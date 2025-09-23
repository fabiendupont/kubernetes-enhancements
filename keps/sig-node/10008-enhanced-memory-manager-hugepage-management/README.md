# KEP-10008: Enhanced Memory Manager with Advanced HugePage Discovery and Allocation

<!-- toc -->
- [Release Signoff Checklist](#release-signoff-checklist)
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories](#user-stories)
    - [Story 1: High-Performance Database with NUMA-Aware HugePages](#story-1-high-performance-database-with-numa-aware-hugepages)
    - [Story 2: AI/ML Workload with Multi-Size HugePage Requirements](#story-2-aiml-workload-with-multi-size-hugepage-requirements)
    - [Story 3: Mixed Workload Environment with THP Fallback](#story-3-mixed-workload-environment-with-thp-fallback)
  - [Notes/Constraints/Caveats](#notesconstraintscaveats)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [Advanced HugePage Discovery Engine](#advanced-hugepage-discovery-engine)
  - [Sophisticated Allocation Strategies](#sophisticated-allocation-strategies)
  - [Enhanced Resource Model](#enhanced-resource-model)
  - [Comprehensive Monitoring and Observability](#comprehensive-monitoring-and-observability)
  - [THP Fallback Mechanisms](#thp-fallback-mechanisms)
  - [API Extensions](#api-extensions)
  - [Test Plan](#test-plan)
  - [Graduation Criteria](#graduation-criteria)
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
- [Infrastructure Needed](#infrastructure-needed)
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
  - [ ] (R) [all GA Endpoints](https://github.com/kubernetes/community/pull/1806) must be hit by [Conformance Tests](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/conformance-tests.md) within one minor version of promotion to GA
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

This KEP proposes enhancing the Memory Manager with advanced hugepage discovery and allocation capabilities. Building on KEP-1769 (Memory Manager) and leveraging KEP-10002 (Enhanced Topology Hints) and KEP-10003 (Multi-Domain Topology), this enhancement provides sophisticated NUMA-aware hugepage management with multiple allocation strategies, comprehensive monitoring, and THP fallback mechanisms.

The enhanced Memory Manager will offer:
- **Advanced Discovery Engine**: Real-time NUMA topology scanning and hugepage pool detection
- **Sophisticated Allocation Strategies**: Single-NUMA, multi-NUMA balanced, and best-fit placement algorithms
- **Enhanced Resource Model**: Individual hugepage device tracking with topology awareness
- **Comprehensive Monitoring**: Prometheus metrics, health checks, and performance tracking
- **THP Fallback**: Transparent Huge Pages fallback when pre-allocated hugepages are unavailable

This addresses the current limitation where Memory Manager provides basic hugepage support but lacks the sophisticated discovery, allocation strategies, and observability needed for high-performance workloads requiring optimal hugepage placement.

## Motivation

### Current Limitations

The existing Memory Manager (KEP-1769) provides basic hugepage support but has several limitations:

1. **Basic Discovery**: Limited hugepage topology discovery capabilities
2. **Simple Allocation**: Basic NUMA-aware allocation without sophisticated strategies
3. **Limited Observability**: Minimal monitoring and health checking capabilities
4. **No Fallback Mechanisms**: No THP fallback when hugepages are unavailable
5. **Resource Fragmentation**: Inefficient hugepage utilization across NUMA nodes

### Problems This Solves

1. **Suboptimal HugePage Placement**: Current allocation strategies don't optimize for performance
2. **Limited Topology Awareness**: Insufficient understanding of complex memory topologies
3. **Poor Resource Utilization**: Inefficient hugepage allocation across NUMA nodes
4. **Lack of Observability**: Difficult to monitor and troubleshoot hugepage allocation
5. **No Fallback Strategy**: Applications fail when hugepages are unavailable

### Goals

1. **Advanced HugePage Discovery**: Real-time NUMA topology scanning and pool detection
2. **Sophisticated Allocation Strategies**: Multiple placement algorithms for optimal performance
3. **Enhanced Resource Model**: Individual hugepage device tracking with topology awareness
4. **Comprehensive Monitoring**: Production-grade observability and health monitoring
5. **THP Fallback Support**: Graceful degradation when hugepages are unavailable
6. **Performance Optimization**: Optimal hugepage placement for high-performance workloads
7. **Backward Compatibility**: Maintain existing Memory Manager behavior

### Non-Goals

1. **Dynamic HugePage Allocation**: Hugepages must be pre-allocated by administrators
2. **Cross-Cluster Management**: Focus on node-local hugepage management
3. **Real-Time Topology Changes**: Topology discovery is periodic, not real-time
4. **Breaking Changes**: Maintain backward compatibility with existing Memory Manager

## Proposal

### User Stories

#### Story 1: High-Performance Database with NUMA-Aware HugePages

As a database administrator, I want my PostgreSQL database to receive hugepages allocated from a single NUMA node for optimal memory access performance, ensuring minimal cross-NUMA memory access latency for my latency-sensitive database workload.

#### Story 2: AI/ML Workload with Multi-Size HugePage Requirements

As an ML engineer, I want my training workload to receive both 2Mi and 1Gi hugepages allocated optimally across NUMA nodes, with comprehensive monitoring to track hugepage utilization and performance characteristics.

#### Story 3: Mixed Workload Environment with THP Fallback

As a platform engineer, I want workloads to gracefully fall back to Transparent Huge Pages when pre-allocated hugepages are unavailable, ensuring application continuity while maintaining performance optimization when hugepages are available.

### Notes/Constraints/Caveats

- **Pre-allocated HugePages**: Hugepages must be configured by administrators before use
- **NUMA Topology Dependency**: Requires NUMA-aware hardware for optimal performance
- **Memory Controller Awareness**: Complex memory controller topologies may affect placement decisions
- **THP Compatibility**: THP fallback requires kernel support and may have performance implications

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Complex topology discovery overhead | Efficient caching and periodic refresh strategies |
| Allocation strategy conflicts | Clear priority ordering and fallback mechanisms |
| THP fallback performance impact | Comprehensive performance monitoring and user education |
| Memory fragmentation | Sophisticated allocation algorithms and defragmentation strategies |

## Design Details

### Advanced HugePage Discovery Engine

The enhanced Memory Manager includes a sophisticated discovery engine for real-time hugepage topology scanning:

```go
type HugePageDiscoverer struct {
    sysfsPath string
    nodeName  string
    cache    *TopologyCache
}

type HugePageTopology struct {
    NodeName       string
    Pools          map[string]*HugePagePool
    LastDiscovered time.Time
    NUMANodes      []int
}

type HugePagePool struct {
    NUMANode  int
    Size      HugePageSize
    Total     int
    Available int
    Allocated int
    Devices   []*HugePageDevice
    Properties map[string]string
}
```

**Key Features:**
- **Real-time Discovery**: Continuous monitoring of hugepage availability
- **NUMA Topology Scanning**: Comprehensive NUMA node and memory controller discovery
- **Pool Validation**: Consistency checks and integrity validation
- **Performance Optimization**: Efficient caching and incremental updates

### Sophisticated Allocation Strategies

The enhanced Memory Manager implements multiple allocation strategies:

#### **1. Single NUMA Node (Preferred)**
```go
type SingleNUMAAllocationStrategy struct {
    preferLocal bool
    maxDistance int
}

func (s *SingleNUMAAllocationStrategy) Allocate(request *AllocationRequest) (*AllocationResult, error) {
    // Prefer single NUMA node allocation for optimal locality
    // Fall back to multi-NUMA if insufficient capacity
}
```

#### **2. Multi-NUMA Balanced**
```go
type MultiNUMABalancedStrategy struct {
    balanceThreshold float64
    preferClosest    bool
}

func (s *MultiNUMABalancedStrategy) Allocate(request *AllocationRequest) (*AllocationResult, error) {
    // Balance allocation across multiple NUMA nodes
    // Optimize for memory bandwidth and access patterns
}
```

#### **3. Best Fit**
```go
type BestFitStrategy struct {
    scoringWeights map[string]float64
    topologyAware bool
}

func (s *BestFitStrategy) Allocate(request *AllocationRequest) (*AllocationResult, error) {
    // Select optimal NUMA nodes based on scoring algorithm
    // Consider distance, bandwidth, and utilization
}
```

### Enhanced Resource Model

The enhanced Memory Manager tracks individual hugepage devices with comprehensive topology awareness:

```go
type HugePageDevice struct {
    Name        string
    Size        HugePageSize
    NUMANode    int
    Index       int
    Available   bool
    AllocatedTo string
    Properties  map[string]string
    Metrics     *DeviceMetrics
}

type DeviceMetrics struct {
    AllocationTime    time.Time
    UtilizationRatio float64
    AccessLatency    time.Duration
    Bandwidth        int64
}
```

**Key Features:**
- **Individual Device Tracking**: Per-hugepage device management
- **Topology Properties**: NUMA node, memory controller, and interconnect information
- **Performance Metrics**: Access latency, bandwidth, and utilization tracking
- **Allocation History**: Complete allocation and deallocation tracking

### Comprehensive Monitoring and Observability

The enhanced Memory Manager provides production-grade monitoring:

```go
type HugePageMetrics struct {
    DiscoveryDuration    *prometheus.HistogramVec
    AllocationRequests   *prometheus.CounterVec
    AllocationErrors     *prometheus.CounterVec
    UtilizationRatio     *prometheus.GaugeVec
    NUMAPlacementScore   *prometheus.GaugeVec
    THPFallbackUsage     *prometheus.CounterVec
}

type HealthChecker struct {
    checks map[string]CheckFunc
    status *HealthStatus
}

type CheckFunc func() error

type HealthStatus struct {
    Overall    string            `json:"overall"`
    Checks     map[string]string `json:"checks"`
    Timestamp  time.Time         `json:"timestamp"`
}
```

**Monitoring Features:**
- **Prometheus Metrics**: Comprehensive allocation and performance metrics
- **Health Checks**: Service availability and hugepage discovery validation
- **Performance Tracking**: Discovery latency, allocation success rates, utilization ratios
- **NUMA Awareness**: Per-NUMA node utilization and placement scoring

### THP Fallback Mechanisms

The enhanced Memory Manager implements sophisticated THP fallback:

```go
type THPFallbackManager struct {
    enabled     bool
    strategies  map[string]THPStrategy
    monitoring  *THPMetrics
}

type THPStrategy interface {
    CanFallback(request *AllocationRequest) bool
    ExecuteFallback(request *AllocationRequest) (*FallbackResult, error)
}

type FallbackResult struct {
    Success        bool
    THPEnabled     bool
    PerformanceImpact string
    MonitoringData map[string]interface{}
}
```

**Fallback Strategies:**
- **Automatic THP**: Enable THP for the container when hugepages unavailable
- **Graceful Degradation**: Reduce hugepage requirements and use THP for remainder
- **Error Reporting**: Clear indication when fallback is used and performance impact

### API Extensions

The enhanced Memory Manager extends the pod specification:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hugepage-workload
spec:
  containers:
  - name: app
    image: my-app
    resources:
      requests:
        hugepages-2Mi: "4"
        hugepages-1Gi: "2"
    # New: Enhanced hugepage configuration
    hugepageAllocation:
      strategy: "single-numa"           # single-numa, multi-numa-balanced, best-fit
      preferredNUMANodes: [0, 1]       # Preferred NUMA nodes in order
      fallbackStrategy: "thp"           # thp, error, graceful-degradation
      topologyConstraints:
        maxDistance: 2                  # Maximum NUMA distance
        preferLocal: true              # Prefer NUMA-local allocation
      monitoring:
        enabled: true                   # Enable detailed monitoring
        metricsInterval: "30s"          # Metrics collection interval
```

**API Types:**
```go
type HugePageAllocation struct {
    Strategy           AllocationStrategy `json:"strategy,omitempty"`
    PreferredNUMANodes []int             `json:"preferredNUMANodes,omitempty"`
    FallbackStrategy   FallbackStrategy  `json:"fallbackStrategy,omitempty"`
    TopologyConstraints *TopologyConstraints `json:"topologyConstraints,omitempty"`
    Monitoring         *MonitoringConfig `json:"monitoring,omitempty"`
}

type TopologyConstraints struct {
    MaxDistance int  `json:"maxDistance,omitempty"`
    PreferLocal bool `json:"preferLocal,omitempty"`
}

type MonitoringConfig struct {
    Enabled        bool          `json:"enabled,omitempty"`
    MetricsInterval time.Duration `json:"metricsInterval,omitempty"`
}
```

### Test Plan

#### Prerequisite testing updates

- NUMA topology testing infrastructure setup
- Hugepage allocation strategy validation tests
- THP fallback mechanism testing
- Performance benchmarking infrastructure

#### Unit tests

- Hugepage discovery engine validation
- Allocation strategy algorithm testing
- THP fallback mechanism validation
- Monitoring and metrics collection testing

#### Integration tests

- Memory Manager integration with enhanced hugepage management
- Topology Manager integration with enhanced hints
- Scheduler integration with hugepage topology awareness

#### e2e tests

- End-to-end hugepage allocation and placement validation
- Multi-NUMA allocation strategy testing
- THP fallback mechanism validation
- Performance and monitoring validation

### Graduation Criteria

#### Alpha

- Feature implemented behind EnhancedMemoryManagerHugePages feature gate
- Basic advanced discovery engine and allocation strategies
- THP fallback mechanism implementation
- Initial monitoring and observability features
- Initial e2e tests completed and enabled

#### Beta

- Comprehensive testing across multiple NUMA topologies
- Performance benchmarking and optimization
- Documentation and user guides completed
- Advanced monitoring and health checking implemented
- Feedback collection from early adopters

#### GA

- Production readiness review completed
- Multiple real-world deployments validated
- All known issues and gaps resolved
- Conformance tests implemented
- Feature gate graduated to stable

### Upgrade / Downgrade Strategy

**Upgrade:**
- Feature gate enables enhanced hugepage management
- Existing Memory Manager behavior preserved
- New hugepage allocation strategies available
- Enhanced monitoring and observability enabled

**Downgrade:**
- Feature gate disables enhanced hugepage management
- Falls back to existing Memory Manager behavior
- No impact on existing hugepage allocations
- Monitoring data preserved for analysis

### Version Skew Strategy

**Control Plane and Node Coordination:**
- Memory Manager must support enhanced hugepage allocation
- Scheduler must understand hugepage topology constraints
- Graceful degradation when components don't support enhanced features

**Node Requirements:**
- NUMA topology awareness required for optimal performance
- THP support required for fallback mechanisms
- Enhanced monitoring requires Prometheus integration

## Production Readiness Review Questionnaire

### Feature Enablement and Rollback

#### How can this feature be enabled / disabled in a live cluster?

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: EnhancedMemoryManagerHugePages
  - Components depending on the feature gate: kubelet, kube-scheduler

#### Does enabling the feature change any default behavior?

No, enhanced hugepage management is opt-in through pod spec configuration. Existing Memory Manager behavior is preserved by default.

#### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes, disabling the feature gate causes pods to fall back to existing Memory Manager behavior. No impact on existing hugepage allocations.

#### What happens if we reenable the feature if it was previously rolled back?

Enhanced hugepage management resumes with all advanced features available. No data loss or state corruption.

#### Are there any tests for feature enablement/disablement?

Yes, unit tests verify feature gate behavior and fallback mechanisms.

### Rollout, Upgrade and Rollback Planning

#### How can a rollout or rollback fail? Can it impact already running workloads?

Rollout failures could occur if:
- NUMA topology discovery fails
- Allocation strategy conflicts arise
- THP fallback mechanisms malfunction
- Monitoring infrastructure is unavailable

Mitigation: Comprehensive testing, gradual rollout, monitoring metrics.

#### What specific metrics should inform a rollback?

- Hugepage allocation failure rate
- NUMA placement score degradation
- THP fallback usage increase
- Memory utilization anomalies
- Discovery engine performance issues

#### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Comprehensive testing planned including:
- Feature gate enable/disable cycles
- NUMA topology changes
- Hugepage allocation strategy validation
- THP fallback mechanism testing

#### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No deprecations or removals. This is an additive feature building on existing Memory Manager.

### Monitoring Requirements

#### How can an operator determine if the feature is in use by workloads?

- [x] Metrics
  - Metric name: memory_manager_hugepage_allocation_requests_total
  - Components exposing the metric: kubelet

#### How can someone using this feature know that it is working for their instance?

- [x] API .status
  - Condition name: HugePageAllocationConfigured
  - Other field: Container status includes hugepage allocation details

#### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

- 99% of hugepage allocation requests succeed within 100ms
- <5% increase in memory allocation latency for hugepage requests
- <1% hugepage allocation failures under normal conditions
- 95% of allocations achieve optimal NUMA placement score

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [x] Metrics
  - Metric name: memory_manager_hugepage_utilization_ratio
  - Aggregation method: Average over 5-minute windows
  - Components exposing the metric: kubelet

#### Are there any missing metrics that would be useful to have to improve observability of this feature?

Additional metrics for comprehensive observability:
- Hugepage allocation strategy distribution
- NUMA topology discovery performance
- THP fallback usage and performance impact
- Memory controller utilization and bandwidth

### Dependencies

#### Does this feature depend on any specific services running in the cluster?

- [NUMA Topology]
  - Usage description: Required for optimal hugepage placement
  - Impact of its outage on the feature: Falls back to basic allocation strategies
  - Impact of its degraded performance or high-error rates on the feature: Reduced placement optimization

- [THP Support]
  - Usage description: Required for fallback mechanisms
  - Impact of its outage on the feature: Fallback mechanisms unavailable
  - Impact of its degraded performance or high-error rates on the feature: Performance degradation in fallback scenarios

### Scalability

#### Will enabling / using this feature result in any new API calls?

No new API calls. Extends existing Memory Manager and pod scheduling APIs.

#### Will enabling / using this feature result in introducing new API types?

Yes, extends Container spec with HugePageAllocation field. Estimated impact:
- API type: Container
- Estimated increase in size: ~200 bytes per container with hugepage allocation configuration
- Estimated amount of new objects: Only containers explicitly requesting enhanced hugepage allocation

#### Will enabling / using this feature result in any new calls to the cloud provider?

No cloud provider API calls required.

#### Will enabling / using this feature result in increasing size or count of the existing API objects?

Minimal increase in pod spec size for containers with enhanced hugepage configuration only.

#### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

Potential minor increase in memory allocation latency due to enhanced discovery and allocation strategies.

#### Will enabling / using this feature result in non-negligible increase of resource usage (CPU, RAM, disk, IO, ...) in any components?

Minimal increase in kubelet memory usage for enhanced topology tracking and scheduler CPU usage for sophisticated allocation algorithms.

#### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

No additional resource exhaustion risks beyond existing Memory Manager mechanisms.

### Troubleshooting

#### How does this feature react if the API server and/or etcd is unavailable?

Hugepage allocation configuration is set at pod creation time. Once configured, pods continue running with enhanced hugepage management regardless of API server availability.

#### What are other known failure modes?

- [NUMA Topology Discovery Failure]
  - Detection: memory_manager_hugepage_discovery_duration_seconds metric spikes
  - Mitigations: Fall back to basic allocation strategies, enable THP fallback
  - Diagnostics: Check NUMA topology and hugepage configuration
  - Testing: Comprehensive NUMA topology compatibility testing

- [Allocation Strategy Conflicts]
  - Detection: memory_manager_hugepage_allocation_errors_total metric increase
  - Mitigations: Adjust allocation strategies, increase hugepage capacity
  - Diagnostics: Monitor allocation strategy performance and success rates
  - Testing: Load testing with maximum hugepage allocation scenarios

- [THP Fallback Performance Issues]
  - Detection: THP fallback usage metrics and performance degradation
  - Mitigations: Optimize THP configuration, increase hugepage capacity
  - Diagnostics: Monitor THP performance impact and allocation patterns
  - Testing: Performance testing with THP fallback scenarios

#### What steps should be taken if SLOs are not being met to determine the problem?

1. Check NUMA topology discovery and hugepage configuration
2. Monitor allocation strategy performance and success rates
3. Verify THP fallback mechanisms and performance impact
4. Analyze hugepage utilization and placement scoring metrics
5. Review memory controller utilization and bandwidth constraints

## Implementation History

- 2025-01-08: Initial KEP creation and design proposal

## Drawbacks

1. **Complexity**: Adds sophisticated allocation algorithms and monitoring to Memory Manager
2. **NUMA Dependency**: Requires NUMA-aware hardware for optimal performance
3. **THP Compatibility**: THP fallback may have performance implications
4. **Resource Overhead**: Enhanced discovery and monitoring consume additional resources
5. **Testing Complexity**: Requires comprehensive NUMA topology testing infrastructure

## Alternatives

### Alternative 1: External DRA Driver

Implement enhanced hugepage management as an external DRA driver.

**Rejected because:** Memory is a core Kubernetes resource that should be managed natively. External drivers add unnecessary complexity and overhead.

### Alternative 2: Enhanced Topology Manager Only

Implement enhanced hugepage management only through Topology Manager enhancements.

**Rejected because:** Memory Manager provides the core allocation logic and resource tracking needed for sophisticated hugepage management.

### Alternative 3: Separate HugePage Manager

Create a separate HugePage Manager component independent of Memory Manager.

**Rejected because:** Hugepages are a type of memory resource that should be managed by the Memory Manager for consistency and integration.

## Infrastructure Needed

### Hardware Requirements

- NUMA topology testing infrastructure
- Multiple NUMA node configurations for testing
- Hugepage allocation testing hardware
- Performance benchmarking infrastructure

### Software Requirements

- NUMA topology discovery and validation tools
- Hugepage allocation strategy testing tools
- THP fallback mechanism testing tools
- Performance monitoring and analysis tools

### Documentation

- Enhanced Memory Manager setup and configuration guide
- Hugepage allocation strategy tuning documentation
- THP fallback configuration and performance optimization
- Troubleshooting guide for common issues
- Performance tuning best practices
