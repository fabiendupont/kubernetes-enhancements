# [KEP-10004](https://github.com/kubernetes/enhancements/issues/10004): Scheduler Integration for Topology-Aware Pod Placement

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
  - [Test Plan](#test-plan)
      - [Prerequisite testing updates](#prerequisite-testing-updates)
      - [Unit tests](#unit-tests)
      - [Integration tests](#integration-tests)
      - [e2e tests](#e2e-tests)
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

This KEP proposes integrating topology information from kubelet's Topology Manager with the Kubernetes scheduler to enable cluster-wide topology-aware pod placement decisions. Building on KEP-10001 (DRA + Topology Manager integration), KEP-10002 (enhanced hints with objective metrics), and KEP-10003 (hybrid multi-domain topology), this extends current node-local topology management to provide global optimization across the entire cluster.

Key integration points:
- **Native topology domains** (PCIe, CPU, memory, storage, network) automatically discovered by core Kubernetes using standard Linux interfaces
- **Enhanced topology hints** with objective performance metrics (bandwidth, latency, hop count, distance, score) from KEP-10002
- **Driver-enhanced domains** where DRA drivers can enhance native domains and add vendor-specific domains (NVLink, CXL, InfiniBand) from KEP-10003
- **Generic multi-domain scoring** algorithms that work with any driver-defined domain type
- **Cluster-wide optimization** using comprehensive topology information from both native and driver sources

## Motivation

### Current Limitations

While KEP-10001 (basic topology), KEP-10002 (enhanced hints), and KEP-10003 (multi-domain topology) provide comprehensive node-local topology awareness, the scheduler still makes pod placement decisions without considering:

1. **Cross-node topology optimization**: Optimal placement of pods that need to communicate across nodes
2. **Cluster-wide resource distribution**: Balancing topology-aware resources across the cluster
3. **Multi-pod topology coordination**: Placing related pods with specific topology requirements
4. **Global topology optimization**: Making placement decisions that optimize for cluster-wide performance using enhanced topology metrics
5. **Multi-domain cluster awareness**: Leveraging native and driver-provided topology domains for scheduling decisions

### Use Cases

- **Distributed AI/ML Training**: Placing training pods with optimal GPU-to-GPU connectivity
- **High-Performance Computing**: MPI workloads requiring specific network topology
- **Microservices with Topology Requirements**: Placing related services with optimal communication paths
- **Multi-tenant Isolation**: Ensuring topology-aware resource isolation between tenants

### Benefits

- **Global Optimization**: Better resource utilization across the entire cluster
- **Performance Improvement**: Reduced cross-node communication latency
- **Cost Efficiency**: Optimal placement reduces data movement and improves efficiency
- **Scalability**: Support for large-scale topology-aware deployments

### Goals

1. **Expose topology hints to scheduler** through enhanced node status and resource information
2. **Implement topology-aware scheduling** algorithms in the scheduler
3. **Support multi-pod topology constraints** for related workloads
4. **Provide cluster-wide topology optimization** capabilities
5. **Maintain backward compatibility** with existing scheduling behavior
6. **Enable gradual rollout** of topology-aware scheduling features

### Non-Goals

1. **Real-time topology changes**: Dynamic topology updates during scheduling
2. **Cross-cluster topology**: Topology awareness across multiple Kubernetes clusters
3. **Hardware-specific optimizations**: Vendor-specific topology optimizations
4. **Legacy scheduler support**: Support for older scheduler versions

## Proposal

### User Stories (Optional)

#### Story 1: Distributed AI Training Workload
As a machine learning engineer, I want the scheduler to place my multi-GPU training pods on nodes with optimal GPU-to-GPU connectivity (NVLink, PCIe proximity) so that my distributed training achieves maximum performance across the cluster.

#### Story 2: High-Performance Computing Job
As an HPC administrator, I want the scheduler to consider InfiniBand fabric topology when placing MPI workloads so that inter-node communication latency is minimized for compute-intensive applications.

#### Story 3: Database Cluster Deployment
As a database administrator, I want related database pods (primary/replica) to be placed with optimal storage and network topology awareness so that replication and backup operations achieve maximum throughput.

### Notes/Constraints/Caveats (Optional)

- **Scheduler performance impact**: Topology-aware scheduling adds computational overhead to placement decisions
- **Node information freshness**: Topology information may become stale between kubelet updates and scheduler decisions
- **Cross-SIG coordination**: Requires collaboration between SIG Node (topology collection) and SIG Scheduling (placement decisions)
- **Cluster size considerations**: Topology optimization complexity increases with cluster size and topology diversity

### Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Scheduler performance degradation with large clusters | High | Implement caching, optimize algorithms, provide feature gates for gradual rollout |
| Topology information staleness leading to suboptimal decisions | Medium | Implement efficient topology change propagation and fallback mechanisms |
| Increased scheduling complexity affecting troubleshooting | Medium | Provide comprehensive logging, metrics, and debugging tools |
| Compatibility issues with existing scheduler plugins | Medium | Maintain backward compatibility and provide migration guides |

### Enhanced Node Status with Topology Information

Extend the node status to include topology information for scheduler consumption:

```go
type NodeStatus struct {
    // ... existing fields ...
    
    // Topology information for scheduler
    TopologyInfo *NodeTopologyInfo `json:"topologyInfo,omitempty"`
}

type NodeTopologyInfo struct {
    // Enhanced CPU topology information (minimal changes to CPU Manager)
    CPUTopology *EnhancedCPUTopologyInfo `json:"cpuTopology,omitempty"`

    // Enhanced Memory topology information (minimal changes to Memory Manager)
    MemoryTopology *EnhancedMemoryTopologyInfo `json:"memoryTopology,omitempty"`

    // Multi-domain topology including native + driver domains (from KEP-10003)
    MultiDomainTopology *MultiDomainTopologyInfo `json:"multiDomainTopology,omitempty"`

    // Available topology-aware resources with enhanced metrics
    TopologyResources map[string]TopologyResourceInfo `json:"topologyResources,omitempty"`

    // Topology constraints and preferences
    TopologyConstraints map[string]string `json:"topologyConstraints,omitempty"`
}

// Enhanced CPU topology information - extends existing CPU Manager output
type EnhancedCPUTopologyInfo struct {
    // Existing NUMA topology
    NUMATopology *NUMATopology `json:"numaTopology,omitempty"`

    // Enhanced metrics from KEP-10002
    CPUHints []EnhancedTopologyHint `json:"cpuHints,omitempty"`

    // Multi-domain information from KEP-10003
    CPUDomains map[string]DomainTopology `json:"cpuDomains,omitempty"`

    // Scheduler-relevant information
    AvailableCPUs       map[string]int                `json:"availableCPUs,omitempty"`       // Per NUMA node
    CPUCharacteristics  map[string]CPUCharacteristics `json:"cpuCharacteristics,omitempty"`  // Per NUMA node
}

type CPUCharacteristics struct {
    Architecture   string  `json:"architecture"`   // "x86_64", "arm64"
    BaseFrequency  float64 `json:"baseFrequency"`  // MHz
    L3CacheSize    int64   `json:"l3CacheSize"`    // Bytes
    ThermalDesign  int     `json:"thermalDesign"`  // Watts (TDP)
    CoreCount      int     `json:"coreCount"`      // Physical cores
    ThreadCount    int     `json:"threadCount"`    // Logical threads
}

// Enhanced Memory topology information - extends existing Memory Manager output
type EnhancedMemoryTopologyInfo struct {
    // Existing NUMA topology
    NUMATopology *NUMATopology `json:"numaTopology,omitempty"`

    // Enhanced metrics from KEP-10002
    MemoryHints []EnhancedTopologyHint `json:"memoryHints,omitempty"`

    // Multi-domain information from KEP-10003
    MemoryDomains map[string]DomainTopology `json:"memoryDomains,omitempty"`

    // Scheduler-relevant information
    AvailableMemory        map[string]int64                   `json:"availableMemory,omitempty"`        // Per NUMA node
    MemoryCharacteristics  map[string]MemoryCharacteristics  `json:"memoryCharacteristics,omitempty"`  // Per NUMA node
}

type MemoryCharacteristics struct {
    MemoryType    string  `json:"memoryType"`    // "DDR4", "DDR5", "HBM"
    Bandwidth     float64 `json:"bandwidth"`     // GB/s
    Latency       float64 `json:"latency"`       // nanoseconds
    ECC           bool    `json:"ecc"`           // Error correction support
    Capacity      int64   `json:"capacity"`      // Total capacity in bytes
}

type EnhancedTopologyHint struct {
    NUMANodeAffinity bitmask.BitMask        `json:"numaNodeAffinity"`
    Preferred        bool                   `json:"preferred"`
    // Enhanced metrics from KEP-10002
    HopCount         int                    `json:"hopCount,omitempty"`
    Bandwidth        float64                `json:"bandwidth,omitempty"`
    Distance         int                    `json:"distance,omitempty"`
    Score            float64                `json:"score,omitempty"`
    // Multi-domain information from KEP-10003
    Domains          map[string]DomainTopology `json:"domains,omitempty"`
}

type DomainTopology struct {
    DomainType    string                 `json:"domainType"`    // Driver-defined: "nvlink", "cxl", "pcie", etc.
    Affinity      bitmask.BitMask        `json:"affinity"`      // Domain-specific affinity mask
    Properties    map[string]string      `json:"properties"`    // Driver-defined properties
    Metrics       map[string]float64     `json:"metrics"`       // Driver-defined metrics
    Constraints   map[string]string      `json:"constraints"`   // Driver-defined constraints
}

type TopologyResourceInfo struct {
    ResourceName string                 `json:"resourceName"`
    Available    map[string]int64       `json:"available"`    // Available per topology domain
    Properties   map[string]string      `json:"properties"`   // Resource properties
    Metrics      map[string]float64     `json:"metrics"`      // Performance metrics
}
```

### Scheduler Topology Interface

Create a new interface for topology-aware scheduling:

```go
type TopologyAwareScheduler interface {
    // Get topology information for a node
    GetNodeTopology(nodeName string) (*NodeTopologyInfo, error)
    
    // Calculate topology score for pod placement
    CalculateTopologyScore(pod *v1.Pod, nodeName string) (float64, error)
    
    // Get topology constraints for pod
    GetTopologyConstraints(pod *v1.Pod) ([]TopologyConstraint, error)
    
    // Validate topology constraints
    ValidateTopologyConstraints(pod *v1.Pod, nodeName string) (bool, error)
}

type TopologyConstraint struct {
    Type        string                 `json:"type"`        // "affinity", "anti-affinity", "required"
    ResourceName string                `json:"resourceName"`
    TopologyKey  string                `json:"topologyKey"`  // "numa", "pcie", "fabric", "network"
    Values       []string              `json:"values"`
    Weight       int32                 `json:"weight"`
    Properties   map[string]string     `json:"properties"`
}

```

### Enhanced Pod Spec for Topology Constraints

Extend pod specifications to include topology constraints:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: topology-aware-pod
spec:
  containers:
  - name: app
    image: nvidia/cuda:11.8-runtime
    resources:
      requests:
        nvidia.com/gpu: "1"
        memory: "8Gi"
        cpu: "4"
  
  # Topology constraints for scheduler (leverages hybrid architecture)
  topologyConstraints:
  - type: "affinity"
    resourceName: "nvidia.com/gpu"
    topologyKey: "nvlink_fabric"  # Driver-provided domain from KEP-10003
    values: ["0", "1"]
    weight: 100
    properties:
      "nvlink_generation": "4"

  - type: "affinity"
    resourceName: "memory"
    topologyKey: "numa"  # Enhanced with KEP-10002 metrics
    values: ["0", "1"]
    weight: 80
    properties:
      "bandwidth_preference": "high"
  
  # Multi-pod topology constraints (hybrid domains)
  multiPodTopology:
    groupName: "ai-training"
    constraints:
    - type: "affinity"
      topologyKey: "nvlink_fabric"  # Driver-provided domain
      values: ["mesh"]
      weight: 200
    - type: "affinity"
      topologyKey: "pcie"  # Native domain from KEP-10003
      values: ["same_root_complex"]
      weight: 150
```

### Topology-Aware Scheduling Algorithms

Implement topology-aware scheduling algorithms:

#### Topology Score Calculation
```go
func (s *TopologyAwareScheduler) CalculateTopologyScore(pod *v1.Pod, nodeName string) (float64, error) {
    nodeTopology, err := s.GetNodeTopology(nodeName)
    if err != nil {
        return 0, err
    }
    
    constraints, err := s.GetTopologyConstraints(pod)
    if err != nil {
        return 0, err
    }
    
    totalScore := 0.0
    totalWeight := 0.0

    // First, calculate constraint-based scores
    for _, constraint := range constraints {
        score := s.calculateConstraintScore(constraint, nodeTopology)
        totalScore += float64(constraint.Weight) * score
        totalWeight += float64(constraint.Weight)
    }

    // Calculate enhanced topology scores from CPU Manager enhanced info
    if nodeTopology.CPUTopology != nil && nodeTopology.CPUTopology.CPUHints != nil {
        for _, hint := range nodeTopology.CPUTopology.CPUHints {
            cpuScore := calculateMultiDomainScore(hint, pod)
            cpuWeight := getResourceDomainWeight(pod, "cpu") * 50.0
            totalScore += cpuScore * cpuWeight
            totalWeight += cpuWeight
        }
    }

    // Calculate enhanced topology scores from Memory Manager enhanced info
    if nodeTopology.MemoryTopology != nil && nodeTopology.MemoryTopology.MemoryHints != nil {
        for _, hint := range nodeTopology.MemoryTopology.MemoryHints {
            memoryScore := calculateMultiDomainScore(hint, pod)
            memoryWeight := getResourceDomainWeight(pod, "memory") * 50.0
            totalScore += memoryScore * memoryWeight
            totalWeight += memoryWeight
        }
    }

    // Calculate multi-domain scores from KEP-10003 driver-provided domains
    if nodeTopology.MultiDomainTopology != nil {
        for domainName, domainInfo := range nodeTopology.MultiDomainTopology.Domains {
            domainScore := calculateGenericDomainScore(DomainTopology{
                DomainType:  domainInfo.DomainType,
                Properties:  domainInfo.Properties,
                Metrics:     domainInfo.Metrics,
                Constraints: domainInfo.Constraints,
            })
            domainWeight := getResourceDomainWeight(pod, domainInfo.DomainType) * 30.0
            totalScore += domainScore * domainWeight
            totalWeight += domainWeight
        }
    }

    if totalWeight == 0 {
        return 1.0, nil // No constraints, neutral score
    }

    return totalScore / totalWeight, nil
}

func (s *TopologyAwareScheduler) calculateConstraintScore(constraint TopologyConstraint, nodeTopology *NodeTopologyInfo) float64 {
    switch constraint.Type {
    case "affinity":
        return s.calculateAffinityScore(constraint, nodeTopology)
    case "anti-affinity":
        return s.calculateAntiAffinityScore(constraint, nodeTopology)
    case "required":
        return s.calculateRequiredScore(constraint, nodeTopology)
    default:
        return 0.0
    }
}

// Generic multi-domain scoring aligned with KEP-10003
func calculateMultiDomainScore(hint EnhancedTopologyHint, pod *v1.Pod) float64 {
    totalScore := 0.0
    weightSum := 0.0

    // Score enhanced topology metrics from KEP-10002
    if hint.Score > 0 {
        totalScore += hint.Score * 1.0  // Base weight for enhanced metrics
        weightSum += 1.0
    }

    // Score multi-domain topology from KEP-10003
    for domainKey, domain := range hint.Domains {
        weight := getResourceDomainWeight(pod, domain.DomainType)
        score := calculateGenericDomainScore(domain)

        totalScore += weight * score
        weightSum += weight
    }

    if weightSum == 0 {
        return 1.0  // Default neutral score
    }
    return totalScore / weightSum
}

func calculateGenericDomainScore(domain DomainTopology) float64 {
    score := 0.0

    // Generic scoring using standardized metrics all domains can provide
    if bandwidth, ok := domain.Metrics["bandwidth_gbps"]; ok {
        score += bandwidth / 1000.0  // Higher bandwidth = better score
    }

    if latency, ok := domain.Metrics["latency_ns"]; ok {
        score -= latency / 10000.0   // Lower latency = better score
    }

    if hops, ok := domain.Metrics["hops"]; ok {
        score -= hops * 10.0         // Fewer hops = better score
    }

    return score
}

// Resource-driven domain weighting - infer from requested resources
func getResourceDomainWeight(pod *v1.Pod, domainType string) float64 {
    // Base weights for all domains
    baseWeight := 1.0

    // Analyze pod resource requests to infer domain importance
    for _, container := range pod.Spec.Containers {
        requests := container.Resources.Requests

        // GPU resources indicate high importance for GPU-related domains
        if requests.Name("nvidia.com/gpu", resource.DecimalSI).Cmp(resource.MustParse("0")) > 0 ||
           requests.Name("amd.com/gpu", resource.DecimalSI).Cmp(resource.MustParse("0")) > 0 {
            switch domainType {
            case "nvlink_fabric", "pcie":
                return 2.0  // High weight for GPU connectivity domains
            }
        }

        // High memory requests indicate NUMA sensitivity
        if requests.Memory().Cmp(resource.MustParse("8Gi")) > 0 {
            if domainType == "numa" {
                return 1.5  // Higher weight for NUMA domains
            }
        }

        // Network-intensive workloads (many replicas or network resources)
        if requests.Name("rdma/hca", resource.DecimalSI).Cmp(resource.MustParse("0")) > 0 {
            if domainType == "ib_fabric" {
                return 2.0  // High weight for InfiniBand domains
            }
        }
    }

    return baseWeight
}
```

#### Multi-Pod Topology Coordination
```go
func (s *TopologyAwareScheduler) ScheduleMultiPodTopology(pods []*v1.Pod) (map[string]string, error) {
    // Group pods by topology group
    groups := s.groupPodsByTopology(pods)
    
    // Calculate optimal placement for each group
    placements := make(map[string]string)
    
    for groupName, groupPods := range groups {
        groupPlacement, err := s.scheduleTopologyGroup(groupName, groupPods)
        if err != nil {
            return nil, err
        }
        
        for podName, nodeName := range groupPlacement {
            placements[podName] = nodeName
        }
    }
    
    return placements, nil
}

func (s *TopologyAwareScheduler) scheduleTopologyGroup(groupName string, pods []*v1.Pod) (map[string]string, error) {
    // Get topology constraints for the group
    groupConstraints := s.getGroupTopologyConstraints(groupName)
    
    // Find nodes that can satisfy all constraints
    candidateNodes := s.findCandidateNodes(groupConstraints)
    
    // Use optimization algorithm to find best placement
    placement, err := s.optimizeGroupPlacement(pods, candidateNodes, groupConstraints)
    if err != nil {
        return nil, err
    }
    
    return placement, nil
}
```

### Scheduler Plugin Integration

Integrate topology-aware scheduling as a scheduler plugin:

```go
type TopologyAwarePlugin struct {
    topologyScheduler TopologyAwareScheduler
    scoreWeight       int32
}

func (p *TopologyAwarePlugin) Name() string {
    return "TopologyAware"
}

func (p *TopologyAwarePlugin) Score(ctx context.Context, state *framework.CycleState, pod *v1.Pod, nodeName string) (int64, *framework.Status) {
    score, err := p.topologyScheduler.CalculateTopologyScore(pod, nodeName)
    if err != nil {
        return 0, framework.NewStatus(framework.Error, err.Error())
    }
    
    // Convert to scheduler score (0-100)
    schedulerScore := int64(score * 100)
    
    return schedulerScore, nil
}

func (p *TopologyAwarePlugin) Filter(ctx context.Context, state *framework.CycleState, pod *v1.Pod, nodeInfo *framework.NodeInfo) *framework.Status {
    valid, err := p.topologyScheduler.ValidateTopologyConstraints(pod, nodeInfo.Node().Name)
    if err != nil {
        return framework.NewStatus(framework.Error, err.Error())
    }
    
    if !valid {
        return framework.NewStatus(framework.Unschedulable, "Topology constraints not satisfied")
    }
    
    return nil
}
```

## Design Details

### Enhanced Topology Information Flow

1. **Enhanced HintProvider Discovery**: CPU Manager and Memory Manager generate enhanced topology hints with KEP-10002 metrics and KEP-10003 domain information
2. **Kubelet Aggregation**: Kubelet aggregates enhanced topology information from all HintProviders (CPU, Memory, Device, DRA)
3. **Rich Node Status**: Enhanced topology information is included in node status updates with full characteristics
4. **Scheduler Consumption**: Scheduler reads rich topology information from node status across all nodes
5. **Global Scoring**: Scheduler uses enhanced metrics and domain information for cluster-wide placement scoring
6. **Optimal Placement**: Scheduler makes placement decisions considering global topology optimization

### Minimal Changes to Existing Managers

#### CPU Manager Enhancement
```go
// Extend existing CPU Manager to provide enhanced topology information
func (cm *CPUManager) GetEnhancedTopologyInfo() *EnhancedCPUTopologyInfo {
    info := &EnhancedCPUTopologyInfo{
        NUMATopology: cm.GetExistingNUMATopology(),
    }

    // Add enhanced hints with KEP-10002 metrics
    info.CPUHints = cm.generateEnhancedCPUHints()

    // Add native domain information from KEP-10003
    info.CPUDomains = cm.discoverCPUDomains()

    // Add scheduler-relevant characteristics
    info.AvailableCPUs = cm.getAvailableCPUsPerNUMA()
    info.CPUCharacteristics = cm.getCPUCharacteristics()

    return info
}

func (cm *CPUManager) generateEnhancedCPUHints() []EnhancedTopologyHint {
    // Generate hints with hop count, bandwidth, distance, score
    // Based on CPU topology and NUMA distance matrix
}

func (cm *CPUManager) discoverCPUDomains() map[string]DomainTopology {
    // Discover native CPU domains using standard Linux interfaces
    // Example: CPU socket domains, L3 cache domains
}
```

#### Memory Manager Enhancement
```go
// Extend existing Memory Manager to provide enhanced topology information
func (mm *MemoryManager) GetEnhancedTopologyInfo() *EnhancedMemoryTopologyInfo {
    info := &EnhancedMemoryTopologyInfo{
        NUMATopology: mm.GetExistingNUMATopology(),
    }

    // Add enhanced hints with KEP-10002 metrics
    info.MemoryHints = mm.generateEnhancedMemoryHints()

    // Add native domain information from KEP-10003
    info.MemoryDomains = mm.discoverMemoryDomains()

    // Add scheduler-relevant characteristics
    info.AvailableMemory = mm.getAvailableMemoryPerNUMA()
    info.MemoryCharacteristics = mm.getMemoryCharacteristics()

    return info
}

func (mm *MemoryManager) generateEnhancedMemoryHints() []EnhancedTopologyHint {
    // Generate hints with memory bandwidth, latency metrics
    // Based on memory topology and NUMA distance matrix
}

func (mm *MemoryManager) discoverMemoryDomains() map[string]DomainTopology {
    // Discover native memory domains using standard Linux interfaces
    // Example: memory controller domains, memory type domains
}
```

### Benefits of Enhanced Approach

1. **Minimal Disruption**: Extends existing managers rather than replacing them
2. **Rich Information**: Scheduler gets same quality topology data as node-local decisions
3. **Backward Compatibility**: Enhanced fields are optional, existing code continues working
4. **Consistent Architecture**: Same pattern across all HintProviders
5. **Global Optimization**: Enables sophisticated cluster-wide topology-aware scheduling

### Performance Considerations

#### Topology Information Caching
- Cache topology information in scheduler to avoid repeated API calls
- Update cache on node status changes
- Provide cache invalidation mechanisms

#### Scoring Optimization
- Pre-calculate topology scores for common scenarios
- Use incremental updates for topology score changes
- Implement efficient algorithms for multi-pod topology coordination

#### Resource Management
- Limit topology information size to prevent memory issues
- Implement compression for large topology datasets
- Provide configuration options for topology information limits

### Backward Compatibility

#### Gradual Rollout
- Feature gate for topology-aware scheduling
- Fallback to existing scheduling when topology information is unavailable
- Support for mixed clusters with different topology capabilities

#### API Compatibility
- Maintain existing scheduler API compatibility
- Add optional topology fields to existing structures
- Provide migration path for existing workloads

### Configuration Options

#### Scheduler Configuration
```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
  plugins:
    score:
      enabled:
      - name: TopologyAware
        weight: 10
  pluginConfig:
  - name: TopologyAware
    args:
      topologyWeight: 10
      enableMultiPodTopology: true
      topologyCacheSize: 1000
      topologyUpdateInterval: "30s"
```

#### Node Configuration
```yaml
apiVersion: v1
kind: Node
metadata:
  name: worker-node-1
spec:
  # Topology configuration
  topologyConfig:
    enableTopologyDiscovery: true
    topologyUpdateInterval: "30s"
    topologyCacheSize: 1000
    topologyConstraints:
      "max-numa-nodes": "2"
      "min-pcie-lanes": "16"
```

## Test Plan

### Unit Tests
- [ ] Topology score calculation algorithms
- [ ] Topology constraint validation
- [ ] Multi-pod topology coordination
- [ ] Scheduler plugin integration
- [ ] Topology information caching

### Integration Tests
- [ ] Scheduler with topology-aware scheduling
- [ ] Multi-pod topology placement
- [ ] Cross-node topology optimization
- [ ] Performance impact measurement

### E2E Tests
- [ ] End-to-end topology-aware pod placement
- [ ] Multi-pod topology coordination
- [ ] Cluster-wide topology optimization
- [ ] Performance regression testing

## Graduation Criteria

### Alpha
- [ ] Basic topology-aware scheduling implemented
- [ ] Scheduler plugin for topology awareness
- [ ] Unit tests with 80% coverage
- [ ] Documentation for topology-aware scheduling

### Beta
- [ ] Integration tests with real hardware
- [ ] Performance benchmarks for topology-aware scheduling
- [ ] Multi-pod topology coordination
- [ ] E2E tests with complex topology scenarios

**Note:** Beta criteria must include all functional, security, monitoring, and testing requirements along with resolving all issues and gaps identified

### GA
- [ ] Production-ready topology-aware scheduling
- [ ] Comprehensive performance testing
- [ ] Complete migration documentation
- [ ] Long-term stability validation

**Note:** GA criteria must not include any functional, security, monitoring, or testing requirements. Those must be beta requirements.

**Note:** Generally we also wait at least two releases between beta and GA/stable, because there's no opportunity for user feedback, or even bug reports, in back-to-back releases.

## Upgrade/Downgrade Strategy

### Upgrade
- **Gradual rollout**: Enable topology-aware scheduling per scheduler profile
- **Feature gate**: `TopologyAwareScheduling` feature gate for controlled enablement
- **Backward compatibility**: Existing scheduling behavior maintained when disabled
- **Migration path**: Gradual migration to topology-aware scheduling

### Downgrade
- **Graceful degradation**: Fall back to existing scheduling when topology-aware scheduling is disabled
- **Data preservation**: Preserve existing topology information during downgrade
- **Rollback support**: Automatic rollback to previous scheduling behavior

## Version Skew Strategy

- **Scheduler version skew**: Support for mixed versions with different topology capabilities
- **API versioning**: Versioned topology API to support different client capabilities
- **Compatibility matrix**: Clear compatibility requirements for topology-aware scheduling

## Feature Enablement and Rollback

### Feature Gates
- `TopologyAwareScheduling`: Enable topology-aware scheduling
- `MultiPodTopology`: Enable multi-pod topology coordination
- `TopologyAwareScoring`: Enable topology-aware scoring algorithms

### Rollback
- **Automatic rollback**: Disable topology-aware features on errors
- **Manual rollback**: Admin-controlled rollback via feature gates
- **Data cleanup**: Clean up topology information on rollback

## Production Readiness Review Questionnaire

### Feature Enablement and Rollback

###### How can this feature be enabled / disabled in a live cluster?

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: `TopologyAwareScheduling`, `MultiPodTopology`, `TopologyAwareScoring`
  - Components depending on the feature gate:
    - kube-scheduler

###### Does enabling the feature change any default behavior?

No. The feature only affects scheduling decisions when topology information is available and workloads request topology-aware placement.

###### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes. Existing workloads continue running, scheduler falls back to existing scheduling algorithms.

###### What happens if we reenable the feature if it was previously rolled back?

Topology-aware scheduling resumes for new pod placements when topology information is available.

###### Are there any tests for feature enablement/disablement?

Yes. Unit tests verify feature gate behavior and fallback to standard scheduling algorithms.

### Rollout, Upgrade and Rollback Planning

###### How can a rollout or rollback fail? Can it impact already running workloads?

Rollout failures are unlikely since topology-aware scheduling is additive. Existing workloads continue with current scheduling behavior.

###### What specific metrics should inform a rollback?

- Increased scheduling latency beyond acceptable thresholds
- Topology-aware scoring failures impacting placement quality
- Scheduler resource usage exceeding limits
- Node topology information staleness causing suboptimal decisions

###### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Manual testing planned for alpha. Automated testing for beta.

###### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No.

### Monitoring Requirements

###### How can an operator determine if the feature is in use by workloads?

- Metrics: `topology_scheduling_duration_seconds` with topology-aware scheduling events
- Scheduler logs show topology-aware placement decisions

###### How can someone using this feature know that it is working for their instance?

- [ ] Events
  - Event Reason: TopologyAwarePlacement
- [ ] API .status
  - Pod status shows topology placement annotations
- [ ] Other
  - Prometheus metrics show topology-aware scheduling activity

###### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

- 99% of topology-aware scheduling decisions complete within acceptable latency
- <100ms additional latency for topology-aware scoring per pod
- No increase in scheduling failures due to topology constraints

###### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [ ] Metrics
  - Metric name: `topology_scheduling_duration_seconds`
  - Aggregation method: Histogram
  - Components exposing the metric: kube-scheduler

###### Are there any missing metrics that would be useful to have to improve observability of this feature?

Per-workload topology constraint satisfaction metrics would be useful but add complexity.

### Dependencies

###### Does this feature depend on any specific services running in the cluster?

No external dependencies. Requires:
- kubelet with topology manager enabled (existing)
- DRA + Topology Manager integration (KEP-10001, v1.36+)
- Enhanced topology hints (KEP-10002, v1.36+)
- Multi-domain topology support (KEP-10003, v1.36+)

### Scalability

###### Will enabling / using this feature result in any new API calls?

No new API calls. Uses existing node status information with topology data.

###### Will enabling / using this feature result in introducing new API types?

No new API types. Extensions to existing Pod spec and Node status structures.

###### Will enabling / using this feature result in any new calls to the cloud provider?

No.

###### Will enabling / using this feature result in increasing size or count of the existing API objects?

Minimal increase in Pod spec size with topology preferences and Node status with topology information.

###### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

Moderate increase in scheduling time for topology-aware placement (~50-100ms per pod).

###### Will enabling / using this feature result in non-negligible increase of resource usage (CPU, RAM, disk, IO, ...) in any components?

Moderate increase in scheduler CPU and memory usage for topology processing and optimization.

###### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

No.

### Troubleshooting

###### How does this feature react if the API server and/or etcd is unavailable?

Feature continues working with cached topology information and node status.

###### What are other known failure modes?

- Topology information unavailable: Falls back to standard scheduling
- Topology optimization timeouts: Falls back to simplified placement
- Node topology staleness: May result in suboptimal but functional placement
- Memory pressure in scheduler: Topology processing can be reduced or disabled

###### What steps should be taken if SLOs are not being met to determine the problem?

1. Check topology scheduling metrics for latency and success rates
2. Verify topology information freshness and accuracy
3. Review scheduler logs for topology-aware placement errors
4. Consider adjusting topology optimization timeouts or disabling feature

## Implementation History

- Kubernetes 1.37: KEP proposed
- Kubernetes 1.38: Alpha implementation
- Kubernetes 1.39: Beta implementation
- Kubernetes 1.40: GA implementation

## Drawbacks

1. **Complexity**: Topology-aware scheduling adds significant complexity to the scheduler
2. **Performance**: Topology scoring may impact scheduler performance
3. **Resource usage**: Additional memory and CPU usage for topology information
4. **Migration effort**: Existing workloads may need updates to benefit from topology awareness

## Alternatives

### Alternative 1: Node-Local Only
- Keep topology management only at the node level
- **Pros**: Simpler implementation, less complexity
- **Cons**: Limited optimization for cross-node workloads

### Alternative 2: External Topology Service
- Delegate topology-aware scheduling to external services
- **Pros**: Separation of concerns, specialized topology management
- **Cons**: Additional complexity, external dependencies

### Alternative 3: Custom Scheduler
- Implement topology-aware scheduling as a custom scheduler
- **Pros**: Maximum flexibility, specialized implementation
- **Cons**: Fragmentation, maintenance overhead

## Infrastructure Needed

### Hardware Requirements
- Multi-node clusters with complex topology
- Performance testing infrastructure
- Network topology testing tools

### Software Requirements
- Enhanced scheduler with topology awareness
- Topology information management tools
- Performance monitoring tools

### Documentation
- Topology-aware scheduling design documentation
- Migration guide for existing workloads
- Performance tuning guide

## Release Signoff Checklist

- [ ] **Code quality**: Code review completed
- [ ] **Testing**: Unit, integration, and E2E tests passing
- [ ] **Documentation**: Complete documentation provided
- [ ] **Performance**: Performance impact assessed and acceptable
- [ ] **Security**: Security review completed
- [ ] **Compatibility**: Backward compatibility maintained
- [ ] **Migration**: Migration path provided for existing users

