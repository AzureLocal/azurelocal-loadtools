# Cmdlet Reference

![Category: Reference](https://img.shields.io/badge/Category-Reference-7F8C8D?style=flat-square)

This document covers the custom PowerShell functions provided by the core modules.

## ConfigManager Module

### Export-SolutionConfig

Generates a solution-specific JSON configuration file from the master environment.

```powershell
Export-SolutionConfig [-Solution] <string> [-MasterConfigPath <string>] [-OutputPath <string>] [-ClusterConfigPath <string>] [-InfrastructureFile <string>]
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `-Solution` | string | Solution name: vmfleet, fio, iperf, hammerdb, stress-ng |
| `-MasterConfigPath` | string | Path to the test-settings file `variables.yml` (default: `config/variables/variables.yml`) |
| `-OutputPath` | string | Output path for generated JSON (default: `config/variables/solutions/{solution}.json`) |
| `-InfrastructureFile` | string | The environment's `infrastructure.yml` (schema 5). Its cluster facts (`cluster_name`, `cluster_domain`, `cluster_nodes`, `csv_path`, `azure_*`, `keyvault_name`) are written to the solution JSON |
| `-ClusterConfigPath` | string | A cluster file. An `infrastructure.yml` is read as with `-InfrastructureFile`; a per-cluster file of the earlier layout is merged, with a warning |

### Get-ConfigValue

Retrieves a configuration value with override chain support.

```powershell
Get-ConfigValue [-Name] <string> [-Solution <string>] [-DefaultValue <object>] [-Override <object>]
```

## Logger Module

### Write-Log

Writes a structured log entry to the component log file.

```powershell
Write-Log [-Message] <string> [-Severity <string>] [-Component <string>] [-Data <hashtable>]
```

**Severity Levels**

- `DEBUG` — Detailed diagnostic information
- `INFO` — General operational messages
- `WARNING` — Potential issues that don't stop execution
- `ERROR` — Failures that affect the current operation
- `CRITICAL` — Fatal errors requiring immediate attention

### Start-LogSession / Stop-LogSession

Manages log session lifecycle with correlation IDs.

```powershell
$sessionId = Start-LogSession -Component "VMFleet" -RunId "run-001"
# ... operations ...
Stop-LogSession -SessionId $sessionId
```

## StateManager Module

### New-RunState

Creates a new run state file for tracking automation progress.

```powershell
New-RunState [-RunId] <string> [-Phases <string[]>]
```

### Update-RunPhase

Updates the status of a specific phase in the run state.

```powershell
Update-RunPhase [-RunId] <string> [-Phase] <string> [-Status] <string> [-Details <hashtable>]
```

**Phase Statuses**

- `pending` — Not yet started
- `running` — Currently executing
- `completed` — Successfully finished
- `failed` — Encountered an error
- `skipped` — Intentionally bypassed

### Test-PhaseCompleted

Checks if a phase has already completed (for resume support).

```powershell
Test-PhaseCompleted [-RunId] <string> [-Phase] <string>
```

## CredentialManager Module

### Get-ManagedCredential

Retrieves a credential from a parameter, an environment variable or Azure Key Vault. Never prompts.

```powershell
Get-ManagedCredential [-Name] <string> [-Source <string>] [-Credential <PSCredential>] [-Username <string>] [-VaultConfigPath <string>] [-ProjectRoot <string>]
```

**Credential Sources**

- `Auto` (default) — `-Credential` when passed, then `<NAME>_USERNAME` / `<NAME>_PASSWORD`, then Key Vault; stops with a message when none has a value
- `KeyVault` — Retrieve from Azure Key Vault
- `Environment` — Read `<NAME>_USERNAME` and `<NAME>_PASSWORD`
- `Parameter` — Expect credential passed as parameter

## MonitoringManager Module

### Start-MetricCollection

Begins background metric collection for the specified categories.

```powershell
Start-MetricCollection [-Categories <string[]>] [-SampleIntervalSeconds <int>] [-OutputPath <string>]
```

### Stop-MetricCollection

Stops background metric collection and finalizes output files.

```powershell
Stop-MetricCollection [-CollectionId] <string>
```

## ReportGenerator Module

### New-TestReport

Generates test reports in the specified formats.

```powershell
New-TestReport [-RunId] <string> [-ResultsPath <string>] [-OutputPath <string>]
             [-Formats <string[]>] [-IncludeMetrics] [-ClusterConfig <string>]
```

## Additional exported functions

These functions are exported by their module manifests (`common/modules/<Module>/<Module>.psd1`). Parameter lists come from the function definitions; use `Get-Help <name> -Full` for the comment-based help.

!!! note "Not exported by the manifest"
    `ConfigManager.psm1` also lists `Import-InfrastructureConfig` and `Import-ClusterConfig` in its `Export-ModuleMember` call, but `ConfigManager.psd1` does not list them in `FunctionsToExport`, so `Import-Module` on the manifest does not expose them. `Export-SolutionConfig -InfrastructureFile` and `-ClusterConfigPath` call them internally.

### ConfigManager

| Function | What it does | Parameters |
| --- | --- | --- |
| `Import-MasterConfig` | Loads the master test-settings file from YAML | `-MasterConfigPath`, `-Force` |
| `Export-AllSolutionConfigs` | Runs `Export-SolutionConfig` for every solution | `-MasterConfigPath`, `-ClusterConfigPath`, `-InfrastructureFile` |
| `Test-MasterConfig` | Validates the master test-settings file | `-MasterConfigPath` |

### CredentialManager

| Function | What it does | Parameters |
| --- | --- | --- |
| `Get-ManagedSecret` | Returns one secret value (not a full credential); never prompts | `-Name` (required), `-Source`, `-Value`, `-EnvironmentVariable`, `-VaultConfigPath`, `-ProjectRoot` |
| `Import-VaultConfig` | Loads the Key Vault mapping file (`config/credentials/keyvault-config.yml` by default) | `-VaultConfigPath`, `-ProjectRoot` |

### Logger, MonitoringManager, ReportGenerator, StateManager

| Function | What it does | Parameters |
| --- | --- | --- |
| `Get-LogSession` | Returns information about active log sessions | `-SessionId` |
| `Get-MetricSummary` | Reads collected metrics and produces a summary | `-MetricsPath` (required), `-Category` |
| `Import-TestResults` | Loads test results from a results directory | `-ResultsPath` (required) |
| `Get-RunState` | Reads the current run state | `-RunId` |
| `Complete-Run` | Marks the current run completed and archives its state | `-Status` |

### ResultAnalysis

Compares a run with a baseline and writes reports. Input is the aggregate result JSON each tool writes.

| Function | What it does | Parameters |
| --- | --- | --- |
| `Get-ResultMetricDefinition` | Returns the metric table (direction, gated, unit, required) used by the report and the gate | none |
| `ConvertTo-NormalizedResult` | Reads one aggregate result JSON (file or object) into a flat, validated object | `-Path` or `-InputObject` |
| `Test-ResultComparable` | Returns the reasons two results must not be compared (empty means comparable) | `-Baseline`, `-Candidate` |
| `Compare-LoadTestResult` | Compares a candidate with a baseline and applies a regression threshold | `-Baseline`, `-Candidate`, `-MaxDropPercent`, `-MaxRisePercent`, `-LatencySlackMs`, `-Threshold`, `-AllowMismatch` |
| `Get-ResultTrend` | Lines several result files up in time order and compares each run with the previous one | `-Path` (string array) |
| `New-ResultReport` | Writes a self-contained HTML report and a CSV for one result, optionally against a baseline | `-Result`, `-Baseline`, `-OutputPath`, `-Threshold` |
| `New-Day2SmokeResult` | Builds the Day-2 smoke result object (see [Day-2 smoke](day2-smoke.md)) | `-Result`, `-Threshold`, `-NodeCount`, `-Baseline`, `-Status`, `-Message`, `-StartedAt`, `-FinishedAt`, `-ProfileName` |

### FaultInjection

Opt-in failure injection for VMFleet runs; see [Failure injection](../tools/vmfleet/failure-injection.md). It changes the cluster only with `-AllowFault` and a confirmation.

| Function | What it does | Parameters |
| --- | --- | --- |
| `New-FaultPlan` | Builds the plan for one fault with the exact apply and undo commands as text; changes nothing | `-FaultType`, `-NodeName` (required), `-DiskSerialNumber`, `-Method`, `-ComputerName` |
| `Get-FaultHealthSnapshot` | Collects the read-only health snapshot used by the preflight (remote Get- and Debug- cmdlets only) | `-ComputerName` (required), `-Credential` |
| `Test-FaultPreflight` | Read-only: decides from a snapshot whether the cluster can take one fault now | `-Health`, `-Plan` (required), `-IgnoreLock`, `-AcceptReducedRedundancy`, `-MaxSnapshotAgeSeconds` |
| `Get-FaultLock` | Returns the active fault lock, or `$null` | none |
| `Invoke-FaultInjection` | Applies one fault | `-Plan`, `-ComputerName` (required), `-Credential`, `-AllowFault`, `-AcceptReducedRedundancy`, `-Health`, `-DrainTimeoutMinutes`, `-SolutionConfigPath` |
| `Undo-FaultInjection` | Reverses the active fault, waits for the repair, and clears the lock only after the cluster stayed Healthy | `-ComputerName` (required), `-Credential`, `-AllowFault`, `-ResyncTimeoutMinutes`, `-PollSeconds`, `-SettleObservations`, `-SolutionConfigPath` |
