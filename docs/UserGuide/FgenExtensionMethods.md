# FGen Extension Methods

The Semiconductor Test Library (STL) provides high-level extension methods for the `FgenSessionsBundle` class to configure, control, and generate standard waveforms on NI-FGEN (function generator) instruments.
These methods operate across all instrument sessions, pins, and sites in the bundle. Configuration methods apply settings to each channel mapped in the bundle, while control methods operate on the instrument session.

Standard waveform generation supports the following waveforms types:

- Sine
- Square
- Triangle
- Ramp Up
- Ramp Down
- DC
- Noise

> [!NOTE]
> User defined and arbitrary waveform types are not currently supported by STL.

The extension methods are defined in the `NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Fgen` namespace. You will need to add both of the following `using` directives to your code source files to get access to both the extensions and abstractions for FGen, including the `TSMSessionManager` methods required to create `FgenSessionsBundle` objects associated with FGen pins.

```C#
using NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction;
using NationalInstruments.SemiconductorTestLibrary.InstrumentAbstraction.Fgen;
```

## Creating an FGen Sessions Bundle

Use the `Fgen` method of the `TSMSessionManager` to create an `FgenSessionsBundle` object for the required pins or pin groups.

```C#
TSMSessionManager sessionManager = new TSMSessionManager(tsmContext);
FgenSessionsBundle fgenBundle = sessionManager.Fgen(pinsOrPinGroups);
```

> [!IMPORTANT]
> Channels that belong to the same FGen instrument share one driver session. All pins mapping to an instrument must be included in the same bundle. Creating multiple bundles that share a channel, or a bundle that contains only some of the channels of an instrument, is not supported and will result in the TSMSessionManager.Fgen method throwing an NISemiconductorTestException. For the supported Pin Map and bundle configurations, refer to the [Supported Pin Map and Bundle Configurations](#supported-pin-map-and-bundle-configurations) table below.

### Limitations

Due to compatibility with older TSM versions, the current STL abstraction creates a single session per FGen instrument. Consequently, all control operations are applied at the instrument level and affect every channel associated with the session.

While channel-specific configuration is supported, channel-specific control is not. Therefore, use cases that require independent generation, triggering, initiation, abortion, or runtime control of individual channels within the same FGen instrument are not supported.

#### Supported Pin Map and Bundle Configurations

|Case | Scenario                                                                           | SessionsBundle Contains                     | Number of Instruments                                  | Number of Sites | Support Status                              | Supported Multisite Option in TestStand|
|-----|------------------------------------------------------------------------------------|---------------------------------------------|--------------------------------------------------------|-----------------|---------------------------------------------|----------------------------------------|
|1    | Only one channel is mapped in the Pin Map                                          | N/A                                         | Single or Multiple Instruments                         | Multiple sites  |  <font color="Green">**Supported**</font>   | Any of the options                     |
|2    | Multiple channels are mapped to the same pin across sites                          | All channels of a given instrument          | Single or Multiple Instruments                         | Multiple sites  |  <font color="Green">**Supported**</font>   | **One-thread only**                    |
|3    | Multiple channels are mapped to the same pin across sites                          | A subset of channels (split across bundles) | Single or Multiple Instruments                         | Multiple sites  |  <font color="Red">**Not supported**</font> | NA                                     |
|4    | Multiple channels are mapped to different pins                                     | All channels of a given instrument          | Single Instrument                                      | Single site     |  <font color="Green">**Supported**</font>   | Any of the options                     |
|5    | Multiple channels are mapped to different pins                                     | A subset of channels (split across bundles) | Single Instrument                                      | Single site     |  <font color="Red">**Not supported**</font> | NA                                     |
|6    | Multiple channels are mapped to different pins                                     | All channels of a given instrument          | Multiple Instruments (one per site)                    | Multiple sites  |  <font color="Green">**Supported**</font>   | Any of the options                     |
|7    | Multiple channels are mapped to different pins                                     | A subset of channels (split across bundles) | Multiple Instruments (one per site)                    | Multiple sites  |  <font color="Red">**Not supported**</font> | NA                                     |
|8    | Multiple channels are mapped to different pins and different sites across a module | All channels of a given instrument          | Multiple Instruments (channels straddled across sites) | Multiple sites  |  <font color="Green">**Supported**</font>   | **One-thread only**                    |
|9    | Multiple channels are mapped to different pins and different sites across a module | A subset of channels (split across bundles) | Multiple Instruments (channels straddled across sites) | Multiple sites  |  <font color="Red">**Not supported**</font> | NA                                     |

> [!IMPORTANT]
> When the scenarios involve channels from same instrument being shared across different sites, the code has to be executed in a single thread. Therefore, if a code module is called from a TestStand sequence, ensure that the Multisite Option in the TestStand step is set to **One-thread only**.

### User Recommendations

- When creating the pin map
  - Do not include connections for FGen channels that are not being used. If you are only using one channel of a multi-channel FGen instrument, ensure the 2nd channel of the instrument is not mistakenly mapped to unused pins in connection list.
  - Map channels of the same FGen instrument to DUT pins of the same site that are likely to be operated on together. Avoid mapping channels of the same FGen instrument to the same DUT pin across sites, as this configuration is not fully supported by the FilterBySite method.
  - Avoid using the second channel whenever possible. If additional FGen instruments are available and currently unused, prefer using the first channel of an unused instrument over the second channel of an instrument that is already in use.
- When creating the bundle
  - Avoid creating multiple separate bundles for different sites. This case is not supported.
  - Avoid calling `FilterBySite` when operating on an `FgenSessionsBundle` object, unless you are absolutely certain that none of the pins in the bundle map their respective sites across channels of the same FGEN instrument. For example, if the site0 connection for PinA maps to channel0, and the site1 connection for PinA maps to channel1 of the same FGEN instrument, then calling the `FilterBySite` method will throw an exception.
  - Avoid creating an `FgenSessionsBundle` from a `ISemiconductorModuleContext` instance obtained by calling `GetSiteSemiconductorModuleContexts()` or `GetSemiconductorModuleContextWithSites(int[])` in your code module, as this can result in unsupported bundle configurations and exceptions during FGen bundle creation.
  - Ensure that all pins mapping to the same instrument are included in the bundle.
  - Do not create more than one bundle for the same set of pins. Channels of the same FGen instrument share one driver session, and control methods such as `Initiate`, `Abort`, and `Reset` act on that session. Overlapping bundles would give you multiple handles to the same channels, so configuration or control applied through one bundle can unexpectedly change the state of channels that another bundle is using. `TSMSessionManager.Fgen` also rejects overlapping bundles by throwing an `NISemiconductorTestException`. Instead, create a single bundle that includes all the pins you need and reuse it.

## Disabled Site Behavior

When a site is disabled due to a site-specific failure or by the handler/prober driver, STL accounts for how the channels of a multi-channel FGen instrument are mapped across sites. If one channel is mapped to the disabled site while another is mapped to an active site, STL automatically disables the output of the channel mapped to the disabled site. This prevents unintended waveform generation on the disabled site. When the site becomes active again, STL re-enables the channel's output relay.

## Extension Methods

### Output Methods

| Method                   | Parameter Type                                   | Description                                                                                                                                       |
| -------------------------| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ConfigureOutputEnabled` | `bool`, `SiteData<bool>`, or `PinSiteData<bool>` | Enables or disables the output relay of each channel. Overloads accept the same value for all pins, per-site values, or per-pin, per-site values. |
| `ConfigureOutputMode`    | `OutputMode`                                     | Configures the output mode, such as function generation. This is a session-level setting and applies to all channels of the instrument.           |

### Standard Waveform Methods

| Method                      | Parameter Type                                                                                               | Description                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `ConfigureStandardWaveform` | `StandardWaveformSettings`, `SiteData<StandardWaveformSettings>`, or `PinSiteData<StandardWaveformSettings>` | Configures the standard waveform type, frequency, amplitude, DC offset, and start phase of each channel. |

Settings are grouped into a `StandardWaveformSettings` object before they are passed to the STL method. Create a new `StandardWaveformSettings` object using the following constructor. Properties that are not set by the user keep their previously configured values in the driver. This ensures that the settings are applied as efficiently as possible by the instrument driver.

```C#
new StandardWaveformSettings(StandardWaveform waveformFunctionType, double frequency, double amplitude, double dcOffset = 0, double startPhase = 0)
```

| Property               | Unit                 | Description                                                                                                                                     |
| ---------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `WaveformFunctionType` | None                 | The standard waveform to generate, such as Sine, Square, Triangle, Ramp Up, Ramp Down, DC, or Noise. The `User` waveform type is not supported. |
| `Frequency`            | Hertz                | The frequency of the waveform.                                                                                                                  |
| `Amplitude`            | Volts (peak-to-peak) | The peak-to-peak amplitude of the waveform.                                                                                                     |
| `DcOffset`             | Volts                | The DC offset of the waveform.                                                                                                                  |
| `StartPhase`           | Degrees              | The horizontal offset of the waveform, in degrees of one cycle.                                                                                 |

> [!TIP]
> Settings are grouped into a `StandardWaveformSettings` object before they are passed to the STL method. Properties that are not set by the user keep their previously configured values in the driver.

### Clock Methods

| Method                    | Parameter Type                      | Description                                                                          |
| ------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------ |
| `ConfigureClockMode`      | `ClockMode`                         | Configures the clock mode of the device. This is a device-level setting.             |
| `ConfigureSampleSource`   | `string`                            | Configures the sample clock source. This is a device-level setting.                  |
| `ConfigureReferenceClock` | `string` source, `double` frequency | Configures the reference clock source and frequency. This is a device-level setting. |

### Trigger and Event Methods

| Method                              | Parameter Type                                       | Description                                                                                                                                                     |
| ----------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ConfigureStartTriggerDigitalEdge`  | `string` source, `DigitalEdge`                       | Configures a digital edge start trigger from the specified source.                                                                                              |
| `ConfigureStartTriggerSoftwareEdge` | None                                                 | Configures a software edge start trigger.                                                                                                                       |
| `SendSoftwareEdgeTrigger`           | None                                                 | Sends a software edge trigger to start generation on all channels that are waiting for the trigger.                                                             |
| `ConfigureTriggerMode`              | `TriggerMode`                                        | Configures the trigger mode of the device. Values: `Single`, `Continuous`, `Stepped`, `Burst`. Only `Continuous` is supported for standard waveform generation. |
| `DisableStartTrigger`               | None                                                 | Disables the start trigger.                                                                                                                                     |
| `ExportSignal`                      | `SignalSource` signalSource, `string` outputTerminal | Exports a signal from the instrument to the specified output terminal.                                                                                          |

### Control Methods

| Method          | Return Type | Description                                                                                          |
| --------------- | ----------- | ---------------------------------------------------------------------------------------------------- |
| `Commit`        | `void`      | Commits all configured settings to the hardware so that parameter changes are immediately reflected. |
| `Initiate`      | `void`      | Starts waveform generation. This method does not wait for generation to complete.                    |
| `IsDone`        | `bool[]`    | Gets whether generation is complete, for each session in the bundle.                                 |
| `WaitUntilDone` | `void`      | Waits until generation is complete or the timeout expires. The default timeout is 10000 ms.          |
| `Abort`         | `void`      | Aborts an in-progress generation.                                                                    |

> [!NOTE]
> Control methods operate on the instrument session. Their effect applies to all enabled channels of that session, so they cannot start, stop, or wait on an individual channel.

### Utility Methods

| Method        | Description                                                          |
| ------------- | -------------------------------------------------------------------- |
| `Reset`       | Resets the session to its default state.                             |
| `ResetDevice` | Resets the device, including the hardware state of all its channels. |

## Example Usage

The following example demonstrates:

1. Setting the output mode to function generation
2. Configuring a standard sine waveform on all channels of the bundle
3. Enabling the output
4. Generating the waveform for 10 seconds
5. Aborting generation

```C#
public static void GenerateSineWaveform(ISemiconductorModuleContext tsmContext, string[] pinsOrPinGroups)
{
	TSMSessionManager sessionManager = new TSMSessionManager(tsmContext);
	FgenSessionsBundle fgenBundle = sessionManager.Fgen(pinsOrPinGroups);

	fgenBundle.ConfigureOutputMode(OutputMode.Function);
	fgenBundle.ConfigureStandardWaveform(new StandardWaveformSettings(
		waveformFunctionType: StandardWaveform.Sine,
		frequency: 1e3,
		amplitude: 1.0));
	fgenBundle.ConfigureOutputEnabled(true);

	fgenBundle.Initiate();
	PreciseWait(timeInSeconds: 10);
	fgenBundle.Abort();
}
```

There is also a sequence style example available that showcases a complete working example of generating standard waveforms on FGen instruments. Refer to the [FGenStandardWaveformGeneration Example README](https://github.com/ni/semi-test-library-dotnet/blob/main/Examples/source/Sequence/FGenStandardWaveformGeneration/README.md) for more details. This example is also installed on any system using STS Software 26.5 or later, under the following directory, `C:\Users\Public\Documents\National Instruments\NI_SemiconductorTestLibrary\Examples\Sequence\FGenStandardWaveformGeneration`.
