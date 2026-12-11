---
title: StatefulMachineSet

iep-number: NNNN

creation-date: 2026-09-17

status: implementable

authors:

- "@shawnsarwar"

reviewers: []

---

# IEP-NNNN: StatefulMachineSet

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
    - [Goals](#goals)
    - [Non-Goals](#non-goals)
- [Proposal](#proposal)
    - [Overview](#overview)
    - [Packaging](#packaging)
    - [StatefulMachineSet API](#statefulmachineset-api)
    - [Template changes](#template-changes)
    - [Example](#example)
    - [Member identity and naming](#member-identity-and-naming)
    - [Machine health](#machine-health)
    - [Creating Machines](#creating-machines)
    - [Rollout](#rollout)
    - [Scale-down and deletion](#scale-down-and-deletion)
    - [Status](#status)
- [Security Considerations](#security-considerations)
- [Testing Strategy](#testing-strategy)
- [Alternatives](#alternatives)

## Summary

Introduce `StatefulMachineSet`, an optional operator that keeps a requested number of VM workloads running from one template. It follows the Kubernetes StatefulSet pattern, from which it takes its name.

Each workload in the set, called a member, has a stable identity. It runs on one Machine at a time, which remains replaceable. The member's data disks and network identity survive when its Machine is recreated, and are kept when the set is scaled down or deleted.

When a member's Machine is deleted or evicted, the set recreates it. When the Machine template changes, the set replaces the members' Machines one at a time.

## Motivation

IronCore's `Machine` is a replaceable execution resource. [IEP-21](https://github.com/ironcore-dev/enhancements/blob/main/ieps/21-machine-eviction.md) defines eviction through Machine deletion and leaves recreation to an external owner. Today, direct API consumers have to recreate evicted Machines and reattach their disks and network interfaces themselves.

Several Machine properties, such as the MachineClass, are immutable. Changing them means creating a new Machine. A workload that should outlive a single Machine needs its data disks, its addresses, and its declared configuration to carry over to the new Machine.

[Issue #65](https://github.com/ironcore-dev/enhancements/issues/65) discusses this ownership boundary, and [issue #75](https://github.com/ironcore-dev/enhancements/issues/75) outlines the set proposed here. The proposal covers a singleton VM as well as a homogeneous group, such as three VMs of a clustered application with the same configuration but independent data disks and addresses. A heterogeneous application uses several sets.

### Goals

- Maintain a requested number of members from one template, each running on one Machine at a time, and recreate a member's Machine when it has been deleted or evicted.
- Give each member a stable identity and its own data Volumes and NetworkInterfaces, which survive the recreation of its Machine.
- Apply Machine template changes by rolling the set, replacing one member's Machine at a time.
- Keep members' data Volumes and network identity when the set is scaled down or deleted.
- Let an existing VM be brought under a set with one replica, by referencing its Volumes and NetworkInterfaces in the Machine template.

### Non-Goals

These are out of scope for this version. Deferred features are described under [Alternatives](#alternatives).

- Updating Machines in place, live migration, or CPU and memory hotplug. A Machine's MachineClass is immutable, and IronCore has no API for live migration or hotplug. A recreated Machine is a new object with a new UID.
- Mutating either created or pre-existing Volumes or NetworkInterfaces. Users resize Volumes or rotate their keys through the Volume API directly.
- Health checks beyond a new Machine coming up, and recovering unhealthy VMs. This depends on more detailed Machine health reporting; today a Machine reports only its state (see [Machine health](#machine-health)).
- Per-member configuration or heterogeneous sets.
- Reserving compute capacity.
- Snapshots, backup, and restore.
- Taking over Machines that are managed by other controllers.

## Proposal

### Overview

Introduce a namespaced `StatefulMachineSet` resource, reconciled by one controller. The controller works only through IronCore's public APIs; placement, provisioning, attachment, and power remain with the existing controllers, poollets, and providers.

A member is one VM workload of the set. It is identified by its ordinal and has its own Volumes and NetworkInterfaces, created from the set's templates and retained until explicitly deleted. Its Machine is its current execution: it is replaced on rollout and recreated automatically after deletion or eviction.

For a set `my-application` with a Volume template `data` and a NetworkInterface template `primary`, the member with ordinal `2` consists of:

| Object | Name | Created by | Deleted by |
| --- | --- | --- | --- |
| Machine | `my-application-2` | The set | The set on rollout or scale-down; a user; eviction; garbage collection on set deletion |
| Volume from template `data` | `my-application-data-2` | The set | A user |
| NetworkInterface from template `primary` | `my-application-primary-2` | The set | A user |
| Ephemeral Volumes and NetworkInterfaces defined in the Machine template | (per Machine) | IronCore, with the Machine | With their Machine |

The set labels the Machines it creates with the template's labels, and the Volumes and NetworkInterfaces it creates with their template's labels and the selector's labels. All of them also get labels with the set's name and the member's ordinal. Machines have a controller owner reference to the set. Volumes and NetworkInterfaces have none, so garbage collection never deletes them.

### Packaging

StatefulMachineSet is an optional operator, installed by deployments that need it. Its API is a CustomResourceDefinition with its own API group, because IronCore's aggregated API server serves `compute.ironcore.dev`. This document writes the group as `<group>`.

### StatefulMachineSet API

| Field | Meaning |
| --- | --- |
| `spec.replicas` | Number of members; default `1`. |
| `spec.selector` | Label selector for the set's Machines; required and immutable. Only `matchLabels` is allowed, and `template.metadata.labels` must contain its labels. |
| `spec.template.metadata` | Labels and annotations of each Machine. |
| `spec.template.spec` | A Machine spec, passed through to each Machine. |
| `spec.volumeTemplates[]` | Templates for per-member Volumes: `metadata`, with a required `name` and optional labels and annotations, and a Volume `spec`. |
| `spec.networkInterfaceTemplates[]` | Templates for per-member NetworkInterfaces: `metadata`, with a required `name` and optional labels and annotations, and a NetworkInterface `spec`. |
| `spec.revisionHistoryLimit` | Number of template revisions kept for rollback; default `10`. |

Volumes and NetworkInterfaces created from `spec.volumeTemplates[]` and `spec.networkInterfaceTemplates[]` are appended to `template.spec.volumes` and `template.spec.networkInterfaces` as references, after the inline entries, in template order, and under the template's `metadata.name`. These entries are durable and belong to the member: they are kept across Machine incarnations.

Conversely, inline entries are part of the Machine template, so changing them rolls the set. Each new Machine gets them again: ephemeral volumes, ephemeral interfaces, and local disks are created anew, while referenced Volumes and NetworkInterfaces are reattached.

The set copies the templates to every member and does not check whether a value makes sense for more than one member. A fixed IP, prefix, VirtualIP reference, hostname, or inline reference to an existing Volume or NetworkInterface is copied to every member, which can result in duplicate addresses or members that do not come up. A reference to an existing Volume, NetworkInterface, or VirtualIP can be used by only one Machine, so a set with such a reference works only with `replicas: 1`; a further member does not come up. Likewise, an inline entry with the same name as a template makes IronCore reject the Machine. IronCore's controllers handle invalid values as for any Machine, Volume, or NetworkInterface. Making the templates fit the number of members is the user's responsibility.

A member's network identity consists of its NetworkInterfaces created from templates, with their IPs, prefixes, and VirtualIP. Attaching the same NetworkInterfaces to every new Machine keeps this identity. An ephemeral NetworkInterface defined inline gets new addresses with every new Machine.

### Template changes

Once a set is defined, the set definition remains mutable, but the behavior on change depends on the resource and sometimes the specific property. In most cases, instances are not mutated by the set, and changes will be applied either on rollout, or when Volumes, NetworkInterfaces, or Machines are created later.

| Change | Effect |
| --- | --- |
| `selector` | Not allowed; the selector is immutable. |
| `template.metadata` | Applied to existing Machines. Must keep the selector's labels. |
| `template.spec`, except `power` | Rolls the set (see [Rollout](#rollout)). |
| `template.spec.power` | Value only applies on Machine creation. |
| Contents of `volumeTemplates`, `networkInterfaceTemplates` | Applies only to Volumes and NetworkInterfaces created after the change. |
| Adding, removing, or reordering templates | Rolls the set, because it changes each Machine's volumes or network interfaces. |
| `replicas` | Applies at once. |
| `revisionHistoryLimit` | Applies at once; does not roll the set. |

`power` is excluded from rolling, because a change of power state should not replace Machines. Other fields can be excluded the same way later, for example fields that IronCore can change on a running Machine.

The set never changes existing Volumes or NetworkInterfaces. To add a data disk or network interface to every member, add a template; this rolls the set, and each member's new Machine gets its new resource. Removing a template also rolls the set, removing the reference, but leaving the dangling resources in place.

Only the template is compared. A change to the content behind a reference, such as new ignition data in the same Secret or a new image pushed to the same tag, does not roll the set. Each new Machine uses the content that is current when it is created.

### Example

```yaml
apiVersion: <group>/v1alpha1
kind: StatefulMachineSet
metadata:
  name: my-application
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-application
  template:
    metadata:
      labels:
        app: my-application              # must contain the selector's labels
    spec:                                # Machine spec: changes roll the set
      machineClassRef:
        name: my-machine-class
      ignitionRef:
        name: my-ignition
      volumes:
        - name: root                     # inline: recreated with every Machine
          ephemeral:
            volumeTemplate:
              spec:
                volumeClassRef:
                  name: my-volume-class
                resources:
                  storage: 20Gi
                dataSource:
                  osImage:
                    image: registry.example.org/images/my-image:v1
  volumeTemplates:                       # appended as references; changes apply only to new Volumes
    - metadata:
        name: data
      spec:
        volumeClassRef:
          name: my-volume-class
        resources:
          storage: 100Gi
  networkInterfaceTemplates:             # appended as references; changes apply only to new NetworkInterfaces
    - metadata:
        name: primary
      spec:
        networkRef:
          name: my-network
        ipFamilies:
          - IPv4
        ips:
          - ephemeral:
              prefixTemplate:
                spec:
                  ipFamily: IPv4
                  prefixLength: 32
                  parentRef:
                    name: my-prefix
        virtualIP:
          ephemeral:
            virtualIPTemplate:
              spec:
                type: Public
                ipFamily: IPv4
```

Each of the three members gets its own data Volume, private address, and public VirtualIP, which survive the recreation of the member's Machine and the deletion of the set. Changing the image of the inline `root` volume rolls the set, and each new Machine boots from a new root Volume with that image.

### Member identity and naming

Members have ordinals from `0` to `replicas - 1`. A member's objects have fixed names: its Machine is `<set>-<ordinal>`, and its Volumes and NetworkInterfaces created from templates are `<set>-<template>-<ordinal>`, where `<template>` is the template's `metadata.name`.

If a Volume or NetworkInterface with such a name already exists, the member uses it as it is, whoever created it, as StatefulSet does with PersistentVolumeClaims. A set therefore picks up the resources of a deleted set with the same name, and the resources of a member that is scaled down and up again. If such a resource lacks one of the selector's labels, the set reports `MissingLabels`; it does not change the resource.

An existing Machine with a member's name that the set does not own is not adopted; the set reports `NameConflict` and never deletes a Machine it did not create. The selector does not adopt Machines either: a Machine that matches the selector but is not a member is reported as `SelectorOverlap` and does not block the set. Because a Machine name exists only once, a member never has two Machines.

To bring an existing VM under a set, reference its Volumes and NetworkInterfaces in the Machine template with `volumeRef` and `networkInterfaceRef`, delete its Machine, and create the set with `replicas: 1`. The set's Machine attaches the same resources, so data and addresses are kept, while the root disk comes from the template, so OS updates roll the set as usual. The set does not create, label, or delete referenced resources.

### Machine health

A new Machine has come up once it is `Running` with all its volumes and network interfaces attached. Until then, it holds back the creation and replacement of other members' Machines. Once it has come up, it holds nothing back, even if it is later shut down. The set never restarts, powers on, or replaces a Machine because of its state.

### Creating Machines

The set creates Machines for members that have none, one at a time, in ascending ordinal order, each after the previous one has come up. This covers new members and members whose Machine was deleted, including by eviction. For each member, the set:

1. Waits until the member's previous Machine is gone and has released the member's Volumes and NetworkInterfaces.
2. Creates the member's Volumes and NetworkInterfaces from the current templates if they do not exist yet.
3. Creates the Machine from the current template, with the template entries appended.

As with StatefulSet, the set does not check that the objects the template references exist, such as the MachineClass or the ignition Secret. A Machine with a bad or missing reference does not come up, which halts further progress (see [Machine health](#machine-health)).

A Machine on an unreachable pool cannot finish deleting, so its member waits (see [Interaction with fencing](#interaction-with-fencing)). If a new Machine cannot be placed, the member waits with `WaitingForCapacity` and keeps its resources.

### Rollout

A Machine is outdated when its template differs from the current one: the `spec`, apart from fields excluded from rolling, or the list of Volume and NetworkInterface templates.

A rollout starts only when every requested member has a Machine that has come up, so members without a Machine are created first, in ascending order (see [Creating Machines](#creating-machines)). The set then replaces outdated Machines one at a time, highest ordinal first: it deletes the Machine and creates it again from the latest template.

An outdated Machine that has not come up is the exception: the set replaces it straight away, without waiting for the rest of the set. Such a Machine is not serving, so replacing it disrupts nothing, and changing the template is enough to recover from a bad change. A Machine that has not come up but is not outdated, for example one waiting for capacity, is left as it is.

Each replacement takes that member out of service and recreates its inline ephemeral volumes, ephemeral interfaces, and local disks. A new Machine that never comes up, for example because of a typo in a reference, stops the rollout at that member until the template is changed again.

To roll back, write an earlier template back into the spec, for example from the set's revision history or by reverting it in Git. Revisions are identified by their content, so Machines already on the restored revision are left as they are; the others are replaced as in any rollout, and Machines that have not come up are replaced straight away. `kubectl rollout undo` does not support custom resources; the equivalent is to copy the template from a stored revision into `spec.template`. Each replaced member reboots, and its inline ephemeral volumes are rebuilt from the restored template. Data on retained Volumes is not rolled back, and changes to the contents of Volume and NetworkInterface templates are not part of a revision.

### Scale-down and deletion

Scale-down deletes Machines one at a time, highest ordinal first. Their Volumes and NetworkInterfaces remain, and are used again with the same ordinal when the set is scaled up again.

Deleting the StatefulMachineSet deletes only its Machines. Volumes and NetworkInterfaces remain and count against quotas until users delete them, for example by name or by the set's label.

### Status

| Field | Meaning |
| --- | --- |
| `observedGeneration` | Generation observed by the controller. |
| `replicas` | Existing Machines of the set. |
| `readyReplicas` | Machines that have come up (see [Machine health](#machine-health)). A later shutdown does not change this. |
| `updatedReplicas` | Machines created from the current template and list of templates. |
| `selector` | The set's selector as a string, for the scale subresource and tools. |
| `currentRevision` | Revision the set ran before the current rollout; equal to `updateRevision` once every member is updated. |
| `updateRevision` | Identifier of the current template and list of templates, apart from fields excluded from rolling, derived from their content. |
| `conditions` | `Ready` and `Progressing`. The reason and message name the blocking ordinal or object. `SelectorOverlap` and `MissingLabels` are reported without blocking the set and name the object concerned. |

The set keeps its last `revisionHistoryLimit` revisions as history for rollback. How revisions are stored is left to the implementation; ControllerRevisions, as used by [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#revision-history), are the suggested direction.

`Ready` is `True` when every requested member has a Machine that has come up. Power state does not affect it. `Progressing` is `True` while the set has work left: creating, replacing, or deleting Machines. It stays `True` while that work is blocked, and the reason names the blocking member or object, for example a Machine that has not come up or is waiting for capacity, or a name conflict. For a Machine that has not come up because a referenced resource is in use, the message names the resource and the Machine holding it. `Progressing` is `False` only when nothing is left to do. As with StatefulSet, there is no progress deadline; users and tools that need one apply their own timeout.

## Security Considerations

- **Acting for the user.** Permission to create a StatefulMachineSet effectively grants creating Machines, Volumes, NetworkInterfaces, and public VirtualIPs in that namespace. Existing quotas apply to everything the controller creates.
- **Retained resources.** Volumes and NetworkInterfaces outlive the set. Their data and public addresses stay allocated until a user deletes them.
- **Resource reuse.** The set uses existing Volumes and NetworkInterfaces by name. A user who can create those resources in the namespace can place one under an expected name; the namespace is the trust boundary, as for StatefulSet PersistentVolumeClaims. IronCore does not attach a resource that another Machine claims. The selector never makes the set adopt or delete a Machine. A resource used by name without the selector's labels is not selected by LoadBalancers or NetworkPolicies on those labels; the set reports `MissingLabels`.
- **One Machine per member.** The stable Machine name prevents two Machines for the same member, and the set waits until the old Machine is gone before creating a new one. An unreachable pool never leads to a second Machine (see [Interaction with fencing](#interaction-with-fencing)).
- **Template values.** The set copies every template value to each member without checking it, so a value meant for one member, such as a fixed address or a reference to an existing Volume, ends up on all of them.
- **Secrets.** The set has no access to Secrets. It passes the Secret references in the templates to Machines and Volumes, so all members share those Secrets.

## Testing Strategy

- **Unit and envtest:** appending template entries, rollout detection with `power` excluded, content-derived revisions, adoption by name and `NameConflict` for Machines, and status. Validation: the selector is immutable, allows only `matchLabels`, and is contained in the template labels; templates require `metadata.name`. A Machine with a member's name that the set does not own gives `NameConflict` and is not deleted; a non-member Machine matching the selector gives `SelectorOverlap`, and a resource used by name without the selector's labels gives `MissingLabels`, neither blocking the set nor changing the object.
- **End to end** (IronCore e2e suite), on a multi-host environment with network-attached Volumes and IronCore networking: provisioning, a rollout after a Machine template change including the image of an inline root volume, recreation after eviction, scale-down and scale-up, set deletion and recreation, and capacity shortage. After each recreation, check that Volumes, IPs, prefixes, VirtualIPs, and interface order from templates are unchanged and inline ephemeral volumes are new. Check that a rollout replaces one Machine at a time, highest ordinal first; that adding a template rolls the set, while changes to `power` or to the contents of Volume and NetworkInterface templates do not; that a Machine that never comes up stops the rollout and is replaced once the template is fixed, without manual deletion; and that a Machine shut down after coming up does not stop it. Check that reverting to an earlier template leaves Machines on it untouched and returns replaced and stuck Machines to it, and that the history is limited to `revisionHistoryLimit`. Check that a set with one replica whose template references existing Volumes and NetworkInterfaces keeps them across a rollout and across deletion and recreation of the set.

## Alternatives

Alternatives under "Deferred" are excluded from this version but may be added later. Alternatives under "Not chosen" were considered and set aside for this design.

### Deferred

#### Other rollout strategies

StatefulSet also offers `partition` for canaries, `maxUnavailable` for parallel updates, and `OnDelete`, which leaves the timing to the user. This version rolls one Machine at a time. A limit that never replaces Machines automatically is closely related to `OnDelete` (see [Disruption control](#disruption-control)).

#### Disruption control

GCP managed instance groups let users bound how disruptive an update may be: no action, refreshing a running VM, restarting it, or replacing it. In IronCore, a running Machine can attach and detach Volumes and NetworkInterfaces, and its power state and metadata change without replacement; other changes, such as the MachineClass, need a new Machine. Restarting a Machine applies nothing new, so there is no level between the two.

This version already takes the least disruptive action that applies a change: template metadata is applied in place, `power` only on creation, the contents of Volume and NetworkInterface templates only to new resources, and every other template change replaces Machines. Disruption control can be added later with defaults that keep this behavior. A first candidate is attaching added Volumes and NetworkInterfaces to running Machines instead of rolling the set.

#### Retention policies

The set could offer policies to delete Volumes and NetworkInterfaces on scale-down or set deletion, as StatefulSet does with `persistentVolumeClaimRetentionPolicy`. This version always retains them and leaves cleanup to the user. A policy can be added with `Retain` as the default.

#### Interaction with fencing

A Machine on a pool that stays unreachable cannot finish deleting, so its member waits and the set does not create a replacement. Replacing it safely needs a platform fencing mechanism, which guarantees that the old Machine can no longer write to its disks before a new Machine starts. The set does not implement its own mechanism; once IronCore provides one, the set will use it to replace Machines on unreachable pools.

### Not chosen

#### Per-member API object

An earlier draft proposed a controller-owned per-member object that recorded each member's resources, UIDs, and replacement progress. Stable names and labels make that state derivable from existing objects, so the extra API, its RBAC, and its garbage-collection rules are not needed.

#### Dedicated template type

An earlier draft used a set-specific subset of the Machine spec with its own root-disk fields. Passing the Machine spec through needs no change to the set when the Machine API gains fields, and leaves validation to IronCore's controllers.

#### Applying template changes to existing resources

The set could push Volume size or encryption changes from the templates to existing Volumes. Volumes and NetworkInterfaces are first-class API objects that users can change directly, so the set leaves them alone and applies template changes only to resources it creates later.

#### Adopting Machines by selector

StatefulSet adopts an unowned Pod whose name and labels match. The set does not adopt Machines. Deleting a set deletes its Machines, and only its Volumes and NetworkInterfaces remain, which the set finds again by name. Machines are left behind only when a set is deleted with `--cascade=orphan`; a new set reports them as `NameConflict`, and the user deletes them. Adopting them would break the rule that the set deletes only Machines it created.

#### StatefulSet behavior for stuck rollouts

With its default ordered policy, StatefulSet waits for a Pod that never becomes ready, even after the template is fixed. The user must also delete the stuck Pod, which the Kubernetes documentation describes as a known issue. The set instead replaces an outdated Machine that has not come up straight away (see [Rollout](#rollout)), so fixing the template is enough. This disrupts nothing, because such a Machine is not serving. It also makes rollback a plain revert of the template.

#### External orchestration only

Consumers can already recreate Machines and reattach resources themselves, but each would repeat the same IronCore-specific lifecycle and failure handling.
