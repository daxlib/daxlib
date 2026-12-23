# JPZ.Color

JPZ.Color 为 Power BI 报表提供配色和条件格式函数。将指标值转换为颜色后，可以让表格或矩阵保留原始数值，同时用字体色或背景色提示指标表现。

## 安装与使用

本包依赖 `JPZ.Str`。请先在同一语义模型中安装 `JPZ.Str`，再安装 `JPZ.Color`。

假设模型已有以小数表示的度量值 `[毛利率.%]`，新建以下颜色度量值。

```dax
毛利率.颜色 =
    JPZ.Color.Sentiment ( [毛利率.%], 0.30, 0.23 )
```

在毛利率的条件格式中选择“字段值”，依据字段选 `[毛利率.颜色]`。使用默认配色时，30% 显示绿色，25% 显示橙色，20% 显示红色。

## 函数索引

<!-- pbi-utils:functions:start -->
> **安装顺序**
>
> 1. `JPZ.Str.Unquote@1.0.0`
> 2. `JPZ.Color.Sentiment@1.0.0`

| 函数 | 功能 | 详细文档 |
| --- | --- | --- |
| `JPZ.Color.Sentiment` | 根据两条阈值将指标分为 **较好、一般、较差** 三档，返回对应的颜色字符串。可将返回值用于 Power BI 的字体颜色或背景颜色条件格式。 | [查看文档](https://github.com/jiaopengzi/dax-udf/blob/55a070eababa91b110e1d8a3bb58bcce0a26f2103fb438eb7bde6834ae88aafc/JPZ.Color/docs/functions/JPZ.Color.Sentiment.md) |
<!-- pbi-utils:functions:end -->
