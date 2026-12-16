# Time Measurement Unit (TMU)

Digital Instrument Abstraction allows you to use the Time Measurement Unit (TMU) of an NI Digital Pattern Instrument to make timing measurements on digital pins, such as:

- Period measurements
- Pulse width measurements
- Duty cycle measurements
- Rise time measurements
- Fall time measurements
- Skew measurements

The TMU measures the time between digital events. These events can occur on the same pin or on different pins. The Semiconductor Test Library (STL) handles the pin and site awareness for TMU operations. It assigns the limited TMU resources of each instrument to the target pins and sites. It returns the measurement results as `PinSiteData`.

> [!NOTE]
> Supported in the Semiconductor Test Library 26.5 NuGet package or later.
>
> TMU measurements require STS Software 26.5.0 or later. The Semiconductor Test Library remains compatible with earlier versions of STS Software, but TMU measurements are not available with them.

## TMU Overview

Each TMU has three primary inputs:

- Arm
- Start
- Stop

After the arm condition is satisfied, the TMU records the time of the digital transitions at the start and stop inputs. It uses these times to produce a single sample, which is the time difference between the stop event and the start event.

```mermaid
flowchart LR
    arm["Arm"] --> tmu["TMU"]
    start["Start"] --> tmu
    stop["Stop"] --> tmu
    tmu --> sample["Sample = t(stop) - t(start)"]
```

This document uses the following terms:

- **Timestamp**: The recorded time value of a detected digital event, such as a transition on a pin.
- **Sample**: A single data point that represents the time difference between two events. A sample is calculated from a pair of timestamps (start and stop).
- **Measurement**: A collection of one or more samples acquired during a TMU measurement.

The following settings define each start and stop input:

- **Source**: The pin that the event is detected on.
- **Source event**: The comparator threshold used to detect the event, either `Voh` or `Vol`.
- **Source event polarity**: The edge used to detect the event, either rising or falling.

Because the TMU detects edges using the `Voh` and `Vol` comparator thresholds, you must configure the pin levels to match the amplitude of the signal being measured.

For more details about TMU hardware concepts, refer to the TMU programming topic in the user manual of your NI Digital Pattern Instrument.

**Related Information:**

- [PXIe-6570 User Manual: Programming TMUs](https://www.ni.com/docs/en-US/bundle/pxie-6570/page/programming-TMUs.html)
- [PXIe-6571 User Manual: Programming TMUs](https://www.ni.com/docs/en-US/bundle/pxie-6571/page/programming-TMUs.html)

## TMU Resources

TMU resources are limited per instrument module. Each 32-channel PXIe-657x Digital Pattern Instrument has **two TMUs**. All channels of that module share the two TMUs.

You need one TMU for each pin on each site that you want to measure simultaneously. The number of simultaneous measurements on a module is limited by the number of TMUs on that module, not by the number of channels. A TMU can measure only pins on the module that contains it; it cannot measure pins across modules.

> [!NOTE]
> Not all Digital Pattern Instruments support the TMU. Refer to the documentation of the NI Digital Pattern Instruments (PXIe-657x) for more details.

You can use the `GetTMUCount` method to query the total number of TMU resources available. The method returns one value for each instrument session in the `DigitalSessionsBundle` object. Each value is the total across all modules in that session.

However, you do not need to manually manage the available TMU resources across modules for multi-site testing. The Digital Instrument Abstraction of STL manages these resources automatically, as described in the next section.

### Assigning, Reserving, and Releasing TMU Resources

STL manages TMU resources in the following stages:

- **Assignment**: The `AssignTMUResources` method assigns an available TMU on the associated module to each target pin and site in the bundle. Assignment happens only in software. It does not reserve the TMU in hardware. STL records each assignment in two places:
  - Each pin-site pair in the bundle object records the TMU assigned to that pin-site pair. All other TMU methods use this record to find the TMU to operate on.
  - The list of TMUs in use, which is shared by the whole process, records only which TMUs are in use. It does not record which bundle object, pin, or site each TMU is assigned to. Only the bundle object's own record, described above, contains that information. `AssignTMUResources` uses this list to ensure that a TMU in use is not assigned again, to any pin or site in any bundle object, until the TMU is released. The TMU resources that are not in this list make up the available TMU resource pool. `AssignTMUResources` assigns only TMU resources that are both in the available TMU resource pool and are disabled in hardware.
- **Reservation**: Enabling the assigned TMU reserves the TMU in hardware. All the measurement configuration methods, such as `ConfigurePeriodMeasurement`, enable the assigned TMU, so you don't need to call `EnableTMU` separately. The `DisableTMU` method disables the assigned TMU and unreserves the TMU in hardware. The TMU configuration remains unchanged.
- **Release**: The `ClearTMUAssignment` method clears the assignment and removes the TMU from the list of TMUs in use, which returns the TMU to the available TMU resource pool. You must disable the TMU before you clear the assignment. If any assigned TMU is still enabled, this method throws an exception.

The following list shows the lifecycle of a TMU resource:

1. `AssignTMUResources`: Assigns a TMU in software.
2. `Configure...Measurement` or `EnableTMU`: Enables the TMU and reserves it in hardware.
3. `TMUInitiate`, then `FetchAveragedTMUMeasurement`: Performs the measurement.
4. `DisableTMU`: Unreserves the TMU in hardware.
5. `ClearTMUAssignment`: Releases the TMU to the available TMU resource pool.

Keep the following caveats in mind when working with TMU resources:

- **Releasing TMU resources after use.** Call `DisableTMU` and then `ClearTMUAssignment` at the end of every code module that assigns TMU resources. A TMU returns to the available TMU resource pool only when you call `ClearTMUAssignment`, or when STL releases the TMU automatically after a TMU extension method throws an exception.
  - If you do not call `DisableTMU`, the TMU remains enabled and reserved in hardware. `ClearTMUAssignment` will throw an exception for any enabled TMU. Before the exception reaches your code, STL aborts, disables, and releases the TMUs assigned to every pin in the bundle, as described in the failure cleanup caveat.
  - If you do not call `ClearTMUAssignment`, the TMU remains assigned, even though the TMU is disabled. That TMU cannot be assigned again by any bundle object, for any pin or site. Subsequent calls to `AssignTMUResources` on a different bundle object will throw an exception if the module has no remaining TMU resources available to assign. Calling `AssignTMUResources` again on the same bundle object does not fail, because the method skips pin-site pairs that already have an assigned TMU in that bundle object's record, and does not request a new TMU from the list for them.
- **Using assigned TMUs within a code module.** `AssignTMUResources` stores the TMU assigned to each pin-site pair in the `AssignedTmuContext` property of the corresponding `DigitalSitePinInfo` object. The `DigitalSitePinInfo` objects belong to the `DigitalSessionsBundle` object that `AssignTMUResources` was called on. As a result, only that bundle object can access the assignment. The pin and the instrument session do not store the assignment. Within a code module, use the same bundle object for all TMU operations, from `AssignTMUResources` through `ClearTMUAssignment`.
  - Each bundle object queried from `TSMSessionManager` contains its own `DigitalSitePinInfo` objects. A new bundle object has no assigned TMUs, even for the same pin and site. Calling `AssignTMUResources` on the new bundle object assigns a different, additional TMU from the same module. If no other TMU is free on that module, the method throws an exception.
  - Methods that operate on the assigned TMU throw an exception when called on a bundle object that has no assigned TMUs. This includes the configure, enable, initiate, fetch, and `GetTMU...` setting query methods, but not `GetTMUCount`.
- **Filtered bundles.** `FilterBySite` and `FilterByPin` copy the bundle object's record of assigned TMUs at the time the filter is applied. If you filter a bundle object after assigning TMU resources, both bundle objects refer to the same TMUs. Clearing the assignment on one of them returns the TMUs to the available TMU resource pool, but the other bundle object still refers to them and can operate on them after they are assigned elsewhere. Filter the bundle object first. Then assign, use, and release the TMU resources on the filtered bundle object.
- **Insufficient resources.** If there are not enough TMUs available on a module for all the targeted pins and sites, `AssignTMUResources` throws an exception. Before the exception reaches your code, STL releases the TMUs assigned to every pin in the bundle, as described in the failure cleanup caveat. This includes any TMUs that the failed call assigned before it ran out of resources, and any TMUs assigned to the bundle by earlier calls.
- **Failure cleanup.** If any TMU extension method throws an exception, STL aborts, disables, and releases the TMUs assigned to every pin in the bundle, not only the targeted pins. This prevents TMU resources from being stranded. When attempting to catch and recover from such exceptions, you must call `AssignTMUResources` again before retrying.

### Scaling with Sites

Each site-pin pair needs its own TMU. As a result, the number of TMUs on the module that the pins are mapped to limits the number of sites you can measure at the same time.

For example, assume a pin is mapped to the same PXIe-657x module across four sites. The module has only two TMUs, so only two of the four sites can be measured at the same time. If you call `AssignTMUResources` for all four sites at once, the method throws an exception.

Use one or more of the following approaches to work within this limit:

- **Measure in batches.** Use the `FilterBySite` or `FilterByPin` method of the `DigitalSessionsBundle` object to create a filtered bundle that does not exceed the number of available TMUs. Filter the bundle before assigning TMU resources, and complete the full assign, configure, initiate, fetch, disable, and clear sequence before processing the next batch. Alternatively, target a subset of pins within the `DigitalSessionsBundle` object by passing the `pinNames` parameter to all TMU methods when completing the full assign, configure, initiate, fetch, disable, and clear sequence.
- **Distribute pins across modules.** TMUs are allocated per module. When you design the pin map, mapping the measured pins for different sites to different modules increases the number of measurements that can run at the same time. Conversely, if you do not map pins that must use the same TMU to a single module, you cannot perform the TMU measurement. For example, the reference pin and the target pin of a skew measurement must be mapped to the same module.

> [!TIP]
> For a skew measurement, only the reference pin needs a TMU. The target pin is used as the stop source of the reference pin's TMU, so you don't need to assign a TMU to it.

## Arming

The arm input of the TMU selects the start and stop events of interest for each sample. The measurement configuration methods expose this through the `armSetting` parameter, which accepts a `TmuArmSetting` value:

- `TmuArmSetting.Immediate` (default): Arms each sample immediately. The TMU begins looking for start and stop events as soon as the measurement is initiated.
- `TmuArmSetting.StartEdge`: Arms each sample on an edge that has the same source, event, and polarity as the start source.
- `TmuArmSetting.StopEdge`: Arms each sample on an edge that has the same source, event, and polarity as the stop source.

TMU samples are signed time intervals, so the measurement result can be negative. With `TmuArmSetting.Immediate`, if the signal is free-running, the TMU might detect the stop event before the start event. If you need a positive time interval, use `TmuArmSetting.StartEdge` to set the order of the events.

## Taking a TMU Measurement

To take a TMU measurement, perform the following steps:

1. Query the `DigitalSessionsBundle` object for the target pins.
2. Assign TMU resources using the `AssignTMUResources` method.
3. Configure the measurement using one of the measurement configuration methods. This also enables and reserves the assigned TMU.
4. Initiate the measurement using the `TMUInitiate` method. This method returns immediately. It doesn't wait for the measurement to complete.
5. Fetch the averaged result using the `FetchAveragedTMUMeasurement` method. The method returns a `PinSiteData<double>` that contains the averaged time expressed in seconds for each pin and site.
6. Disable the TMU using the `DisableTMU` method, and release the assignment using the `ClearTMUAssignment` method.

### Example Usage

The following C#/.NET code snippet shows how to measure the period of a signal on a DUT's `C0` pin.

```C#
var sessionManager = new TSMSessionManager(tsmContext);
DigitalSessionsBundle digitalPins = sessionManager.Digital("C0");

// Assign a TMU resource to each pin and site in the bundle.
digitalPins.AssignTMUResources();

// Configure and enable (reserve) the assigned TMU resources.
digitalPins.ConfigurePeriodMeasurement(
    edgeType: TmuPolarity.RisingEdge,
    samplesToAcquire: 100,
    armSetting: TmuArmSetting.StartEdge);

// Initiate the measurement and fetch the averaged result.
digitalPins.TMUInitiate();
PinSiteData<double> period = digitalPins.FetchAveragedTMUMeasurement(timeoutInSeconds: 5.0);
tsmContext.PublishResults(period, publishedDataId: "Period");

// Disable the TMU resources and release them back to the available TMU resource pool.
digitalPins.DisableTMU();
digitalPins.ClearTMUAssignment();
```

## TMU Examples

The following examples demonstrate how to use the TMU extension methods:

- **Code snippets**: The [CodeSnippets/InstrumentAbstraction](https://github.com/ni/semi-test-library-dotnet/tree/main/Examples/source/CodeSnippets/InstrumentAbstraction) directory of the repository contains a code snippet for each TMU measurement type.
- **Sequence style example**: The TMU sequence style example showcases a complete working example of each TMU measurement type. Refer to the [TMU Example README](https://github.com/ni/semi-test-library-dotnet/blob/main/Examples/source/Sequence/TMU/README.md) for more details.

These examples are also installed on any system using STS Software 26.5 or later, under the following directories:

- Code snippets: `C:\Users\Public\Documents\National Instruments\NI_SemiconductorTestLibrary\Examples\CodeSnippets\InstrumentAbstraction`
- Sequence style example: `C:\Users\Public\Documents\National Instruments\NI_SemiconductorTestLibrary\Examples\Sequence\TMU`

## API Overview

STL provides high-level TMU extension methods that operate on the `DigitalSessionsBundle` class. Most methods accept an optional `pinNames` parameter, or have an overload that accepts a single `pinName`. This allows you to target a subset of the pins in the bundle. If you don't specify any pins, all pins in the bundle are targeted. If you specify pins for one method, you must specify the same pins for all subsequent TMU method calls in the same measurement workflow: assign, configure, initiate, fetch, disable, and clear.

> [!NOTE]
> Class: `TmuExtensions` \
> Namespace: `NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Digital` \
> Assembly: `NationalInstruments.SemiconductorTestLibrary.Extensions.dll`
>
> The `NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Digital.TMU` namespace defines the TMU enumeration types, such as `TmuPolarity` and `TmuArmSetting`.
>
> Refer to the API Reference for more details regarding the `TmuExtensions` class.

### Resource Management

| Method | Description |
| --- | --- |
| `AssignTMUResources` | Assigns an available TMU to each target pin and site in software. |
| `EnableTMU` | Enables and reserves the assigned TMU in hardware. |
| `DisableTMU` | Disables and unreserve the assigned TMU in hardware. The TMU configuration remains unchanged. |
| `ClearTMUAssignment` | Clears the assignment and releases the TMU back to the available TMU resource pool. |
| `GetTMUCount` | Returns the total number of TMU resources for each instrument session in the bundle. |

### Measurement Configuration

These methods configure the start and stop sources, the number of samples, and the arm setting. They also enable the assigned TMU.

| Measurement | Method | Parameter | Start Event | Stop Event |
| --- | --- | --- | --- | --- |
| Period (Rising Edge) | `ConfigurePeriodMeasurement` | `edgeType` = `TmuPolarity.RisingEdge` | Rising edge at `Voh` | Rising edge at `Voh`, on the same pin |
| Period (Falling Edge) | `ConfigurePeriodMeasurement` | `edgeType` = `TmuPolarity.FallingEdge` | Falling edge at `Vol` | Falling edge at `Vol`, on the same pin |
| Pulse Width High | `ConfigureTMUPulseWidthMeasurement` | `pulseWidthType` = `TmuPulseWidth.High` | Rising edge at `Voh` | Falling edge at `Vol`, on the same pin |
| Pulse Width Low | `ConfigureTMUPulseWidthMeasurement` | `pulseWidthType` = `TmuPulseWidth.Low` | Falling edge at `Vol` | Rising edge at `Voh`, on the same pin |
| Duty Cycle High | `ConfigureTMUDutyCycleMeasurement` | `dutyCycleType` = `TmuDutyCycle.High` | Rising edge at `Voh` | Falling edge at `Voh`, on the same pin |
| Duty Cycle Low | `ConfigureTMUDutyCycleMeasurement` | `dutyCycleType` = `TmuDutyCycle.Low` | Falling edge at `Vol` | Rising edge at `Vol`, on the same pin |
| Rise Time | `ConfigureTMURiseTimeMeasurement` | N/A | Rising edge at `Vol` | Rising edge at `Voh`, on the same pin |
| Fall Time | `ConfigureTMUFallTimeMeasurement` | N/A | Falling edge at `Voh` | Falling edge at `Vol`, on the same pin |
| Skew (Rising Edge) | `ConfigureTMUSkewMeasurement` | `edgeType` = `TmuPolarity.RisingEdge` | Rising edge at `Voh`, on the reference pin | Rising edge at `Voh`, on the target pin |
| Skew (Falling Edge) | `ConfigureTMUSkewMeasurement` | `edgeType` = `TmuPolarity.FallingEdge` | Falling edge at `Vol`, on the reference pin | Falling edge at `Vol`, on the target pin |

> [!NOTE]
> The duty cycle measurement returns the time that the signal spends in the high or low state expressed in seconds. The measurement does not return a percentage. To express the result as a ratio, divide it by the period of the signal.

For skew measurements, a positive result means the target edge occurs after the reference edge, and a negative result means it occurs before.

### Measurement Execution

| Method | Description |
| --- | --- |
| `TMUInitiate` | Validates the configuration and starts the measurement. Returns immediately. |
| `FetchAveragedTMUMeasurement` | Returns the averaged result expressed in seconds as `PinSiteData<double>`. |
| `TMUAbort` | Aborts any in-progress measurement. Does not affect the configuration or reservation state. |

### Individual Setting Configuration and Queries

For use cases that the measurement configuration methods don't cover, you can configure each TMU setting individually, and then enable the TMU using `EnableTMU`. These methods include:

- `ConfigureTMUStartSource`
- `ConfigureTMUStopSource`
- `ConfigureTMUStartSourceEvent`
- `ConfigureTMUStopSourceEvent`
- `ConfigureTMUStartSourceEventPolarity`
- `ConfigureTMUStopSourceEventPolarity`
- `ConfigureTMUArmType`
- `ConfigureTMUEdgeArmSource`
- `ConfigureTMUEdgeArmSourceEvent`
- `ConfigureTMUEdgeArmPolarity`
- `ConfigureTMUSamplesToAcquire`
- `ConfigureTMUSampleTimeout`

Each setting has a corresponding `GetTMU...` method that returns the current value of the setting for each pin and site as `PinSiteData`. For example, `GetTMUStartSource`, `GetTMUEnabled`, and `GetTMUSampleTimeout`.

## Low-Level TMU Programming

If you need TMU capabilities that the `TmuExtensions` methods don't expose, you can program the TMU directly using the TMU .NET API of the NI-Digital Pattern Driver. Call the appropriate driver-level API methods on the underlying NI-Digital session by using the `Do` methods of the `ParallelExecution` class, in the same way as other low-level driver calls.

**Related Information:**

- [Making Low-Level Driver Calls](advanced/MakingLowLevelDriverCalls.md)
- [NI-Digital Pattern Driver C#.NET API Reference: DigitalTmu Class](https://www.ni.com/docs/en-US/bundle/ni-digital-pattern-csharp-api-ref/page/nationalinstruments-modularinstruments-nidigital-digitaltmu.html)

> [!NOTE]
> Low-level TMU programming requires STS Software 26.5.0 or later, which includes the TMU .NET API of the NI-Digital Pattern Driver.
>
> Namespace: `NationalInstruments.ModularInstruments.NIDigital`
>
> Refer to the [NI-Digital Pattern Driver C#.NET API Reference](https://www.ni.com/docs/en-US/bundle/ni-digital-pattern-csharp-api-ref/page/api-reference.html) for more details regarding the TMU classes and methods provided by the NI-Digital Pattern Driver's .NET API.

The NI-Digital Pattern Driver provides the following TMU classes:

| Class | Description |
| --- | --- |
| `NationalInstruments.ModularInstruments.NIDigital.DigitalTmuCollection` | Provides access to the TMUs of an NI-Digital session through the `NIDigital.Tmu` property. Use the `GetTmu` method to get the `DigitalTmu` object for a TMU context, such as `"PXI1Slot2/tmu0"`. |
| `NationalInstruments.ModularInstruments.NIDigital.DigitalTmu` | Configures and operates a single TMU. Provides the `Enabled`, `SamplesToAcquire`, `SampleTimeout`, and `ArmType` properties. Provides the `Start`, `Stop`, and `EdgeArm` configuration objects. Provides the `Initiate`, `Abort`, and `FetchAveragedMeasurement` methods. |
| `NationalInstruments.ModularInstruments.NIDigital.DigitalTmuSource` | Configures the start or stop source of a TMU: `Source`, `SourceEvent`, `SourceEventPolarity`, and `InputDebounceTime`. |
| `NationalInstruments.ModularInstruments.NIDigital.DigitalTmuEdgeArm` | Configures the edge arm source of a TMU: `Source`, `SourceEvent`, and `Polarity`. |

### Translating Extension Method Types

Some types that you pass to the `TmuExtensions` methods are specific to the Semiconductor Test Library. They have no equivalent in the driver, so you must translate them into the individual TMU settings when you program the TMU at a lower level.

| Extension Method Type | Driver Settings |
| --- | --- |
| `TmuArmSetting.Immediate` | `ArmType` = `TmuArmType.Immediate` |
| `TmuArmSetting.StartEdge` | `ArmType` = `TmuArmType.Edge`. The `EdgeArm` source, event, and polarity match those of the start source. |
| `TmuArmSetting.StopEdge` | `ArmType` = `TmuArmType.Edge`. The `EdgeArm` source, event, and polarity match those of the stop source. |
| `TmuPulseWidth`, `TmuDutyCycle` | The start and stop sources, events, and polarities listed in the [Measurement Configuration](#measurement-configuration) table. |

The `TmuSourceEvent`, `TmuPolarity`, and `TmuArmType` enumerations of the Semiconductor Test Library use the same names and values as the corresponding driver enumerations. If you need to pass a value returned by a `GetTMU...` extension method to the driver, cast it to the driver enumeration type.

### Resolving Type Name Conflicts

The `NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Digital.TMU` namespace contains types with the same names as the driver TMU types, such as `DigitalTmu`, `TmuPolarity`, and `TmuSourceEvent`. If your code file includes using directives for both this namespace and the `NationalInstruments.ModularInstruments.NIDigital` namespace, the compiler reports an ambiguous reference error.

> [!NOTE]
> The `TmuExtensions` methods use the `DigitalTmuCollection`, `DigitalTmu`, `DigitalTmuSource`, and `DigitalTmuEdgeArm` classes in the Semiconductor Test Library namespace internally. They are not intended for use in your code, and they will be removed in a future release. Use the driver TMU classes instead.

To avoid the conflict, use one of the following approaches:

- If your code file only uses the driver TMU types, don't include a using directive for the `NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Digital.TMU` namespace.
- If your code file also passes TMU enumerations to the `TmuExtensions` methods, use an alias for the Semiconductor Test Library namespace, and qualify those enumerations with the alias. For example:

```C#
using NationalInstruments.ModularInstruments.NIDigital;
using StlTmu = NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Digital.TMU;

digitalPins.ConfigurePeriodMeasurement(StlTmu.TmuPolarity.RisingEdge, samplesToAcquire: 100, armSetting: StlTmu.TmuArmSetting.StartEdge);
```

### Managing TMU Resources in Low-Level Code

Use the `AssignTMUResources` and `ClearTMUAssignment` extension methods to manage TMU resources, even when you program the TMU using the driver APIs. This keeps the resources used by your code consistent with the resources used by the extension methods. After you call `AssignTMUResources`, you can read the TMU context assigned to each pin and site from the `AssignedTmuContext` property of the `DigitalSitePinInfo` class, and then pass the TMU context to the `NIDigital.Tmu.GetTmu` method.

Don't select a TMU yourself from the list returned by the `GetDisabledTmuContexts` method.

Unlike the extension methods, the driver APIs do not provide automatic cleanup. If a driver call throws an exception, STL does not abort, disable, or release the TMU. You must handle the exception and release the TMU resources yourself. To see how the extension methods handle these failures, refer to the [source code of the TMU extension methods](https://github.com/ni/semi-test-library-dotnet/blob/main/SemiconductorTestLibrary.Extensions/source/InstrumentAbstraction/Digital/TMU/TmuExtensions.cs) in the main branch of the STL repository.

### Low-Level Example

The following C#/.NET code snippet configures a period measurement using the driver TMU APIs. It produces the same configuration as calling `ConfigurePeriodMeasurement` with `TmuPolarity.RisingEdge` and `TmuArmSetting.StartEdge`. The code uses the extension methods to manage resources and to initiate and fetch the measurement.

```C#
using NationalInstruments.ModularInstruments.NIDigital;
using NationalInstruments.SemiconductorTestLibrary.Common;
using NationalInstruments.SemiconductorTestLibrary.DataAbstraction;
using NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction;
using NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Digital;

var sessionManager = new TSMSessionManager(tsmContext);
DigitalSessionsBundle digitalPins = sessionManager.Digital("C0");

digitalPins.AssignTMUResources();
try
{
    digitalPins.Do((sessionInfo, sitePinInfo) =>
    {
        string tmuContext = ((DigitalSitePinInfo)sitePinInfo).AssignedTmuContext;
        DigitalTmu tmu = sessionInfo.Session.Tmu.GetTmu(tmuContext);
        string channel = sitePinInfo.IndividualChannelString;

        tmu.Start.Source = channel;
        tmu.Start.SourceEvent = TmuSourceEvent.Voh;
        tmu.Start.SourceEventPolarity = TmuPolarity.RisingEdge;
        tmu.Stop.Source = channel;
        tmu.Stop.SourceEvent = TmuSourceEvent.Voh;
        tmu.Stop.SourceEventPolarity = TmuPolarity.RisingEdge;
        tmu.SamplesToAcquire = 100;

        // TmuArmSetting.StartEdge translates to an edge arm that matches the start source.
        tmu.ArmType = TmuArmType.Edge;
        tmu.EdgeArm.Source = channel;
        tmu.EdgeArm.SourceEvent = TmuSourceEvent.Voh;
        tmu.EdgeArm.Polarity = TmuPolarity.RisingEdge;

        // Enabling the TMU reserves it in hardware.
        tmu.Enabled = true;
    });
}
catch
{
    // Driver calls don't release TMU resources on failure.
    digitalPins.DisableTMU();
    digitalPins.ClearTMUAssignment();
    throw;
}

digitalPins.TMUInitiate();
PinSiteData<double> period = digitalPins.FetchAveragedTMUMeasurement(timeoutInSeconds: 5.0);
tsmContext.PublishResults(period, publishedDataId: "Period");

digitalPins.DisableTMU();
digitalPins.ClearTMUAssignment();
```
