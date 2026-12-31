
PV/PVC, dynamic provisioning, shared volumes and storage troubleshooting deserve substantially more attention.

# 1. Official CKA curriculum

The [official CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md) explicitly includes:

**Storage — 10%**

- Implement storage classes and dynamic volume provisioning.
- Configure volume types, access modes and reclaim policies.
- Manage persistent volumes and persistent volume claims.

**Workloads and Scheduling — 15%**

- Use ConfigMaps and Secrets to configure applications.

**Troubleshooting — 30%**

Storage-related failures can also occur during workload troubleshooting.

Volume knowledge therefore has practical relevance beyond the dedicated 10% storage domain.

# 2. Probability of encountering volume types

The following estimates represent my assessment of the likelihood of encountering each topic in some capacity during a complete CKA examination. They are subjective preparation estimates. CNCF does not publish individual question frequencies.

| Volume type | Estimated likelihood | Priority | Preparation |
|---|---|---|---|
| `persistentVolumeClaim` | Very high | Critical | Memorize |
| `emptyDir` | High | Critical | Memorize |
| `secret` | High | Critical | Memorize |
| `configMap` | High | Critical | Memorize |
| `hostPath` | Medium–High | High | Memorize |
| `local` PV | Medium | High | Practice |
| `nfs` | Low–Medium | Medium | Recognize |
| `downwardAPI` | Low–Medium | Medium | Understand |
| `projected` | Low | Low | Recognize |
| `csi` inline volume | Low | Low | Recognize |
| Generic ephemeral volume | Very low | Low | Skip initially |
| `image` volume | Very low | Low | Skip initially |
| `iscsi` | Very low | Low | Skip |
| `fc` | Very low | Low | Skip |

Official reference: [Kubernetes Volume Types](https://kubernetes.io/docs/concepts/storage/volumes/).

**Important distinction:** CSI-based dynamic provisioning is highly relevant. Manually configuring inline CSI volumes is a lower preparation priority.

# 3. Probability of encountering volumeMounts properties

| Property | Estimated likelihood | Priority |
|---|---|---|
| `name` | Very high | Critical |
| `mountPath` | Very high | Critical |
| `readOnly: true` | High | Critical |
| Multiple containers sharing a volume | High | Critical |
| Multiple volumes in one container | High | Critical |
| `subPath` | Medium–High | High |
| Different mount paths for the same volume | Medium | High |
| `subPathExpr` | Low | Low |
| `mountPropagation` | Very low | Skip |
| `recursiveReadOnly` | Very low | Skip |

I would **add `subPath` to your troubleshooting guide**. It is one of the more important omissions.

Remember that ConfigMap and Secret files mounted using `subPath` do not receive automatic content updates.

Sources: [Using subPath](https://kubernetes.io/docs/concepts/storage/volumes/#using-subpath) · [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/).

# 4. What your actual reference materials contain

I searched the GitHub documents you previously provided.

| Reference | Scenario | Volume-related competency |
|---|---|---|
| [Killer.sh A — Q06](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-10-05-killersh-cka-simulator-A.txt#L191) | Static persistent storage | `hostPath`, PV, PVC, Deployment |
| [Killer.sh B — Q10](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-10-05-killersh-cka-simulator-B.txt#L170) | Dynamic provisioning | StorageClass, PVC, Job |
| [Killer.sh B — Q11](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-10-05-killersh-cka-simulator-B.txt#L201) | Mount credentials | Secret, read-only mount |
| [Killer.sh B — Shared Volume](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-10-05-killersh-cka-simulator-B.txt#L227) | Multi-container Pod | `emptyDir`, shared logs |
| [Desai — Storage](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-07-23-JS_Desai-CKA-questions-V01.txt#L129) | Backup Job | Dynamic PVC provisioning |
| [Desai — Secrets](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-07-23-JS_Desai-CKA-questions-V01.txt#L135) | Secret consumption | Volume and environment variables |
| [Desai — Shared Volume](https://github.com/ichasovshik/KS-B/blob/main/sessions/MockExams/2026-07-23-JS_Desai-CKA-questions-V01.txt#L151) | Three-container Pod | Shared ephemeral storage |

The strongest recurring patterns are persistent storage, Secret mounts and shared ephemeral storage. The Desai and Killer.sh scenarios overlap, so these are not seven independent observations.

# 5. Storage topics missing from your guide

Your guide concentrates on Pod-level volume configuration. The CKA also requires administrator-level storage knowledge.

```text
TOPIC                                      PRIORITY
-------------------------------------------------------
StorageClass creation                      CRITICAL
Dynamic volume provisioning                CRITICAL
PersistentVolume creation                  CRITICAL
PersistentVolumeClaim creation             CRITICAL
PV and PVC binding                         CRITICAL
Troubleshooting Pending PVC                CRITICAL
WaitForFirstConsumer                       CRITICAL
Retain and Delete reclaim policies         CRITICAL
ReadWriteOnce                              CRITICAL
ReadWriteMany                              HIGH
ReadOnlyMany                               HIGH
ReadWriteOncePod                           MEDIUM
Default StorageClass                       HIGH
storageClassName: ""                       HIGH
PV nodeAffinity                            HIGH
PVC expansion                              MEDIUM
StatefulSet volumeClaimTemplates           MEDIUM
volumeMode: Filesystem                     MEDIUM
volumeMode: Block                          LOW
Volume snapshots                           LOW
```

Official references:

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)

# 6. Important corrections to your GitHub guide

I identified several areas where the comparison table could be more precise.

| Topic | Clarification |
|---|---|
| PVC — Shared | Depends on access mode and storage backend. |
| `hostPath` — Shared | Multiple Pods on the same node can access the same host directory. |
| `emptyDir` — Persistent | Survives container restarts but disappears when the Pod is removed from its node. |
| ConfigMap — Persistent | The Kubernetes ConfigMap object survives Pod deletion. Its mounted files are not writable persistent application storage. |
| Secret — Persistent | The Secret object survives Pod deletion independently of its volume mount. |
| Downward API — Shared | Multiple containers in the same Pod can mount it. |
| `readOnly` | Defaults to false at the mount field level, but certain volume sources are inherently read-only. |

### Particularly important CKA distinction

```text
ReadWriteOnce (RWO)
    Read-write access from one NODE.
    Multiple Pods on that node may use the volume.

ReadWriteOncePod (RWOP)
    Read-write access from one POD.
```

This is an important distinction to memorize.

Source: [Kubernetes — Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes).

# 7. Proposed practical training selection

Considering how we drifted into unnecessary specialization during Kustomize training, I would keep this tightly focused.

```text
===============================================================
        CKA — VOLUMES AND VOLUMEMOUNTS — DRAFT 01
===============================================================

SECTION A — POD VOLUMES

[X] V01  ConfigMap mounted as directory                 3 min
[X] V02  ConfigMap mounted as single file, subPath      4 min
[X] V03  Secret mounted read-only                       3 min
[X] V04  Secret volume and environment variables        5 min
[X] V05  Shared emptyDir between containers             5 min
[X] V06  Native sidecar sharing application logs        6 min
[X] V07  hostPath with DirectoryOrCreate                3 min

SECTION B — PERSISTENT STORAGE

[X] V08  Static PV + PVC + Deployment                   7 min
[X] V09  StorageClass + PVC + backup Job                8 min
[X] V10  Default StorageClass configuration             3 min
[X] V11  Reclaim policy and existing PV                 3 min
[X] V12  Local PV and node affinity                     6 min

SECTION C — TROUBLESHOOTING

[X] V13  Diagnose Pending PVC                           5 min
[X] V14  Repair incorrect volumeMount                  4 min
[X] V15  Repair missing ConfigMap or Secret key         4 min
[X] V16  Resolve storage and scheduling conflict       6 min

SECTION D — OPTIONAL

[ ] V17  Downward API volume                           4 min
[ ] V18  Projected ConfigMap and Secret                 5 min
[ ] V19  NFS-backed PersistentVolume                   5 min
[ ] V20  StatefulSet volumeClaimTemplates              7 min

===============================================================
RECOMMENDED       16 exercises                         75 min
OPTIONAL           4 exercises                         21 min
===============================================================
```

# 8. Your current readiness

Based on the exercises I've personally graded during Exam10 through Exam13:

```text
COMPETENCY                              ASSESSMENT
--------------------------------------------------------
ConfigMap generation                    Strong
Secret generation                       Strong
Environment variable references         Strong
Shared emptyDir                         Strong
Native sidecar volume sharing           Strong

ConfigMap file mounts                   Needs verification
Secret file mounts                      Needs verification
subPath                                 Needs verification
hostPath                                Needs verification
Static PV/PVC provisioning              Needs verification
Dynamic provisioning                    Needs verification
StorageClass administration             Needs verification
Storage troubleshooting                 Needs verification
```

I would avoid assigning you a numerical storage competency score until we've tested these areas independently.

## My recommendation

Hermano, I would prioritize **persistent storage and provisioning** over additional ConfigMap and Secret generation exercises.

If we wanted to minimize preparation time, I would start with these eight exercises:

```text
V02   ConfigMap subPath
V04   Secret volume and environment variables
V05   Shared emptyDir
V08   Static PV + PVC + Deployment
V09   StorageClass + PVC + backup Job
V11   Reclaim policy
V13   Pending PVC
V16   Storage and scheduling conflict
------------------------------------------------
TOTAL                                     43 min
```

These would provide a compact assessment of your remaining storage knowledge.

**Exam13 A02 remains on hold. Your GitHub guide, examination files and clusters have not been modified.**
