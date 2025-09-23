# KEP-10101: Kubelet Native Feature Discovery

## Table of Contents

<!-- toc -->
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories](#user-stories)
  - [Implementation Details](#implementation-details)
  - [API Changes](#api-changes)
  - [Configuration](#configuration)
- [Design Details](#design-details)
  - [Plugin Architecture](#plugin-architecture)
  - [Feature Discovery Flow](#feature-discovery-flow)
  - [Migration Strategy](#migration-strategy)
- [Risks and Mitigations](#risks-and-mitigations)
- [Alternatives](#alternatives)
- [Graduation Criteria](#graduation-criteria)
- [Implementation History](#implementation-history)
<!-- /toc -->

## Summary

This KEP proposes integrating Node Feature Discovery (NFD) functionality directly into kubelet as a native plugin system. This will eliminate the need for separate NFD DaemonSet deployments while providing better performance, simplified management, and reduced complexity.

Currently, NFD operates as a separate add-on with `nfd-master` and `nfd-worker` components that discover hardware features and publish them as node labels via Kubernetes API calls. This proposal moves this functionality into kubelet's core, leveraging existing node status reporting mechanisms and eliminating API server round-trips.

## Motivation

### Current State Problems

1. **Operational Complexity**: NFD requires separate DaemonSet deployment and management
2. **Performance Overhead**: Feature discovery involves API server round-trips and CRD operations
3. **Code Duplication**: NFD reimplements node labeling logic that kubelet already handles
4. **Deployment Fragmentation**: Users must deploy and configure multiple components for basic hardware discovery
5. **Resource Overhead**: Separate containers and processes for functionality that could be native

### Benefits of Native Integration

1. **Simplified Deployment**: No separate DaemonSet required
2. **Better Performance**: Direct node label updates without API server calls
3. **Reduced Complexity**: ~50-60% reduction in NFD codebase
4. **Unified Management**: Single component responsible for node feature reporting
5. **Better Integration**: Leverages kubelet's existing node status and labeling mechanisms

### Goals

1. **Integrate NFD functionality into kubelet** as a native plugin system
2. **Maintain compatibility** with existing NFD source plugins
3. **Improve performance** by eliminating API server round-trips
4. **Simplify deployment** by removing separate NFD components
5. **Preserve extensibility** through plugin architecture

### Non-Goals

1. **Immediate deprecation** of standalone NFD (gradual migration)
2. **Breaking changes** to existing NFD source plugins
3. **Modification** of NodeFeatureGroup logic (belongs in scheduler)
4. **Changes** to kubelet's core node status reporting API

## Proposal

### User Stories

#### As a cluster administrator
- I want hardware feature discovery to work out-of-the-box without additional deployments
- I want better performance for node labeling operations
- I want simplified cluster management with fewer components to deploy

#### As a Kubernetes user
- I want consistent hardware feature availability across all clusters
- I want faster pod scheduling based on hardware features
- I want reliable feature discovery without dependency on external components

#### As a platform developer
- I want to extend hardware discovery without modifying kubelet core
- I want plugin-based architecture for vendor-specific features
- I want integration with existing kubelet plugin systems

### Implementation Details

#### Core Architecture

The native feature discovery will be implemented as a kubelet plugin system with the following components:

1. **Feature Discovery Manager**: Core component managing discovery lifecycle
2. **Plugin Interface**: Standardized interface for feature sources
3. **Source Plugins**: Migrated NFD source plugins (CPU, memory, network, etc.)
4. **Label Manager**: Integration with kubelet's existing node labeling

#### Plugin Interface

```go
// FeatureDiscoveryPlugin defines the interface for feature discovery plugins
type FeatureDiscoveryPlugin interface {
    // Name returns the plugin name
    Name() string
    
    // Discover performs feature discovery
    Discover() (*FeatureDiscoveryResult, error)
    
    // WatchFeatures returns a channel for feature change notifications
    WatchFeatures() (<-chan *FeatureDiscoveryResult, error)
    
    // GetConfig returns plugin configuration
    GetConfig() Config
    
    // SetConfig updates plugin configuration
    SetConfig(Config) error
}

// FeatureDiscoveryResult contains discovered features
type FeatureDiscoveryResult struct {
    Labels      map[string]string            `json:"labels,omitempty"`
    Annotations map[string]string            `json:"annotations,omitempty"`
    Resources   map[string]int64             `json:"resources,omitempty"`
    Features    map[string]interface{}       `json:"features,omitempty"`
    Timestamp   metav1.Time                  `json:"timestamp"`
}
```

#### Integration Points

1. **Node Status Updates**: Integrate with kubelet's existing node status reporting
2. **Plugin Registry**: Leverage kubelet's plugin management system
3. **Configuration**: Use kubelet's configuration mechanisms
4. **Metrics**: Integrate with kubelet's metrics collection

### API Changes

#### New Kubelet Configuration

```yaml
# kubelet configuration
featureDiscovery:
  enabled: true
  interval: "60s"
  plugins:
    - name: "cpu"
      enabled: true
      config:
        cpuid:
          enabled: true
        pstate:
          enabled: true
    - name: "memory"
      enabled: true
      config:
        numa:
          enabled: true
    - name: "network"
      enabled: true
      config:
        interfaces:
          enabled: true
```

#### New Metrics

```go
// New kubelet metrics for feature discovery
var (
    featureDiscoveryDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "kubelet_feature_discovery_duration_seconds",
            Help: "Duration of feature discovery operations",
        },
        []string{"plugin", "node"},
    )
    
    featureDiscoveryErrors = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "kubelet_feature_discovery_errors_total",
            Help: "Total number of feature discovery errors",
        },
        []string{"plugin", "node", "error_type"},
    )
)
```

### Configuration

#### Feature Gates

- `KubeletFeatureDiscovery`: Enable native feature discovery
- `KubeletFeatureDiscoveryAnnotations`: Enable annotation publishing
- `KubeletFeatureDiscoveryResources`: Enable extended resource publishing

#### Command Line Flags

```bash
--feature-discovery-enabled=true
--feature-discovery-interval=60s
--feature-discovery-config-file=/etc/kubernetes/feature-discovery.yaml
```

## Design Details

### Plugin Architecture

The plugin system will follow kubelet's existing plugin patterns:

1. **Plugin Discovery**: Scan plugin directories for available sources
2. **Plugin Loading**: Load and initialize plugins at kubelet startup
3. **Plugin Lifecycle**: Manage plugin start/stop/restart
4. **Plugin Communication**: Use kubelet's plugin communication mechanisms

### Feature Discovery Flow

```mermaid
graph TD
    A[Kubelet Start] --> B[Load Feature Discovery Plugins]
    B --> C[Initialize Plugin Manager]
    C --> D[Start Discovery Loop]
    D --> E[Run Plugin Discovery]
    E --> F[Collect Features]
    F --> G[Update Node Labels]
    G --> H[Wait for Next Interval]
    H --> D
    
    I[Plugin Change Event] --> J[Trigger Immediate Discovery]
    J --> E
```

### Migration Strategy

#### Phase 1: Core Integration (Alpha)
- Implement basic plugin interface
- Migrate core NFD source plugins (CPU, memory)
- Add feature gates for gradual rollout
- Maintain backward compatibility

#### Phase 2: Full Feature Set (Beta)
- Migrate all NFD source plugins
- Add annotation and resource support
- Implement plugin configuration
- Add comprehensive metrics

#### Phase 3: Production Ready (GA)
- Optimize performance
- Add comprehensive testing
- Deprecate standalone NFD
- Update documentation

#### Phase 4: Cleanup
- Remove deprecated NFD components
- Clean up migration code
- Finalize API

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Increased kubelet complexity | Medium | Implement as optional plugin system with feature gates |
| Plugin compatibility issues | Medium | Maintain NFD source plugin interfaces |
| Performance impact | Low | Use efficient discovery intervals and caching |
| Migration complexity | High | Gradual migration with parallel operation |
| Breaking changes | High | Maintain backward compatibility throughout migration |

## Alternatives

### Alternative 1: Enhanced NFD Integration
- Keep NFD as separate component but improve integration
- **Pros**: Lower risk, easier migration
- **Cons**: Still requires separate deployment, performance overhead remains

### Alternative 2: Scheduler-Based Discovery
- Move feature discovery to scheduler
- **Pros**: Centralized discovery
- **Cons**: Single point of failure, doesn't solve deployment complexity

### Alternative 3: CRD-Based Approach
- Enhance existing NodeFeature CRD approach
- **Pros**: Maintains current architecture
- **Cons**: Doesn't address performance or complexity issues

## Graduation Criteria

### Alpha
- [ ] Basic plugin interface implemented
- [ ] Core source plugins migrated (CPU, memory)
- [ ] Feature gates working
- [ ] Basic metrics available
- [ ] Unit tests passing

### Beta
- [ ] All NFD source plugins migrated
- [ ] Annotation and resource support
- [ ] Plugin configuration system
- [ ] Comprehensive metrics
- [ ] Integration tests passing
- [ ] Documentation updated

### GA
- [ ] Performance benchmarks meet targets
- [ ] Production deployments successful
- [ ] Migration tools available
- [ ] Standalone NFD deprecated
- [ ] Community adoption demonstrated

## Implementation History

- **2025-09-23**: Initial KEP draft
- **v1.35**: Alpha implementation
- **v1.36**: Beta implementation  
- **v1.37**: GA implementation

## References

- [Node Feature Discovery Repository](https://github.com/kubernetes-sigs/node-feature-discovery)
- [Kubelet Plugin Architecture](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
- [KEP-3573: Device Plugin](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/3573-device-plugin)
- [KEP-4381: DRA Structured Parameters](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/4381-dra-structured-parameters)
