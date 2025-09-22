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
  sections in the issue template. The maintainers can help you complete the
  information, but it cannot be done at the time of creation.
- [ ] **Create a PR**
  After you create your KEP, make sure to link the PR to the issue you created
  in the previous step. You can do this by including a "Fixes #XXXX" in your PR
  description.
- [ ] **Merge early and iterate.**
  Avoid getting hung up on specific details and instead aim to get consensus in
  the SIG. The best way to do this is to work with the maintainers and other
  interested parties to iterate on the design.

# Changes to this template

Consider whether this KEP should be tracked as a [Minor change][minor-change] or
[Major change][major-change]. It will be used by the [Release Team][] to
determine the type of release note this change should be assigned.

[minor-change]: https://git.k8s.io/community/contributors/devel/sig-release/release.md#minor-change
[major-change]: https://git.k8s.io/community/contributors/devel/sig-release/release.md#major-change
[Release Team]: https://git.k8s.io/community/release-team/

When updating this template, make sure to update the [KEP template][] as well.

[KEP template]: https://git.k8s.io/enhancements/keps/NNNN-kep-template/README.md

**Note:** Remove this comment block when you are ready to merge this KEP.
-->

# KEP-10006: Topology-Aware CPU Placement Scheduler Integration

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
  - [Scheduler Integration Architecture](#scheduler-integration-architecture)
  - [CPU Topology Information Flow](#cpu-topology-information-flow)
  - [Scheduling Algorithm Enhancements](#scheduling-algorithm-enhancements)
  - [API Changes](#api-changes)
  - [Test Plan](#test-plan)
  - [Graduation Criteria](#graduation-criteria)
  - [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy)
  - [Version Skew Strategy](#version-skew-strategy)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
- [Infrastructure Needed (Optional)](#infrastructure-needed-optional)

<!-- tocstop -->

## Release Signoff Checklist

<!--
**ACTION REQUIRED:** In order to merge code into a release, there must be an
issue in [kubernetes/enhancements] referencing this KEP in the milestone field.

For enhancements that make changes to code or processes/procedures in core
Kubernetes—i.e., [kubernetes/kubernetes], we require the following to be
completed. These can be checked off once the KEP is merged and a release of
kubernetes/kubernetes includes the new code.

For enhancements that will be released as part of a new API, we will require
the enhancement to be available in a beta release for a minimum of 2 releases
before graduating to stable.

**Check these off as they are completed for the Release Team to track.**
-->

- [ ] **Enhancement Issue**: <!-- kubernetes/enhancements issue to be created -->
- [ ] **Design Details**: If design details are needed, they are captured in this KEP
- [ ] **Prerequisite KEPs**: <!-- Link to any prerequisite KEPs -->
- [ ] **Code PR**: <!-- Link to the code PR -->
- [ ] **Documentation**: <!-- Link to the documentation PR -->
- [ ] **Test Plan**: <!-- Link to the test plan -->
- [ ] **Release Notes**: <!-- Link to the release notes -->
- [ ] **PRR Approvals**: <!-- Link to the PRR approvals -->
- [ ] **Milestone**: <!-- Link to the milestone -->

## Summary

This KEP proposes integrating topology-aware CPU placement capabilities into the Kubernetes scheduler to work in conjunction with KEP-10005 (Enhanced CPU Manager with Individual Core Allocation). The scheduler will be enhanced to make intelligent CPU core placement decisions based on topology constraints, NUMA affinity, and performance requirements.

The integration enables cluster-wide optimization of CPU resource allocation by allowing the scheduler to:
- Consider CPU topology information when making placement decisions
- Optimize for NUMA locality and cache coherency
- Support hybrid CPU architectures (P-cores vs E-cores)
- Coordinate with the enhanced CPU Manager for optimal resource utilization

## Motivation

### Current Limitations

The current Kubernetes scheduler makes CPU placement decisions based solely on CPU quantity (e.g., "4 CPUs") without considering:
- **Topology constraints**: Which specific CPU cores are available and their relationships
- **NUMA affinity**: Whether requested CPUs should be on the same NUMA node
- **Performance characteristics**: Differences between P-cores and E-cores in hybrid architectures
- **Cache coherency**: L3 cache sharing relationships between CPU cores

### Problems This Solves

1. **Suboptimal CPU Placement**: Pods may be scheduled on CPU cores that don't meet their performance requirements
2. **NUMA Inefficiency**: Cross-NUMA memory access can significantly impact performance
3. **Resource Fragmentation**: Inefficient CPU core allocation leads to wasted resources
4. **Lack of Topology Awareness**: Scheduler cannot make informed decisions about CPU placement

### Goals

- Enable topology-aware CPU placement decisions in the scheduler
- Integrate with KEP-10005 Enhanced CPU Manager for coordinated resource allocation
- Provide cluster-wide optimization of CPU resource utilization
- Support complex CPU topology constraints and requirements
- Maintain backward compatibility with existing scheduling behavior

### Non-Goals

- Replacing the existing CPU Manager functionality
- Modifying the core scheduling framework architecture
- Supporting non-CPU topology constraints (memory, devices, etc.)
- Implementing custom scheduling policies beyond topology awareness

## Proposal

### User Stories (Optional)

#### Story 1: High-Performance Computing Workload
As a cluster administrator, I want to ensure that my HPC workloads are scheduled on CPU cores that are:
- On the same NUMA node for optimal memory access
- P-cores for maximum performance
- Not sharing L3 cache with other workloads

#### Story 2: Mixed Workload Optimization
As a cluster administrator, I want the scheduler to automatically:
- Place latency-sensitive workloads on P-cores
- Place batch workloads on E-cores
- Optimize for NUMA locality based on workload requirements

#### Story 3: Resource Efficiency
As a cluster administrator, I want the scheduler to:
- Minimize CPU core fragmentation
- Maximize resource utilization across the cluster
- Consider topology constraints when making placement decisions

### Notes/Constraints/Caveats (Optional)

- This KEP depends on KEP-10005 for CPU topology information
- Scheduler changes are backward compatible with existing workloads
- Topology-aware scheduling is opt-in via feature gates
- Performance impact on scheduling latency should be minimal

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Increased scheduling latency | Implement efficient topology-aware algorithms and caching |
| Complex integration with existing scheduler | Maintain backward compatibility and gradual rollout |
| Performance impact on large clusters | Optimize algorithms and consider cluster size limits |
| Breaking existing workloads | Ensure backward compatibility and opt-in behavior |

## Design Details

### Scheduler Integration Architecture

```mermaid
graph TB
    subgraph "Kubernetes Scheduler"
        SA[Scheduler API]
        SF[Scheduling Framework]
        SP[Scheduling Plugins]
        TAP[Topology-Aware Plugin]
        CAP[CPU Affinity Plugin]
    end
    
    subgraph "Node Information"
        NS[Node Status]
        CT[CPU Topology]
        CA[CPU Attributes]
        NA[NUMA Info]
    end
    
    subgraph "Pod Requirements"
        PR[Pod Spec]
        CR[CPU Resources]
        CCR[CPU Core Requirements]
        TC[Topology Constraints]
    end
    
    subgraph "Enhanced CPU Manager"
        ECM[CPU Manager]
        ESP[enhanced-static Policy]
        CCA[CPU Core Allocator]
    end
    
    SA --> SF
    SF --> SP
    SP --> TAP
    SP --> CAP
    TAP --> CT
    TAP --> CA
    TAP --> NA
    CAP --> CCR
    CAP --> TC
    TAP --> ECM
    CAP --> ECM
    ECM --> ESP
    ESP --> CCA
```

### CPU Topology Information Flow

#### 1. Node Status Enhancement
The scheduler will consume enhanced node status information from KEP-10005:

```yaml
status:
  allocatable:
    cpu: "8"
    cpu-cores: "8"
  nodeInfo:
    cpuTopology:
      sockets: 2
      coresPerSocket: 4
      threadsPerCore: 2
      numaNodes:
        - id: 0
          cores: [0, 1, 2, 3]
          l3Cache: 0
        - id: 1
          cores: [4, 5, 6, 7]
          l3Cache: 1
      coreTypes:
        p-cores: [0, 1, 4, 5]
        e-cores: [2, 3, 6, 7]
```

#### 2. Pod Spec Extensions
The scheduler will process enhanced pod specifications:

```yaml
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "4"
        cpu-cores: "4"
      cpuCoreRequirements:
        count: 4
        topologyConstraints:
          numaAffinity: required
          coreType: p-core
          l3CacheSharing: exclusive
```

### Scheduling Algorithm Enhancements

#### 1. Topology-Aware Filtering
```go
type TopologyAwareFilter struct {
    topologyInfo map[string]*CPUTopology
}

func (f *TopologyAwareFilter) Filter(ctx context.Context, state *framework.CycleState, pod *v1.Pod, nodeInfo *framework.NodeInfo) *framework.Status {
    // Check if node has sufficient CPU cores
    if !f.hasSufficientCores(nodeInfo, pod) {
        return framework.NewStatus(framework.Unschedulable, "Insufficient CPU cores")
    }
    
    // Check topology constraints
    if !f.satisfiesTopologyConstraints(nodeInfo, pod) {
        return framework.NewStatus(framework.Unschedulable, "Topology constraints not satisfied")
    }
    
    return nil
}
```

#### 2. CPU Affinity Scoring
```go
type CPUAffinityScorer struct {
    topologyInfo map[string]*CPUTopology
}

func (s *CPUAffinityScorer) Score(ctx context.Context, state *framework.CycleState, pod *v1.Pod, nodeName string) (int64, *framework.Status) {
    score := int64(0)
    
    // NUMA locality bonus
    if s.hasNUMAAffinity(nodeName, pod) {
        score += 100
    }
    
    // Core type preference
    if s.matchesCoreTypePreference(nodeName, pod) {
        score += 50
    }
    
    // L3 cache sharing optimization
    score += s.calculateCacheSharingScore(nodeName, pod)
    
    return score, nil
}
```

#### 3. Resource Reservation
```go
type CPUReservationPlugin struct {
    cpuManager CPUManagerInterface
}

func (p *CPUReservationPlugin) Reserve(ctx context.Context, state *framework.CycleState, pod *v1.Pod, nodeName string) *framework.Status {
    // Reserve CPU cores for the pod
    cores, err := p.cpuManager.ReserveCores(pod, nodeName)
    if err != nil {
        return framework.NewStatus(framework.Error, err.Error())
    }
    
    // Store reservation in cycle state
    state.Write(framework.StateKey("cpu-cores"), cores)
    
    return nil
}
```

### API Changes

#### 1. Pod Spec Extensions
```go
type CPUCoreRequirements struct {
    Count int32 `json:"count,omitempty"`
    TopologyConstraints *TopologyConstraints `json:"topologyConstraints,omitempty"`
}

type TopologyConstraints struct {
    NUMAAffinity NUMAAffinityType `json:"numaAffinity,omitempty"`
    CoreType CoreType `json:"coreType,omitempty"`
    L3CacheSharing L3CacheSharingType `json:"l3CacheSharing,omitempty"`
    Hyperthreading HyperthreadingType `json:"hyperthreading,omitempty"`
}

type NUMAAffinityType string
const (
    NUMAAffinityRequired NUMAAffinityType = "required"
    NUMAAffinityPreferred NUMAAffinityType = "preferred"
    NUMAAffinityNone NUMAAffinityType = "none"
)

type CoreType string
const (
    CoreTypeP CoreType = "p-core"
    CoreTypeE CoreType = "e-core"
    CoreTypeAny CoreType = "any"
)

type L3CacheSharingType string
const (
    L3CacheSharingExclusive L3CacheSharingType = "exclusive"
    L3CacheSharingShared L3CacheSharingType = "shared"
    L3CacheSharingAny L3CacheSharingType = "any"
)

type HyperthreadingType string
const (
    HyperthreadingEnabled HyperthreadingType = "enabled"
    HyperthreadingDisabled HyperthreadingType = "disabled"
    HyperthreadingAny HyperthreadingType = "any"
)
```

#### 2. Node Status Extensions
```go
type CPUTopology struct {
    Sockets int32 `json:"sockets"`
    CoresPerSocket int32 `json:"coresPerSocket"`
    ThreadsPerCore int32 `json:"threadsPerCore"`
    NUMANodes []NUMANode `json:"numaNodes"`
    CoreTypes map[string][]int32 `json:"coreTypes"`
}

type NUMANode struct {
    ID int32 `json:"id"`
    Cores []int32 `json:"cores"`
    L3Cache int32 `json:"l3Cache"`
}
```

### Test Plan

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

Additionally, for Alpha try to enumerate the core package you will be touching
to implement this enhancement and provide the current unit coverage for those
in the form of:
- <package>: <date> - <current coverage>
-->

- Test topology-aware filtering logic
- Test CPU affinity scoring algorithms
- Test resource reservation mechanisms
- Test integration with enhanced CPU Manager
- Test backward compatibility with existing workloads

##### Integration tests

<!--
Integration tests are contained in https://git.k8s.io/kubernetes/test/integration.
Integration tests allow control of the configuration parameters used to start the binaries under test.
This is different from e2e tests which do not allow configuration of parameters.
Doing this allows testing non-default options and multiple different and potentially conflicting command line options.
For more details, see https://github.com/kubernetes/community/blob/master/contributors/devel/sig-testing/testing-strategies.md#integration-tests
-->

- Test scheduler integration with enhanced CPU Manager
- Test topology-aware scheduling with various node configurations
- Test CPU core allocation and deallocation workflows
- Test performance impact on scheduling latency

##### e2e tests

<!--
This question should be filled when targeting a release.
For Alpha, describe what tests will be added to ensure proper quality of the enhancement.

For Beta and GA, document that tests have been written,
have been executed regularly, and have been stable.
This can be done with:
- permalinks to the GitHub source code
- links to the periodic job (typically a job owned by the SIG responsible for the feature), filtered by the test name
- a search in the Kubernetes bug triage tool (https://storage.googleapis.com/k8s-triage/index.html) for the test name
- a search in the Kubernetes test grid (https://testgrid.k8s.io/) for the test name

For non-kubernetes/kubernetes repos, this will be filled by the owning SIG.
-->

- Test end-to-end topology-aware CPU placement workflow
- Test integration between scheduler and enhanced CPU Manager
- Test performance characteristics with various workload patterns
- Test backward compatibility with existing workloads

### Graduation Criteria

#### Alpha
- [ ] Topology-aware scheduling plugin implemented
- [ ] Integration with enhanced CPU Manager working
- [ ] Basic CPU core allocation and deallocation
- [ ] Unit and integration tests passing

#### Beta
- [ ] Performance optimization completed
- [ ] Comprehensive e2e tests implemented
- [ ] Documentation and examples available
- [ ] Community feedback incorporated

#### Stable
- [ ] Feature used in production by multiple users
- [ ] Performance characteristics validated
- [ ] No critical bugs for 2 releases
- [ ] Graduation criteria met

### Upgrade / Downgrade Strategy

- **Upgrade**: New scheduler features are opt-in via feature gates
- **Downgrade**: Existing workloads continue to work with standard CPU scheduling
- **Compatibility**: Backward compatible with existing pod specifications

### Version Skew Strategy

- **Scheduler**: New scheduler can work with older kubelets (standard CPU scheduling)
- **Kubelet**: New kubelet with enhanced CPU Manager works with older schedulers
- **API**: New pod spec extensions are optional and backward compatible

## Implementation History

- **2024-01-XX**: Initial KEP creation
- **TBD**: Alpha implementation
- **TBD**: Beta implementation
- **TBD**: Stable implementation

## Drawbacks

- **Complexity**: Adds complexity to the scheduler
- **Performance**: May increase scheduling latency
- **Dependencies**: Requires KEP-10005 for full functionality
- **Learning Curve**: Users need to understand new pod spec extensions

## Alternatives

### Alternative 1: Custom Scheduler
- **Pros**: Complete control over scheduling logic
- **Cons**: Requires maintaining separate scheduler, complex integration

### Alternative 2: DRA-based Solution
- **Pros**: Uses existing DRA framework
- **Cons**: More complex, requires ResourceClaims/ResourceSlices

### Alternative 3: Node Affinity Only
- **Pros**: Simpler implementation
- **Cons**: Limited topology awareness, less optimal placement

## Infrastructure Needed (Optional)

- Enhanced testing infrastructure for topology-aware scheduling
- Performance benchmarking tools for scheduling latency
- Documentation and examples for users
- Monitoring and observability tools for CPU topology
