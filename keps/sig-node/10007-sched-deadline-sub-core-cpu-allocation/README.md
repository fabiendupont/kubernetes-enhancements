# KEP-10007: SCHED_DEADLINE Support for Sub-Core Guaranteed CPU Resources

<!-- toc -->
- [Release Signoff Checklist](#release-signoff-checklist)
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories](#user-stories)
    - [Story 1: Real-Time Workload with Sub-Core Requirements](#story-1-real-time-workload-with-sub-core-requirements)
    - [Story 2: Latency-Sensitive Microservices](#story-2-latency-sensitive-microservices)
    - [Story 3: Mixed Workload Environment](#story-3-mixed-workload-environment)
  - [Notes/Constraints/Caveats](#notesconstraintscaveats)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [SCHED_DEADLINE Parameter Translation](#sched_deadline-parameter-translation)
  - [CPU Manager Enhancement](#cpu-manager-enhancement)
  - [Scheduler Integration](#scheduler-integration)
  - [Node Requirements and Detection](#node-requirements-and-detection)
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

This KEP proposes adding SCHED_DEADLINE support to Kubernetes for sub-core guaranteed CPU resources (< 1 CPU core). Building on KEP-10005 (Enhanced CPU Manager) and KEP-10006 (Topology-Aware CPU Placement), this enhancement completes the CPU allocation story by providing deterministic CPU scheduling for fractional CPU requests.

SCHED_DEADLINE enables precise CPU time allocation through runtime, period, and deadline parameters, ensuring guaranteed CPU budget per pod. This addresses the current limitation where sub-core CPU requests rely on CFS scheduling, which can lead to variable CPU availability and unpredictable performance for latency-sensitive workloads.

The implementation extends the CPU Manager with SCHED_DEADLINE policy support and integrates with the scheduler for cluster-wide resource management, requiring Real-Time (RT) kernel support on target nodes.

## Motivation

### Current Limitations

Kubernetes currently handles CPU allocation through two distinct mechanisms:

1. **Integer CPU cores (≥1)**: Handled by CPU Manager static policy with exclusive CPU allocation (cpuset + isolcpu)
2. **Sub-core CPU requests (<1)**: Handled by CFS scheduling with CPU shares and quotas

This creates a performance gap where workloads requiring deterministic CPU guarantees for sub-core resources cannot achieve the same level of isolation and predictability as integer core allocations.

### Problems This Solves

1. **Variable CPU Performance**: CFS scheduling can lead to inconsistent CPU availability under high system load
2. **Latency Sensitivity**: Real-time workloads with sub-core requirements lack deterministic scheduling guarantees
3. **Resource Fragmentation**: Inefficient CPU time allocation for fractional requests
4. **Incomplete CPU Allocation Story**: Gap between integer core exclusivity and sub-core CFS scheduling

### Goals

1. **Deterministic Sub-Core CPU Allocation**: Provide SCHED_DEADLINE scheduling for fractional CPU requests
2. **Real-Time Kernel Integration**: Support RT kernel environments with automatic detection
3. **Seamless Integration**: Extend existing CPU Manager and scheduler without breaking changes
4. **Performance Predictability**: Ensure guaranteed CPU budget allocation per pod
5. **Backward Compatibility**: Maintain existing behavior for non-SCHED_DEADLINE workloads

### Non-Goals

1. **Replacing CFS**: SCHED_DEADLINE is opt-in, CFS remains the default for sub-core requests
2. **Cross-Cluster Scheduling**: Focus on node-local CPU allocation decisions
3. **Dynamic Parameter Adjustment**: Runtime, period, and deadline are set at pod creation time
4. **Non-RT Kernel Support**: SCHED_DEADLINE requires RT kernel capabilities

## Proposal

### User Stories

#### Story 1: Real-Time Workload with Sub-Core Requirements

As a developer of real-time control systems, I want to run my latency-critical application with 0.3 CPU cores and receive guaranteed CPU time allocation every scheduling period, ensuring deterministic response times for safety-critical operations.

#### Story 2: Latency-Sensitive Microservices

As a platform engineer, I want my microservices with sub-core CPU requirements to have predictable performance characteristics, avoiding the variability introduced by CFS scheduling under high cluster load.

#### Story 3: Mixed Workload Environment

As a cluster administrator, I want to run both integer core workloads (with exclusive CPU allocation) and sub-core workloads (with SCHED_DEADLINE) on the same cluster, with automatic node selection based on kernel capabilities.

### Notes/Constraints/Caveats

- **RT Kernel Requirement**: SCHED_DEADLINE requires Real-Time kernel support (PREEMPT_RT patches or RT kernel)
- **Node Selection**: Pods requesting SCHED_DEADLINE must be scheduled on RT kernel nodes
- **Resource Accounting**: Total runtime across all SCHED_DEADLINE pods cannot exceed available CPU time
- **Container Runtime Support**: Requires CRI support for SCHED_DEADLINE parameter configuration

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| RT kernel compatibility issues | Comprehensive testing matrix, graceful degradation to CFS |
| Performance overhead from SCHED_DEADLINE | Optional feature gate, performance benchmarking |
| Complex resource accounting | Clear documentation, monitoring metrics |
| Breaking existing workloads | Opt-in behavior, backward compatibility maintained |

## Design Details

### SCHED_DEADLINE Parameter Translation

CPU requests are translated to SCHED_DEADLINE parameters:

```go
type SCHEDDeadlineParams struct {
    Runtime  time.Duration // Guaranteed CPU time per period
    Period   time.Duration // Scheduling period (default: 100ms)
    Deadline time.Duration // When runtime must complete (default: = Runtime)
}

func translateCPURequestToSCHEDDeadline(cpuRequest string, period time.Duration) SCHEDDeadlineParams {
    milliCPU := parseMilliCPU(cpuRequest)
    runtime := (milliCPU * period.Milliseconds()) / 1000
    
    return SCHEDDeadlineParams{
        Runtime:  time.Duration(runtime) * time.Millisecond,
        Period:   period,
        Deadline: time.Duration(runtime) * time.Millisecond, // deadline = runtime
    }
}
```

**Example Translation:**
- CPU Request: `0.5` cores
- Period: `100ms`
- Runtime: `50ms`
- Deadline: `50ms`

### CPU Manager Enhancement

Extend the enhanced CPU Manager (KEP-10005) with SCHED_DEADLINE policy:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cpuManagerPolicy: "enhanced-static"
cpuManagerPolicyOptions:
  enableSCHEDDeadline: true
  schedDeadlinePeriod: "100ms"  # Default period
  rtKernelRequired: true         # Require RT kernel for SCHED_DEADLINE
```

**Policy Logic:**
1. **Integer cores (≥1)**: Use existing exclusive CPU allocation (cpuset + isolcpu)
2. **Sub-core requests (<1) with SCHED_DEADLINE**: Configure SCHED_DEADLINE parameters
3. **Sub-core requests (<1) without SCHED_DEADLINE**: Use CFS scheduling (existing behavior)

### Scheduler Integration

The scheduler handles SCHED_DEADLINE resource accounting:

```go
type NodeResources struct {
    // Existing fields
    MilliCPU int64
    
    // New SCHED_DEADLINE fields
    SCHEDDeadlineCapacity int64  // Total available runtime per period
    SCHEDDeadlineAllocated int64 // Currently allocated runtime per period
}
```

**Scheduling Logic:**
1. **Node Selection**: Only schedule SCHED_DEADLINE pods on RT kernel nodes
2. **Resource Accounting**: Track SCHED_DEADLINE capacity vs allocation
3. **Admission Control**: Ensure total runtime doesn't exceed available capacity

### Node Requirements and Detection

**RT Kernel Detection:**
```bash
# Check for RT kernel support
cat /proc/sys/kernel/realtime
# Returns: 1 (RT kernel) or 0 (standard kernel)

# Check SCHED_DEADLINE availability
ls /proc/sys/kernel/sched_rt_runtime_us
# File exists if SCHED_DEADLINE is supported
```

**Node Labels:**
```yaml
metadata:
  labels:
    node.kubernetes.io/kernel: "rt"
    node.kubernetes.io/sched-deadline: "supported"
```

### API Extensions

**Pod Spec Extensions:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rt-workload
spec:
  containers:
  - name: app
    image: my-app
    resources:
      requests:
        cpu: "0.5"  # Sub-core request
    # New: SCHED_DEADLINE configuration
    cpuScheduling:
      policy: "SCHED_DEADLINE"
      period: "100ms"      # Optional: override default
      deadline: "50ms"    # Optional: override runtime
      priority: 50        # SCHED_DEADLINE priority
```

**API Types:**
```go
type CPUScheduling struct {
    Policy   string        `json:"policy,omitempty"`   // "SCHED_DEADLINE" or "CFS"
    Period   *time.Duration `json:"period,omitempty"`  // Scheduling period
    Deadline *time.Duration `json:"deadline,omitempty"` // Deadline (default: = runtime)
    Priority *int          `json:"priority,omitempty"`  // SCHED_DEADLINE priority
}

type Container struct {
    // Existing fields
    Name     string
    Image    string
    Resources ResourceRequirements
    
    // New optional field
    CPUScheduling *CPUScheduling `json:"cpuScheduling,omitempty"`
}
```

### Test Plan

#### Prerequisite testing updates

- RT kernel testing infrastructure setup
- SCHED_DEADLINE parameter validation tests
- CPU Manager policy integration tests

#### Unit tests

- CPU request to SCHED_DEADLINE parameter translation
- RT kernel detection and validation
- SCHED_DEADLINE capacity accounting
- Scheduler node selection logic

#### Integration tests

- CPU Manager SCHED_DEADLINE policy integration
- Scheduler SCHED_DEADLINE resource accounting
- Cross-component communication and validation

#### e2e tests

- End-to-end SCHED_DEADLINE pod scheduling and execution
- RT kernel node selection and scheduling
- Performance validation under load
- Graceful degradation to CFS on non-RT kernels

### Graduation Criteria

#### Alpha

- Feature implemented behind SCHEDDeadlineCPUAllocation feature gate
- Basic SCHED_DEADLINE parameter translation and CPU Manager integration
- Scheduler integration for RT kernel node selection
- Initial e2e tests completed and enabled

#### Beta

- Comprehensive testing across multiple RT kernel versions
- Performance benchmarking and optimization
- Documentation and user guides completed
- Monitoring and observability metrics implemented
- Feedback collection from early adopters

#### GA

- Production readiness review completed
- Multiple real-world deployments validated
- All known issues and gaps resolved
- Conformance tests implemented
- Feature gate graduated to stable

### Upgrade / Downgrade Strategy

**Upgrade:**
- Feature gate enables SCHED_DEADLINE support
- Existing workloads continue using CFS scheduling
- New SCHED_DEADLINE workloads can be scheduled on RT kernel nodes

**Downgrade:**
- Feature gate disables SCHED_DEADLINE support
- SCHED_DEADLINE pods fall back to CFS scheduling
- No impact on existing CFS workloads

### Version Skew Strategy

**Control Plane and Node Coordination:**
- Scheduler must understand SCHED_DEADLINE resource requirements
- Kubelet must support SCHED_DEADLINE parameter configuration
- Graceful degradation when components don't support SCHED_DEADLINE

**Node Requirements:**
- RT kernel required for SCHED_DEADLINE support
- Automatic detection and node labeling
- Fallback to CFS scheduling on non-RT kernels

## Production Readiness Review Questionnaire

### Feature Enablement and Rollback

#### How can this feature be enabled / disabled in a live cluster?

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: SCHEDDeadlineCPUAllocation
  - Components depending on the feature gate: kubelet, kube-scheduler

#### Does enabling the feature change any default behavior?

No, SCHED_DEADLINE is opt-in through pod spec configuration. Existing workloads continue using CFS scheduling by default.

#### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes, disabling the feature gate causes SCHED_DEADLINE pods to fall back to CFS scheduling. No impact on existing CFS workloads.

#### What happens if we reenable the feature if it was previously rolled back?

SCHED_DEADLINE pods resume using SCHED_DEADLINE scheduling. No data loss or state corruption.

#### Are there any tests for feature enablement/disablement?

Yes, unit tests verify feature gate behavior and fallback mechanisms.

### Rollout, Upgrade and Rollback Planning

#### How can a rollout or rollback fail? Can it impact already running workloads?

Rollout failures could occur if:
- RT kernel nodes are not properly labeled
- SCHED_DEADLINE capacity accounting is incorrect
- Container runtime doesn't support SCHED_DEADLINE parameters

Mitigation: Comprehensive testing, gradual rollout, monitoring metrics.

#### What specific metrics should inform a rollback?

- SCHED_DEADLINE allocation failure rate
- Runtime vs deadline compliance ratio
- Pod scheduling latency increase
- Node resource utilization anomalies

#### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Comprehensive testing planned including:
- Feature gate enable/disable cycles
- RT kernel node addition/removal
- SCHED_DEADLINE pod lifecycle management

#### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No deprecations or removals. This is an additive feature.

### Monitoring Requirements

#### How can an operator determine if the feature is in use by workloads?

- [x] Metrics
  - Metric name: cpu_manager_sched_deadline_allocation_requests_total
  - Components exposing the metric: kubelet

#### How can someone using this feature know that it is working for their instance?

- [x] API .status
  - Condition name: SCHEDDeadlineConfigured
  - Other field: Container status includes SCHED_DEADLINE parameters

#### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

- 99% of SCHED_DEADLINE pods receive their guaranteed runtime within deadline
- <5% increase in pod scheduling latency for SCHED_DEADLINE requests
- <1% SCHED_DEADLINE allocation failures under normal conditions

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [x] Metrics
  - Metric name: cpu_manager_sched_deadline_runtime_compliance_ratio
  - Aggregation method: Average over 5-minute windows
  - Components exposing the metric: kubelet

#### Are there any missing metrics that would be useful to have to improve observability of this feature?

Additional metrics for comprehensive observability:
- SCHED_DEADLINE parameter distribution (runtime, period, deadline)
- RT kernel node capacity utilization
- SCHED_DEADLINE vs CFS performance comparison

### Dependencies

#### Does this feature depend on any specific services running in the cluster?

- [RT Kernel]
  - Usage description: Required for SCHED_DEADLINE support
  - Impact of its outage on the feature: SCHED_DEADLINE pods fall back to CFS scheduling
  - Impact of its degraded performance or high-error rates on the feature: Reduced deterministic scheduling guarantees

### Scalability

#### Will enabling / using this feature result in any new API calls?

No new API calls. Extends existing pod scheduling and resource management APIs.

#### Will enabling / using this feature result in introducing new API types?

Yes, extends Container spec with CPUScheduling field. Estimated impact:
- API type: Container
- Estimated increase in size: ~100 bytes per container with SCHED_DEADLINE configuration
- Estimated amount of new objects: Only containers explicitly requesting SCHED_DEADLINE

#### Will enabling / using this feature result in any new calls to the cloud provider?

No cloud provider API calls required.

#### Will enabling / using this feature result in increasing size or count of the existing API objects?

Minimal increase in pod spec size for SCHED_DEADLINE containers only.

#### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

Potential minor increase in pod scheduling latency due to RT kernel node selection and SCHED_DEADLINE capacity accounting.

#### Will enabling / using this feature result in non-negligible increase of resource usage (CPU, RAM, disk, IO, ...) in any components?

Minimal increase in kubelet memory usage for SCHED_DEADLINE parameter tracking and scheduler CPU usage for RT kernel node selection.

#### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

No additional resource exhaustion risks beyond existing CPU allocation mechanisms.

### Troubleshooting

#### How does this feature react if the API server and/or etcd is unavailable?

SCHED_DEADLINE configuration is set at pod creation time. Once configured, pods continue running with SCHED_DEADLINE scheduling regardless of API server availability.

#### What are other known failure modes?

- [RT Kernel Not Available]
  - Detection: Node labels missing `node.kubernetes.io/kernel: rt`
  - Mitigations: Schedule SCHED_DEADLINE pods on RT kernel nodes only
  - Diagnostics: Check node kernel version and SCHED_DEADLINE support
  - Testing: Comprehensive RT kernel compatibility testing

- [SCHED_DEADLINE Capacity Exceeded]
  - Detection: cpu_manager_sched_deadline_allocation_errors_total metric
  - Mitigations: Reduce SCHED_DEADLINE pod density or increase RT kernel node capacity
  - Diagnostics: Monitor SCHED_DEADLINE capacity utilization metrics
  - Testing: Load testing with maximum SCHED_DEADLINE allocation

#### What steps should be taken if SLOs are not being met to determine the problem?

1. Check RT kernel node availability and labeling
2. Monitor SCHED_DEADLINE capacity utilization
3. Verify container runtime SCHED_DEADLINE support
4. Analyze runtime vs deadline compliance metrics
5. Review pod scheduling latency and allocation success rates

## Implementation History

- 2025-01-08: Initial KEP creation and design proposal

## Drawbacks

1. **RT Kernel Requirement**: Requires specialized kernel configuration, limiting deployment flexibility
2. **Complexity**: Adds another CPU scheduling mechanism alongside existing CFS and exclusive allocation
3. **Resource Accounting**: More complex capacity management across different scheduling policies
4. **Testing Overhead**: Requires RT kernel testing infrastructure and validation

## Alternatives

### Alternative 1: Enhanced CFS with CPU Isolation

Improve CFS scheduling with better CPU isolation mechanisms instead of SCHED_DEADLINE.

**Rejected because:** SCHED_DEADLINE provides deterministic guarantees that CFS cannot match, regardless of isolation improvements.

### Alternative 2: DRA-Based Implementation

Implement SCHED_DEADLINE as a Dynamic Resource Allocation (DRA) resource class.

**Rejected because:** CPU is a core Kubernetes resource that shouldn't require external drivers. DRA is designed for vendor-specific resources like GPUs and specialized accelerators.

### Alternative 3: Custom Scheduler Plugin

Implement SCHED_DEADLINE as a custom scheduler plugin rather than core Kubernetes functionality.

**Rejected because:** CPU allocation is fundamental to Kubernetes and should be part of the core CPU Manager and scheduler, not an external plugin.

## Infrastructure Needed

### Hardware Requirements

- RT kernel testing infrastructure
- Multiple RT kernel versions for compatibility testing
- Performance benchmarking hardware

### Software Requirements

- RT kernel installation and configuration tools
- SCHED_DEADLINE parameter validation tools
- Performance monitoring and analysis tools

### Documentation

- RT kernel setup and configuration guide
- SCHED_DEADLINE parameter tuning documentation
- Performance optimization best practices
- Troubleshooting guide for common issues
