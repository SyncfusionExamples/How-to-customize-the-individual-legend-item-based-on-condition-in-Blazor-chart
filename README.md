# Customize Individual Legend Items Conditionally in Syncfusion Blazor Accumulation Chart

## Overview

This sample demonstrates how to customize individual legend items in a Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts) accumulation chart based on runtime conditions. The implementation uses the [`OnLegendItemRender`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.AccumulationChartEvents.html#Syncfusion_Blazor_Charts_AccumulationChartEvents_OnLegendItemRender) event to intercept legend rendering and apply different colors and shapes to specific legend entries according to the associated browser category. This approach helps visually group related data points and improves legend readability by making important categories easier to identify. The sample uses browser usage statistics displayed in an accumulation chart and dynamically customizes each legend item before rendering.

## Features

- **Conditional legend customization** - Demonstrates how to customize individual legend items based on specific data conditions.
- **Dynamic legend styling** - Applies custom colors, icons, or formatting to legend items according to business rules.
- **Data-driven visual representation** - Enhances chart interpretation by visually distinguishing legend entries that meet defined criteria.
- **Individual legend item control** - Configures legend appearance separately for each series or data point.
- **Improved data identification** - Helps users quickly recognize important categories, thresholds, or highlighted data through customized legends.
- **Advanced Chart personalization** - Demonstrates extending the default legend behavior to meet application-specific requirements.
- **Enhanced user experience** - Makes chart legends more informative and meaningful by reflecting underlying data conditions.
- **Flexible legend configuration** - Supports implementing custom logic for legend rendering and appearance.
- **Syncfusion Chart integration** - Showcases legend customization capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`LegendCustomization.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `LegendCustomization.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

```cshtml

@using Syncfusion.Blazor.Charts

<SfAccumulationChart Title="Mobile Browser Statistics">

    <AccumulationChartSeriesCollection>
        <AccumulationChartSeries DataSource="@StatisticsDetails" XName="Browser" YName="Users" Name="Browser">
        </AccumulationChartSeries>
    </AccumulationChartSeriesCollection>
    <AccumulationChartEvents OnLegendItemRender="@LegendRender"></AccumulationChartEvents>
    <AccumulationChartLegendSettings Visible="true" Position="LegendPosition.Top"></AccumulationChartLegendSettings>

</SfAccumulationChart>

@code {

    public class Statistics
    {
        public string Browser { get; set; }
        public double Users { get; set; }
    }

    public List<Statistics> StatisticsDetails = new List<Statistics>
    {
        new Statistics { Browser = "Chrome", Users = 37 },
        new Statistics { Browser = "UC Browser", Users = 17 },
        new Statistics { Browser = "iPhone", Users = 19 },
        new Statistics { Browser = "Others", Users = 4  },
        new Statistics { Browser = "Opera", Users = 11 },
        new Statistics { Browser = "Android", Users = 12 },
    };

    public void LegendRender(AccumulationLegendRenderEventArgs args)
    {
        if(args.Text == "Chrome" || args.Text == "UC Browser")
        {
            args.Fill = "green";
            args.Shape = LegendShape.Diamond;
        }
        if (args.Text == "iPhone" || args.Text == "Android")
        {
            args.Fill = "blue";
            args.Shape = LegendShape.Circle;
        }
        if (args.Text == "Others" || args.Text == "Opera")
        {
            args.Fill = "red";
            args.Shape = LegendShape.InvertedTriangle;
        }
    }
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

![](/legend-customization.png) 

## Conclusion

We hope you enjoyed learning how to customize legend items based on conditions in Blazor Chart Component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!
