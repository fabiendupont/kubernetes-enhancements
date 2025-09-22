<!--
**Note:** When your KEP is complete, all of these comment blocks should be removed.

Follow the guidelines of the [documentation style guide].
In particular, wrap lines to a reasonable length, to make it
easier for reviewers to cite specific portions, and to minimize diff churn on
updates.

[documentation style guide]: https://github.com/kubernetes/community/blob/master/contributors/guide/style-guide.md

To get started with this template:

- [ ] **Pick a hosting SIG.**
  Make sure that the problem space is something the SIG is interested in taking
  up. KEPs should not be checked in without a sponsoring SIG.
- [ ] **Create an issue in kubernetes/enhancements**
  When filing an enhancement tracking issue, please make sure to complete all
  fields in that template. One of the fields asks for a link to the KEP. You
  can leave that blank until this KEP is filed, and then go back to the
  enhancement and add the link.
- [ ] **Make a copy of this template directory.**
  Copy this template into the owning SIG's directory and name it
  `NNNN-short-descriptive-title`, where `NNNN` is the issue number (with no
  leading-zero padding) assigned to your enhancement above.
- [ ] **Fill out as much of the kep.yaml file as you can.**
  At minimum, you should fill in the "Title", "Authors", "Owning-sig",
  "Status", and date-related fields.
- [ ] **Fill out this file as best you can.**
  At minimum, you should fill in the "Summary" and "Motivation" sections.
  These should be easy if you've preflighted the idea of the KEP with the
  appropriate SIG(s).
- [ ] **Create a PR for this KEP.**
  Assign it to people in the SIG who are sponsoring this process.
- [ ] **Merge early and iterate.**
  Avoid getting hung up on specific details and instead aim to get the goals of
  the KEP clarified and merged quickly. The best way to do this is to just
  start with the high-level sections and fill out details incrementally in
  subsequent PRs.

Just because a KEP is merged does not mean it is complete or approved. Any KEP
marked as `provisional` is a working document and subject to change. You can
denote sections that are under active debate as follows:

```
<<[UNRESOLVED optional short context or usernames ]>>
Stuff that is being argued.
<<[/UNRESOLVED]>>
```

When editing KEPS, aim for tightly-scoped, single-topic PRs to keep discussions
focused. If you disagree with what is already in a document, open a new PR
with suggested changes.

One KEP corresponds to one "feature" or "enhancement" for its whole lifecycle.
You do not need a new KEP to move from beta to GA, for example. If
new details emerge that belong in the KEP, edit the KEP. Once a feature has become
"implemented", major changes should get new KEPs.

The canonical place for the latest set of instructions (and the likely source
of this file) is [here](/keps/NNNN-kep-template/README.md).

**Note:** Any PRs to move a KEP to `implementable`, or significant changes once
it is marked `implementable`, must be approved by each of the KEP approvers.
If none of those approvers are still appropriate, then changes to that list
should be approved by the remaining approvers and/or the owning SIG (or
SIG Architecture for cross-cutting KEPs).
-->
# KEP-10005: Enhanced CPU Manager with Individual Core Allocation

<!--
This is the title of your KEP. Keep it short, simple, and descriptive. A good
title can help communicate what the KEP is and should be considered as part of
any review.
-->

<!--
A table of contents is helpful for quickly jumping to sections of a KEP and for
highlighting any additional information provided beyond the standard KEP
template.

Ensure the TOC is wrapped with
  <code>&lt;!-- toc --&rt;&lt;!-- /toc --&rt;</code>
tags, and then generate with `hack/update-toc.sh`.
-->

<!-- toc -->
- [Release Signoff Checklist](#release-signoff-checklist)
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories (Optional)](#user-stories-optional)
  - [Notes/Constraints/Caveats (Optional)](#notesconstraintscaveats-optional)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [Enhanced CPU Manager Architecture](#enhanced-cpu-manager-architecture)
  - [New Policy: enhanced-static](#new-policy-enhanced-static)
  - [Pod Spec Extensions](#pod-spec-extensions)
  - [Runtime Integration](#runtime-integration)
  - [Backward Compatibility](#backward-compatibility)
  - [API Changes](#api-changes)
  - [Test Plan](#test-plan)
      - [Prerequisite testing updates](#prerequisite-testing-updates)
      - [Unit tests](#unit-tests)
      - [Integration tests](#integration-tests)
      - [e2e tests](#e2e-tests)
  - [Graduation Criteria](#graduation-criteria)
    - [Alpha](#alpha)
    - [Beta](#beta)
    - [GA](#ga)
  - [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy)
  - [Version Skew Strategy](#version-skew-strategy)
- [Production Readiness Review Questionnaire](#production-readiness-review-questionnaire)
  - [Feature Enablement and Rollback](#feature-enablement-and-rollback)
  - [Rollout, Upgrade and Rollback Planning](#rollout-upgrade-and-rollback-planning)
  - [Monitoring Requirements](#monitoring-requirements)
  - [Dependencies](#dependencies)
  - [Scalability](#scalability)
  - [Troubleshooting](#troubleshooting)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
- [Infrastructure Needed (Optional)](#infrastructure-needed-optional)
<!-- /toc -->

## Release Signoff Checklist

Items marked with (R) are required *prior to targeting to a milestone / release*.

- [ ] (R) Enhancement issue in release milestone, which links to KEP dir in [kubernetes/enhancements] (not the initial KEP PR)
- [ ] (R) KEP approvers have approved the KEP status as `implementable`
- [ ] (R) Design details are appropriately documented
- [ ] (R) Test plan is in place, giving consideration to SIG Architecture and SIG Testing input (including test refactors)
  - [ ] e2e Tests for all Beta API Operations (endpoints)
  - [ ] (R) Ensure GA e2e tests meet requirements for [Conformance Tests](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/conformance-tests.md)
  - [ ] (R) Minimum Two Week Window for GA e2e tests to prove flake free
- [ ] (R) Graduation criteria is in place
  - [ ] (R) [all GA Endpoints](https://github.com/kubernetes/community/pull/1806) must be hit by [Conformance Tests](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/conformance-tests.md)
- [ ] (R) Production readiness review completed
- [ ] (R) Production readiness review approved
- [ ] "Implementation History" section is up-to-date for milestone
- [ ] User-facing documentation has been created in [kubernetes/website], for publication to [kubernetes.io]
- [ ] Supporting documentation—e.g., additional design documents, links to mailing list discussions/SIG meetings, relevant PRs/issues, release notes

[kubernetes.io]: https://kubernetes.io/
[kubernetes/enhancements]: https://git.k8s.io/enhancements
[kubernetes/kubernetes]: https://git.k8s.io/kubernetes
[kubernetes/website]: https://git.k8s.io/website

## Summary

This KEP proposes enhancing the existing CPU Manager to provide individual CPU core allocation with rich topology attributes, eliminating the need for separate CPU DRA drivers while maintaining full backward compatibility. The enhancement introduces a new `enhanced-static` policy that supports topology-aware CPU core allocation with NUMA, socket, cache, and core type awareness.

## Motivation

### Current Limitations

The existing CPU Manager provides basic exclusive CPU allocation for Guaranteed pods, but lacks several capabilities that are available in CPU DRA drivers:

1. **Individual CPU Core Management**: Current CPU Manager treats CPU as a quantitative resource (e.g., "4 CPUs") rather than managing individual cores
2. **Rich Topology Attributes**: No per-core topology information (NUMA, socket, cache, core type)
3. **Hybrid CPU Architecture Support**: Limited support for P-cores vs E-cores in hybrid architectures
4. **Hyperthreading Awareness**: No explicit handling of hyperthreading relationships
5. **Topology-Aware Placement**: Basic NUMA awareness but no sophisticated placement algorithms

### Use Cases

- **High-Performance Computing**: Workloads requiring specific CPU core placement for optimal performance
- **AI/ML Training**: GPU-adjacent CPU cores for optimal data movement
- **Real-time Applications**: Deterministic CPU core allocation for latency-sensitive workloads
- **Hybrid CPU Architectures**: Optimal placement on P-cores vs E-cores
- **NUMA-Optimized Workloads**: Memory-local CPU allocation for bandwidth-sensitive applications

### Goals

1. **Individual CPU Core Allocation**: Manage CPU cores as discrete allocatable resources
2. **Rich Topology Attributes**: Provide NUMA, socket, cache, and core type information per core
3. **Backward Compatibility**: Maintain 100% compatibility with existing CPU Manager behavior
4. **Policy-Based Design**: Introduce new `enhanced-static` policy without modifying existing policies
5. **Runtime Integration**: Seamless integration with existing container runtime mechanisms
6. **Hybrid Architecture Support**: Support for P-cores, E-cores, and standard cores
7. **Hyperthreading Awareness**: Proper handling of sibling CPU relationships

### Non-Goals

1. **ResourceClaim/ResourceSlice**: Use existing Kubernetes resource management instead of DRA framework
2. **Breaking Changes**: Maintain backward compatibility with existing CPU Manager
3. **Scheduler Integration**: Focus on node-local CPU allocation (covered in KEP-10006)
4. **Topology Manager Integration**: Focus on CPU Manager enhancements (covered in KEP-10001)
5. **Cross-Node Optimization**: Cluster-wide optimization (covered in KEP-10006)

## Proposal

### User Stories (Optional)

#### Story 1: High-Performance Computing Workload
As an HPC administrator, I want to allocate specific CPU cores with NUMA awareness so that my compute-intensive workloads achieve optimal performance with minimal memory access latency.

#### Story 2: AI/ML Training with GPU Adjacency
As a machine learning engineer, I want CPU cores allocated near my GPUs so that data movement between CPU and GPU is optimized for my training workloads.

#### Story 3: Real-time Application with Deterministic Performance
As a real-time application developer, I want exclusive CPU cores allocated with specific topology characteristics so that my application has predictable, low-latency performance.

#### Story 4: Hybrid CPU Architecture Optimization
As a cluster operator, I want to allocate P-cores for performance-critical workloads and E-cores for background tasks so that I can optimize power consumption and performance.

### Notes/Constraints/Caveats (Optional)

- **Backward Compatibility**: All existing CPU Manager functionality must remain unchanged
- **Policy-Based Design**: New functionality implemented as new policy, not modifications to existing policies
- **Feature Gate Controlled**: Enhanced features only enabled when explicitly configured
- **Runtime Integration**: Must work with existing container runtime mechanisms (cgroups, CRI)
- **Performance Impact**: Must not impact existing workload performance

### Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Breaking existing workloads | High | Maintain 100% backward compatibility, feature gate controlled |
| Performance regression | Medium | Extensive testing, gradual rollout, rollback capability |
| Complex implementation | Medium | Incremental implementation, clear separation of concerns |
| Runtime integration issues | Medium | Leverage existing CRI mechanisms, thorough testing |

## Design Details

### Enhanced CPU Manager Architecture

```mermaid
graph TB
    subgraph "Enhanced CPU Manager"
        CM[CPU Manager]
        ESP[enhanced-static Policy]
        SCA[CPU Core Allocator]
        CTD[CPU Topology Discovery]
        CRA[CPU Runtime Adapter]
    end
    
    subgraph "CPU Cores"
        C1[Core 0<br/>NUMA: 0, Socket: 0<br/>Type: p-core, L3: 0]
        C2[Core 1<br/>NUMA: 0, Socket: 0<br/>Type: p-core, L3: 0]
        C3[Core 2<br/>NUMA: 1, Socket: 1<br/>Type: e-core, L3: 1]
        C4[Core 3<br/>NUMA: 1, Socket: 1<br/>Type: e-core, L3: 1]
    end
    
    subgraph "Pod Spec"
        PS[Pod Spec]
        CR[CPU Resources<br/>cpu: "4"]
        CCR[CPU Core Requirements<br/>cpuCores: {count: 4, topologyConstraints: {...}}]
    end
    
    subgraph "Runtime"
        CRI[Container Runtime Interface]
        CGROUP[cgroups/cpuset.cpus]
    end
    
    subgraph "Existing Policies"
        NP[none Policy]
        SP[static Policy]
    end
    
    CM --> ESP
    CM --> NP
    CM --> SP
    ESP --> SCA
    ESP --> CTD
    ESP --> CRA
    
    CTD --> C1
    CTD --> C2
    CTD --> C3
    CTD --> C4
    
    PS --> CR
    PS --> CCR
    CCR --> SCA
    
    SCA --> C1
    SCA --> C2
    SCA --> C3
    SCA --> C4
    
    CRA --> CRI
    CRI --> CGROUP
    
    style CM fill:#e1f5fe
    style ESP fill:#f3e5f5
    style SCA fill:#e8f5e8
    style CTD fill:#fff3e0
    style CRA fill:#fce4ec
```

### Enhanced CPU Manager Architecture

#### Core Allocation Model
```go
type CPUCore struct {
    CoreID           int                    `json:"coreId"`
    SocketID         int                    `json:"socketId"`
    NumaNode         int                    `json:"numaNode"`
    L3CacheID        int64                  `json:"l3CacheId"`
    CoreType         CoreType               `json:"coreType"` // p-core, e-core, standard
    SiblingCoreID    int                    `json:"siblingCoreId,omitempty"`
    Allocated        bool                   `json:"allocated"`
    AllocatedToPod   string                 `json:"allocatedToPod,omitempty"`
    TopologyAttributes map[string]string    `json:"topologyAttributes,omitempty"`
}

type CoreType int

const (
    CoreTypeStandard CoreType = iota
    CoreTypePerformance
    CoreTypeEfficiency
)

type EnhancedCPUManager struct {
    // Existing fields...
    
    // New fields for core allocation
    cpuCores         map[int]*CPUCore       // CoreID -> CPUCore
    availableCores   map[int][]*CPUCore     // NumaNode -> available cores
    allocatedCores   map[string][]*CPUCore  // PodUID -> allocated cores
    coreAttributes   map[int]map[string]string // CoreID -> topology attributes
}
```

#### Enhanced Resource Discovery
```go
func (cm *EnhancedCPUManager) DiscoverCPUCores() error {
    // Discover individual CPU cores with topology
    cpuInfos, err := cm.cpuInfoProvider.GetCPUInfos()
    if err != nil {
        return err
    }
    
    // Group by physical cores (handle hyperthreading)
    coreGroups := cm.groupCPUsByPhysicalCore(cpuInfos)
    
    // Create CPUCore objects with rich attributes
    for _, group := range coreGroups {
        for _, cpu := range group {
            core := &CPUCore{
                CoreID:           cpu.CoreID,
                SocketID:         cpu.SocketID,
                NumaNode:         cpu.NumaNode,
                L3CacheID:        cpu.L3CacheID,
                CoreType:         cpu.CoreType,
                SiblingCoreID:    cpu.SiblingCpuID,
                Allocated:        false,
                TopologyAttributes: cm.generateTopologyAttributes(cpu),
            }
            cm.cpuCores[cpu.CoreID] = core
            cm.availableCores[cpu.NumaNode] = append(cm.availableCores[cpu.NumaNode], core)
        }
    }
    
    return nil
}
```

### New Policy: enhanced-static

#### Policy Implementation
```go
type EnhancedStaticPolicy struct {
    staticPolicy *StaticPolicy  // Embed existing static policy
    coreAllocator *CPUCoreAllocator  // New core allocation logic
}

func (p *EnhancedStaticPolicy) Name() string {
    return "enhanced-static"
}

func (p *EnhancedStaticPolicy) AddContainer(s State, pod *Pod, container *Container, containerID string) error {
    // First, try enhanced core allocation
    if p.hasCPUCoreRequirements(container) {
        return p.allocateCPUCores(s, pod, container, containerID)
    }
    
    // Fall back to existing static policy behavior
    return p.staticPolicy.AddContainer(s, pod, container, containerID)
}

func (p *EnhancedStaticPolicy) hasCPUCoreRequirements(container *Container) bool {
    return container.Resources.CPUCores != nil
}
```

#### Policy Configuration
```yaml
# Kubelet configuration
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cpuManagerPolicy: "enhanced-static"
cpuManagerPolicyOptions:
  enableCoreAllocation: true
  enableTopologyDiscovery: true
  enableHybridArchitecture: true
```

### Pod Spec Extensions

#### CPU Core Requests
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-intensive-app
spec:
  containers:
  - name: app
    image: my-app
    resources:
      requests:
        cpu: "4"  # Standard CPU quantity (unchanged)
      # New: CPU core allocation
      cpuCores:
        count: 4
        topologyConstraints:
          numaNode: "0"           # Prefer NUMA node 0
          socketId: "0"           # Prefer socket 0
          coreType: "p-core"      # Prefer performance cores
          l3Cache: "shared"       # Prefer shared L3 cache
        affinity:
          - type: "numa-local"    # Co-locate with memory
          - type: "socket-local"  # Co-locate with other cores
        antiAffinity:
          - type: "cross-numa"    # Avoid cross-NUMA allocation
```

#### API Extensions
```go
// Add optional fields to existing Container struct
type Container struct {
    // Existing fields (unchanged)
    Name  string
    Image string
    Resources ResourceRequirements
    
    // New optional fields
    CPUCores *CPUCoreRequirements `json:"cpuCores,omitempty"`
}

type CPUCoreRequirements struct {
    Count               int                    `json:"count,omitempty"`
    TopologyConstraints *TopologyConstraints   `json:"topologyConstraints,omitempty"`
    Affinity            []AffinityRule         `json:"affinity,omitempty"`
    AntiAffinity        []AntiAffinityRule     `json:"antiAffinity,omitempty"`
}

type TopologyConstraints struct {
    NumaNode    *int    `json:"numaNode,omitempty"`
    SocketID    *int    `json:"socketId,omitempty"`
    CoreType    *string `json:"coreType,omitempty"`
    L3Cache     *string `json:"l3Cache,omitempty"`
}

type AffinityRule struct {
    Type  string `json:"type"`
    Value string `json:"value,omitempty"`
}

type AntiAffinityRule struct {
    Type  string `json:"type"`
    Value string `json:"value,omitempty"`
}
```

### Runtime Integration

#### CPU Core Pinning
```go
func (cm *EnhancedCPUManager) AllocateCPUCores(pod *v1.Pod, container *v1.Container) error {
    // Get CPU core requirements
    coreReqs := cm.extractCPUCoreRequirements(container)
    if coreReqs == nil {
        return nil // No specific core requirements
    }
    
    // Find best available cores
    selectedCores := cm.selectOptimalCores(coreReqs)
    if len(selectedCores) < coreReqs.Count {
        return fmt.Errorf("insufficient CPU cores available")
    }
    
    // Allocate cores
    for _, core := range selectedCores {
        core.Allocated = true
        core.AllocatedToPod = string(pod.UID)
        cm.allocatedCores[string(pod.UID)] = append(cm.allocatedCores[string(pod.UID)], core)
    }
    
    // Generate cgroup configuration for CPU pinning
    return cm.configureCPUPinning(container, selectedCores)
}

func (cm *EnhancedCPUManager) configureCPUPinning(container *v1.Container, cores []*CPUCore) error {
    // Generate cpuset.cpus for the container
    cpuSet := cm.generateCPUSet(cores)
    
    // Configure container runtime with CPU set
    return cm.containerRuntime.SetCPUSet(container, cpuSet)
}
```

### Backward Compatibility

#### Policy-Based Design
- **Existing policies unchanged**: `none` and `static` policies remain exactly the same
- **New policy added**: `enhanced-static` policy provides new functionality
- **Feature gate controlled**: Enhanced features only enabled when explicitly configured

#### API Compatibility
- **Existing APIs unchanged**: All current Manager and State interfaces remain unchanged
- **Additive only**: Only add new fields, never modify existing ones
- **Optional features**: New CPU core allocation is only used when explicitly requested

#### Workload Compatibility
- **Existing workloads**: Continue working without any changes
- **No performance impact**: Existing workloads see no performance changes
- **No configuration changes**: Existing kubelet configurations continue working

### API Changes

#### Enhanced Manager Interface
```go
// Extend existing Manager interface with optional methods
type Manager interface {
    // Existing methods (unchanged)
    Start(ActivePodsFunc, status.PodStatusProvider, runtimeService)
    AddContainer(p *Pod, c *Container, containerID string) error
    RemoveContainer(containerID string) error
    State() state.Reader
    
    // New optional methods (only implemented by enhanced policies)
    AllocateCPUCores(pod *v1.Pod, container *v1.Container) ([]*CPUCore, error)
    GetCPUCoreTopology() (*CPUTopologyInfo, error)
    GetAvailableCores() map[int][]*CPUCore
}
```

#### Enhanced State Interface
```go
// Extend existing State interface with optional methods
type State interface {
    // Existing methods (unchanged)
    GetCPUSet(containerID string) (cpuset.CPUSet, bool)
    GetDefaultCPUSet() cpuset.CPUSet
    GetCPUSetOrDefault(containerID string) cpuset.CPUSet
    SetCPUSet(containerID string, cpuset CPUSet)
    SetDefaultCPUSet(cpuset CPUSet)
    Delete(containerID string)
    
    // New optional methods
    GetCPUCores(containerID string) ([]*CPUCore, bool)
    SetCPUCores(containerID string, cores []*CPUCore)
    GetCPUCoreTopology() *CPUTopologyInfo
}
```

## Test Plan

<!--
**Note:** *Not required until targeted at a release.*
The goal is to ensure that we don't accept enhancements with inadequate testing.

All code is expected to have adequate tests (eventually with coverage
expectations). Please adhere to the [Kubernetes testing guidelines][testing-guidelines]
when drafting this test plan.

[testing-guidelines]: https://git.k8s.io/community/contributors/devel/sig-testing/testing.md
-->

[ ] I/we understand the owners of the involved components may require updates to
existing tests to make this code solid enough prior to committing the changes necessary
to implement this enhancement.

##### Prerequisite testing updates

<!--
Based on reviewers feedback describe what additional tests need to be added prior
implementing this enhancement to ensure the enhancements have also solid foundations.
-->

No prerequisite testing updates are required.

##### Unit tests

<!--
In principle every added code should have complete unit test coverage, so providing
the exact set of tests will not bring additional value.
However, if complete unit test coverage is not possible, explain the reason of it
together with explanation why this is acceptable.
-->

<!--
Additionally, for Alpha try to enumerate the core package you will be touching
to implement this enhancement and provide the current unit coverage for those
in the form of:
- <package>: <date> - <current test coverage>
The data can be easily read from:
https://testgrid.k8s.io/sig-testing-canaries#ci-kubernetes-coverage-unit

This can inform certain test coverage improvements that we want to do before
extending the production code to implement this enhancement.
-->

- Test enhanced CPU Manager core allocation logic
- Test new `enhanced-static` policy implementation
- Test CPU core discovery and topology attributes
- Test backward compatibility with existing policies
- Test pod spec extensions and validation
- Test runtime integration and CPU pinning

- `<package>`: `<date>` - `<test coverage>`

##### Integration tests

<!--
Integration tests are contained in https://git.k8s.io/kubernetes/test/integration.
Integration tests allow control of the configuration parameters used to start the binaries under test.
This is different from e2e tests which do not allow configuration of parameters.
Doing this allows testing non-default options and multiple different and potentially conflicting command line options.
For more details, see https://github.com/kubernetes/community/blob/master/contributors/devel/sig-testing/testing-strategy.md

If integration tests are not necessary or useful, explain why.
-->

<!--
This question should be filled when targeting a release.
For Alpha, describe what tests will be added to ensure proper quality of the enhancement.

For Beta and GA, document that tests have been written,
have been executed regularly, and have been stable.
This can be done with:
- permalinks to the GitHub source code
- links to the periodic job (typically https://testgrid.k8s.io/sig-release-master-blocking#integration-master), filtered by the test name
- a search in the Kubernetes bug triage tool (https://storage.googleapis.com/k8s-triage/index.html)
-->

- Test enhanced CPU Manager with real hardware
- Test policy switching between `static` and `enhanced-static`
- Test CPU core allocation with various topology constraints
- Test hyperthreading awareness and co-location
- Test hybrid CPU architecture support

- [test name](https://github.com/kubernetes/kubernetes/blob/2334b8469e1983c525c0c6382125710093a25883/test/integration/...): [integration master](https://testgrid.k8s.io/sig-release-master-blocking#integration-master?include-filter-by-regex=MyCoolFeature), [triage search](https://storage.googleapis.com/k8s-triage/index.html?test=MyCoolFeature)

##### e2e tests

<!--
This question should be filled when targeting a release.
For Alpha, describe what tests will be added to ensure proper quality of the enhancement.

For Beta and GA, document that tests have been written,
have been executed regularly, and have been stable.
This can be done with:
- permalinks to the GitHub source code
- links to the periodic job (typically a job owned by the SIG responsible for the feature), filtered by the test name
- a search in the Kubernetes bug triage tool (https://storage.googleapis.com/k8s-triage/index.html)

We expect no non-infra related flakes in the last month as a GA graduation criteria.
If e2e tests are not necessary or useful, explain why.
-->

- Test end-to-end CPU core allocation workflow
- Test backward compatibility with existing workloads
- Test performance impact on existing workloads
- Test CPU core allocation with complex topology constraints
- Test policy rollback and upgrade scenarios

- [test name](https://github.com/kubernetes/kubernetes/blob/2334b8469e1983c525c0c6382125710093a25883/test/e2e/...): [SIG ...](https://testgrid.k8s.io/sig-...?include-filter-by-regex=MyCoolFeature), [triage search](https://storage.googleapis.com/k8s-triage/index.html?test=MyCoolFeature)

## Graduation Criteria

### Alpha

- Enhanced CPU Manager implemented with core allocation
- New `enhanced-static` policy implemented
- Pod spec extensions for CPU core requests
- Unit tests with 80% coverage
- Basic integration tests with real hardware

### Beta

- Integration tests with complex topology scenarios
- Performance benchmarks for CPU core allocation
- Backward compatibility validation
- E2E tests with real workloads
- Documentation and examples

**Note:** Beta criteria must include all functional, security, monitoring, and testing requirements along with resolving all issues and gaps identified

### GA

- Production-ready CPU core allocation
- Comprehensive performance testing
- Complete migration documentation
- Long-term stability validation
- Community feedback incorporated

**Note:** GA criteria must not include any functional, security, monitoring, or testing requirements. Those must be beta requirements.

**Note:** Generally we also wait at least two releases between beta and GA/stable, because there's no opportunity for user feedback, or even bug reports, in back-to-back releases.

## Upgrade / Downgrade Strategy

### Upgrade Strategy

- **Gradual rollout**: Enable enhanced CPU Manager per node
- **Feature gate**: `EnhancedCPUManager` feature gate for controlled enablement
- **Backward compatibility**: Existing workloads continue working without changes
- **Policy migration**: Gradual migration from `static` to `enhanced-static` policy

### Downgrade Strategy

- **Graceful degradation**: Fall back to existing CPU Manager when disabled
- **Policy rollback**: Switch back to `static` policy if needed
- **Data preservation**: Preserve existing CPU allocation state during downgrade
- **Rollback support**: Automatic rollback to previous CPU Manager behavior

## Version Skew Strategy

- **kubelet version skew**: Support for mixed versions with different CPU Manager capabilities
- **API versioning**: Versioned CPU Manager API to support different client capabilities
- **Compatibility matrix**: Clear compatibility requirements for enhanced CPU Manager

## Production Readiness Review Questionnaire

### Feature Enablement and Rollback

###### How can this feature be enabled / disabled in a live cluster?

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: `EnhancedCPUManager`
  - Components depending on the feature gate:
    - kubelet

###### Does enabling the feature change any default behavior?

No. The feature only affects CPU allocation when the `enhanced-static` policy is enabled and workloads request CPU core allocation.

###### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes. Existing workloads continue running, CPU allocation falls back to existing CPU Manager behavior.

###### What happens if we reenable the feature if it was previously rolled back?

Enhanced CPU Manager functionality resumes for new workloads when the `enhanced-static` policy is enabled.

###### Are there any tests for feature enablement/disablement?

Yes. Unit tests verify feature gate behavior and fallback to existing CPU Manager.

### Rollout, Upgrade and Rollback Planning

###### How can a rollout or rollback fail? Can it impact already running workloads?

Rollout failures are unlikely since enhanced CPU Manager is additive and backward compatible. Existing workloads continue with existing CPU allocation behavior.

###### What specific metrics should inform a rollback?

- CPU core allocation failures
- Performance degradation in CPU-intensive workloads
- Increased kubelet resource usage
- CPU Manager policy switching failures

###### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Manual testing planned for alpha. Automated testing for beta.

###### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No.

### Monitoring Requirements

###### How can an operator determine if the feature is in use by workloads?

- Metrics: `cpu_manager_core_allocation_requests_total`
- CPU core allocation appears in kubelet logs
- Pod status shows CPU core allocation annotations

###### How can someone using this feature know that it is working for their instance?

- [ ] Events
  - Event Reason: CPUCoreAllocated
- [ ] API .status
  - CPU core allocation visible in pod status
- [ ] Other
  - Prometheus metrics show CPU core allocation activity

###### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

- 99% of CPU core allocation requests succeed
- <10ms additional latency for CPU core allocation
- No increase in existing CPU Manager admission failures

###### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [ ] Metrics
  - Metric name: `cpu_manager_core_allocation_requests_total`
  - Aggregation method: Rate
  - Components exposing the metric: kubelet

###### Are there any missing metrics that would be useful to have to improve observability of this feature?

CPU core topology distribution metrics would be useful but add complexity.

### Dependencies

###### Does this feature depend on any specific services running in the cluster?

No external dependencies. Requires:
- CPU Manager (existing)
- Container runtime with CPU pinning support (existing)

### Scalability

###### Will enabling / using this feature result in any new API calls?

No new API calls to Kubernetes API server.

###### Will enabling / using this feature result in introducing new API types?

No new API types. Extensions to existing Pod spec structures.

###### Will enabling / using this feature result in any new calls to the cloud provider?

No.

###### Will enabling / using this feature result in increasing size or count of the existing API objects?

Minimal increase in Pod spec size with CPU core preferences.

###### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

Minimal increase in CPU allocation time (<1ms per allocation).

###### Will enabling / using this feature result in non-negligible increase of resource usage (CPU, RAM, disk, IO, ...) in any components?

Minimal increase in kubelet memory usage for CPU core tracking.

###### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

No.

### Troubleshooting

###### How does this feature react if the API server and/or etcd is unavailable?

Feature continues working with cached CPU topology information.

###### What are other known failure modes?

- CPU core allocation failures: Falls back to existing CPU allocation
- Topology discovery failures: Uses basic CPU allocation
- Policy switching failures: Falls back to existing policy
- Memory pressure: CPU core tracking can be reduced or disabled

###### What steps should be taken if SLOs are not being met to determine the problem?

1. Check CPU core allocation metrics for success rates
2. Verify CPU topology discovery is working
3. Review kubelet logs for CPU core allocation errors
4. Consider switching back to `static` policy if issues persist

## Implementation History

- Kubernetes 1.37: KEP proposed

## Drawbacks

1. **Complexity**: Enhanced CPU Manager adds complexity to CPU allocation
2. **Memory usage**: Additional memory usage for CPU core tracking
3. **Migration effort**: Users need to migrate to new policy for enhanced features
4. **Testing overhead**: Requires additional testing for CPU core allocation

## Alternatives

### Alternative 1: Keep CPU DRA Driver
- Continue using separate CPU DRA Driver
- **Pros**: No changes to existing CPU Manager
- **Cons**: Additional complexity, separate driver to maintain

### Alternative 2: Modify Existing Static Policy
- Enhance existing `static` policy with core allocation
- **Pros**: Simpler implementation
- **Cons**: Breaking changes, harder to rollback

### Alternative 3: External CPU Management
- Delegate CPU core allocation to external services
- **Pros**: Separation of concerns
- **Cons**: Additional complexity, external dependencies

## Infrastructure Needed (Optional)

### Hardware Requirements
- Multi-NUMA test nodes for topology testing
- Hybrid CPU architectures for P-core/E-core testing
- Performance testing infrastructure

### Software Requirements
- Enhanced CPU Manager implementation
- CPU core allocation testing tools
- Performance monitoring tools

### Documentation
- Enhanced CPU Manager design documentation
- Migration guide for existing workloads
- Performance tuning guide
