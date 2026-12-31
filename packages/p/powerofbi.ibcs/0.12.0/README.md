# About PowerofBI.IBCS

A package of DAX user-defined functions (UDFs) for creating IBCS-guided data visualizations embedded in core Power BI visuals (matrix, button slicer, and others).

The International Business Communication Standards (IBCS) are practical proposals for the conceptual and visual design of comprehensible reports and presentations. Visit https://www.ibcs.com/ to get official information about the standards. The solution provided here is not produced, certified, authorized, or endorsed by IBCS®. The author is IBCS®-certified analyst, but not affiliated with IBCS®.

Visit https://powerofbi.org/ibcs/ to read more about this package and see interactive data visualizations created using the package.

Author: [Andrzej Leszkiewicz](https://www.linkedin.com/in/avatorl/)

## Usage Instructions

These UDFs generate charts (as SVG images) that can be embedded in core Power BI visuals such as table, matrix, button slicer, list slicer, card (new), or image (depending on the chart type).

PBIX files with examples: https://github.com/avatorl/dax-udf-svg-ibcs/tree/main/docs/pbix

➡️ Create a measure that calls one of the functions and passes all required parameters.

➡️ Change the measure's data category to "Image URL" to ensure Power BI renders the SVG images.

<img width="430" height="73" alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_data_category.png" /><br>

➡️ Then add the measure to the visual (e.g., as a table column or matrix value)

<img width="178" height="208" alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_visual_values.png" />

or use the Image section of the Format pane (e.g., button slicer).

<img width="162" height="164" alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_format_image.png" /><br>

➡️ Adjust the image height and width settings in the Format pane (tables, matrix). Use the same numbers as the `imageWidth` and `imageHeight` arguments of the function.

<img width="173" height="204" alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_format_image_size.png" /><br>

Every function carries a description of its parameters, with a usage example for each one.

## Functions included in the package

The pictures below show what the functions draw. Some are screenshots of Power BI reports; the others are the images the functions return for a small set of example numbers, placed side by side the way a table, matrix or button slicer shows them. Interactive Power BI visuals created with this package and embedded in a web page using Power BI Embedded are available at https://powerofbi.org/ibcs/.

### PowerofBI.IBCS.BarChart.AbsoluteValues

Bar chart to compare absolute values (e.g., actual year vs. previous year).

<img width="199" alt="Bars for five rows: actual year in dark grey, previous year in light grey behind, and a total" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-bar-chart-abs-values.png" /><br>

Recommended to use in Table, Matrix, Button Slicer visuals.

To show it next to `BarChart.AbsoluteVariance` on one scale, pass `syncWithAbsVariance = TRUE()` and give this chart half the image width of the variance chart (for example 175 and 350), with the same image height.

### PowerofBI.IBCS.BarChart.AbsoluteVariance

Bar chart to compare absolute variance (e.g., actual year over previous year).

<img width="244" alt="Variance bars for the same five rows: green to the right for a favorable variance, red to the left for an unfavorable one" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-bar-chart-abs-variance.png" /><br>

Recommended to use in Table, Matrix visuals.

By default the chart uses the same scale as `BarChart.AbsoluteValues`, so one unit has the same length in both charts. The optional last parameter `scaleValueExpr` sets another scale, for example to make small variances visible.

### PowerofBI.IBCS.BarChart.RelativeVariance

Pin chart to compare relative variance (e.g., actual year over previous year, in percent of the previous year).

<img width="244" alt="Pins for the same five rows showing the variance in percent of the previous year" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-bar-chart-rel-variance.png" /><br>

Recommended to use in Table, Matrix visuals.

### PowerofBI.IBCS.BarChart.WithAbsoluteVariance

Bar chart to compare absolute values (e.g., actual year vs. previous year), with absolute variance bars.

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_button_slicer_bar_chart.png" /><br>

Recommended to use in Button Slicer.

### PowerofBI.IBCS.ColumnChart.WithAbsoluteVariance

Column chart to show absolute values (e.g., actual year and previous year) and absolute variance (actual year minus previous year) on a timeline (e.g., months on the X-axis).

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-column-chart-with-abs-variance.png" /><br>

Recommended to use in Matrix, Button Slicer visuals.

### PowerofBI.IBCS.ColumnChart.AbsoluteVarianceWide

Column chart to show absolute values (e.g., actual year and previous year) and absolute variance (actual year minus previous year) on a timeline (e.g., months on the X-axis). Version with wide variance bars. Negative values are supported: they are drawn below a zero line.

<img width="684" alt="Twelve monthly columns with the previous year behind and the variance in green or red; two months are negative and drawn below the zero line" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-column-chart-with-abs-variance-wide.png" /><br>

Recommended to use in Matrix, Button Slicer visuals.

### PowerofBI.IBCS.Extras.PieChart.PctOfTotal

Small pie charts to show the percent of the total for each table or matrix row.

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-extras-pie-chart-pct-of-total.png" /><br>

Recommended to use in Table, Matrix visuals.

To strictly follow IBCS, pie charts can be disabled to output only the percent data label (in italic font style, which still requires using SVG because it is not supported natively for specific columns only). But I believe this form of pie charts deserves to exist if used together with absolute variance bars.

See Top N + Others Without Any Changes in the Data Model (using PowerofBI.IBCS): https://www.powerofbi.org/2025/12/02/top-n-others-without-any-changes-in-the-data-model/.

### PowerofBI.IBCS.ColumnChart.WithWaterfall

Chart with up to 3 tiers (timeline): column chart with absolute values, waterfall with absolute variance, and relative variance pins. The number of tiers is a parameter.

<img width="700" alt="Three tiers for twelve months: columns with actual and forecast values, a waterfall of the variance, and pins with the variance in percent" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-column-chart-with-waterfall.png" />

Recommended to use in Button Slicer visual.

One call draws one period. Month numbers 1 to 12 draw the months; month number 0 draws a column for the previous year's total and 13 a column for the actual year's total, so the waterfall can start and end at an annual column.

Two optional parameters add:

- a scaling band: a light blue area with a line at a value of your choice, the same in every period, which helps to compare charts that use different scales;
- a highlight: a background color behind one period (a month or an annual column), for example the selected or the current month.

The same chart with the annual columns (PY on the left, AC on the right), the scaling band and a highlighted month:

<img width="812" alt="The three-tier chart for a full year between a previous-year column and an actual-year column, with a light blue scaling band along the bottom and a yellow background behind August" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-column-chart-with-waterfall-annual.png" />

This function calls two hidden helper functions of the package: `ColumnChart.WaterfallMonthlyPinsUnder` for the months and `ColumnChart.WaterfallTotal` for the annual columns. Call `ColumnChart.WithWaterfall` in your measures. The only reason to call `ColumnChart.WaterfallTotal` directly is an annual column with a data label of your own.

### PowerofBI.IBCS.ColumnChart.SmallMultiple

Small multiple column charts (absolute and relative variance).

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_button_slicer_small_multiple_column_values.png" />

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_button_slicer_small_multiple_column_abs.png" />

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen_button_slicer_small_multiple_column_rel.png" />

Recommended to use in Button Slicer visual.

### PowerofBI.IBCS.ColumnChart.Stacked

Stacked column chart. Features top N ranking (default 3) with an "Other" group, highlight of selected group (with placement of the highlighted group on the bottom of the stack), and value labels inside segments.

<img alt="image" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/screen-button-slicer-stacked-column.png" />

Recommended to use in Button Slicer visual.

### PowerofBI.IBCS.Waterfall.Vertical

Vertical waterfall chart for hierarchical P&L structures.

<img width="845" alt="A profit and loss statement from revenue to gross profit, with a vertical waterfall for the previous year and one for the actual year" src="https://raw.githubusercontent.com/avatorl/dax-udf-svg-ibcs/refs/heads/main/docs/images/img-waterfall-vertical.png" />

The two chart columns above are two calls of the function, one for the previous year and one for the actual year, with the same scale.

Recommended to use in Matrix visuals.

### PowerofBI.IBCS.Helpers.Title

Not a chart: returns a title of up to three lines of text (for example: measure and unit, context, period and scenario). Use it as the title of a visual.

## Requirements

- A semantic model with compatibility level 1702 or higher.
- A current version of Power BI Desktop. DAX user-defined functions are generally available from the June 2026 release; some functions of this package have optional parameters.

## Upgrading from version 0.11.0

Version 0.12.0 changes three things that need a change in your measures:

- `BarChart.AbsoluteVariance`: the parameter `scaleValueExpr` moved from the 5th position to the end and became optional. Delete the 5th argument of an existing call to get the scale shared with `BarChart.AbsoluteValues`, or move it to the end to keep your own scale. A call that is left unchanged fails or draws a wrong chart.
- `BarChart.AbsoluteValues` with `syncWithAbsVariance = TRUE()`: give it half the image width of the paired `BarChart.AbsoluteVariance` chart (for example 175 and 350). With equal widths the two charts no longer share a scale, and no error is shown.
- `Waterfall.Vertical`: the unused parameter `level1Column` (the 8th) was removed. Delete the 8th argument of existing calls; a call that is left unchanged fails, because it passes one argument too many.

Charts that look different without a change in your measures:

- `BarChart.AbsoluteVariance`: a label that would reach the edge of the image moves inside the bar, in white.
- `BarChart.AbsoluteValues`: the scale includes the forecast value.
- `ColumnChart.AbsoluteVarianceWide`: a quarter of the height is reserved for negative values, so positive columns are a quarter shorter.
- `Waterfall.Vertical`: bars use at most 37.5% of the image width (56% before), the same as `BarChart.AbsoluteVariance` at the same image width.
- `ColumnChart.WithWaterfall`: grey connector lines without gaps between the months; month numbers 0 and 13 draw the annual columns.
- `ColumnChart.SmallMultiple`: the characters `&` and `<` in a category name no longer break the image.
- `BarChart.RelativeVariance`: a table sorted by this column is now sorted by the relative variance (before: by the absolute variance).

Many parameters got clearer names (for example `pMonth` became `monthNumber`). Arguments are passed by position, so this needs no change in your measures.

## License

This project is licensed under the MIT License.
