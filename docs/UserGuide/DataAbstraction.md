# Data Abstraction

The Semiconductor Test Library provides Pin- and Site-Aware data types to simplify how you configure instrumentation and manage returned measurement results. The high-level extension methods both return and accept these types as input parameters. This abstracts your need to manage confusing array manipulations or translate between instrument- and channel-formatted data to pin- and site-formatted data. Basic math functions can also be operated on these types.

## Pin- and Site-Aware Data Types

---

### SiteData

Class: `SiteData<T>` \
Namespace: `NationalInstruments.SemiconductorTestLibrary.DataAbstraction`

Defines an object containing values for one or more sites, where `T` can be passed as any data type.

This type is returned from methods in the Semiconductor Test Library where there may be a unique per-site value. This type can also be passed as an input parameter to some Semiconductor Test Library methods when there is a unique per-site value to operate with.

The `SiteData` object exposes basic methods for extracting a single site value or a subset of values. In release 26.5.0 or later, you can also add and remove sites and set values after the object is created. For more information, refer to [Working with SiteData](DataAbstraction/WorkingWithSiteData.md). Additionally, you can perform frequently used [mathematical operations](MathOperations/MathOperationsWithSiteData.md) on a `SiteData` object for the most commonly used data types.

> [!NOTE]
> - The ability to add and remove sites and to set values after object creation is supported in STL 26.5.0 or later.
> - Refer to the API Reference for more details regarding the properties and methods exposed by the `SiteData` class.
> - Find examples of using the `SiteData` object in [STL DataAbstraction Examples](https://github.com/ni/semi-test-library-dotnet/tree/main/Examples/source/CodeSnippets/DataAbstraction).

A `SiteData` object is a dictionary of key-value pairs, where each key corresponds to a unique site number, and each value represents site-specific data for that site. This is also the observable structure when debugging a `SiteData` object at runtime in Visual Studio, as shown in the example below.

**Example of `SiteData` objects in Visual Studio at runtime (STL 26.5.0 or later):**

![ExampleOfDebuggingSiteDataInVisualStudio_26_5OrLater](../images/ExampleOfDebuggingSiteDataInVisualStudio_26_5OrLater.png)

**Example of `SiteData` objects in Visual Studio at runtime (prior to STL 26.5.0):**

![ExampleOfDebuggingSiteDataInVisualStudio](../images/ExampleOfDebuggingSiteDataInVisualStudioPriorTo26_5.png)

---

### PinSiteData

Class: `PinSiteData<T>` \
Namespace: `NationalInstruments.SemiconductorTestLibrary.DataAbstraction`

Defines an object containing values for one or more sites that are associated with a particular pin or set of pins, where `T` can be passed as any data type.

This type is returned from methods in the Semiconductor Test Library, such as measurement methods, where there may be a unique value for each pin, regardless of whether the value is the same across all sites and/or pins. This type can also be passed as an input parameter to some Semiconductor Test Library methods when there is a unique per-site, per-pin value to operate with.

The `PinSiteData` object exposes basic methods for extracting a single site value or a subset of values. In release 26.5.0 or later, you can also add and remove pins and sites and set values after the object is created. For more information, refer to [Working with PinSiteData](DataAbstraction/WorkingWithPinSiteData.md). Additionally, you can perform frequently used [mathematical operations](MathOperations/MathOperationsWithPinSiteData.md) on a `PinSiteData` object for the most commonly used data types.

> [!NOTE]
> - The ability to add and remove pins and sites and to set values after object creation is supported in STL 26.5.0 or later.
> - Refer to the API Reference for more details regarding the properties and methods exposed by the `PinSiteData` class.
> - Find examples of using the `PinSiteData` object in [STL DataAbstraction Examples](https://github.com/ni/semi-test-library-dotnet/tree/main/Examples/source/CodeSnippets/DataAbstraction).

A `PinSiteData` object is a dictionary of key-value pairs, where each key corresponds to a unique pin name, and each value is a `SiteData` object containing site-unique data for the given pin. This is also the observable structure when debugging a `PinSiteData` object at runtime in Visual Studio, as shown in the examples below.

**Example of `PinSiteData` objects in Visual Studio at runtime (STL 26.5.0 or later):**

![ExampleOfDebuggingPinSiteDataInVisualStudio_26_5OrLater](../images/ExampleOfDebuggingPinSiteDataInVisualStudio_26_5OrLater.png)

**Example of `PinSiteData` objects in Visual Studio at runtime (prior to STL 26.5.0):**

![ExampleOfDebuggingPinSiteDataInVisualStudio](../images/ExampleOfDebuggingPinSiteDataInVisualStudioPriorTo26_5.png)

## Using SiteData and PinSiteData

The following topics describe how to create, modify, access, transform, and publish `SiteData` and `PinSiteData` objects.

### Creating and Modifying Data

- [Working with SiteData](DataAbstraction/WorkingWithSiteData.md)
- [Working with PinSiteData](DataAbstraction/WorkingWithPinSiteData.md)

### Accessing and Extracting Data

- [Accessing and Extracting Site Information from SiteData and PinSiteData](DataAbstraction/AccessingAndExtractingSiteInformationFromSiteDataAndPinSiteData.md)
- [Accessing and Extracting Pin Information from PinSiteData](DataAbstraction/AccessingAndExtractingPinInformationFromPinSiteData.md)

### Transforming Data and Performing Math Operations

- [Data Transforms Using Select Method](DataAbstraction/DataTransformsUsingSelectMethod.md)
- [Math Operations with SiteData](MathOperations/MathOperationsWithSiteData.md)
- [Math Operations with PinSiteData](MathOperations/MathOperationsWithPinSiteData.md)
- [Exception Conditions for Math Operations](MathOperations/ExceptionConditionsForMathOperations.md)

### Publishing Results

- [Publishing SiteData and PinSiteData Results](DataAbstraction/PublishingSiteDataAndPinSiteDataResults.md)
