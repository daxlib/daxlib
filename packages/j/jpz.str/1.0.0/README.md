# JPZ.Str

JPZ.Str 为 Power BI 语义模型提供字符串处理函数。可以从度量值的公式文本中提取简单的文本常量，用于检查模型配置或读取主题色。

## 安装与使用

本包可独立安装，无需其他 DAX Lib 包。在 Power BI Desktop 中安装后，打开 DAX 查询视图，运行下面的示例。

```dax
EVALUATE
    ROW (
        "公式源码", JPZ.Str.Unquote ( """#188818""" ),
        "已求值的文本", JPZ.Str.Unquote ( "#188818" )
    )
```

第一列返回 `#188818`。第二列的输入没有外层双引号，返回 `BLANK()`。从模型读取公式源码时，可使用 `INFO.VIEW.MEASURES ()` 的 `[Expression]` 列。

## 函数索引

<!-- pbi-utils:functions:start -->
| 函数 | 功能 | 详细文档 |
| --- | --- | --- |
| `JPZ.Str.Unquote` | 从 DAX 公式源码中提取由一对英文双引号包围的简单文本常量。例如，主题色度量值的公式为 `"#188818"` 时，函数返回可用于条件格式的 `#188818`。 | [查看文档](https://github.com/jiaopengzi/dax-udf/blob/5aa85bb1d240cef4dd8c81dc01783ddbd12230e63b9bb449dc53011fb2f8ad08/JPZ.Str/docs/functions/JPZ.Str.Unquote.md) |
<!-- pbi-utils:functions:end -->
