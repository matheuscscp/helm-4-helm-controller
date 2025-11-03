# Comprehensive Analysis: Helm 4 Support Implementation for Flux helm-controller

**Date:** November 1, 2025
**Author:** AI Analysis System
**Version:** 1.0

---

## ⚠️ CRITICAL WARNING: THIS REPORT CONTAINS MAJOR ERRORS

**Date Updated:** November 3, 2025
**Status:** SUPERSEDED BY CORRECTIONS DOCUMENT

This analysis contains **fundamental errors** that invalidate key findings. The most critical mistake was confusing **optional linting validation** with **enforced runtime validation**.

### Major Errors Identified

1. **Chart API v3 Support**: This report incorrectly claims v3 charts are production-ready. **ACTUAL**: Helm 4 actions explicitly reject v3 charts at runtime.
2. **SemVer Validation**: This report claims v3 uses strict SemVer validation. **ACTUAL**: Both v2 and v3 use lenient validation at runtime.
3. **API Version Enforcement**: This report claims v3 rejects v1/v2 apiVersions. **ACTUAL**: Only linting rejects them; runtime uses apiVersion for routing only.
4. **Metadata Validation**: This report claims v3 has stricter validation. **ACTUAL**: v2 and v3 have identical runtime validation.

### Required Action

**READ THE CORRECTIONS DOCUMENT FIRST**: `CRITICAL-CORRECTIONS-helm4-analysis.md`

The corrections document provides:
- Detailed explanation of each error
- Corrected analysis with code evidence
- Revised recommendations and timeline
- Simpler migration path (3-4 months vs 6-9 months originally estimated)

**DO NOT** use this report for planning or decision-making without reading the corrections.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Helm 4 Architecture Overview](#helm-4-architecture-overview)
3. [Chart API v2 vs v3: Complete Behavioral Analysis](#chart-api-v2-vs-v3-complete-behavioral-analysis)
4. [Helm 4 Action Layer Changes](#helm-4-action-layer-changes)
5. [Flux Component Analysis](#flux-component-analysis)
6. [Critical Integration Points](#critical-integration-points)
7. [Missing Opt-In/Opt-Out Mechanisms](#missing-opt-inopt-out-mechanisms)
8. [Implementation Roadmap](#implementation-roadmap)
9. [Risk Assessment](#risk-assessment)
10. [Recommendations](#recommendations)

---

## Executive Summary

### Current State

- **helm-controller**: Uses Helm v3.19.0
- **source-controller**: Uses Helm v3.19.0
- **pkg/chartutil**: Uses Helm v3.19.0
- **Chart API Support**: Currently v2 (Helm 3) only

### Helm 4 Key Changes

Helm 4 introduces **27 major behavioral changes** across:
- Chart API versioning (v2 → v3)
- Action layer refactoring (DryRunStrategy, ServerSideApply)
- Release management (ApplyMethod tracking)
- Values and dependency processing

### Critical Finding

**Helm 4 maintains backward compatibility at the API level** through:
- Dual chart loaders (v2 and v3 support)
- Accessor pattern for version abstraction
- However, **Chart API v3 is v3-only** and will NOT accept v1 or v2 charts

### Impact on Flux

- **Breaking**: Chart API v3 charts require Helm 4 behaviors
- **Compatible**: Chart API v2 charts can work with both Helm 3 and Helm 4
- **Required**: Opt-in mechanism to enable Helm 4 behaviors for v2 charts

---

## Helm 4 Architecture Overview

### Package Structure

Helm 4 reorganizes chart handling:

```
helm.sh/helm/v4/
├── pkg/chart/               # Public chart interfaces
│   ├── common.go            # Accessor pattern (v2Accessor, v3Accessor)
│   ├── v2/                  # Chart API v2 implementation
│   │   ├── chart.go
│   │   ├── metadata.go
│   │   └── loader/
│   └── loader/              # Version-agnostic loader
│       └── load.go          # Routes to v2 or v3 loader
├── internal/chart/v3/       # Chart API v3 implementation (internal!)
│   ├── chart.go
│   ├── metadata.go
│   └── loader/
└── pkg/action/              # Action layer (install, upgrade, etc.)
```

### Key Design Patterns

#### 1. Accessor Pattern

**File:** `helm.sh/helm/v4/pkg/chart/common.go`

```go
type Charter interface {
    // Common interface for all chart versions
}

type Accessor interface {
    Name() string
    IsRoot() bool
    MetadataAsMap() map[string]interface{}
    Files() []*common.File
    Templates() []*common.File
    // ... other methods
}

// Factory creates version-specific accessor
func NewDefaultAccessor(chrt Charter) (Accessor, error) {
    switch v := chrt.(type) {
    case v2chart.Chart:
        return &v2Accessor{&v}, nil
    case *v2chart.Chart:
        return &v2Accessor{v}, nil
    case v3chart.Chart:
        return &v3Accessor{&v}, nil
    case *v3chart.Chart:
        return &v3Accessor{v}, nil
    default:
        return nil, errors.New("unsupported chart type")
    }
}
```

#### 2. Version-Routing Loader

**File:** `helm.sh/helm/v4/pkg/chart/loader/load.go`

```go
func LoadDir(dir string) (chart.Charter, error) {
    // Read Chart.yaml
    data, err := os.ReadFile(filepath.Join(dir, "Chart.yaml"))

    // Parse apiVersion
    c := new(chartBase)
    yaml.Unmarshal(data, c)

    // Route to appropriate loader
    switch c.APIVersion {
    case c2.APIVersionV1, c2.APIVersionV2, "":
        return c2load.Load(dir)  // v2 loader
    case c3.APIVersionV3:
        return c3load.Load(dir)  // v3 loader
    default:
        return nil, errors.New("unsupported chart version")
    }
}
```

---

## Chart API v2 vs v3: Complete Behavioral Analysis

### 1. API Version Enforcement

| Aspect | Chart API v2 | Chart API v3 | Breaking |
|--------|-------------|--------------|----------|
| **Supported Versions** | v1, v2 | v3 only | ✅ YES |
| **Default Version** | v1 if empty | v3 if empty | ✅ YES |
| **Validation** | Accepts v1 or v2 | Rejects v1 and v2 | ✅ YES |

**File:** `helm-4/internal/chart/v3/lint/rules/chartfile.go:126-136`

```go
// v3 validation
func validateChartAPIVersion(cf *chart.Metadata) error {
    if cf.APIVersion == "" {
        return errors.New("apiVersion is required. The value must be \"v3\"")
    }
    if cf.APIVersion != chart.APIVersionV3 {
        return fmt.Errorf("apiVersion '%s' is not valid. The value must be \"v3\"", cf.APIVersion)
    }
    return nil
}
```

**Impact:** Chart API v3 will REJECT all v1 and v2 charts. No backward compatibility.

### 2. SemVer Validation Strictness

| Aspect | Chart API v2 | Chart API v3 | Breaking |
|--------|-------------|--------------|----------|
| **Parsing** | `semver.NewVersion()` (lenient) | `semver.StrictNewVersion()` | ✅ YES |
| **Accepts** | `1.0`, `v1.0.0`, `1.0.0-alpha` | `1.0.0` only (strict SemVer 2) | ✅ YES |

**File:** `helm-4/internal/chart/v3/lint/rules/chartfile.go:150`

```go
// v3 uses strict validation by default
version, err := semver.StrictNewVersion(cf.Version)
```

**Impact:** Charts with loose version strings will fail v3 validation.

### 3. Requirements.yaml Deprecation

| Aspect | Chart API v2 | Chart API v3 | Breaking |
|--------|-------------|--------------|----------|
| **requirements.yaml** | Supported (with warnings) | Removed | ✅ YES |
| **Chart.lock** | Optional | Required | ⚠️ MIGRATION |
| **Dependency Location** | Chart.yaml or requirements.yaml | Chart.yaml only | ✅ YES |

**File:** `helm-4/pkg/chart/v2/loader/load.go:116-145`

```go
// v2 supports deprecated format
if apiVersion == chart.APIVersionV1 {
    // Load requirements.yaml
    if req := loadFile("requirements.yaml"); req != nil {
        c.Metadata.Dependencies = parseDependencies(req)
    }
    if lock := loadFile("requirements.lock"); lock != nil {
        c.Lock = parseLock(lock)
    }
}
```

**v3:** Completely removes this code path.

**Impact:** Charts using requirements.yaml cannot be loaded as v3.

### 4. Subchart Loading Order

| Aspect | Chart API v2 | Chart API v3 | Breaking |
|--------|-------------|--------------|----------|
| **Order** | Non-deterministic (map iteration) | Deterministic (tracked keys) | ⚠️ BEHAVIOR |

**File:** `helm-4/internal/chart/v3/loader/load.go:128-134`

```go
// v3 tracks subchart keys for deterministic ordering
var subChartsKeys []string
for _, n := range files {
    cname := strings.TrimPrefix(n.Name, "charts/")
    if slices.Index(subChartsKeys, cname) == -1 {
        subChartsKeys = append(subChartsKeys, cname)
    }
}
```

**Impact:** Subchart processing order may change, affecting template rendering if order-dependent logic exists.

### 5. Chart Creation Defaults

| Aspect | Chart API v2 | Chart API v3 |
|--------|-------------|--------------|
| **helm create** | Creates v2 charts | Creates v3 charts |
| **Default apiVersion** | `apiVersion: v2` | `apiVersion: v3` |

**File:** `helm-4/internal/chart/v3/util/create.go:81`

```go
const defaultChartfile = `apiVersion: v3
name: %s
description: A Helm chart for Kubernetes
```

**Impact:** New charts will be v3 by default; users must explicitly create v2 charts for compatibility.

### 6. Template Linting API Changes

| Aspect | Chart API v2 | Chart API v3 | Breaking |
|--------|-------------|--------------|----------|
| **API Pattern** | Functional options | Wrapper functions | ✅ YES |

**v2 Signature:**
```go
func Templates(linter *support.Linter, namespace string, values map[string]any,
               options ...TemplateLinterOption)

type TemplateLinterOption func(*templateLinter)
func TemplateLinterKubeVersion(kubeVersion *common.KubeVersion) TemplateLinterOption
```

**v3 Signature:**
```go
func Templates(linter *support.Linter, values map[string]interface{},
               namespace string, _ bool)
func TemplatesWithKubeVersion(linter *support.Linter, values map[string]interface{},
               namespace string, kubeVersion *common.KubeVersion)
func TemplatesWithSkipSchemaValidation(linter *support.Linter,
               values map[string]interface{}, namespace string,
               kubeVersion *common.KubeVersion, skipSchemaValidation bool)
```

**Impact:** Code calling linting functions must be refactored for v3.

### 7. SaveChartfile v1 Compatibility

**v2:** Has special handling for v1 chart dependencies.

**File:** `helm-4/pkg/chart/v2/util/chartfile.go:56-71`

```go
func SaveChartfile(filename string, cf *chart.Metadata) error {
    // Special handling for v1
    savedDependencies := cf.Dependencies
    if cf.APIVersion == chart.APIVersionV1 {
        cf.Dependencies = nil  // Don't save to Chart.yaml for v1
    }
    out, err := yaml.Marshal(cf)
    if cf.APIVersion == chart.APIVersionV1 {
        cf.Dependencies = savedDependencies  // Restore
    }
    // ...
}
```

**v3:** Removes this logic entirely.

**Impact:** v1 chart support completely removed.

---

## Helm 4 Action Layer Changes

### 1. DryRunStrategy Refactoring

**Helm 3:**
```go
type Install struct {
    DryRun       bool
    DryRunOption string  // "none", "client", "server"
}
```

**Helm 4:**
```go
type DryRunStrategy string

const (
    DryRunNone   DryRunStrategy = "none"
    DryRunClient DryRunStrategy = "client"
    DryRunServer DryRunStrategy = "server"
)

type Install struct {
    DryRunStrategy DryRunStrategy
}
```

**Helper functions:**
```go
func isDryRun(strategy DryRunStrategy) bool {
    return strategy == DryRunClient || strategy == DryRunServer
}

func interactWithServer(strategy DryRunStrategy) bool {
    return strategy == DryRunNone || strategy == DryRunServer
}
```

**Impact:** Type-safe dry-run handling; clearer semantics.

### 2. Server-Side Apply (SSA) - Install Action

**File:** `helm-4/pkg/action/install.go:86-88`

```go
// ServerSideApply when true (default) will enable changes to be applied
// via Kubernetes server-side apply
ServerSideApply bool
```

**Default:** `true` (enabled by default in Helm 4)

**Helm 3:** No SSA support (client-side apply only)

**Impact:**
- Field management changes from client-side to server-side
- Different conflict resolution behavior
- **helm-controller must configure this explicitly**

### 3. Server-Side Apply - Upgrade Action (Auto Mode)

**File:** `helm-4/pkg/action/upgrade.go:91-95`

```go
// ServerSideApply enables changes to be applied via Kubernetes server-side apply
// Can be the string: "true", "false" or "auto"
// When "auto", server-side usage will be based upon the releases previous usage
ServerSideApply string  // ← STRING type, not bool
```

**Default:** `"auto"`

**Auto Mode Logic:**
```go
func getUpgradeServerSideValue(serverSideOption string, releaseApplyMethod string) (bool, error) {
    switch serverSideOption {
    case "auto":
        return releaseApplyMethod == "ssa", nil
    case "false":
        return false, nil
    case "true":
        return true, nil
    default:
        return false, fmt.Errorf("invalid server-side apply method: %s", serverSideOption)
    }
}
```

**Impact:**
- Seamless transition between CSA and SSA
- Release tracks its `ApplyMethod` (`"csa"` or `"ssa"`)
- **helm-controller needs to handle string vs bool type difference**

### 4. ForceConflicts Flag

**File:** `helm-4/pkg/action/install.go:83-85`

```go
// ForceConflicts causes server-side apply to force conflicts
// ("Overwrite value, become sole manager")
ForceConflicts bool
```

**Helm 3:** No conflict forcing mechanism

**Impact:** Allows overriding conflicting field managers in SSA mode.

### 5. RollbackOnFailure - Install

**File:** `helm-4/pkg/action/install.go:108-109`

```go
// RollbackOnFailure enables rolling back (uninstalling) the release on failure
RollbackOnFailure bool
```

**Behavior:**
```go
if i.RollbackOnFailure {
    i.cfg.Logger().Debug("install failed, uninstalling release")
    uninstall := NewUninstall(i.cfg)
    uninstall.DisableHooks = i.DisableHooks
    uninstall.Run(i.ReleaseName)
}
```

**Helm 3:** No automatic rollback on install failure

**Impact:** Atomic install operations possible.

### 6. RollbackOnFailure - Upgrade

**File:** `helm-4/pkg/action/upgrade.go:104-105`

```go
// RollbackOnFailure enables rolling back the upgraded release on failure
RollbackOnFailure bool
```

**Behavior:**
```go
if u.RollbackOnFailure {
    hist := NewHistory(u.cfg)
    fullHistory, _ := hist.Run(rel.Name)
    // Find last successful release
    // Perform rollback
}
```

**Helm 3:** `Atomic` flag (boolean)

**Impact:** More intelligent rollback with history search.

### 7. CleanupOnFail - Upgrade

**File:** `helm-4/pkg/action/upgrade.go:106-107`

```go
// CleanupOnFail will, if true, cause the upgrade to delete newly-created
// resources on a failed update
CleanupOnFail bool
```

**Behavior:**
```go
if u.CleanupOnFail && len(created) > 0 {
    _, errs := u.cfg.KubeClient.Delete(created, metav1.DeletePropagationBackground)
}
```

**Impact:** Prevents orphaned resources from failed upgrades.

### 8. TakeOwnership Flag

**File:** `helm-4/pkg/action/install.go:129-130`

```go
// TakeOwnership will ignore the check for helm annotations and take
// ownership of the resources
TakeOwnership bool
```

**Behavior:**
```go
if i.TakeOwnership {
    toBeUpdated, err := requireAdoption(toBeCreated)
} else {
    toBeUpdated, err := existingResourceConflict(toBeCreated, ...)
}
```

**Impact:** Enables adopting pre-existing resources without Helm annotations.

### 9. WaitStrategy Type (Replaces Wait Boolean)

**Helm 3:**
```go
type Install struct {
    Wait        bool
    WaitForJobs bool
}
```

**Helm 4:**
```go
type Install struct {
    WaitStrategy kube.WaitStrategy
    WaitForJobs  bool
}
```

**WaitStrategy values:**
- `kube.HookOnlyStrategy`
- `kube.StatusWatcherStrategy`
- (extensible)

**Impact:** More flexible waiting behavior.

### 10. Context-Based Execution

**File:** `helm-4/pkg/action/install.go:248-256`

```go
// Run executes the installation
func (i *Install) Run(chrt ci.Charter, vals map[string]interface{}) (ri.Releaser, error) {
    ctx := context.Background()
    return i.RunWithContext(ctx, chrt, vals)
}

// RunWithContext executes the installation with Context
func (i *Install) RunWithContext(ctx context.Context, ch ci.Charter, vals map[string]interface{}) (ri.Releaser, error) {
    // Runs installation in goroutine
    // Monitors context cancellation
    select {
    case <-ctx.Done():
        return rel, ctx.Err()
    case msg := <-resultChan:
        return msg.r, msg.e
    }
}
```

**Impact:** Enables timeout and cancellation handling.

### 11. Release ApplyMethod Tracking

**File:** `helm-4/pkg/action/action.go:572-577`

```go
func determineReleaseSSApplyMethod(serverSideApply bool) release.ApplyMethod {
    if serverSideApply {
        return release.ApplyMethodServerSideApply
    }
    return release.ApplyMethodClientSideApply
}
```

**Release Structure:**
```go
type Release struct {
    // ... other fields
    ApplyMethod string  // "ssa" or "csa"
}
```

**Impact:** Releases now track which apply method was used, enabling intelligent upgrade decisions.

### 12. Structured Logging (slog)

**Helm 3:**
```go
type Configuration struct {
    Log func(string, ...interface{})  // printf-style
}
```

**Helm 4:**
```go
import "log/slog"

type Configuration struct {
    logging.LogHolder  // Embeds structured logger
}

func (c *Configuration) Logger() *slog.Logger {
    return c.LogHolder.Logger()
}
```

**Usage:**
```go
i.cfg.Logger().Error("install failed", slog.Any("error", err))
i.cfg.Logger().Debug("installing release", "name", releaseName)
```

**Impact:** Better observability, filtering, and structured logging.

### 13. Post-Renderer File Merging

**File:** `helm-4/pkg/action/action.go:147-214`

**New Behavior:**
1. Annotates each document with its source filename
2. Merges all files into single YAML stream
3. Passes to post-renderer
4. Splits stream back to individual files based on annotations

```go
func annotateAndMerge(files map[string]string) (string, error) {
    for fname, content := range files {
        for _, manifest := range manifests {
            manifest.PipeE(kyaml.SetAnnotation(filenameAnnotation, fname))
        }
    }
    return merged, nil
}
```

**Impact:** Post-renderers receive streams instead of separate files.

---

## Flux Component Analysis

### 1. helm-controller

**Current Version:** Helm v3.19.0
**File:** `helm-controller/go.mod:44`

#### Helm Package Usage

| Package | Usage Location | Purpose |
|---------|---------------|---------|
| `helm.sh/helm/v3/pkg/action` | `internal/action/*.go` | Install, Upgrade, Rollback, Uninstall, Test actions |
| `helm.sh/helm/v3/pkg/chart` | `internal/loader/*.go` | Chart metadata, chart structures |
| `helm.sh/helm/v3/pkg/chartutil` | Throughout | Values processing, dependencies |
| `helm.sh/helm/v3/pkg/release` | `internal/reconcile/*.go`, `internal/action/verify.go` | Release objects, status |
| `helm.sh/helm/v3/pkg/storage` | `internal/action/config.go` | Release storage backend |
| `helm.sh/helm/v3/pkg/storage/driver` | `internal/action/config.go` | Secrets, ConfigMaps, Memory drivers |
| `helm.sh/helm/v3/pkg/kube` | `internal/action/crds.go` | Kubernetes resource operations |
| `helm.sh/helm/v3/pkg/postrender` | `internal/postrender/*.go` | Post-renderer interface |
| `helm.sh/helm/v3/pkg/chart/loader` | `internal/loader/artifact_url.go:99` | Chart loading from archives |

#### Key Integration Points

**1. Action Configuration**

**File:** `helm-controller/internal/action/config.go:60-75`

```go
func NewConfigFactory(getter genericclioptions.RESTClientGetter) (*ConfigFactory, error) {
    kubeClient := helmkube.New(getter)

    return &ConfigFactory{
        Getter:     getter,
        KubeClient: kubeClient,
    }, nil
}

func (c *ConfigFactory) Build(log helmaction.DebugLog, obs storage.Observer) *helmaction.Configuration {
    return &helmaction.Configuration{
        RESTClientGetter: c.Getter,
        Releases:         c.NewStorage(c.Driver, obs),
        KubeClient:       c.KubeClient,
        Log:              log,
    }
}
```

**Impact for Helm 4:**
- Replace `DebugLog` with `slog.Handler`
- Handle `logging.LogHolder` embedding

**2. Chart Loading**

**File:** `helm-controller/internal/loader/artifact_url.go:58-100`

```go
func SecureLoadChartFromURL(client *retryablehttp.Client, url, digest string) (*chart.Chart, error) {
    // Download chart archive
    // Verify digest
    c := copyAndVerify(resp.Body, digest)

    // Load using Helm loader
    return loader.LoadArchive(&c)
}
```

**Impact for Helm 4:**
- `loader.LoadArchive()` will automatically route to v2 or v3 loader based on apiVersion
- No changes needed unless forcing v3

**3. Install Action**

**File:** `helm-controller/internal/action/install.go:50-97`

```go
func Install(ctx context.Context, config *helmaction.Configuration,
             obj *v2.HelmRelease, chrt *helmchart.Chart,
             vals helmchartutil.Values) (*helmrelease.Release, error) {

    install := newInstall(config, obj)

    // Apply CRDs first
    if err := applyCRDs(ctx, config, obj.GetInstall().GetCRDs(), chrt, vals); err != nil {
        return nil, err
    }

    return install.RunWithContext(ctx, chrt, vals.AsMap())
}
```

**Current Configuration:**
```go
install.TakeOwnership = obj.GetInstall().TakeOwnership
install.Wait = obj.GetInstall().GetWait()
install.WaitForJobs = obj.GetInstall().GetWaitForJobs()
install.DisableHooks = obj.GetInstall().DisableHooks
install.Replace = obj.GetInstall().Replace
install.SkipCRDs = true
install.Devel = true
```

**Helm 4 Changes Needed:**
- Add `install.ServerSideApply` configuration
- Add `install.ForceConflicts` configuration
- Add `install.RollbackOnFailure` configuration
- Change `install.Wait` to `install.WaitStrategy`
- Update `config.Log` to `config.SetLogger(slog.Handler)`

**4. Upgrade Action**

**File:** `helm-controller/internal/action/upgrade.go:50-94`

```go
func Upgrade(ctx context.Context, config *helmaction.Configuration,
             obj *v2.HelmRelease, chrt *helmchart.Chart,
             vals helmchartutil.Values) (*helmrelease.Release, error) {

    upgrade := newUpgrade(config, obj)

    // Apply CRDs
    if err := applyCRDs(ctx, config, obj.GetUpgrade().GetCRDs(), chrt, vals); err != nil {
        return nil, err
    }

    return upgrade.RunWithContext(ctx, release.ShortenName(obj.GetReleaseName()), chrt, vals.AsMap())
}
```

**Current Configuration:**
```go
upgrade.ResetValues = obj.GetUpgrade().GetResetValues()
upgrade.ReuseValues = !upgrade.ResetValues && len(vals) == 0
upgrade.MaxHistory = obj.GetMaxHistory()
upgrade.TakeOwnership = obj.GetUpgrade().TakeOwnership
upgrade.Wait = obj.GetUpgrade().GetWait()
upgrade.Force = obj.GetUpgrade().Force
upgrade.CleanupOnFail = obj.GetUpgrade().CleanupOnFail
```

**Helm 4 Changes Needed:**
- Add `upgrade.ServerSideApply` (string type: "auto", "true", "false")
- Add `upgrade.ForceConflicts` configuration
- Add `upgrade.RollbackOnFailure` configuration
- Change `upgrade.Wait` to `upgrade.WaitStrategy`

**5. CRD Handling**

**File:** `helm-controller/internal/action/crds.go:68-222`

```go
func applyCRDs(ctx context.Context, cfg *helmaction.Configuration,
               policy v2.CRDsPolicy, chrt *helmchart.Chart,
               vals helmchartutil.Values) error {

    crds := chrt.CRDObjects()  // Get CRDs from chart

    // Process dependencies
    helmchartutil.ProcessDependenciesWithMerge(chrt, vals)

    // Build and apply CRDs
    for _, obj := range crds {
        res, err := cfg.KubeClient.Build(bytes.NewBuffer(obj.File.Data), false)

        switch policy {
        case v2.Create:
            _, err = cfg.KubeClient.Create(res)
        case v2.CreateReplace:
            _, err = cfg.KubeClient.Update(res, ...)
        }
    }

    // Wait for CRDs to be available
    cfg.KubeClient.Wait(totalItems, 60*time.Second)

    // Reset REST mapper cache
    rm.Reset()
}
```

**Helm 4 Changes Needed:**
- Add ServerSideApply option to `Create()` and `Update()` calls
- Handle ForceConflicts for CRD updates

**6. Release Verification**

**File:** `helm-controller/internal/action/verify.go:98-162`

```go
func VerifyReleaseObject(rls *helmrelease.Release, snapshot *v2.Snapshot) error {
    return VerifyRelease(rls, snapshot.ChartMetadata, snapshot.ConfigDigest, snapshot.Digest)
}

func VerifyRelease(rls *helmrelease.Release, chartMeta string,
                    configDigest, digest string) error {
    // Compare chart metadata
    // Compare values digest
    // Compare configuration digest
}
```

**Helm 4 Changes:**
- Need to track and verify `ApplyMethod` in snapshot
- Ensure release compatibility across apply method transitions

#### Configuration API Changes Required

**HelmRelease CRD** (`helm-controller/api/v2beta2/helmrelease_types.go`)

Current spec needs extensions:

```go
type Install struct {
    // ... existing fields

    // NEW: Helm 4 fields
    ServerSideApply  *bool   `json:"serverSideApply,omitempty"`
    ForceConflicts   *bool   `json:"forceConflicts,omitempty"`
    RollbackOnFailure *bool   `json:"rollbackOnFailure,omitempty"`
    WaitStrategy     *string `json:"waitStrategy,omitempty"`  // "hooks", "status", "none"
}

type Upgrade struct {
    // ... existing fields

    // NEW: Helm 4 fields
    ServerSideApply   *string `json:"serverSideApply,omitempty"`  // "auto", "true", "false"
    ForceConflicts    *bool   `json:"forceConflicts,omitempty"`
    RollbackOnFailure *bool   `json:"rollbackOnFailure,omitempty"`
    WaitStrategy      *string `json:"waitStrategy,omitempty"`
}

type Rollback struct {
    // ... existing fields

    // NEW: Helm 4 fields
    ServerSideApply *string `json:"serverSideApply,omitempty"`  // "auto", "true", "false"
    ForceConflicts  *bool   `json:"forceConflicts,omitempty"`
}
```

### 2. source-controller

**Current Version:** Helm v3.19.0
**File:** `source-controller/go.mod:69`

#### Helm Package Usage

| Package | Usage Location | Purpose |
|---------|---------------|---------|
| `helm.sh/helm/v3/pkg/chart` | `internal/helm/chart/*.go` | Chart structures |
| `helm.sh/helm/v3/pkg/chart/loader` | `internal/helm/chart/secureloader/*.go` | Secure chart loading |
| `helm.sh/helm/v3/pkg/chartutil` | `internal/helm/chart/dependency_manager.go` | Dependency management |
| `helm.sh/helm/v3/pkg/repo` | `internal/helm/repository/*.go` | Helm repository client |
| `helm.sh/helm/v3/pkg/getter` | `internal/helm/getter/*.go` | Protocol handlers |
| `helm.sh/helm/v3/pkg/registry` | `internal/helm/registry/*.go` | OCI registry client |

#### Key Integration Points

**1. Secure Chart Loader**

**File:** `source-controller/internal/helm/chart/secureloader/loader.go`

```go
// SecureLoad loads a chart from a path, verifying it does not contain
// unsafe content
func SecureLoad(path string) (*chart.Chart, error) {
    // Wrapper around loader.Load() with security checks
    return loader.Load(path)
}
```

**Impact for Helm 4:**
- `loader.Load()` will automatically detect v2 vs v3
- Security validation may need updates for v3-specific structures

**2. Dependency Manager**

**File:** `source-controller/internal/helm/chart/dependency_manager.go`

```go
import "helm.sh/helm/v3/pkg/chartutil"

func BuildDependencies(chart *chart.Chart, ...) error {
    // Uses chartutil.ProcessDependencies()
    return chartutil.ProcessDependencies(chart, values)
}
```

**Impact for Helm 4:**
- `chartutil.ProcessDependencies()` works with both v2 and v3
- No changes needed unless v3-specific dependency features are used

**3. Chart Repository Client**

**File:** `source-controller/internal/helm/repository/chart_repository.go`

```go
import (
    "helm.sh/helm/v3/pkg/repo"
)

// Uses Helm's repo.ChartRepository for index operations
```

**Impact for Helm 4:**
- Repository format unchanged between v2 and v3 charts
- Can host both v2 and v3 charts in same repository

**4. OCI Chart Repository**

**File:** `source-controller/internal/helm/repository/oci_chart_repository.go`

```go
import "helm.sh/helm/v3/pkg/registry"

// Uses Helm's OCI registry client
```

**Impact for Helm 4:**
- OCI artifact format unchanged
- Can store both v2 and v3 charts

### 3. pkg/chartutil

**Current Version:** Helm v3.19.0
**File:** `pkg/chartutil/go.mod:17`

#### Helm Package Usage

| Package | Usage | File |
|---------|-------|------|
| `helm.sh/helm/v3/pkg/chartutil` | Values type, ReadValues() | values.go:26, 154, 245 |
| `helm.sh/helm/v3/pkg/strvals` | ParseInto(), ParseIntoString() | values.go:27, 267, 270 |

#### Key Integration Points

**1. Values Processing**

**File:** `pkg/chartutil/values.go:148-252`

```go
import (
    "helm.sh/helm/v3/pkg/chartutil"
    "helm.sh/helm/v3/pkg/strvals"
)

func ChartValuesFromReferences(ctx context.Context, log logr.Logger,
                                client kubeclient.Client, namespace string,
                                values map[string]interface{},
                                refs ...meta.ValuesReference) (chartutil.Values, error) {

    result := chartutil.Values{}

    for _, ref := range refs {
        // Fetch from ConfigMap or Secret
        valuesData := fetchFromK8s(ref)

        // Parse using Helm's ReadValues
        values, err := chartutil.ReadValues(valuesData)

        // Merge
        result = MergeMaps(result, values)
    }

    return MergeMaps(result, values), nil
}
```

**Impact for Helm 4:**
- `chartutil.Values` type unchanged
- `chartutil.ReadValues()` works with both v2 and v3
- No changes needed

**2. Target Path Value Replacement**

**File:** `pkg/chartutil/values.go:254-271`

```go
func ReplacePathValue(values chartutil.Values, path string, value string) error {
    // Uses Helm's strvals parser for path notation
    if isSingleQuoted || isDoubleQuoted {
        return strvals.ParseIntoString(path+"="+value, values)
    }
    return strvals.ParseInto(path+"="+value, values)
}
```

**Impact for Helm 4:**
- `strvals` package unchanged
- Works with both v2 and v3

---

## Critical Integration Points

### 1. Chart Loading Path

**Current Flow:**
```
source-controller downloads chart
  ↓
helm-controller calls loader.SecureLoadChartFromURL()
  ↓
loader.LoadArchive()  (Helm v3.19.0)
  ↓
Returns *chart.Chart (v2 structure)
```

**Helm 4 Flow:**
```
source-controller downloads chart (unchanged)
  ↓
helm-controller calls loader.SecureLoadChartFromURL()
  ↓
loader.LoadArchive()  (Helm v4)
  ↓
Reads Chart.yaml apiVersion
  ├─ "v1"/"v2"/empty → c2load.Load() → *v2chart.Chart
  └─ "v3" → c3load.Load() → *v3chart.Chart
  ↓
Returns chart.Charter interface (can be v2 or v3)
```

**Changes Needed:**
- `helm-controller/internal/loader/artifact_url.go:99`
  - Change return type from `*chart.Chart` to `chart.Charter`
  - Update all consumers to use accessor pattern

### 2. Action Configuration Path

**Current Flow:**
```
helm-controller creates action.Configuration
  ↓
Sets Log callback function
  ↓
Passes to Install/Upgrade actions
```

**Helm 4 Flow:**
```
helm-controller creates action.Configuration
  ↓
Sets Logger via slog.Handler
  ↓
Configuration embeds logging.LogHolder
  ↓
Passes to Install/Upgrade actions
```

**Changes Needed:**
- `helm-controller/internal/action/config.go:148-165`
  - Replace `Log: logFunc` with `SetLogger(slog.Handler)`
  - Create slog handler adapter for controller's logger

### 3. CRD Application Path

**Current Flow:**
```
helm-controller calls applyCRDs()
  ↓
chart.CRDObjects() returns []CRD
  ↓
cfg.KubeClient.Create(resources)  (client-side apply)
```

**Helm 4 Flow:**
```
helm-controller calls applyCRDs()
  ↓
chart.CRDObjects() returns []CRD  (works for v2 and v3)
  ↓
cfg.KubeClient.Create(resources,
    kube.ClientCreateOptionServerSideApply(serverSideApply, forceConflicts))
```

**Changes Needed:**
- `helm-controller/internal/action/crds.go:107-194`
  - Add ServerSideApply option parameter
  - Pass through to Create() and Update() calls

### 4. Release Storage Path

**Current Flow:**
```
Release stored as helmrelease.Release
  ↓
Contains chart as *chart.Chart (v2)
  ↓
Stored in Secret/ConfigMap via storage driver
```

**Helm 4 Flow:**
```
Release stored as helmrelease.Release (unchanged structure)
  ↓
Contains chart as chart.Charter interface (v2 or v3)
  ↓
Release now includes ApplyMethod field ("ssa" or "csa")
  ↓
Stored in Secret/ConfigMap (format unchanged)
```

**Changes Needed:**
- No changes to storage format
- Add ApplyMethod tracking in release snapshot
- Update verification to check ApplyMethod compatibility

---

## Missing Opt-In/Opt-Out Mechanisms

### 1. Chart API Version Selection for v2 Charts

**Problem:**
- Helm 4 defaults to v3 for empty apiVersion
- v2 charts with empty apiVersion will be loaded as v3
- No mechanism to force v2 behavior for v2 charts

**Current Helm 4 Code:**

**File:** `helm-4/internal/chart/v3/loader/load.go:88-93`

```go
// If apiVersion is empty, default to v3
if c.Metadata.APIVersion == "" {
    c.Metadata.APIVersion = chart.APIVersionV3
}
```

**Missing Mechanism:**
- Environment variable: `HELM_CHART_API_VERSION=v2`
- Loader option: `loader.WithAPIVersion(chart.APIVersionV2)`
- Configuration field: `cfg.DefaultChartAPIVersion`

**Recommendation:**
Add a chart loading option to force v2 behavior:

```go
// Proposed API
type LoadOptions struct {
    ForceAPIVersion string  // "v2" or "v3" or "" (auto-detect)
}

func LoadWithOptions(path string, opts LoadOptions) (chart.Charter, error) {
    // ...
    if opts.ForceAPIVersion != "" {
        c.APIVersion = opts.ForceAPIVersion
    }
    // Route to appropriate loader
}
```

### 2. Server-Side Apply Migration Control

**Problem:**
- Helm 4 enables SSA by default for Install
- Existing releases using CSA may conflict
- No gradual migration path

**Current Behavior:**
- Install: `ServerSideApply = true` (default)
- Upgrade: `ServerSideApply = "auto"` (follows previous)
- First install creates SSA release, upgrade continues SSA

**Missing Mechanism:**
- Global default configuration: `HELM_DEFAULT_SSA=false`
- Per-action environment variable: `HELM_INSTALL_SSA=false`
- Configuration option: `cfg.DefaultServerSideApply`

**Recommendation:**
Add global SSA control:

```go
// Proposed API
type Configuration struct {
    // ...
    DefaultServerSideApply bool  // Default: false for backward compatibility
}

func NewInstall(cfg *Configuration) *Install {
    return &Install{
        cfg:             cfg,
        ServerSideApply: cfg.DefaultServerSideApply,  // Inherit from config
        // ...
    }
}
```

### 3. Strict SemVer Validation Opt-Out

**Problem:**
- Chart API v3 enforces strict SemVer 2.0
- Existing charts may use loose versions: `1.0`, `v1.0.0`, etc.
- No way to disable strict validation

**Current Behavior:**

**File:** `helm-4/internal/chart/v3/lint/rules/chartfile.go:150`

```go
// Always uses strict validation
version, err := semver.StrictNewVersion(cf.Version)
```

**Missing Mechanism:**
- Lint option: `--strict-semver=false`
- Chart metadata flag: `strictSemVer: false`
- Environment variable: `HELM_STRICT_SEMVER=false`

**Recommendation:**
Add lenient mode option:

```go
// Proposed API
type LintOptions struct {
    StrictSemVer bool  // Default: true for v3, false for v2
}

func validateChartVersion(cf *chart.Metadata, opts LintOptions) error {
    var version *semver.Version
    var err error

    if opts.StrictSemVer {
        version, err = semver.StrictNewVersion(cf.Version)
    } else {
        version, err = semver.NewVersion(cf.Version)
    }
    // ...
}
```

### 4. Subchart Loading Order Control

**Problem:**
- v3 enforces deterministic subchart loading order
- v2 had non-deterministic order (map iteration)
- Templates relying on specific order may break

**Current Behavior:**
- v3 tracks subchart keys explicitly
- Processes in the order subcharts are encountered

**Missing Mechanism:**
- Load order configuration in Chart.yaml
- Dependency ordering specification
- Opt-in to v2 behavior (non-deterministic)

**Recommendation:**
Add explicit dependency ordering:

```yaml
# Chart.yaml
dependencies:
  - name: database
    version: 1.0.0
    loadOrder: 1  # NEW: explicit ordering
  - name: cache
    version: 2.0.0
    loadOrder: 2
```

### 5. Template Linting API Compatibility

**Problem:**
- v3 changes linting API from functional options to wrapper functions
- No compatibility layer for v2-style calls
- Code must be rewritten

**Current v2 API:**
```go
rules.Templates(linter, namespace, values,
    rules.TemplateLinterKubeVersion(kubeVersion),
    rules.TemplateLinterSkipSchemaValidation(true))
```

**Current v3 API:**
```go
rules.TemplatesWithSkipSchemaValidation(linter, values, namespace,
    kubeVersion, true)
```

**Missing Mechanism:**
- Compatibility wrapper accepting functional options
- Automatic API bridging

**Recommendation:**
Add v2 API compatibility layer:

```go
// Proposed compatibility wrapper
func Templates(linter *support.Linter, namespace string, values map[string]any,
               options ...TemplateLinterOption) error {
    // Extract options
    opts := &lintOpts{}
    for _, o := range options {
        o(opts)
    }

    // Call v3 API
    if opts.skipSchemaValidation {
        return TemplatesWithSkipSchemaValidation(linter, values, namespace,
            opts.kubeVersion, true)
    }
    return TemplatesWithKubeVersion(linter, values, namespace, opts.kubeVersion)
}
```

### 6. Post-Renderer File Format Control

**Problem:**
- v3 merges files into single stream before post-rendering
- v2 passed individual files
- Post-renderers expecting files will break

**Current Behavior:**
- Annotates files with source filename
- Merges into stream
- Passes to post-renderer
- Splits back to files

**Missing Mechanism:**
- Post-renderer capability negotiation
- Opt-in to stream mode vs file mode
- Post-renderer interface version declaration

**Recommendation:**
Add post-renderer capability declaration:

```go
// Proposed API
type PostRenderer interface {
    Run(renderedManifests *bytes.Buffer) (*bytes.Buffer, error)

    // NEW: Declare capabilities
    Capabilities() PostRendererCapabilities
}

type PostRendererCapabilities struct {
    SupportsFileAnnotations bool
    SupportsStreamMode      bool
    PreferredMode          string  // "files" or "stream"
}
```

### 7. Dependency requirements.yaml Migration

**Problem:**
- v3 removes requirements.yaml support
- Charts using requirements.yaml cannot be loaded as v3
- No automatic migration tool

**Missing Mechanism:**
- Migration command: `helm chart migrate v2-to-v3`
- Automatic conversion during chart load
- Warning/error messages guiding migration

**Recommendation:**
Add migration helper:

```bash
# Proposed command
helm chart migrate path/to/chart --from v2 --to v3
```

```go
// Proposed API
func MigrateChartV2ToV3(chartPath string) error {
    // Read requirements.yaml
    reqs := readRequirementsYAML(chartPath)

    // Append to Chart.yaml dependencies
    chart := readChartYAML(chartPath)
    chart.Dependencies = append(chart.Dependencies, reqs...)

    // Update apiVersion
    chart.APIVersion = "v3"

    // Write Chart.yaml
    writeChartYAML(chartPath, chart)

    // Remove requirements.yaml
    removeFile(chartPath, "requirements.yaml")

    return nil
}
```

### 8. Release ApplyMethod Migration

**Problem:**
- Existing releases (Helm 3) have no ApplyMethod field
- Upgrading with Helm 4 in "auto" mode doesn't know previous method
- Defaults to CSA, but may not be correct

**Missing Mechanism:**
- Release metadata migration command
- Automatic detection of apply method from release resources
- Configuration option: `DefaultLegacyApplyMethod`

**Recommendation:**
Add release migration:

```go
// Proposed API
func MigrateReleaseMetadata(rel *release.Release) error {
    if rel.ApplyMethod == "" {
        // Inspect release resources to detect apply method
        method := detectApplyMethodFromResources(rel.Manifest)
        rel.ApplyMethod = method

        // Update release in storage
        storage.Update(rel)
    }
    return nil
}

func detectApplyMethodFromResources(manifest string) string {
    // Parse manifest
    // Check for server-side apply annotations
    // Default to CSA for legacy releases
    return "csa"
}
```

---

## Implementation Roadmap

### Phase 1: Preparation (No Breaking Changes)

**Objective:** Prepare codebase for Helm 4 without breaking existing functionality.

#### Tasks

1. **Add Helm 4 Feature Flags to HelmRelease CRD**
   - Add optional fields: `serverSideApply`, `forceConflicts`, `rollbackOnFailure`, `waitStrategy`
   - Maintain backward compatibility (all fields optional)
   - Default to Helm 3 behavior when unset
   - **File:** `helm-controller/api/v2beta2/helmrelease_types.go`

2. **Create slog Adapter for Helm Configuration**
   - Implement `slog.Handler` that writes to controller logger
   - **File:** `helm-controller/internal/action/logging.go` (new)
   ```go
   type ControllerLogHandler struct {
       logger logr.Logger
   }

   func (h *ControllerLogHandler) Handle(ctx context.Context, r slog.Record) error {
       h.logger.Info(r.Message, toKeyValues(r)...)
       return nil
   }
   ```

3. **Add Chart Accessor Pattern Support**
   - Update loader to return `chart.Charter` interface
   - Add accessor utility functions
   - **File:** `helm-controller/internal/loader/artifact_url.go`

4. **Document Helm 4 Migration Path**
   - Create migration guide for users
   - Document new fields and their behaviors
   - Provide examples

### Phase 2: Helm 4 Integration (Non-Breaking)

**Objective:** Integrate Helm 4 while maintaining Helm 3 compatibility.

#### Tasks

1. **Update Helm Dependency to v4**
   - Update `go.mod`: `helm.sh/helm/v3` → `helm.sh/helm/v4`
   - Update imports throughout codebase
   - **Files:** All files importing Helm packages

2. **Implement ServerSideApply Support**
   - Pass `ServerSideApply` option to actions
   - Handle string vs bool type difference (Install vs Upgrade)
   - **Files:**
     - `helm-controller/internal/action/install.go`
     - `helm-controller/internal/action/upgrade.go`
     - `helm-controller/internal/action/rollback.go`
     - `helm-controller/internal/action/crds.go`

3. **Implement WaitStrategy Support**
   - Map HelmRelease waitStrategy string to `kube.WaitStrategy`
   - Update action configuration
   - **Files:**
     - `helm-controller/internal/action/install.go`
     - `helm-controller/internal/action/upgrade.go`
     - `helm-controller/internal/action/rollback.go`

4. **Update Logging to slog**
   - Replace `Log func()` with `SetLogger(slog.Handler)`
   - Use controller log adapter
   - **File:** `helm-controller/internal/action/config.go`

5. **Add ApplyMethod Tracking**
   - Track ApplyMethod in release snapshots
   - Verify ApplyMethod during reconciliation
   - **Files:**
     - `helm-controller/internal/action/verify.go`
     - `helm-controller/internal/reconcile/release.go`

6. **Update Post-Renderer Integration**
   - Ensure post-renderers handle stream mode
   - Test Kustomize post-renderer with Helm 4
   - **Files:**
     - `helm-controller/internal/postrender/*.go`

### Phase 3: Chart API v3 Support (Opt-In)

**Objective:** Enable Chart API v3 support with explicit opt-in.

#### Tasks

1. **Add Chart API Version Detection**
   - Detect chart API version from loaded chart
   - Log detected version
   - **File:** `helm-controller/internal/reconcile/atomic_release.go`

2. **Add Helm 4 Behavior Toggle**
   - HelmRelease spec field: `spec.chartAPIVersion: v3` (opt-in)
   - When set to `v3`, enable all Helm 4 behaviors
   - Default: use chart's declared apiVersion
   - **File:** `helm-controller/api/v2beta2/helmrelease_types.go`

3. **Document Chart API v3 Support**
   - List requirements for v3 charts
   - Migration guide from v2 to v3
   - Breaking changes documentation

4. **Create Chart Migration Tool**
   - CLI tool: `flux migrate chart v2-to-v3 path/to/chart`
   - Converts requirements.yaml to Chart.yaml
   - Updates apiVersion
   - Validates SemVer compliance

### Phase 4: Testing and Validation

#### Tasks

1. **Integration Tests**
   - Test v2 charts with Helm 4 (compatibility)
   - Test v3 charts with Helm 4 (new features)
   - Test server-side apply transitions
   - Test rollback scenarios
   - Test CRD handling

2. **Upgrade Tests**
   - Upgrade existing Helm 3 releases with Helm 4
   - Test apply method migration
   - Test release metadata compatibility

3. **Performance Tests**
   - Compare reconciliation speed v3 vs v4
   - Test with large charts (many resources)
   - Test with many releases

4. **Documentation**
   - Update user guides
   - Update API documentation
   - Create troubleshooting guide

### Phase 5: GA Release

#### Tasks

1. **Release Notes**
   - Comprehensive changelog
   - Migration guide
   - Breaking changes list (if any)

2. **Community Communication**
   - Blog post announcing Helm 4 support
   - Slack/Discord announcements
   - GitHub discussions

3. **Monitoring and Support**
   - Monitor for issues
   - Provide migration support
   - Collect feedback

---

## Risk Assessment

### High Risk

#### 1. Server-Side Apply Default

**Risk:** Helm 4 enables SSA by default, potentially conflicting with existing CSA releases.

**Mitigation:**
- Default to CSA in helm-controller (backward compatible)
- Provide explicit opt-in: `spec.install.serverSideApply: true`
- Document migration path

**Timeline to Resolution:** Phase 1-2

#### 2. Chart API v3 Strict Validation

**Risk:** Charts with loose SemVer versions will fail v3 validation.

**Mitigation:**
- Maintain v2 loader for existing charts
- Require explicit opt-in for v3
- Provide migration tool
- Add validation warnings in advance

**Timeline to Resolution:** Phase 3

#### 3. Template Linting API Changes

**Risk:** If helm-controller uses linting APIs directly, code will break.

**Mitigation:**
- Audit codebase for linting API usage
- Implement compatibility wrapper if needed
- Use accessor pattern to abstract API differences

**Timeline to Resolution:** Phase 2

### Medium Risk

#### 4. Post-Renderer File Format

**Risk:** Post-renderers expecting individual files may break with stream format.

**Mitigation:**
- Test existing post-renderers (Kustomize)
- Document new format
- Provide adapter if needed

**Timeline to Resolution:** Phase 2

#### 5. Subchart Loading Order

**Risk:** Charts relying on specific subchart order may render differently.

**Mitigation:**
- Document ordering change
- Encourage idempotent templates
- Test with common chart patterns

**Timeline to Resolution:** Phase 2-3

#### 6. Release Metadata Migration

**Risk:** Existing releases lack ApplyMethod field; upgrade behavior unclear.

**Mitigation:**
- Default to CSA for legacy releases
- Implement migration command
- Document manual migration steps

**Timeline to Resolution:** Phase 2

### Low Risk

#### 7. Structured Logging

**Risk:** Log format changes may affect log parsing.

**Mitigation:**
- Maintain backward-compatible log format
- Use adapter to convert slog to existing format
- Document log format changes

**Timeline to Resolution:** Phase 2

#### 8. Context-Based Execution

**Risk:** New goroutine behavior may affect error handling.

**Mitigation:**
- Use existing context patterns in helm-controller
- Test timeout scenarios
- Document cancellation behavior

**Timeline to Resolution:** Phase 2

---

## Recommendations

### Immediate Actions

1. **Create Feature Branch**
   - Branch: `helm-4-integration`
   - Start with Phase 1 tasks

2. **Establish Testing Infrastructure**
   - Setup Helm 4 test environment
   - Create test charts (v2 and v3)
   - Automate integration tests

3. **Engage with Helm Community**
   - Report missing opt-in/opt-out mechanisms
   - Request backward compatibility features
   - Contribute compatibility wrappers

4. **User Communication**
   - Announce Helm 4 support plans
   - Gather user requirements
   - Set expectations on timeline

### Strategic Decisions

#### Option 1: Conservative Approach (Recommended)

- Default to Helm 3 behaviors
- Require explicit opt-in for Helm 4 features
- Gradual migration path over multiple releases

**Pros:**
- Minimal breaking changes
- Users control migration timing
- Lower risk

**Cons:**
- Slower adoption of Helm 4 features
- More complex codebase (dual support)

#### Option 2: Aggressive Approach

- Adopt Helm 4 defaults immediately
- Provide opt-out for Helm 3 behaviors
- Fast-track to Helm 4 only

**Pros:**
- Simpler codebase (single code path)
- Faster access to new features
- Less long-term maintenance

**Cons:**
- Higher breaking change risk
- Users forced to migrate quickly
- Potential ecosystem disruption

#### Recommendation: **Option 1 (Conservative)**

Rationale:
- helm-controller is GA software (v1.4)
- Large user base with production workloads
- Breaking changes would violate semantic versioning
- Gradual migration reduces risk
- Users can adopt Helm 4 features when ready

### Long-Term Vision

#### HelmRelease API v3 (Future)

Consider a new HelmRelease API version for Helm 4-native support:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v3alpha1
kind: HelmRelease
metadata:
  name: my-app
spec:
  chartAPIVersion: v3  # Require v3 charts
  serverSideApply: true  # Default to SSA
  install:
    rollbackOnFailure: true
  upgrade:
    serverSideApply: auto  # Intelligent mode
```

**Benefits:**
- Clean separation from v2 API
- Helm 4-native defaults
- Allows deprecation of v2 API eventually

**Timeline:** After Phase 5, based on user feedback

---

## Conclusion

Implementing Helm 4 support in Flux helm-controller requires:

1. **Careful Planning:** 27 behavioral changes across chart loading, actions, and release management
2. **Backward Compatibility:** Maintain Helm 3 behavior by default
3. **Opt-In Mechanisms:** Allow users to adopt Helm 4 features gradually
4. **Missing Features:** Work with Helm community to add required opt-in/opt-out mechanisms
5. **Phased Approach:** 5-phase implementation over multiple releases

**Estimated Timeline:** 6-9 months from start to GA

**Critical Success Factors:**
- Zero breaking changes for existing users
- Clear migration path documented
- Comprehensive testing
- Community feedback integration
- Helm maintainer collaboration

The path forward requires collaboration between Flux and Helm teams to ensure missing opt-in/opt-out mechanisms are implemented in Helm itself before full Helm 4 support can be achieved in Flux.

---

## Appendix: File Reference Index

### Helm 4 Core Files

| File | Purpose |
|------|---------|
| `helm-4/pkg/chart/common.go` | Accessor pattern implementation |
| `helm-4/pkg/chart/loader/load.go` | Version-routing chart loader |
| `helm-4/pkg/chart/v2/` | Chart API v2 implementation |
| `helm-4/internal/chart/v3/` | Chart API v3 implementation |
| `helm-4/pkg/action/install.go` | Install action |
| `helm-4/pkg/action/upgrade.go` | Upgrade action |
| `helm-4/pkg/action/rollback.go` | Rollback action |
| `helm-4/pkg/action/action.go` | Action configuration |

### helm-controller Files

| File | Purpose |
|------|---------|
| `helm-controller/internal/action/config.go` | Helm action configuration factory |
| `helm-controller/internal/action/install.go` | Install action wrapper |
| `helm-controller/internal/action/upgrade.go` | Upgrade action wrapper |
| `helm-controller/internal/action/crds.go` | CRD application logic |
| `helm-controller/internal/loader/artifact_url.go` | Chart loading from URL |
| `helm-controller/api/v2beta2/helmrelease_types.go` | HelmRelease CRD definition |

### source-controller Files

| File | Purpose |
|------|---------|
| `source-controller/internal/helm/chart/secureloader/` | Secure chart loading |
| `source-controller/internal/helm/repository/` | Helm repository client |
| `source-controller/internal/helm/registry/` | OCI registry client |

### pkg/chartutil Files

| File | Purpose |
|------|---------|
| `pkg/chartutil/values.go` | Values processing and merging |

---

**End of Report**
