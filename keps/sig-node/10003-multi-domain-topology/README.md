# [KEP-10003](https://github.com/kubernetes/enhancements/issues/10003): Multi-Domain Topology Support for DRA and Topology Manager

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

This KEP proposes extending Kubernetes Topology Manager to support multi-domain topology awareness beyond NUMA nodes through a hybrid approach:

1. **Native domain discovery** for universal Linux topology domains (PCIe, CPU, memory, block storage, network) using standard system interfaces
2. **Driver-enhanced domains** where DRA drivers can enhance native domains and add vendor-specific domains (NVLink, CXL, InfiniBand, etc.)

This enables sophisticated resource placement decisions for both standard and specialized hardware environments while ensuring every node has meaningful topology information.

## Motivation

### Current Limitations

The current Topology Manager and DRA integration (KEP-10001) focuses primarily on NUMA topology awareness. However, modern data center hardware presents complex multi-domain topologies that affect performance:

1. **PCIe Topology**: GPU placement relative to CPU sockets and PCIe root complexes
2. **Fabric Topology**: High-speed interconnects like NVLink, CXL, and InfiniBand
3. **Network Topology**: Network interface placement relative to compute resources
4. **Storage Topology**: Storage controller and disk placement for optimal I/O paths

### Use Cases

- **AI/ML Workloads**: GPU placement considering NVLink connectivity and PCIe topology
- **High-Performance Computing**: InfiniBand fabric awareness for MPI workloads
- **Storage-Intensive Applications**: Optimal placement of compute relative to storage controllers
- **Network-Intensive Workloads**: Network interface placement for low-latency communication

### Benefits

- **Performance Optimization**: Better resource placement based on actual hardware topology
- **Cost Efficiency**: Reduced data movement and improved resource utilization
- **Scalability**: Support for complex multi-node, multi-domain deployments
- **Flexibility**: Extensible framework for future topology domains

### Goals

1. **Extend TopologyHint structure** to support multi-domain topology information
2. **Implement native domain discovery** for universal Linux topology domains using standard interfaces
3. **Enable driver enhancement** of native domains and addition of vendor-specific domains
4. **Create generic multi-domain scoring** algorithms for placement decisions
5. **Ensure universal topology coverage** - every node has meaningful topology information
6. **Maintain backward compatibility** with existing NUMA-only implementations
7. **Provide extensible framework** for future hardware innovations

### Non-Goals

1. **Real-time topology changes**: Dynamic topology updates during runtime
2. **Cross-cluster topology**: Topology awareness across multiple Kubernetes clusters
3. **Hardware-specific optimizations**: Vendor-specific topology optimizations
4. **Legacy hardware support**: Support for hardware without topology discovery capabilities

## Proposal

### User Stories (Optional)

#### Story 1: AI/ML Workload Optimization
As a machine learning engineer, I want my GPU training workloads to consider PCIe topology and NVLink connectivity so that my distributed training achieves optimal performance across multiple GPUs.

#### Story 2: High-Performance Computing
As an HPC administrator, I want workloads to be aware of InfiniBand fabric topology so that MPI applications can achieve the lowest possible inter-node communication latency.

#### Story 3: Storage-Intensive Applications
As a database administrator, I want my database pods to be placed considering storage controller topology so that disk I/O operations achieve maximum throughput.

### Notes/Constraints/Caveats (Optional)

- **Multi-domain topology discovery**: Requires hardware support and appropriate discovery tools
- **Complex scoring algorithms**: May require tuning for different hardware architectures
- **Hardware dependency**: Some domains may not be available on all hardware platforms
- **Vendor-specific implementations**: Different vendors may expose topology information differently

### Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Increased complexity in topology discovery | Medium | Implement fallback mechanisms and optional domain support |
| Performance overhead from multi-domain scoring | Medium | Optimize scoring algorithms and implement caching |
| Hardware-specific implementations may not be portable | High | Use standardized interfaces and provide abstraction layers |
| Breaking existing topology workflows | High | Maintain backward compatibility and provide migration paths |

### Multi-Domain TopologyHint Structure

Extend the existing `TopologyHint` structure to support multiple topology domains defined by DRA drivers:

```go
type TopologyHint struct {
    NUMANodeAffinity bitmask.BitMask
    Preferred        bool

    // Enhanced metrics (from KEP-10002)
    HopCount         int     `json:"hopCount,omitempty"`
    Bandwidth        float64 `json:"bandwidth,omitempty"`
    Distance         int     `json:"distance,omitempty"`
    Score            float64 `json:"score,omitempty"`

    // Multi-domain topology information (driver-defined)
    Domains          map[string]DomainTopology `json:"domains,omitempty"`
}

type DomainTopology struct {
    DomainType    string                 `json:"domainType"`    // Driver-defined: "nvlink", "cxl", "omnipath", etc.
    Affinity      bitmask.BitMask        `json:"affinity"`      // Domain-specific affinity mask
    Properties    map[string]string      `json:"properties"`    // Driver-defined properties
    Metrics       map[string]float64     `json:"metrics"`       // Driver-defined metrics
    Constraints   map[string]string      `json:"constraints"`   // Driver-defined constraints
}
```

**Key Design Principle**: Core Kubernetes provides native domain discovery for universal Linux topology plus a generic framework for driver-defined domains.

### Hybrid Architecture: Native + Driver Domains

This KEP introduces a two-tier approach to multi-domain topology:

#### **Tier 1: Native Domain Discovery (Core Kubernetes)**
Core Kubernetes automatically discovers universal topology domains present on every Linux system:

- **PCIe Domain**: Discovered via `lspci` and `/sys/bus/pci/devices/`
- **CPU Topology Domain**: Discovered via `/proc/cpuinfo` and `/sys/devices/system/cpu/`
- **Memory Domain**: Discovered via `/sys/devices/system/node/` and `/proc/meminfo`
- **Block Storage Domain**: Discovered via `lsblk` and `/sys/block/`
- **Network Interface Domain**: Discovered via `/sys/class/net/` and `ip link`

#### **Tier 2: Driver-Enhanced Domains (DRA Drivers)**
DRA drivers can:

1. **Enhance native domains** with vendor-specific details and metrics
2. **Add vendor-specific domains** (NVLink, CXL, InfiniBand, etc.)
3. **Provide specialized discovery** using vendor SDKs and tools

#### **Benefits of Hybrid Approach**
- **Universal baseline**: Every node has meaningful topology information immediately
- **Vendor enhancement**: Specialized hardware gets optimized topology awareness
- **Incremental adoption**: Works with or without vendor drivers
- **Future-proof**: New hardware types integrate seamlessly

### Enhanced ResourceSlice Structure

DRA drivers extend `ResourceSlice` to include their domain-specific topology information:

```go
type ResourceSlice struct {
    // ... existing fields ...
    NodeTopology *NodeTopologyInfo `json:"nodeTopology,omitempty"`

    // Multi-domain topology information (driver-provided)
    MultiDomainTopology *MultiDomainTopologyInfo `json:"multiDomainTopology,omitempty"`
}

type MultiDomainTopologyInfo struct {
    Domains map[string]DomainInfo `json:"domains"`  // Keys are driver-defined domain names
}

type DomainInfo struct {
    DomainType    string                 `json:"domainType"`    // Driver-defined type
    Resources     map[string]int64       `json:"resources"`     // Available resources per domain
    Properties    map[string]string      `json:"properties"`    // Driver-defined properties
    Metrics       map[string]float64     `json:"metrics"`       // Driver-defined metrics
    Constraints   map[string]string      `json:"constraints"`   // Driver-defined constraints
}
```

**Driver Extensibility**: Each DRA driver defines its own domain types, properties, and metrics. Core Kubernetes handles them generically without knowing hardware-specific details.

### Native Domain Discovery + Driver Enhancement

#### Native Domain Discovery (Core Kubernetes)

Core Kubernetes implements native discovery for universal Linux topology domains:

```go
type NativeTopologyDiscovery struct {
    cache map[string]DomainInfo
}

func (n *NativeTopologyDiscovery) DiscoverNativeDomains() (*MultiDomainTopologyInfo, error) {
    domains := make(map[string]DomainInfo)

    // PCIe topology via standard Linux interfaces
    if pcie := n.discoverPCIeTopology(); pcie != nil {
        domains["pcie"] = DomainInfo{
            DomainType: "pcie",
            Properties: map[string]string{
                "discovery_method": "lspci",
                "root_complexes": strconv.Itoa(pcie.RootComplexCount),
                "total_devices": strconv.Itoa(pcie.DeviceCount),
            },
            Metrics: map[string]float64{
                "total_bandwidth_gbps": pcie.TotalBandwidth,
                "device_count": float64(pcie.DeviceCount),
            },
        }
    }

    // CPU topology via standard interfaces
    if cpu := n.discoverCPUTopology(); cpu != nil {
        domains["cpu_topology"] = DomainInfo{
            DomainType: "cpu_topology",
            Properties: map[string]string{
                "sockets": strconv.Itoa(cpu.Sockets),
                "cores_per_socket": strconv.Itoa(cpu.CoresPerSocket),
                "threads_per_core": strconv.Itoa(cpu.ThreadsPerCore),
            },
            Metrics: map[string]float64{
                "l3_cache_mb": cpu.L3CacheMB,
                "base_frequency_mhz": cpu.BaseFrequencyMHz,
            },
        }
    }

    // Block storage topology
    if storage := n.discoverStorageTopology(); storage != nil {
        domains["block_storage"] = DomainInfo{
            DomainType: "block_storage",
            Properties: map[string]string{
                "device_count": strconv.Itoa(storage.DeviceCount),
                "nvme_devices": strconv.Itoa(storage.NVMeCount),
            },
            Metrics: map[string]float64{
                "total_capacity_gb": storage.TotalCapacityGB,
                "max_iops": storage.MaxIOPS,
            },
        }
    }

    return &MultiDomainTopologyInfo{Domains: domains}, nil
}

func (n *NativeTopologyDiscovery) discoverPCIeTopology() *PCIeInfo {
    // Use standard lspci command
    cmd := exec.Command("lspci", "-tv")
    output, err := cmd.Output()
    if err != nil {
        return nil
    }
    return n.parsePCIeOutput(string(output))
}
```

#### Driver Enhancement Examples

DRA drivers can enhance native domains and add vendor-specific domains:

#### Example 1: NVIDIA GPU Driver (Enhances Native + Adds Vendor)
```go
func (d *NVIDIADriver) createResourceSlice() *ResourceSlice {
    // Start with native domains discovered by core Kubernetes
    baseDomains := d.kubelet.GetNativeDomains()

    // Enhance native PCIe domain with NVIDIA-specific information
    if pcieDomain, exists := baseDomains["pcie"]; exists {
        pcieDomain.Properties["nvidia_devices"] = "8"
        pcieDomain.Properties["nvlink_capable"] = "true"
        pcieDomain.Properties["enhanced_by"] = "nvidia-driver"
        pcieDomain.Metrics["gpu_pcie_bandwidth_gbps"] = 64.0
        baseDomains["pcie"] = pcieDomain
    }

    // Add NVIDIA-specific domain
    baseDomains["nvlink_fabric"] = DomainInfo{
        DomainType: "nvlink_fabric",
        Resources:  map[string]int64{"nvidia.com/gpu": 8},
        Properties: map[string]string{
            "nvlink_generation": "4",
            "topology": "mesh",
            "numa_node": "0",
        },
        Metrics: map[string]float64{
            "inter_gpu_bandwidth_gbps": 900.0,
            "inter_gpu_latency_ns": 50.0,
            "hop_count": 0.0,
        },
    }

    return &ResourceSlice{
        MultiDomainTopology: &MultiDomainTopologyInfo{
            Domains: baseDomains,
        },
    }
}
```

#### Example 2: InfiniBand Network Driver (Enhances Native + Adds Fabric)
```go
func (d *InfiniBandDriver) createResourceSlice() *ResourceSlice {
    // Start with native domains
    baseDomains := d.kubelet.GetNativeDomains()

    // Enhance native network domain with InfiniBand details
    if netDomain, exists := baseDomains["network"]; exists {
        netDomain.Properties["infiniband_ports"] = "2"
        netDomain.Properties["ib_speed"] = "200Gbps"
        netDomain.Properties["enhanced_by"] = "infiniband-driver"
        netDomain.Metrics["ib_bandwidth_gbps"] = 200.0
        baseDomains["network"] = netDomain
    }

    // Add InfiniBand-specific fabric domain
    baseDomains["ib_fabric"] = DomainInfo{
        DomainType: "infiniband_fabric",
        Resources:  map[string]int64{"mellanox.com/ib-port": 2},
        Properties: map[string]string{
            "fabric_name": "cluster_ib0",
            "switch_guid": "0x506b4b03005c2740",
            "subnet_prefix": "0xfe80000000000000",
            "numa_affinity": "1",
        },
        Metrics: map[string]float64{
            "fabric_bandwidth_gbps": 200.0,
            "fabric_latency_ns": 800.0,
            "switch_hops": 1.0,
        },
    }

    return &ResourceSlice{
        MultiDomainTopology: &MultiDomainTopologyInfo{
            Domains: baseDomains,
        },
    }
}
```

#### Example 3: Future CXL Memory Driver
```go
func (d *CXLMemoryDriver) createResourceSlice() *ResourceSlice {
    return &ResourceSlice{
        MultiDomainTopology: &MultiDomainTopologyInfo{
            Domains: map[string]DomainInfo{
                "cxl_memory_pool": {
                    DomainType: "cxl_memory_pool",
                    Resources:  map[string]int64{"example.com/cxl-memory": 1024},
                    Properties: map[string]string{
                        "pool_id": "cxl_pool_0",
                        "memory_type": "persistent",
                        "interleaving": "enabled",
                        "numa_proximity": "0,1",
                    },
                    Metrics: map[string]float64{
                        "memory_bandwidth_gbps": 64.0,
                        "memory_latency_ns": 300.0,
                    },
                },
            },
        },
    }
}
```

**Key Benefits**:
- **No core Kubernetes changes** needed for new hardware types
- **Vendor-specific optimization** without vendor-specific core code
- **Forward compatibility** with future hardware innovations
- **Gradual adoption** - mix of basic and advanced drivers works seamlessly

### Generic Multi-Domain Scoring

Core Kubernetes implements generic scoring algorithms that work with any driver-defined domain:

```go
func calculateMultiDomainScore(hint TopologyHint, workload WorkloadProfile) float64 {
    totalScore := 0.0
    weightSum := 0.0

    for domainKey, domain := range hint.Domains {
        weight := getWorkloadDomainWeight(workload, domain.DomainType)
        score := calculateGenericDomainScore(domain)

        totalScore += weight * score
        weightSum += weight
    }

    if weightSum == 0 {
        return 0.0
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

func getWorkloadDomainWeight(workload WorkloadProfile, domainType string) float64 {
    // Workloads can specify domain preferences without hardcoding
    if weights, ok := workload.DomainWeights[domainType]; ok {
        return weights
    }
    return 1.0  // Default weight
}
```

**Key Design Benefits**:
- **Generic algorithms**: Core Kubernetes doesn't need to know about specific hardware
- **Driver independence**: New domain types work immediately without core changes
- **Extensible metrics**: Drivers define their own meaningful metrics
- **Workload preferences**: Applications can express domain priorities declaratively

## Design Details

### Driver-Driven Topology Discovery

#### DRA Driver Responsibility
Each DRA driver implements its own topology discovery using appropriate tools and interfaces:

- **GPU drivers**: Use vendor SDKs (NVIDIA ML, AMD ROCm, Intel Level-Zero)
- **Network drivers**: Use fabric management tools (InfiniBand subnet manager, Ethernet switch APIs)
- **Storage drivers**: Use storage management interfaces (NVMe-oF, SCSI, vendor tools)
- **Memory drivers**: Use memory topology discovery (CXL, persistent memory tools)

#### Core Kubernetes Responsibilities
- **Generic framework**: Provide ResourceSlice structure for domain information
- **Caching**: Cache driver-provided topology information in kubelet
- **Aggregation**: Combine topology information from multiple drivers
- **API consistency**: Ensure consistent domain information format

#### Discovery Pattern
```go
type TopologyDiscoveryInterface interface {
    // Each driver implements this to discover its hardware topology
    DiscoverTopology() (*MultiDomainTopologyInfo, error)

    // Optional: Real-time topology change detection
    WatchTopologyChanges() (<-chan TopologyChangeEvent, error)
}

// Example implementation
func (d *NVIDIADriver) DiscoverTopology() (*MultiDomainTopologyInfo, error) {
    // Use NVIDIA-specific discovery tools
    nvml.Init()
    devices := nvml.GetDevices()
    nvlinks := nvml.GetNVLinkTopology()

    return d.buildDomainTopology(devices, nvlinks), nil
}
```

### Enhanced Topology Manager Policies

Extend existing policies to support multi-domain topology:

#### Best-Effort Policy Enhancement
```go
func (p *BestEffortPolicy) Merge(providersHints []map[string][]TopologyHint) (TopologyHint, bool) {
    filteredHints := filterProvidersHints(providersHints)
    
    // Use enhanced hint merger with multi-domain support
    merger := NewMultiDomainHintMerger(p.numaInfo, filteredHints, p.Name(), p.opts)
    bestHint := merger.Merge()
    
    // Apply multi-domain scoring
    bestHint.Score = calculateMultiDomainScore(bestHint, p.getWorkloadProfile())
    
    admit := p.canAdmitPodResult(&bestHint)
    return bestHint, admit
}
```

#### Restricted Policy Enhancement
```go
func (p *RestrictedPolicy) Merge(providersHints []map[string][]TopologyHint) (TopologyHint, bool) {
    filteredHints := filterProvidersHints(providersHints)
    
    // Use enhanced hint merger with multi-domain support
    merger := NewMultiDomainHintMerger(p.numaInfo, filteredHints, p.Name(), p.opts)
    bestHint := merger.Merge()
    
    // Apply multi-domain scoring and strict validation
    bestHint.Score = calculateMultiDomainScore(bestHint, p.getWorkloadProfile())
    
    // Reject if any domain constraint is violated
    if !p.validateMultiDomainConstraints(bestHint) {
        return TopologyHint{}, false
    }
    
    admit := p.canAdmitPodResult(&bestHint)
    return bestHint, admit
}
```

### DRA Driver Integration

#### Enhanced DRA Driver Interface
```go
type MultiDomainTopologyProvider interface {
    GetMultiDomainTopology() (*MultiDomainTopologyInfo, error)
    GetDomainHints(resourceName string) ([]TopologyHint, error)
    ValidateDomainConstraints(constraints map[string]string) error
}
```

#### DRA Driver Implementation Examples

**Example 1: Advanced GPU Driver**
```go
func (d *AdvancedGPUDriver) GetMultiDomainTopology() (*MultiDomainTopologyInfo, error) {
    topology := &MultiDomainTopologyInfo{
        Domains: make(map[string]DomainInfo),
    }

    // Driver defines its own domain types based on hardware capabilities
    if nvlinkTopology := d.discoverNVLinkTopology(); nvlinkTopology != nil {
        topology.Domains["gpu_nvlink_fabric"] = DomainInfo{
            DomainType: "nvlink_fabric",  // Driver-specific domain type
            Resources:  map[string]int64{"advanced-gpu.com/gpu": 8},
            Properties: map[string]string{
                "nvlink_generation": "4",
                "switch_count": "2",
                "mesh_topology": "true",
            },
            Metrics: map[string]float64{
                "bandwidth_gbps": 900.0,
                "latency_ns": 50.0,
                "hops": 0.0,
            },
        }
    }

    return topology, nil
}
```

**Example 2: Storage Driver with Custom Domain**
```go
func (d *HighPerformanceStorageDriver) GetMultiDomainTopology() (*MultiDomainTopologyInfo, error) {
    topology := &MultiDomainTopologyInfo{
        Domains: make(map[string]DomainInfo),
    }

    // Driver defines storage-specific domain
    if storageTopology := d.discoverStorageTopology(); storageTopology != nil {
        topology.Domains["nvme_fabric"] = DomainInfo{
            DomainType: "nvme_over_fabric",  // Custom domain type
            Resources:  map[string]int64{"hp-storage.com/nvme": 16},
            Properties: map[string]string{
                "fabric_type": "rdma",
                "controller_count": "4",
                "multipath": "enabled",
            },
            Metrics: map[string]float64{
                "bandwidth_gbps": 128.0,
                "iops_k": 2000.0,
                "latency_us": 100.0,
            },
        }
    }

    return topology, nil
}
```

**Key Benefits of This Approach**:
- **Driver autonomy**: Each driver defines domains relevant to its hardware
- **No core changes**: New domain types work without modifying Kubernetes core
- **Hardware expertise**: Domain definitions leverage vendor hardware knowledge
- **Future-proof**: Unknown future hardware types will work seamlessly

## Summary of Hybrid Multi-Domain Design

This KEP establishes a **hybrid multi-domain topology framework** with two complementary tiers:

### **Tier 1: Universal Native Domains**
- **Core Kubernetes** automatically discovers universal Linux topology domains (PCIe, CPU, memory, storage, network)
- **Every node** has meaningful topology information immediately
- **Standard interfaces** using `lspci`, `/proc/cpuinfo`, `/sys/devices/`, `lsblk`, etc.
- **No dependencies** on vendor drivers for basic topology awareness

### **Tier 2: Driver-Enhanced Domains**
- **DRA Drivers** enhance native domains with vendor-specific details
- **DRA Drivers** add specialized domains (NVLink, CXL, InfiniBand, etc.)
- **Vendor expertise** leveraged through driver-specific discovery logic
- **Extensible framework** supporting future hardware innovations

### **Key Benefits**
1. **Universal baseline**: Every node has topology information without vendor drivers
2. **Incremental enhancement**: Vendor drivers add specialized optimization
3. **No vendor lock-in**: Core functionality works on any Linux system
4. **Future-proof**: New hardware domains integrate seamlessly
5. **Graceful degradation**: Works with or without specialized hardware

This approach ensures **immediate practical value** on every Kubernetes node while enabling **specialized optimization** for advanced hardware environments.

## Test Plan

### Unit Tests
- [ ] Multi-domain topology discovery
- [ ] Domain-specific scoring algorithms
- [ ] TopologyHint structure validation
- [ ] ResourceSlice enhancement validation
- [ ] Policy integration with multi-domain hints

### Integration Tests
- [ ] DRA driver multi-domain topology integration
- [ ] Topology Manager policy enhancement
- [ ] Cross-domain topology validation
- [ ] Performance impact measurement

### E2E Tests
- [ ] Multi-domain topology-aware pod placement
- [ ] Cross-domain resource allocation
- [ ] Topology constraint validation
- [ ] Performance regression testing

## Graduation Criteria

### Alpha
- [ ] Multi-domain topology discovery implemented
- [ ] Enhanced TopologyHint structure with domain support
- [ ] Basic domain-specific scoring algorithms
- [ ] Unit tests with 80% coverage
- [ ] Documentation for multi-domain topology

### Beta
- [ ] Integration tests with real hardware
- [ ] Performance benchmarks for multi-domain scoring
- [ ] Migration guide for existing DRA drivers
- [ ] E2E tests with complex topology scenarios

**Note:** Beta criteria must include all functional, security, monitoring, and testing requirements along with resolving all issues and gaps identified

### GA
- [ ] Production-ready multi-domain topology support
- [ ] Comprehensive performance testing
- [ ] Complete migration documentation
- [ ] Long-term stability validation

**Note:** GA criteria must not include any functional, security, monitoring, or testing requirements. Those must be beta requirements.

**Note:** Generally we also wait at least two releases between beta and GA/stable, because there's no opportunity for user feedback, or even bug reports, in back-to-back releases.

## Upgrade/Downgrade Strategy

### Upgrade
- **Gradual rollout**: Enable multi-domain topology support per node
- **Feature gate**: `MultiDomainTopology` feature gate for controlled enablement
- **Backward compatibility**: Existing NUMA-only implementations continue to work
- **Migration path**: DRA drivers can gradually adopt multi-domain support

### Downgrade
- **Graceful degradation**: Fall back to NUMA-only topology when multi-domain support is disabled
- **Data preservation**: Preserve existing topology information during downgrade
- **Rollback support**: Automatic rollback to previous topology implementation

## Version Skew Strategy

- **kubelet version skew**: Support for mixed versions with different topology capabilities
- **API versioning**: Versioned topology API to support different client capabilities
- **Compatibility matrix**: Clear compatibility requirements for multi-domain topology

## Feature Enablement and Rollback

### Feature Gates
- `MultiDomainTopology`: Enable multi-domain topology support
- `MultiDomainTopologyDiscovery`: Enable automatic topology discovery
- `MultiDomainTopologyScoring`: Enable domain-specific scoring algorithms

### Rollback
- **Automatic rollback**: Disable multi-domain features on errors
- **Manual rollback**: Admin-controlled rollback via feature gates
- **Data cleanup**: Clean up multi-domain topology data on rollback

## Production Readiness Review Questionnaire

### Feature Enablement and Rollback

###### How can this feature be enabled / disabled in a live cluster?

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: `MultiDomainTopology`, `MultiDomainTopologyDiscovery`, `MultiDomainTopologyScoring`
  - Components depending on the feature gate:
    - kubelet
    - kube-scheduler

###### Does enabling the feature change any default behavior?

No. The feature only affects topology discovery and scoring when multi-domain data is available.

###### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes. Existing workloads continue running, topology hints fall back to enhanced or basic topology awareness.

###### What happens if we reenable the feature if it was previously rolled back?

Multi-domain topology discovery and scoring are re-enabled when hardware supports it.

###### Are there any tests for feature enablement/disablement?

Yes. Unit tests verify feature gate behavior and fallback to simpler topology modes.

### Rollout, Upgrade and Rollback Planning

###### How can a rollout or rollback fail? Can it impact already running workloads?

Rollout failures are unlikely since multi-domain topology is additive. Existing workloads continue with existing topology awareness.

###### What specific metrics should inform a rollback?

- Multi-domain topology discovery failures
- Performance degradation in topology scoring
- Increased kubelet/scheduler resource usage
- Hardware compatibility issues

###### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Manual testing planned for alpha. Automated testing for beta.

###### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No.

### Monitoring Requirements

###### How can an operator determine if the feature is in use by workloads?

- Metrics: `topology_discovery_duration_seconds` with domain_type labels
- Multi-domain topology information appears in kubelet logs

###### How can someone using this feature know that it is working for their instance?

- [ ] Events
  - Event Reason: MultiDomainTopologyDiscovered
- [ ] API .status
  - Multi-domain topology information visible in node status
- [ ] Other
  - Prometheus metrics show domain-specific topology discovery

###### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

- 99% of multi-domain topology discovery succeeds
- <10ms additional latency for multi-domain scoring
- No increase in existing topology manager admission failures

###### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [ ] Metrics
  - Metric name: `topology_discovery_duration_seconds`
  - Aggregation method: Histogram
  - Components exposing the metric: kubelet, kube-scheduler

###### Are there any missing metrics that would be useful to have to improve observability of this feature?

Per-domain topology hint effectiveness metrics would be useful but add complexity.

### Dependencies

###### Does this feature depend on any specific services running in the cluster?

No external dependencies. Requires:
- Topology Manager (existing)
- Enhanced topology hints (KEP-10002)
- Hardware topology discovery capabilities

### Scalability

###### Will enabling / using this feature result in any new API calls?

No new API calls to Kubernetes API server. May result in system calls for hardware discovery.

###### Will enabling / using this feature result in introducing new API types?

No new API types. Extensions to existing TopologyHint and ResourceSlice structures.

###### Will enabling / using this feature result in any new calls to the cloud provider?

No.

###### Will enabling / using this feature result in increasing size or count of the existing API objects?

Moderate increase in topology hint size with multi-domain information.

###### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

Moderate increase in topology discovery and hint generation time (~5-10ms per allocation).

###### Will enabling / using this feature result in non-negligible increase of resource usage (CPU, RAM, disk, IO, ...) in any components?

Moderate increase in kubelet memory usage for topology cache and CPU usage for discovery.

###### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

No.

### Troubleshooting

###### How does this feature react if the API server and/or etcd is unavailable?

Feature continues working with cached multi-domain topology information.

###### What are other known failure modes?

- Hardware discovery tools unavailable: Falls back to enhanced or basic topology hints
- Specific domain discovery failures: Other domains continue working
- Scoring algorithm failures: Falls back to simpler scoring methods
- Memory pressure: Multi-domain caches can be reduced or disabled

###### What steps should be taken if SLOs are not being met to determine the problem?

1. Check multi-domain topology discovery metrics by domain type
2. Verify hardware discovery tools are functioning
3. Review kubelet/scheduler logs for multi-domain topology errors
4. Consider disabling specific domains or the entire feature if impact is severe

## Implementation History

- Kubernetes 1.36: KEP proposed
- Kubernetes 1.37: Alpha implementation
- Kubernetes 1.38: Beta implementation
- Kubernetes 1.39: GA implementation

## Drawbacks

1. **Complexity**: Multi-domain topology adds significant complexity to the system
2. **Performance**: Topology discovery and scoring may impact kubelet performance
3. **Hardware dependency**: Requires hardware support for topology discovery
4. **Migration effort**: Existing DRA drivers need updates to support multi-domain topology

## Alternatives

### Alternative 1: Single-Domain Focus
- Focus only on NUMA topology (current approach)
- **Pros**: Simpler implementation, less complexity
- **Cons**: Limited optimization for complex hardware

### Alternative 2: Vendor-Specific Extensions
- Allow vendors to define their own topology domains
- **Pros**: Maximum flexibility, vendor-specific optimizations
- **Cons**: Fragmentation, compatibility issues

### Alternative 3: External Topology Service
- Delegate topology discovery to external services
- **Pros**: Separation of concerns, specialized topology management
- **Cons**: Additional complexity, external dependencies

## Infrastructure Needed

### Hardware Requirements
- Multi-domain topology discovery tools
- Hardware with complex topology (PCIe, fabric, network, storage)
- Performance testing infrastructure

### Software Requirements
- Enhanced topology discovery libraries
- Multi-domain scoring algorithms
- Performance monitoring tools

### Documentation
- Multi-domain topology design documentation
- Migration guide for DRA drivers
- Performance tuning guide

## Release Signoff Checklist

- [ ] **Code quality**: Code review completed
- [ ] **Testing**: Unit, integration, and E2E tests passing
- [ ] **Documentation**: Complete documentation provided
- [ ] **Performance**: Performance impact assessed and acceptable
- [ ] **Security**: Security review completed
- [ ] **Compatibility**: Backward compatibility maintained
- [ ] **Migration**: Migration path provided for existing users

