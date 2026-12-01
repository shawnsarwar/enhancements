---
title: MachineSet

iep-number: NNNN

creation-date: 2026-09-17

status: implementable

authors:

- "@shawnsarwar"

reviewers: []

---

# IEP-NNNN: MachineSet

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
    - [Goals](#goals)
    - [Non-Goals](#non-goals)
- [Proposal](#proposal)
    - [Overview](#overview)
    - [Packaging](#packaging)
    - [MachineSet API](#machineset-api)
    - [Template changes](#template-changes)
    - [Network interface templates](#network-interface-templates)
    - [Example](#example)
    - [Member identity and naming](#member-identity-and-naming)
    - [Machine health](#machine-health)
    - [Creating Machines](#creating-machines)
    - [Rollout](#rollout)
    - [Volume changes](#volume-changes)
    - [Scale-down and deletion](#scale-down-and-deletion)
    - [Status](#status)
- [Security Considerations](#security-considerations)
- [Testing Strategy](#testing-strategy)
- [Alternatives](#alternatives)

## Summary

Introduce `MachineSet`, an optional operator that keeps a requested number of VM workloads running from one template, following the Kubernetes StatefulSet pattern.

Each workload in the set, called a member, has a stable identity. It runs on one Machine at a time, which remains replaceable. The member's data disks and network identity survive when its Machine is recreated, and are kept when the set is scaled down or deleted. The root disk is recreated from the image with each new Machine, so durable data belongs on data disks.

When a member's Machine is deleted or evicted, MachineSet recreates it. When the template changes in a way that requires a new Machine, such as a new compute class or image, MachineSet replaces the members' Machines one at a time. Disks can be expanded, and their encryption keys rotated, without replacing Machines.

## Motivation

IronCore's `Machine` is a replaceable execution resource. [IEP-21](https://github.com/ironcore-dev/enhancements/blob/main/ieps/21-machine-eviction.md) defines eviction through Machine deletion and leaves recreation to an external owner. Today, direct API consumers have to recreate evicted Machines and reattach their disks and network interfaces themselves.

Several Machine properties, such as the MachineClass and the root image, are immutable. Changing them means creating a new Machine. A workload that should outlive a single Machine needs its data disks, its addresses, and its declared configuration to carry over to the new Machine.

[Issue #65](https://github.com/ironcore-dev/enhancements/issues/65) discusses this ownership boundary, and [issue #75](https://github.com/ironcore-dev/enhancements/issues/75) outlines the MachineSet proposed here. The proposal covers a singleton VM as well as a homogeneous group, such as three broker VMs with the same configuration but independent data disks and addresses. A heterogeneous application uses several MachineSets.

### Goals

- Maintain a requested number of members from one template, each running on one Machine at a time, and recreate a member's Machine when it has been deleted or evicted.
- Give each member a stable identity and its own data Volumes and NetworkInterfaces, which survive the recreation of its Machine.
- Apply template changes that require a new Machine by rolling the set, replacing one member's Machine at a time.
- Allow root and data Volumes to be expanded, and their encryption keys rotated, in place.
- Keep members' data Volumes and network identity when the set is scaled down or deleted.

### Non-Goals

These are out of scope for this version. Deferred features are described under [Alternatives](#alternatives).

- Updating Machines in place, live migration, or CPU and memory hotplug. A Machine's MachineClass is immutable, and IronCore has no API for live migration or hotplug. A recreated Machine is a new object with a new UID.
- Health checks beyond a new Machine coming up, and recovering unhealthy VMs. This depends on more detailed Machine health reporting; today a Machine reports only its state (see [Machine health](#machine-health)).
- Per-member configuration, heterogeneous sets, or adding and removing data Volumes and NetworkInterfaces after the set has been created.
- Reserving compute capacity.
- Snapshots, backup, and restore.
- Taking over Machines that are managed by other controllers.

## Proposal

### Overview

Introduce a namespaced `MachineSet` resource, reconciled by one controller. The controller works only through IronCore's public APIs; placement, provisioning, attachment, and power remain with the existing controllers, poollets, and providers.

A member is one VM workload of the set. It is identified by its ordinal and has its own data Volumes and NetworkInterfaces, which last as long as the member. Its Machine and root Volume are its current execution: they are replaced on rollout and recreated after deletion or eviction.

The root Volume is created from the image with each new Machine and does not keep its content. Workloads must keep data that has to survive on data Volumes, so that a new OS image can be applied by rolling the set.

For a set `brokers` with a data Volume template `data` and a NetworkInterface template `primary`, the member with ordinal `2` consists of:

| Object | Name | Created by | Deleted by |
| --- | --- | --- | --- |
| Machine | `brokers-2` | MachineSet | MachineSet on rollout or scale-down; a user; eviction; garbage collection on set deletion |
| Root Volume | `brokers-2-root` | Machine ephemeral-volume controller | Garbage collection, with its Machine |
| Data Volume | `brokers-data-2` | MachineSet | A user |
| NetworkInterface | `brokers-primary-2` | MachineSet | A user |
| Ephemeral Prefix, VirtualIP | (per NetworkInterface) | NetworkInterface controllers | With their NetworkInterface |

The controller labels every Machine, data Volume, and NetworkInterface it creates with:

| Label | Value |
| --- | --- |
| `machineset.<group>/name` | Name of the MachineSet. |
| `machineset.<group>/uid` | UID of the MachineSet. |
| `machineset.<group>/ordinal` | Ordinal, such as `2`. |
| `machineset.<group>/template` | Template name (Volumes and NetworkInterfaces only). |
| `machineset.<group>/revision` | Template revision (Machines only). |

Machines have a controller owner reference to the MachineSet. Data Volumes and NetworkInterfaces have none, so garbage collection never deletes them.

### Packaging

MachineSet is packaged as an optional operator. Deployments that need it install it into the cluster that serves the IronCore API. It consists of:

- a `MachineSet` CustomResourceDefinition with `status` and `scale` subresources;
- the controller;
- a validating webhook for the rules in this document;
- RBAC that lets the controller manage Machines, Volumes, and NetworkInterfaces. It needs no access to Secrets, classes, or pools.

The CRD needs its own API group. IronCore's aggregated API server serves `v1alpha1.compute.ironcore.dev` through an APIService, so a CRD cannot share that group and version. This document writes the group as `<group>`.

### MachineSet API

The template is a dedicated MachineSet type, not a full `MachineSpec`. The controller translates it into each Machine's fields. Field names follow the Machine and Volume APIs where a direct counterpart exists.

| MachineSet field | Machine field set by the controller |
| --- | --- |
| `spec.replicas` | Number of Machines; default `1`. |
| `spec.template.metadata` | `metadata.labels`, `metadata.annotations` |
| `spec.template.spec.machineClassRef` | `spec.machineClassRef` |
| `spec.template.spec.machinePoolRef` | `spec.machinePoolRef` (optional) |
| `spec.template.spec.machinePoolSelector` | `spec.machinePoolSelector` (optional) |
| `spec.template.spec.tolerations` | `spec.tolerations` (optional) |
| `spec.template.spec.ignitionRef` | `spec.ignitionRef` (optional) |
| `spec.template.spec.efiVars` | `spec.efiVars` (optional) |
| `spec.template.spec.ephemeralVolume.name` | `spec.volumes[0].name`; default `root` |
| `spec.template.spec.ephemeralVolume.image` | `spec.volumes[0].ephemeral.volumeTemplate.spec.dataSource.osImage.image` |
| `spec.template.spec.ephemeralVolume.size` | `spec.volumes[0].ephemeral.volumeTemplate.spec.resources.storage` |
| `spec.template.spec.ephemeralVolume.volumeClassRef` | `spec.volumes[0].ephemeral.volumeTemplate.spec.volumeClassRef` |
| `spec.template.spec.ephemeralVolume.encryption.secretRef` | `spec.volumes[0].ephemeral.volumeTemplate.spec.encryption.secretRef` |
| `spec.volumeTemplates[i]` | `spec.volumes[i+1].volumeRef` to Volume `<set>-<name>-<ordinal>`, whose spec is `spec.volumeTemplates[i].spec` |
| `spec.networkInterfaceTemplates[i]` | `spec.networkInterfaces[i].networkInterfaceRef` to NetworkInterface `<set>-<name>-<ordinal>` |
| (none) | `spec.power: On` on creation |

A data Volume template has a `name`, optional `metadata`, and a `spec` that is passed through to each Volume. All Volume spec fields are supported, except `claimRef` and `unclaimable`, which IronCore sets. A NetworkInterface template has a `name`, optional `metadata`, and a `spec` described in [Network interface templates](#network-interface-templates).

Template names are unique within their list, and attachment names are unique on the Machine.

A template field is allowed if every member can share its value, or if each member gets its own value from it, such as an address allocated per member. Values that only one member can use are limited to sets of at most one member; see [Network interface templates](#network-interface-templates). Machine fields not listed above can be added under the same rule. `guestConfig.hostname` is not supported: IronCore passes it to the guest as is, so a template would give every member the same hostname.

### Template changes

| Behaviour | Fields |
| --- | --- |
| Rolls the set (see [Rollout](#rollout)) | `machineClassRef`, `machinePoolRef`, `machinePoolSelector`, `tolerations`, `ignitionRef`, `efiVars`, `ephemeralVolume.image`, `ephemeralVolume.volumeClassRef` |
| Applied to existing Volumes | `ephemeralVolume.size` and `volumeTemplates[].spec.resources.storage` (increase only); `ephemeralVolume.encryption` and `volumeTemplates[].spec.encryption` (see [Volume changes](#volume-changes)) |
| Applies at once | `replicas` |
| Applied to existing Machines | `template.metadata.labels`, `template.metadata.annotations` |
| Immutable | everything else, including Volume and NetworkInterface template metadata, `ephemeralVolume.name`, all other `volumeTemplates[].spec` fields, the NetworkInterface templates, and adding, removing, or reordering templates |

Size and encryption changes never roll the set, and other Volume template changes are not applied to existing Volumes; see [Volume changes](#volume-changes).

Only references are compared. A change to the content behind a reference, such as new ignition data in the same Secret or a new image pushed to the same tag, does not create a revision. Each new Machine uses the content that is current when it is created.

`machinePoolRef` is optional. If it is set, MachineSet does not check whether that pool can reach the members' data Volumes and Networks.

### Network interface templates

All members are created from one template, so a field must either yield a distinct value per member or be safe to share. Fixed values work only when there is a single member.

| NetworkInterface field | Allowed |
| --- | --- |
| `networkRef` | Any set. Shared by all members. |
| `ipFamilies` | Any set. |
| `ips[].ephemeral.prefixTemplate` with `prefixLength` and `parentRef` or `parentSelector` | Any set. Each member allocates its own single address (`prefixLength` `32` or `128`) from the parent. The parent must have room for every member; otherwise the next member's Machine does not come up. |
| `prefixes[].ephemeral.prefixTemplate` with `prefixLength` and `parentRef` or `parentSelector` | Any set. Each member allocates its own prefix of that length from the parent, which must have room for every member. |
| `virtualIP.ephemeral.virtualIPTemplate` | Any set. Each member gets its own VirtualIP. With `reclaimPolicy: Retain`, a VirtualIP is kept when a user deletes its NetworkInterface and must be deleted separately. |
| `attributes` | Any set. Copied to each member unchanged; their meaning is defined by the provider. |
| `metadata.labels`, `metadata.annotations`, and the metadata of `prefixTemplate` and `virtualIPTemplate` | Any set. Copied to each member's objects. |
| `ips[].value`, `prefixes[].value`, `prefixTemplate.spec.prefix` | Only while `replicas` is at most `1`. |
| `virtualIP.virtualIPRef` | Only while `replicas` is at most `1`. |
| `machineRef`, `providerID` | Rejected. Set by the system. |

A fixed IP or prefix names one specific address, so it cannot be fanned out to several members. If a `prefixTemplate` with a fixed `prefix` names a parent prefix, IronCore's IPAM allocates it only while it is free, so a second member's allocation would never succeed. Without a parent, IronCore accepts the prefix as allocated without a check, and a fixed `value` is passed to the network as is; in both cases every member would get the same address. A VirtualIP reference points to one VirtualIP, which can be assigned to only one NetworkInterface. A set that uses one of these fields cannot be scaled beyond one member.

A member's network identity consists of its NetworkInterfaces, their IPs, prefixes, and VirtualIP, and the order of the interfaces. Reattaching the same NetworkInterfaces to every new Machine keeps this identity. The guest MAC address is not part of the IronCore API and is not preserved.

### Example

```yaml
apiVersion: <group>/v1alpha1
kind: MachineSet
metadata:
  name: brokers
spec:
  replicas: 3
  template:
    spec:
      machineClassRef:
        name: broker-medium
      ignitionRef:
        name: broker-ignition
      ephemeralVolume:
        name: root
        image: registry.example.org/images/broker:v1
        size: 20Gi
        volumeClassRef:
          name: fast
  volumeTemplates:
    - name: data
      spec:
        volumeClassRef:
          name: durable-expandable
        resources:
          storage: 100Gi
  networkInterfaceTemplates:
    - name: primary
      spec:
        networkRef:
          name: application-network
        ipFamilies:
          - IPv4
        ips:
          - ephemeral:
              prefixTemplate:
                spec:
                  ipFamily: IPv4
                  prefixLength: 32
                  parentRef:
                    name: application-prefix
        virtualIP:
          ephemeral:
            virtualIPTemplate:
              spec:
                type: Public
                ipFamily: IPv4
```

Each of the three members gets its own data Volume, private address, and public VirtualIP. These survive the recreation of the member's Machine and the deletion of the set. Each new Machine boots from a new root Volume.

### Member identity and naming

Members have ordinals from `0` to `replicas - 1`. A member's objects have fixed names: its Machine is `<set>-<ordinal>`, and its data Volumes and NetworkInterfaces are `<set>-<template>-<ordinal>`.

MachineSet uses an existing object under one of these names only if it belongs to the set. Otherwise it reports `NameConflict` and creates nothing for that member; it never adopts or overwrites other objects. A member that is scaled down and up again gets its own data Volumes and NetworkInterfaces back. A set that is deleted and created again under the same name is blocked until the old set's resources are deleted. Because a Machine name exists only once, a member never has two Machines.

### Machine health

A new Machine has come up once it is `Running` with all its volumes and network interfaces attached. Until then, it holds back the creation and replacement of other members' Machines. Once it has come up, it holds nothing back, even if it is later shut down. MachineSet never restarts, powers on, or replaces a Machine because of its state.

### Creating Machines

MachineSet creates Machines for members that have none, one at a time, in ascending ordinal order, each after the previous one has come up. This covers new members and members whose Machine was deleted, including by eviction. For each member, MachineSet:

1. Checks that the member's names are available. Otherwise it reports `NameConflict` and creates nothing.
2. Waits until the member's previous Machine is gone and has released the member's data Volumes and NetworkInterfaces.
3. Creates the data Volumes and NetworkInterfaces if they do not exist yet, and then the Machine from the current template.

As with StatefulSet, MachineSet does not check that the objects the template references exist, such as the MachineClass or the ignition Secret. A Machine with a bad or missing reference does not come up, which halts further progress (see [Machine health](#machine-health)).

A Machine on an unreachable pool cannot finish deleting, so its member waits (see [Interaction with fencing](#interaction-with-fencing)). If a new Machine cannot be placed, the member waits with `WaitingForCapacity` and keeps its resources.

### Rollout

A Machine is outdated when the template's rollout fields (see [Template changes](#template-changes)) differ from those it was created with.

A rollout starts only when every requested member has a Machine that has come up, so members without a Machine are created first, in ascending order (see [Creating Machines](#creating-machines)). MachineSet then replaces outdated Machines one at a time, highest ordinal first: it deletes the Machine and creates it again from the latest template.

An outdated Machine that has not come up is the exception: MachineSet replaces it straight away, without waiting for the rest of the set. Such a Machine is not serving, so replacing it disrupts nothing, and changing the template is enough to recover from a bad change. A Machine that has not come up but is not outdated, for example one waiting for capacity, is left as it is.

Each replacement takes that member out of service and rebuilds its root disk. Powered-off Machines are replaced too. A new Machine that never comes up, for example because of a typo in a reference, stops the rollout at that member until the template is changed again.

### Volume changes

An increase in disk size or a new encryption Secret in the template is applied to all existing root and data Volumes of the set, including those kept from scale-down, without replacing Machines. Volumes created later use the new values. MachineSet rejects a decrease in size.

Whether a Volume accepts a change depends on its VolumeClass and the Volume API, and the IronCore API server decides. Expansion requires `resizePolicy: ExpandOnly`, and key rotation requires the [Volume encryption-key rotation design](https://github.com/ironcore-dev/enhancements/pull/62). If the API server rejects a change, MachineSet leaves the Volume as it is and names it in the `Progressing` reason (see [Status](#status)). Expanding the guest file system is up to the workload.

### Scale-down and deletion

Scale-down deletes Machines one at a time, highest ordinal first. Their data Volumes and NetworkInterfaces remain, and are reused with their addresses when the set is scaled up again.

Deleting the MachineSet deletes only its Machines. Data Volumes and NetworkInterfaces remain and count against quotas until users delete them, for example by the set's label.

### Status

| Field | Meaning |
| --- | --- |
| `observedGeneration` | Generation observed by the controller. |
| `replicas` | Existing Machines of the set. |
| `readyReplicas` | Machines that have come up (see [Machine health](#machine-health)). A later shutdown does not change this. |
| `updatedReplicas` | Machines created from the current template's rollout fields. |
| `updateRevision` | Identifier of the current template's rollout fields. |
| `conditions` | `Ready` and `Progressing`. The reason and message name the blocking ordinal or object. |

`Ready` is `True` when every requested member has a Machine that has come up. Power state does not affect it. `Progressing` is `True` while MachineSet has work left: creating, replacing, or deleting Machines, or applying Volume changes. It stays `True` while that work is blocked, and the reason names the blocking member or object, for example a Machine that has not come up or is waiting for capacity, a name conflict, or a Volume change that the API server rejected. It is `False` only when nothing is left to do. As with StatefulSet, there is no progress deadline; users and tools that need one apply their own timeout.

Members, including those outside the desired range, can be listed by the `machineset.<group>/uid` label across Machines, Volumes, and NetworkInterfaces.

## Security Considerations

- **Acting for the user.** Permission to create a MachineSet effectively grants creating Machines, Volumes, NetworkInterfaces, and public VirtualIPs in that namespace. Existing quotas apply to everything the controller creates.
- **Retained resources.** Volumes and NetworkInterfaces outlive the set. Their data and public addresses stay allocated until a user deletes them.
- **Resource reuse.** MachineSet only reuses Volumes and NetworkInterfaces that carry its UID label. A user who can create those resources and set labels in the namespace could still place one; the namespace is the trust boundary, as for StatefulSet PersistentVolumeClaims.
- **One Machine per member.** The stable Machine name prevents two Machines for the same member, and MachineSet waits until the old Machine is gone before creating a new one. An unreachable pool never leads to a second Machine (see [Interaction with fencing](#interaction-with-fencing)).
- **Exclusive inputs.** Fixed IPs, fixed prefixes, and VirtualIP references are limited to singletons, so a template cannot hand the same address to several members.
- **Secrets.** MachineSet has no access to Secrets. It passes the template's ignition and encryption Secret references to Machines and Volumes, so all members share those Secrets.

## Testing Strategy

- **Unit and envtest:** template validation and immutability, the NetworkInterface field rules, the translation into Machine fields, revision hashing, name checks, expansion, and status.
- **End to end** (IronCore e2e suite), on a multi-host environment with network-attached Volumes and IronCore networking: provisioning, a rollout for each rollout field, recreation after eviction, scale-down and scale-up, set deletion and recreation, Volume expansion with `ExpandOnly` and `Static` VolumeClasses, and capacity shortage. After each recreation, check that data Volumes, IPs, prefixes, VirtualIPs, and interface order are unchanged and the root Volume is new. Check that a rollout replaces one Machine at a time, highest ordinal first; that Volume size and key changes never roll the set; that a Machine that never comes up stops the rollout and is replaced once the template is fixed, without manual deletion; and that a Machine shut down after coming up does not stop it. Check encryption-key rotation once #62 is implemented.
- **Fault injection:** controller restarts at each step, concurrent template edits, name conflicts, and an unreachable pool. Each test asserts that no member has two Machines and that no data Volume or NetworkInterface is deleted or duplicated.

## Alternatives

Alternatives under "Deferred" are excluded from this version but may be added later. Alternatives under "Not chosen" were considered and set aside for this design.

### Deferred

#### Other rollout strategies

StatefulSet also offers `partition` for canaries, `maxUnavailable` for parallel updates, and `OnDelete`, which leaves the timing to the user. This version rolls one Machine at a time.

#### Retention policies

MachineSet could offer policies to delete Volumes and NetworkInterfaces on scale-down or set deletion, as StatefulSet does with `persistentVolumeClaimRetentionPolicy`. This version always retains them and leaves cleanup to the user. A policy can be added with `Retain` as the default.

#### Interaction with fencing

A Machine on a pool that stays unreachable cannot finish deleting, so its member waits and MachineSet does not create a replacement. Replacing it safely needs a platform fencing mechanism, which guarantees that the old Machine can no longer write to its disks before a new Machine starts. MachineSet does not implement its own mechanism; once IronCore provides one, MachineSet will use it to replace Machines on unreachable pools.

### Not chosen

#### Per-member API object

An earlier draft proposed a controller-owned `MachineSetMember` that recorded each member's resources, UIDs, and replacement progress. Stable names and labels make that state derivable from existing objects, so the extra API, its RBAC, and its garbage-collection rules are not needed.

#### StatefulSet behaviour for stuck rollouts

With its default ordered policy, StatefulSet waits for a Pod that never becomes ready, even after the template is fixed. The user must also delete the stuck Pod, which the Kubernetes documentation describes as a known issue. MachineSet instead replaces an outdated Machine that has not come up straight away (see [Rollout](#rollout)), so fixing the template is enough. This disrupts nothing, because such a Machine is not serving.

#### Persistent root disk

The root disk could optionally be a retained Volume instead of an ephemeral one. A new OS image could then no longer be applied by rolling the set; the OS on each member would have to be updated from inside the guest. Keeping the root disk ephemeral and durable data on data Volumes lets an image update roll the set like any other change. If consumers cannot keep their data on data Volumes, this decision can be revisited.

#### External orchestration only

Consumers can already recreate Machines and reattach resources themselves, but each would repeat the same IronCore-specific lifecycle and failure handling.
