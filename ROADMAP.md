# NereidAI Product Roadmap

Last reviewed: 2026-12. This roadmap is a planning document, not a delivery
contract. Dates mark release trains; scope may move to a later train, the
dates do not.

## 1. Product structure

NereidAI is organized in two layers with a strict boundary between them.

| Layer | Contents | Versioning |
| --- | --- | --- |
| **Open-source base suite** | Industry-agnostic capabilities: training, evaluation, quantization, edge packaging, deployment, multi-vendor acceleration, fleet and edge runtimes | This roadmap |
| **Vertical solution packages** | Scenario knowledge: industry datasets, model weights, labeling conventions, scene configuration and business rules | Independent repositories, independent semantic versions, each declaring a compatible platform version range |

Boundary rules:

- Task primitives (detection, classification, segmentation, generative and
  multimodal inference) stay in the base suite; industry-specific data and
  rules stay in vertical packages.
- Vertical packages must not fork platform code. A platform gap discovered
  by a vertical team flows back as a platform requirement and ships on the
  nearest release train.
- Vertical packages consume the standard model package contract; they never
  require private platform builds.

## 2. Release cadence and versioning

- Releases follow a fixed quarterly train. A train that cannot meet its exit
  gates ships without the unfinished scope; the missing work joins the next
  train.
- Each train is structured as development, feature freeze/E2E, then release
  candidate with soak testing.
- Patch releases follow `MAJOR.MINOR.PATCH` semantics on `release/x.y`
  branches. Only the two most recent minor lines are maintained.
- API and model-package contract deprecations remain supported for at least
  two full trains before removal. The contract is frozen at v0.0.3; v1.0.0
  introduces no breaking changes.
- Workload manifests, charts, pipelines and UI reference only the floating
  `0.0.0-dev` tag. Immutable digests identify registry tags and OCI
  annotations. Published `v*` tags are never rewritten.

## 3. Release calendar

| Release | Target | Theme | Primary exit gate |
| --- | --- | --- | --- |
| **v0.0.1** | 2026-12 | Multi-vendor computer-vision release: Intel, NVIDIA and AMD accelerators, all at supported level | Full CV pipeline passes on real hardware from all three vendors |
| **v0.0.2** | 2027 Q1 | Fleet management and robot edge runtime integration; regional architecture adaptation on demand | Multi-node OTA rollout/rollback and a real-vehicle smoke run |
| **v0.0.3** | 2027 Q2 | Seed-customer pilot, near-commercial hardening, API and package-contract freeze | Pilot sites operating without open blocker defects; contract frozen |
| v1.0.0-rc | 2027 Q3 | GA finalization: remaining secondary features, then hard freeze | Release candidates carry no blocker defects |
| **v1.0.0 GA** | 2027 Q4 | General availability, long-term support begins, v2 planning starts | Upgrade matrix and soak tests fully green |

## 4. Release themes

### v0.0.1 — multi-vendor computer vision (2026-12)

One model version must run the same end-to-end pipeline on every supported
accelerator: training, real metric evaluation, quantization with enforced
quality gates, three-precision edge packages, deployment and device
verification.

In scope:

- Close the evaluation, quantization and edge-packaging loop for both
  single-tensor and named-output detection graphs, including FP32 packaging.
- Provider abstraction for device discovery, scheduling, resource names and
  quantization backends, with Intel as the reference implementation.
- Curated model-weight mirroring and fixed seeding for reproducible runs.
- Clean-environment installation and automated end-to-end acceptance on the
  fixed reference dataset.

Explicit non-goals: LLM fine-tuning, in-place upgrade/rollback (fresh
install only in this release), high availability, air-gapped installation,
fleet management, segmentation, and regional architecture adaptation.

Hard decision gates for the December train:

1. Reference hardware racked and passing smoke checks early in the month.
2. Full three-vendor end-to-end run passing once before feature freeze.
3. All three vendors green before the release-candidate window; a vendor
   that cannot meet the gate triggers a schedule renegotiation rather than
   an unsupported or silently degraded release.

### v0.0.2 — fleet and robot edge runtime (2027 Q1)

- Minimum fleet loop: node enrollment and heartbeat, OTA rollout with
  rollback, offline caching and reconciliation after network recovery.
- Robot form factor of the edge runtime: model lifecycle management on the
  vehicle compute unit, starting with detection scenarios.
- Regional architecture adaptation (alternative CPU architectures,
  operating systems, databases and accelerators) is opportunity-driven: it
  starts only when a concrete customer requirement exists, and the provider
  interface stays pluggable so no platform rewrite is needed.
- Segmentation is a pre-research item this quarter if robot obstacle
  avoidance requires it; delivery would follow on a later train.

### v0.0.3 — pilot and hardening (2027 Q2)

- Seed customers are identified before the quarter starts and run the suite
  on their own scenarios; defects are tracked through a shared severity
  process.
- Near-commercial requirements land here: in-place upgrade and rollback,
  support bundle collection, backup and recovery.
- The API and the edge model-package schema are frozen at this release.
- The first vertical solution package (security inspection) is validated
  alongside the pilot.

### GA finalization and v1.0.0 (2027 Q3–Q4)

- Q3 completes secondary features, then enters a hard freeze: only blocker
  fixes enter release candidates; missed features move to v2.
- Q4 ships v1.0.0 when the upgrade matrix, long-running soak and fault
  injection suites are green, then enters the long-term support window.
- v2 planning starts in parallel and collects everything deferred during
  freeze.

## 5. Parallel tracks

### Vertical solution packages

| Quarter | Vertical work |
| --- | --- |
| 2027 Q1 | Scenario research, dataset and labeling conventions, robot task boundaries |
| 2027 Q2 | First package: security inspection, validated with seed customers |
| 2027 Q3 | Second package: four-wheel ground robot, detection first; segmentation-based avoidance only if the Q1 pre-research lands |
| 2027 Q4 | GA-aligned package releases declaring `requires platform >=1.0` |

### LLM and VLM capabilities

LLM/VLM work is introduced gradually and never destabilizes the computer
vision release trains.

- **2027 Q1 — inference first.** Quantized inference and serving for
  small-parameter models, plus the design work that extends the task
  taxonomy and model-package descriptor. The descriptor changes must land
  before the v0.0.3 contract freeze.
- **2027 Q2 — adaptation.** LoRA/PEFT fine-tuning for small-parameter
  models, and VLM integration with robot detection scenarios.
  Full-parameter fine-tuning remains out of scope for v1.
- **Hardware.** LLM/VLM fine-tuning requires accelerators with at least
  32 GB of device memory; the 12–16 GB computer-vision reference nodes are
  not reused for this workload. The Q1 approach is cloud GPU access for
  intermittent development, followed by a utilization-based decision on
  procuring a dedicated large-memory node before Q2.

## 6. v0.0.1 reference hardware

The acceptance nodes are functional reference platforms, not throughput
benchmarks; CPU, memory and storage are sized to feed one single-model
training job at a time.

| Vendor target | Accelerator | Device memory | Software pinning |
| --- | --- | --- | --- |
| Intel | Arc B580-class discrete GPU | 12 GB | oneAPI / OpenVINO development stack |
| AMD | Radeon RX 9060 XT-class (RDNA4, gfx1200) | 16 GB | ROCm 10.x with the architecture-specific PyTorch wheel, no compatibility override |
| NVIDIA | GeForce RTX 3060-class | 12 GB | NVIDIA long-term support driver branch, CUDA 12.x toolkit, container toolkit |

Node bring-up checks include verified visible device memory with a real
allocation test, Resizable BAR enabled where required, NVMe storage, and a
vendor runtime smoke test before the node joins the cluster. End-to-end
batch sizing is set by the smallest device-memory class so acceptance
results remain comparable across vendors.

## 7. Open items

These inputs do not block publication of this roadmap but must be resolved
ahead of the affected trains.

1. Staffing: named owners for the platform, vertical and LLM/VLM tracks;
   the December train requires at least three parallel engineering tracks.
2. Robot vehicle: compute unit, task boundary (detection versus avoidance)
   and supplier SDK openness.
3. Seed-customer profiles and enrollment timeline.
4. Exact trigger criteria for regional architecture adaptation.
5. Long-term support window duration for v1.0.0.
6. LLM/VLM large-memory node procurement decision after cloud-utilization
   review.
