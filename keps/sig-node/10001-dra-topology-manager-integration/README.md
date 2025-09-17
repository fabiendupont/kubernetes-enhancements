# [KEP-10001](https://github.com/kubernetes/enhancements/issues/10001): DRA: Integrate with Topology Manager via HintProvider Interface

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
  - [DRA Manager HintProvider Implementation](#dra-manager-hintprovider-implementation)
  - [DRA Driver Topology Interface](#dra-driver-topology-interface)
  - [Topology Hint Generation](#topology-hint-generation)
  - [Integration with Existing Topology Manager](#integration-with-existing-topology-manager)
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

<!--
**Note:** This checklist is iterative and should be reviewed and updated every time this enhancement is being considered for a milestone.
-->

[kubernetes.io]: https://kubernetes.io/
[kubernetes/enhancements]: https://git.k8s.io/enhancements
[kubernetes/kubernetes]: https://git.k8s.io/kubernetes
[kubernetes/website]: https://git.k8s.io/website

## Summary

This KEP proposes integrating the Dynamic Resource Allocation (DRA) framework with the Topology Manager by implementing the `HintProvider` interface in the DRA Manager. This integration will enable topology-aware resource allocation for DRA resources, allowing the Topology Manager to make informed decisions about resource placement based on NUMA topology.

Currently, only CPU Manager, Memory Manager, and Device Manager implement the `HintProvider` interface. DRA Manager, despite managing resources with topology characteristics (like memory resources, device resources, etc.), does not participate in topology-aware scheduling decisions. This creates a gap where DRA resources cannot benefit from the topology policies available in Kubernetes.

**This is Phase 1 of a multi-phase approach** to comprehensive topology-aware resource management in Kubernetes. This initial phase focuses on basic NUMA topology integration using the existing `TopologyHint` structure, with future phases planned for enhanced topology hints, multi-domain topology support, and scheduler integration.

## Motivation

### Current State

The Kubernetes Topology Manager coordinates resource allocation across different resource managers to ensure optimal placement with respect to NUMA topology. However, DRA resources are currently excluded from this coordination:

- **CPU Manager**: Implements `HintProvider`
- **Memory Manager**: Implements `HintProvider`
- **Device Manager**: Implements `HintProvider`
- **DRA Manager**: Does NOT implement `HintProvider`

This creates several problems:

1. **Suboptimal Resource Placement**: DRA resources are allocated without considering NUMA topology
2. **Inconsistent Policies**: DRA resources don't follow the same topology policies as other resources
3. **Performance Impact**: Applications requiring topology-aware resource allocation cannot benefit from DRA
4. **Fragmented Management**: Resource managers operate independently instead of collaboratively

### Use Cases

**DRA Resource Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: topology-aware-app
spec:
  containers:
  - name: app
    image: my-app
    resources:
      requests:
        example.com/dra-resource: "1"
        memory: "2Gi"
        cpu: "2"
```

Currently, this pod might get:
- CPU allocated on NUMA node 0
- Memory allocated on NUMA node 1  
- DRA resources allocated on NUMA node 2

With this KEP, the Topology Manager can ensure all resources are allocated according to its policy, like `single-numa-node` for optimal performance.

### Goals

**Phase 1 Goals (This KEP):**
* Enable DRA Manager to implement the `HintProvider` interface
* Allow DRA drivers to provide basic NUMA topology hints for their resources
* Integrate DRA resources into Topology Manager's decision-making process
* Maintain backward compatibility with existing DRA drivers
* Enable existing topology policies for DRA resources (single-numa-node, best-effort, etc.)

**Future Phase Goals:**
* Enhanced topology hints with hop count and bandwidth metrics (KEP-10002)
* Multi-domain topology support (PCIe, fabric, network, storage)
* Scheduler integration for cluster-wide topology optimization
* Advanced topology policies and workload-specific preferences

### Non-Goals

**Phase 1 Non-Goals (This KEP):**
* Changing the DRA driver gRPC interface (this KEP focuses on kubelet-side integration)
* Modifying existing Topology Manager policies
* Requiring all DRA drivers to provide topology information
* Changing the ResourceClaim or ResourceSlice APIs
* Adding subjective performance metrics or workload-dependent cost information to TopologyHint
* Supporting non-NUMA topology domains (PCIe, fabric, network)
* Integrating with the scheduler for pod placement decisions

**Future Phase Non-Goals:**
* Breaking backward compatibility with existing TopologyHint structure
* Requiring immediate migration of all DRA drivers

## Proposal

The basic idea is to extend the DRA Manager to implement the `HintProvider` interface, allowing it to participate in topology-aware resource allocation decisions alongside CPU, Memory, and Device managers.

### User Stories

#### Story 1: DRA Resource Topology Awareness
As a Kubernetes user running high-performance workloads, I want my DRA resources to be allocated on the same NUMA node as my CPU and memory, so that my application achieves optimal performance.

#### Story 2: Consistent Topology Policies
As a cluster administrator, I want all resource types (CPU, memory, devices, DRA resources) to follow the same topology policies, so that I can ensure consistent resource placement across my cluster.

#### Story 3: Backward Compatibility
As a DRA driver developer, I want my existing driver to continue working with minimal changes. I need to add NUMA topology information to my ResourceSlice, and then the DRA Manager will provide basic NUMA hints.

### Notes/Constraints/Caveats (Optional)

- **NUMA-only topology**: This phase only supports NUMA topology awareness, not PCIe, fabric, or network topology
- **Required driver changes**: DRA drivers must add NUMA topology information to ResourceSlice for topology awareness
- **Feature gate required**: The feature is behind the `DRATopologyManager` feature gate
- **Kubelet-only integration**: This phase does not integrate with the scheduler

### Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Performance impact on hint generation | Medium | Implement caching and optimize hint generation algorithms |
| Breaking existing DRA drivers | High | Make topology interface optional and maintain backward compatibility |
| Increased complexity in DRA Manager | Medium | Keep initial implementation simple, add complexity incrementally |
| Topology Manager policy conflicts | Low | Use existing Topology Manager conflict resolution mechanisms |

### High-Level Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CPU Manager   │    │  Memory Manager  │    │  Device Manager │    │   DRA Manager   │
│  (HintProvider) │    │  (HintProvider)  │    │  (HintProvider) │    │  (HintProvider) │
└─────────┬───────┘    └─────────┬────────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                       │                      │
          └──────────────────────┼───────────────────────┼──────────────────────┘
                                 │                       │
                                 └───────────────────────┘
                                            │
           ┌────────────────────────────────▼──────────────────────────┐
           │                        Topology Manager                   │
           │                       (Policy Decision)                   │
           └───────────────────────────────────────────────────────────┘
```

### Key Components

1. **DRA Manager HintProvider Implementation**: Extend DRA Manager to implement `HintProvider` interface
2. **DRA Driver Topology Interface**: Optional interface for DRA drivers to provide topology information
3. **Topology Hint Generation**: Logic to generate topology hints from DRA resource information
4. **Integration with Topology Manager**: Register DRA Manager as a hint provider

## Design Details

### DRA Manager HintProvider Implementation

The DRA Manager will implement the `HintProvider` interface with the following methods:

```go
// GetTopologyHints returns topology hints for container-level resource requests
func (m *Manager) GetTopologyHints(pod *v1.Pod, container *v1.Container) map[string][]topologymanager.TopologyHint {
    // Query DRA drivers for topology information
    // Generate hints based on available resources and NUMA topology
    // Return hints for each resource type (e.g., example.com/dra-resource)
}

// GetPodTopologyHints returns topology hints for pod-level resource requests  
func (m *Manager) GetPodTopologyHints(pod *v1.Pod) map[string][]topologymanager.TopologyHint {
    // Similar to GetTopologyHints but for pod-level resources
}

// Allocate triggers resource allocation based on topology hints
func (m *Manager) Allocate(pod *v1.Pod, container *v1.Container) error {
    // Allocate resources according to the topology hints provided by Topology Manager
    // This integrates with existing DRA allocation logic
}
```

### DRA Driver ResourceSlice Enhancement

DRA drivers must enhance their ResourceSlice to include NUMA topology information:

```go
// ResourceSlice with NUMA topology information
type ResourceSlice struct {
    // ... existing fields ...
    NodeTopology *NodeTopologyInfo `json:"nodeTopology,omitempty"`
}

// NodeTopologyInfo describes NUMA topology for resources
type NodeTopologyInfo struct {
    NUMANodes []NUMANodeInfo `json:"numaNodes"`
}

type NUMANodeInfo struct {
    NodeID     int                    `json:"nodeId"`
    Resources  map[string]int64       `json:"resources"`
    Properties map[string]string      `json:"properties,omitempty"`
}
```

**NUMANodeInfo.Resources** would contain:
- Resource quantities available on this specific NUMA node
- Example: `{"example.com/memory-resource": 1024, "example.com/gpu-resource": 2}`
- Similar to existing Device.Capacity but per-NUMA-node

**NUMANodeInfo.Properties** would contain:
- NUMA-specific characteristics
- Example: `{"memory-bandwidth": "high", "latency": "low", "cache-size": "32MB"}`
- Similar to existing Device.Attributes but per-NUMA-node

### Topology Hint Generation

The DRA Manager will generate topology hints based on:

1. **Resource Availability**: Which NUMA nodes have available resources (from ResourceSlice API with NUMA topology info)
2. **Resource Requirements**: How many resources are requested
3. **NUMA Topology**: Distance between NUMA nodes (from existing topology discovery)
4. **ResourceSlice NUMA Info**: NUMA topology information provided by DRA drivers in ResourceSlice

Example hint generation for DRA resources:

```go
func (m *Manager) generateDRATopologyHints(resourceName string, requested int64) []topologymanager.TopologyHint {
    var hints []topologymanager.TopologyHint
    
    // Get available resources per NUMA node
    for numaNode, available := range m.getAvailableResources(resourceName) {
        if available >= requested {
            // Create hint for this NUMA node
            hint := topologymanager.TopologyHint{
                NUMANodeAffinity: bitmask.NewBitMask(numaNode),
                Preferred: true,
            }
            hints = append(hints, hint)
        }
    }
    
    // Generate cross-NUMA hints if needed
    if len(hints) == 0 {
        // Fallback to any NUMA node
        hint := topologymanager.TopologyHint{
            NUMANodeAffinity: m.getAllNUMANodes(),
            Preferred: false,
        }
        hints = append(hints, hint)
    }
    
    return hints
}
```

### Integration with Existing Topology Manager

The DRA Manager will be registered as a hint provider in the container manager:

```go
// In container_manager_linux.go
if utilfeature.DefaultFeatureGate.Enabled(kubefeatures.DynamicResourceAllocation) {
    cm.draManager, err = dra.NewManager(...)
    // Add this line:
    cm.topologyManager.AddHintProvider(cm.draManager)  // NEW
}
```

### Implementation Examples

#### DRA Manager HintProvider Implementation

```go
// pkg/kubelet/cm/dra/manager.go

import (
    "k8s.io/kubernetes/pkg/kubelet/cm/topologymanager"
)

// GetTopologyHints implements topologymanager.HintProvider
func (m *Manager) GetTopologyHints(pod *v1.Pod, container *v1.Container) map[string][]topologymanager.TopologyHint {
    hints := make(map[string][]topologymanager.TopologyHint)
    
    // Get resource requests from container
    requests := m.getContainerResourceRequests(container)
    
    for resourceName, requested := range requests {
        if m.isDRAResource(resourceName) {
            hints[resourceName] = m.generateTopologyHints(resourceName, requested)
        }
    }
    
    return hints
}

// generateTopologyHints creates topology hints for a resource
func (m *Manager) generateTopologyHints(resourceName string, requested int64) []topologymanager.TopologyHint {
    var hints []topologymanager.TopologyHint
    
    // Get available resources per NUMA node
    availablePerNUMA := m.getAvailableResourcesPerNUMA(resourceName)
    
    for numaNode, available := range availablePerNUMA {
        if available >= requested {
            // Create hint for this NUMA node
            hint := topologymanager.TopologyHint{
                NUMANodeAffinity: bitmask.NewBitMask(numaNode),
                Preferred: true,
            }
            hints = append(hints, hint)
        }
    }
    
    return hints
}
```

#### DRA Driver ResourceSlice Example

```go
// Example of how a DRA driver would enhance ResourceSlice with NUMA topology

func (d *ExampleDRADriver) createResourceSlice() *ResourceSlice {
    // Discover NUMA topology
    numaNodes := d.discoverNUMATopology()
    
    return &ResourceSlice{
        // ... existing fields ...
        NodeTopology: &NodeTopologyInfo{
            NUMANodes: numaNodes,
        },
    }
}

func (d *ExampleDRADriver) discoverNUMATopology() []NUMANodeInfo {
    var numaNodes []NUMANodeInfo
    
    for numaNode := 0; numaNode < d.getNUMANodeCount(); numaNode++ {
        resources := make(map[string]int64)
        properties := make(map[string]string)
        
        // Get available resources for this NUMA node
        for resourceName, available := range d.getAvailableResources(numaNode) {
            resources[resourceName] = available
        }
        
        numaNodes = append(numaNodes, NUMANodeInfo{
            NodeID:     numaNode,
            Resources:  resources,
            Properties: properties,
        })
    }
    
    return numaNodes
}
```

### API Changes

No new APIs are required. This enhancement uses existing interfaces:

- `topologymanager.HintProvider` interface
- Existing DRA Manager methods
- Optional DRA driver topology interface (not part of core API)

## Test Plan

### Prerequisite testing updates

No prerequisite testing updates are required.

### Unit tests

- Test DRA Manager `HintProvider` implementation
- Test topology hint generation logic
- Test integration with Topology Manager policies
- Test backward compatibility with existing DRA drivers

### Integration tests

- Test DRA Manager registration with Topology Manager
- Test topology-aware resource allocation
- Test policy enforcement (single-numa-node, best-effort, etc.)

### e2e tests

- Test end-to-end topology-aware DRA resource allocation
- Test with real DRA drivers (e.g., GPU resource drivers)
- Test policy compliance and performance impact

## Graduation Criteria

### Alpha

- Feature implemented behind a feature flag
- DRA Manager implements `HintProvider` interface
- Basic topology hint generation
- Unit tests completed

### Beta

- Integration tests completed
- e2e tests with real DRA drivers
- Performance testing completed
- Documentation updated

**Note:** Beta criteria must include all functional, security, monitoring, and testing requirements along with resolving all issues and gaps identified

### GA

- All tests passing consistently
- Performance impact measured and acceptable
- Community feedback incorporated
- Production readiness review completed

**Note:** GA criteria must not include any functional, security, monitoring, or testing requirements. Those must be beta requirements.

**Note:** Generally we also wait at least two releases between beta and GA/stable, because there's no opportunity for user feedback, or even bug reports, in back-to-back releases.

## Upgrade / Downgrade Strategy

The feature is backward compatible:

- **Upgrade**: Existing DRA drivers continue working without changes
- **Downgrade**: DRA resources fall back to non-topology-aware allocation
- **Feature Gate**: Can be enabled/disabled without affecting existing workloads

## Version Skew Strategy

No version skew issues since:
- No new APIs are introduced
- Existing DRA drivers continue working
- Topology Manager gracefully handles missing hint providers

## Production Readiness Review Questionnaire

### Feature Enablement and Rollback

###### How can this feature be enabled / disabled in a live cluster?

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: `DRATopologyManager`
  - Components depending on the feature gate:
    - kubelet

###### Does enabling the feature change any default behavior?

No. The feature only affects resource allocation when topology policies are enabled.

###### Can the feature be disabled once it has been enabled?

Yes. Existing workloads continue running, new allocations fall back to non-topology-aware behavior.

### Rollout, Upgrade and Rollback Planning

###### How can a rollout or rollback fail?

Rollout failures are unlikely since the feature is additive and backward compatible.

###### What specific metrics should inform a rollback?

- Topology Manager admission failures
- DRA resource allocation failures
- Performance degradation in topology-aware workloads

### Monitoring Requirements

###### How can an operator determine if the feature is in use?

- Metrics: `kubelet_topology_manager_admission_requests_total{resource_type="dra"}`
- Events: Topology Manager admission events for DRA resources

###### What are the reasonable SLOs for the enhancement?

- 99% of topology-aware DRA allocations succeed
- <10ms additional latency for topology hint generation
- No increase in pod admission failures

### Dependencies

###### Does this feature depend on any specific services?

No external dependencies. Requires:
- Topology Manager (existing)
- DRA Manager (existing)
- DRA drivers (existing)

### Scalability

###### Will enabling / using this feature result in any new API calls?

No new API calls. Uses existing DRA driver gRPC interface.

###### Will enabling / using this feature result in introducing new API types?

No new API types.

###### Will enabling / using this feature result in any new calls to the cloud provider?

No.

###### Will enabling / using this feature result in increasing size or count of the existing API objects?

No increase in API object size or count.

###### Will enabling / using this feature result in increasing time taken by any operations?

Minimal increase in topology hint generation time (<1ms per allocation).

###### Will enabling / using this feature result in non-negligible increase of resource usage?

No significant increase in resource usage.

### Troubleshooting

###### How does this feature react if the API server and/or etcd is unavailable?

Feature continues working with cached topology information.

###### What are other known failure modes?

- DRA driver topology interface not implemented: Falls back to basic topology hints
- Topology Manager policy conflicts: Handled by existing Topology Manager logic
- Resource allocation failures: Handled by existing DRA error handling

## Future Work

This KEP establishes the foundation for DRA + Topology Manager integration. Future enhancements may include:

### Enhanced Topology Hints
- **Hop count metrics**: Number of intermediary nodes between NUMA nodes
- **Bandwidth information**: Interconnect bandwidth between nodes (NVLink, PCIe, etc.)
- **Distance matrix integration**: Linux kernel-style distance matrices (10, 20, 30...)
- **Objective scoring**: Simple formula-based topology scoring for placement decisions

### Multi-Domain Topology  
- **PCIe topology**: Support for PCIe slot and root complex awareness
- **Fabric topology**: Integration with fabric switches and ports
- **Network topology**: Network interface and switch port awareness
- **Storage topology**: Disk controller and storage path optimization

### Scheduler Integration
- **Scheduler awareness**: Making topology hints available to the scheduler
- **Cross-node optimization**: Cluster-wide topology-aware pod placement
- **Advanced policies**: Multi-node topology policies and constraints

## Implementation History

- Kubernetes 1.35: KEP proposed

## Drawbacks

- **Limited to NUMA topology**: Current TopologyHint only supports NUMA node affinity
- **No performance metrics**: Hints don't include performance or cost information  
- **Scheduler unaware**: Scheduler doesn't consider topology during pod placement
- **Additional complexity**: Adds complexity to DRA Manager
- **Testing overhead**: Requires additional testing for topology integration

These limitations are by design for this initial implementation and will be addressed in future KEPs.

## Alternatives

**Alternative 1: Extend DRA gRPC Interface**
- Add topology methods to DRA driver gRPC interface
- More invasive change requiring driver updates
- Rejected due to complexity and backward compatibility concerns

**Alternative 2: Topology Manager Plugin**
- Create separate Topology Manager plugin for DRA
- More complex integration
- Rejected in favor of direct HintProvider implementation

**Alternative 3: Resource Annotation**
- Use resource annotations to convey topology information
- Less flexible and harder to maintain
- Rejected in favor of structured interface

## Infrastructure Needed

### Testing Infrastructure
- **Multi-NUMA test nodes**: Test environments with multiple NUMA nodes for topology testing
- **DRA driver test framework**: Enhanced testing framework for DRA drivers with topology support
- **Performance benchmarking**: Tools to measure topology-aware allocation performance

### Monitoring Infrastructure
- **Topology metrics**: Prometheus metrics for topology hint generation and allocation
- **Performance monitoring**: Tools to track topology-aware allocation effectiveness
- **Debug tooling**: Enhanced debugging tools for topology-related issues

### Documentation Infrastructure
- **User guides**: Documentation for topology-aware DRA resource allocation
- **Developer guides**: Documentation for DRA driver topology integration
- **Troubleshooting guides**: Common issues and solutions for topology problems
