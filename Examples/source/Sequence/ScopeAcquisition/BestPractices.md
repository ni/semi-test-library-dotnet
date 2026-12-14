# Best Practices: Scope Instrumentation Programming with STL

This document describes recommended practices for programming NI-SCOPE instruments using the Semiconductor Test Library (STL). It is based on the reference code in [ConfigureInitiateAndFetchScopeAcquisitionUsingWindowTrigger.cs](./Code%20Modules/TestSteps/ConfigureInitiateAndFetchScopeAcquisitionUsingWindowTrigger.cs) and the other trigger examples in this folder.

## Recommended Programming Flow

Every scope acquisition code module should follow this sequence:

1. Create the session manager and get the scope sessions bundle.
2. Configure vertical settings and electrical characteristics.
3. Commit the configuration.
4. Configure the trigger.
5. Initiate the acquisition.
6. Fetch the waveform (abort on failure).
7. Analyze the data.
8. Publish the results.

## 1. Use the TSM Session Manager and Sessions Bundle

Get sessions through `TSMSessionManager` and operate on the `ScopeSessionsBundle` for a pin or pin group. Do not open or manage driver sessions directly inside code modules.

```csharp
TSMSessionManager sessionManager = new TSMSessionManager(tsmContext);
ScopeSessionsBundle scopeBundle = sessionManager.Scope(pinOrPinGroup);
```

- The bundle handles multi-site and multi-instrument operation, so the same code works for any number of sites.
- Pass a pin group to act on several pins with one call instead of looping over pins.

## 2. Group Settings into Settings Objects

Put related settings into STL settings objects, such as `VerticalSettings` and `ElectricalCharacteristics`, and pass them in one call. Avoid setting individual driver properties one at a time.

```csharp
VerticalSettings verticalSettings = new VerticalSettings
{
	Range = range,
	Offset = offset,
	ProbeAttenuation = probeAttenuation,
	EnableTimeInterleavedSampling = enableTimeInterleavedSampling,
};
scopeBundle.ConfigureVertical(verticalSettings);

ElectricalCharacteristics electricalCharacteristics = new ElectricalCharacteristics
{
	InputImpedance = inputImpedance,
	InputFrequencyMax = inputFrequencyMax,
};
scopeBundle.ConfigureElectricalCharacteristics(electricalCharacteristics);
```

**Why:** The STL can apply grouped settings as efficiently as possible through the instrument driver, which reduces driver calls and test time.

## 3. Commit the Configuration Explicitly

Call `Commit()` after configuring the vertical and electrical settings and before configuring the trigger or initiating.

```csharp
scopeBundle.Commit();
```

**Why:** Committing applies the settings to hardware at a known point. Any errors show up during configuration instead of during acquisition, and the instrument has time to settle before the trigger is armed.

## 4. Configure the Trigger Using a Trigger Settings Object

Use the settings object and method that match the trigger type:

| Trigger type | Settings class          | Method                       |
|--------------|-------------------------|------------------------------|
| Immediate    | n/a                     | Immediate trigger configure  |
| Edge         | `EdgeTriggerSettings`   | `ConfigureEdgeTrigger`       |
| Window       | `WindowTriggerSettings` | `ConfigureTriggerWindow`     |
| Hysteresis   | Hysteresis settings     | Hysteresis trigger configure |
| Digital      | Digital settings        | Digital trigger configure    |

See the matching example in `Code Modules/TestSteps` for the exact API of each trigger type.

```csharp
WindowTriggerSettings windowTriggerSettings = new WindowTriggerSettings
{
	HoldOff = PrecisionTimeSpan.FromSeconds(holdOff),
	Delay = PrecisionTimeSpan.FromSeconds(delay),
	WindowLowLevel = windowLowLevel,
	WindowHighLevel = windowHighLevel,
	TriggerWindowMode = triggerWindowMode,
	TriggerCoupling = triggerCoupling,
};
scopeBundle.ConfigureTriggerWindow(windowTriggerSettings);
```

- Use `PrecisionTimeSpan` for time values such as hold-off, delay, and timeouts. This keeps units clear and avoids precision loss.
- Make sure the trigger levels (for example, `WindowLowLevel` and `WindowHighLevel`) are within the configured vertical `Range` and `Offset`. If they aren't, the trigger never fires and the fetch times out.
- Use `ScopeTriggerCoupling.DC` unless the signal requires AC or noise-reject coupling.

## 5. Initiate, Then Fetch

Initiate the acquisition and fetch the waveform as two separate steps.

```csharp
scopeBundle.Initiate();
```

Keeping them separate lets you run other operations between initiate and fetch, such as sourcing a stimulus or starting a pattern that generates the trigger condition.

## 6. Protect the Fetch and Abort on Failure

Put the fetch in a `try`/`catch` block. If it fails (for example, because of a timeout when the trigger never occurs), abort the acquisition and rethrow the exception.

```csharp
PinSiteData<AnalogWaveform<double>> waveforms;
try
{
	waveforms = scopeBundle.FetchWaveform(PrecisionTimeSpan.FromSeconds(50.0), 1000);
}
catch (NISemiconductorTestException)
{
	scopeBundle.Abort();
	throw;
}
```

**Why:** If you don't abort, the instrument can stay in a running state. Later configuration calls in the same or following test steps then fail.

- Use `throw;` rather than `throw ex;` so the original stack trace is kept and TestStand reports the error correctly.
- Catch only `NISemiconductorTestException` (the STL exception type). Don't use a general catch that hides unrelated errors.
- Pick a timeout and record length that fit the expected signal. A long timeout makes failing parts slow to test.

## 7. Work with Per-Pin, Per-Site Data

Fetched data is returned as `PinSiteData<T>`. Keep the data in this type during analysis so each value stays associated with its pin and site.

```csharp
Utilities.CalculateWaveformFrequencyAndPeakToPeakAmplitude(
	waveforms, out PinSiteData<double> frequencies, out PinSiteData<double> amplitudes);
```

- Put reusable analysis in shared helpers (for example, `Common/Utilities.cs`) rather than repeating it in each test step.

## 8. Publish Results Through TSM

Publish measurements with `tsmContext.PublishResults` using published data IDs that match the ones defined in the TestStand step.

```csharp
tsmContext.PublishResults(frequencies, "Frequency");
tsmContext.PublishResults(amplitudes, "Amplitude");
```

## Code Module Design Guidelines

- **Parameterize with sensible defaults:** Expose instrument settings as method parameters with safe defaults (for example, `range = 1.0` and `inputImpedance = 1e6`), so the step can be configured from TestStand without code changes.
- **Use strongly typed enums:** Use `ScopeWindowTriggerMode`, `ScopeTriggerSlope`, and `ScopeTriggerCoupling` instead of strings or integers.
- **Document the module:** Add XML documentation (`<summary>`, `<remarks>`, `<param>`) that describes the operations in order and the published data IDs.
- **Comment each step:** Use numbered comments for each programming step, matching the `<remarks>` list.
- **Keep sessions out of the module:** Initialize and close sessions in the sequence setup and cleanup code modules, not in test steps.
- **Target C# 7.3 / .NET Framework 4.8:** Don't use language features that this target doesn't support.

## Common Pitfalls

| Pitfall | Consequence | Recommendation |
|---------|-------------|----------------|
| Setting properties one at a time | Extra driver calls and slower tests | Use settings objects |
| Not calling `Commit()` | Configuration errors show up late, during acquisition | Commit after configuring |
| Trigger level outside the vertical range | Trigger never fires and the fetch times out | Check trigger levels against range and offset |
| No `Abort()` after a failed fetch | Instrument stays running and later steps fail | Use `try`/`catch` with `Abort()` and `throw;` |
| Fixed site or pin loops | Code breaks when the site count changes | Use `PinSiteData<T>` and bundle operations |
| Timeout too long | Failing parts are slow to test | Size the timeout for the expected signal |
