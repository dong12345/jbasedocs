# Csv 模块

> 命名空间：`JBaseLibrary.Csv`
> 主类：`JBaseLibrary.Csv.CsvHelper`（static）
> 配套类型：`JBaseLibrary.Csv.CsvOptions`、`JBaseLibrary.Csv.CsvReadOptions`、`JBaseLibrary.Csv.CsvImportError`、`JBaseLibrary.Csv.CsvImportResult<T>`、`JBaseLibrary.Extensions.CsvExtensions`、`JBaseLibrary.Extensions.DataTableExtensions`（CSV 部分）
> 依赖：无（纯 BCL，跨平台）

本模块提供 **CSV 导入导出** 能力，基于 RFC 4180 规范实现，跨平台、不依赖 Office。

- **导出**：集合 → CSV（`byte[]` / `Stream` / 文件），DataTable → CSV
- **导入**：CSV → 集合 / DataTable（文件、字节数组、流、文本），支持惰性流式读取
- **表头**：复用 `[ExcelHeader]` 特性，与 Excel 导出共用同一套 DTO
- **转义**：含分隔符 / 引用符 / 换行的值自动包引号，内部引用符按 `""` 转义
- **值格式化**：日期、布尔、枚举、数值按类型自动处理
- **错误明细**：导入时可收集"类型转换失败 / 必填为空 / 列不存在"三类错误

---

## 1. 通用前置：定义 DTO

CSV 导出与 Excel 导出**共用同一套 DTO**，表头文本统一来自 `ExcelHeaderAttribute`：

```csharp
using JBaseLibrary.Attributes;

public class ProductDto
{
    // 列名映射：未标记时回退为 C# 属性名
    [ExcelHeader("名称")]
    public string Name { get; set; }

    [ExcelHeader("价格")]
    public decimal Price { get; set; }

    [ExcelHeader("创建时间")]
    public DateTime CreateTime { get; set; }

    // 未标记 ExcelHeader → 表头为 "Stock"
    public int Stock { get; set; }

    // bool 走 ExcelBoolean 的真/假文本（默认 "True"/"False"）
    [ExcelHeader("是否上架")]
    [ExcelBoolean(TrueText = "是", FalseText = "否")]
    public bool IsOnSale { get; set; }
}
```

**列顺序**：按属性的**声明顺序**输出（通过 `MetadataToken` 排序还原，与 Excel 导出一致）。索引器（`this[int]`）自动排除。

---

## 2. 导出

### 2.1 集合 → CSV

```csharp
using JBaseLibrary.Csv;

// 返回 byte[]（适合直接文件下载）
byte[] bytes = CsvHelper.ExportCsv(products);

// 写到任意 Stream（适合大文件 / 自定义输出）
using var fs = File.Create("products.csv");
CsvHelper.ExportCsvToStream(products, fs);

// 直接写文件（自动创建目录）
CsvHelper.ExportCsvToFile("output/products.csv", products);
```

### 2.2 自定义配置

```csharp
using JBaseLibrary.Csv;
using System.Text;

var options = new CsvOptions
{
    SeparatorCharacter = ';',                          // 欧洲格式用分号
    QuoteCharacter     = '"',
    IncludeHeader      = false,                        // 不输出表头
    Encoding           = Encoding.GetEncoding("GB2312"), // Excel 打开中文不乱码
    WriteBom           = true                          // 写 UTF-8 BOM，双击打开不乱码
};

byte[] bytes = CsvHelper.ExportCsv(products, options);
CsvHelper.ExportCsvToFile("products.csv", products, options);
```

**`CsvOptions` 字段**

| 字段 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `SeparatorCharacter` | `char` | `','` | 字段分隔符 |
| `QuoteCharacter` | `char` | `'"'` | 引用符 |
| `IncludeHeader` | `bool` | `true` | 是否输出表头行 |
| `Encoding` | `Encoding` | `Encoding.UTF8` | 输出编码 |
| `WriteBom` | `bool` | `false` | 是否写入 UTF-8 BOM（Excel 双击打开中文不乱码） |
| `BasicTypeHeaderName` | `string` | `"Value"` | 基础类型集合（`List<string>` 等）时的合成表头名 |

> **关于 BOM**：Excel 双击打开「无 BOM 的 UTF-8」CSV 时，中文会显示为乱码。
> 开启 `WriteBom = true` 后 Excel 能正确识别 UTF-8 编码。
> 但部分导入程序会把 BOM 当成第一个字段名的前缀（如 `\ufeff姓名`），这类场景请保持关闭。

### 2.3 扩展方法写法

`JBaseLibrary.Extensions` 下提供等价扩展，链式调用更顺手：

```csharp
using JBaseLibrary.Extensions;

string text   = products.ToCsvText();
byte[] bytes = products.ToCsvBytes();
products.ToCsvFile("products.csv");
products.ToCsvStream(options, outputStream);
```

### 2.4 DataTable → CSV

```csharp
using JBaseLibrary.Extensions;

var dt = new DataTable();
dt.Columns.Add("列1", typeof(string));
dt.Rows.Add("a");

string text   = dt.ToCsvText();
byte[] bytes = dt.ToCsvBytes();
dt.ToCsvFile("table.csv");
```

### 2.5 取纯文本

```csharp
using JBaseLibrary.Csv;

string text = CsvHelper.GetCsvText(products);            // 行分隔符 \r\n
string text2 = CsvHelper.GetCsvText(products, options);
```

---

## 3. 导入（读取）

### 3.1 CSV → 实体列表

四种数据来源，API 完全对称：

```csharp
using JBaseLibrary.Csv;

// 从文件路径
List<ProductDto> list1 = CsvHelper.ReadCsv<ProductDto>("products.csv");

// 从字节数组
List<ProductDto> list2 = CsvHelper.ReadCsv<ProductDto>(csvBytes);

// 从流
List<ProductDto> list3 = CsvHelper.ReadCsv<ProductDto>(csvStream);

// 从 CSV 文本
List<ProductDto> list4 = CsvHelper.ReadCsvFromText<ProductDto>(csvText);
```

### 3.2 列匹配规则

与 Excel 导入保持一致，**两级匹配**（先匹配表头名，再匹配属性名）：

| 优先级 | 匹配依据 | 说明 |
|--------|----------|------|
| 1 | `[ExcelHeader("...")]` 的 `HeaderName` | DTO 标记了特性时的表头文本 |
| 2 | C# 属性名 | 未标记特性时；也兼容外部系统用英文列名导出的 CSV |

- 匹配**默认忽略大小写**（可用 `CsvReadOptions.IgnoreCase = false` 关闭）；
- CSV 中多余的列会被忽略（不会报错）；
- DTO 中没有对应列的属性会被留空，并记录 `ColumnNotFound` 错误（可关闭）。

```csharp
// CSV 表头：Name,Price
// DTO： [ExcelHeader("名称")] public string Name { get; set; }
// → 匹配 "Name"（属性名），"价格" 的 HeaderName 匹配不上
```

### 3.3 导入配置

```csharp
using JBaseLibrary.Csv;

var options = new CsvReadOptions
{
    SeparatorCharacter   = ';',   // 欧洲格式用分号
    QuoteCharacter       = '"',
    Encoding             = Encoding.UTF8,
    HasHeader            = true,  // 首行是否表头；false 时按列位置映射到属性
    SkipBom              = true,  // 自动剥离 UTF-8 BOM（避免 "\ufeff姓名" 匹配失败）
    IgnoreCase           = true,  // 列名匹配忽略大小写
    ContinueOnError      = true,  // 类型转换失败时记录错误并继续；false 则抛异常
    ReportMissingColumns = true,  // 列缺失时是否记录 ColumnNotFound 错误
    DeduplicateHeader    = true,  // 重名列自动追加 _1 后缀
    SkipEmptyLines       = true   // 跳过空行
};

List<ProductDto> list = CsvHelper.ReadCsv<ProductDto>("products.csv", options);
```

**`CsvReadOptions` 字段**

| 字段 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `SeparatorCharacter` | `char` | `','` | 字段分隔符 |
| `QuoteCharacter` | `char` | `'"'` | 引用符 |
| `Encoding` | `Encoding` | `Encoding.UTF8` | 输入编码 |
| `HasHeader` | `bool` | `true` | 首行是否为表头；`false` 时按列位置顺序映射到属性 |
| `SkipBom` | `bool` | `true` | 是否剥离 UTF-8 BOM |
| `IgnoreCase` | `bool` | `true` | 列名匹配是否忽略大小写 |
| `ContinueOnError` | `bool` | `true` | 类型转换失败时是否继续处理 |
| `ReportMissingColumns` | `bool` | `true` | 列缺失时是否记录错误 |
| `DeduplicateHeader` | `bool` | `true` | 重名列自动去重 |
| `SkipEmptyLines` | `bool` | `true` | 是否跳过空行 |

### 3.4 带错误明细的导入

`ReadCsvWithErrors` 返回实体列表 **和** 完整错误明细，适合"导入部分成功也要告知用户哪些行有问题"的场景：

```csharp
using JBaseLibrary.Csv;

var result = CsvHelper.ReadCsvWithErrors<ProductDto>("products.csv");

if (result.HasErrors)
{
    // 按行分组格式化："第 3 行：类型转换失败：期望 Decimal，实际值 "abc""
    string text = result.Errors.FormatErrorsAsText();

    // 或逐条取
    foreach (var err in result.Errors)
    {
        Console.WriteLine(err);        // [TypeConversionFailed] 行=3 列=价格 (Price): ...
        Console.WriteLine(err.RowIndex);
        Console.WriteLine(err.ColumnName);
        Console.WriteLine(err.PropertyName);
    }
}

// 成功转换的实体（失败字段已填默认值）
List<ProductDto> items = result.Items;
```

**错误类型**

| `CsvImportErrorType` | 含义 | `RowIndex` |
|----------------------|------|-----------|
| `TypeConversionFailed` | 值无法转换为目标类型 | 数据行号（从 1 开始） |
| `RequiredFieldEmpty` | `[ExcelRequired]` 标记的属性为空 | 数据行号 |
| `ColumnNotFound` | 表头中没有对应列 | `0`（表头级别错误） |

> 转换失败的字段会被填为**默认值**：可空类型与引用类型为 `null`，值类型为其零值。

### 3.5 流式回调（不保留完整错误列表）

需要在出错时立刻响应（如立刻返回 400），但不想保留完整结果：

```csharp
using JBaseLibrary.Csv;

var list = CsvHelper.ReadCsvWithCallback<ProductDto>(stream, null, err =>
{
    // 每个错误触发一次
    Console.WriteLine(err.Message);
});
```

### 3.6 惰性（流式）读取

适合百万行级别的大文件，不会把整个文件加载到内存：

```csharp
using JBaseLibrary.Csv;

using var fs = File.OpenRead("big.csv");
foreach (var item in CsvHelper.ReadCsvEntities<ProductDto>(fs))
{
    // 逐条处理
}
```

### 3.7 CSV → DataTable

不需要预先定义 DTO 的动态场景：

```csharp
using JBaseLibrary.Csv;

DataTable dt = CsvHelper.ReadCsvToDataTable("products.csv");
DataTable dt2 = CsvHelper.ReadCsvToDataTable(csvBytes);
DataTable dt3 = CsvHelper.ReadCsvToDataTable(csvStream);
```

- 首行作为列名；
- 所有单元格值都以 `string` 形式存入（与 Excel 导入的 DataSet 行为一致）；
- `HasHeader = false` 时列名合成 `Column1`、`Column2`…

### 3.8 读取为原始字段列表

不需要 DTO、只要原始字段时：

```csharp
using JBaseLibrary.Csv;

List<IReadOnlyList<string>> records = CsvHelper.ReadCsvRecords(stream);
```

### 3.9 单行解析

只解析一行（**不支持引号内跨行**）：

```csharp
using JBaseLibrary.Csv;

IReadOnlyList<string> fields = CsvHelper.ParseLine("a,b,\"c,d\"");
// fields[0] = "a", fields[1] = "b", fields[2] = "c,d"
```

### 3.10 扩展方法写法

```csharp
using JBaseLibrary.Extensions;

List<ProductDto> list1 = csvText.ToListFromCsv<ProductDto>();
List<ProductDto> list2 = csvBytes.ToListFromCsv<ProductDto>();
List<ProductDto> list3 = csvStream.ToListFromCsv<ProductDto>();
List<ProductDto> list4 = filePath.ToListFromCsvFile<ProductDto>();

IEnumerable<ProductDto> lazy = csvStream.ReadEntitiesFromCsv<ProductDto>();

DataTable dt1 = csvBytes.ToDataTableFromCsv();
DataTable dt2 = csvStream.ToDataTableFromCsv();
```

### 3.11 解析规则（RFC 4180）

| 场景 | 行为 |
|------|------|
| 含分隔符的值 | `"含,逗号"` → `含,逗号` |
| 含引用符的值 | `"含""引号"""` → `含"引号"` |
| **引号内含换行** | 视为**同一个字段**，解析为 1 条记录，值内保留换行 |
| 引号内的分隔符 | 视为普通字符，不切分字段 |
| `\r\n` / `\r` / `\n` | 均视为记录分隔符 |
| UTF-8 BOM | 自动剥离（`SkipBom = true`） |
| 空行 | 默认跳过（`SkipEmptyLines = true`） |

> **引号内跨行是流式读取的关键优势**：底层按字符扫描而非按行读取，
> 因此 `姓名,备注` + `张三,"第一行\n第二行"` 会被正确解析为 1 条记录。

---

## 4. 值格式化规则

| 类型 | 输出格式 | 示例 |
|------|----------|------|
| `DateTime` | `yyyy-MM-dd HH:mm:ss` | `2024-01-02 03:04:05` |
| `DateTimeOffset` | `yyyy-MM-dd HH:mm:ss zzz` | `2024-01-02 03:04:05 +08:00` |
| `bool` | `[ExcelBoolean]` 的真/假文本；缺省为 `True`/`False` | `是` / `否` |
| 枚举 | 枚举名 | `Active` |
| 数值 | `InvariantCulture`（不出现千分位逗号，避免破坏 CSV 结构） | `5999.5` |
| `null` | 空字符串 | |

> **为什么数值用 InvariantCulture**：在 `zh-CN` 区域下 `1234.5` 会被格式化为 `1,234.5`，其中的逗号与分隔符冲突，会把一列拆成两列。

---

## 5. 转义规则

当字段值包含**分隔符**、**引用符**、**`\r`** 或 **`\n`** 时：

1. 整个值用引用符包裹；
2. 值内部的引用符按 CSV 规范转义为两个引用符（`""`）。

| 原始值 | 输出 |
|--------|------|
| `含,逗号` | `"含,逗号"` |
| `含"引号"` | `"含""引号"""` |
| `含换行` | `"含换行"`（值内保留真实换行） |
| `普通值` | `普通值`（不加引号） |

表头文本同样走这套转义逻辑。

---

## 6. 与 Excel 导出的差异

| 维度 | Excel 导出 | CSV 导出 |
|------|-----------|---------|
| 大标题行 | `isShowTitle` 可选 | 无此概念 |
| 标题背景色 | `titleRGB` | 无 |
| 单元格样式 | 有（边框、字体、数字格式） | 无 |
| 图片列 | `ExcelImageOptions` | 无 |
| 表头来源 | `Dictionary<表头,属性名>` 或 `[ExcelHeader]` | `[ExcelHeader]`（未标记回退属性名） |
| 列顺序 | `headerValue` 声明顺序 | 属性声明顺序 |

---

## 7. 完整示例

```csharp
using JBaseLibrary.Attributes;
using JBaseLibrary.Csv;
using System.Collections.Generic;

public class StudentDto
{
    [ExcelHeader("姓名")] public string Name { get; set; }
    [ExcelHeader("年龄")] public int Age { get; set; }
    [ExcelHeader("入学日期")] public DateTime EnrollDate { get; set; }
}

var students = new List<StudentDto>
{
    new() { Name = "张三", Age = 20, EnrollDate = new DateTime(2024, 9, 1) },
    new() { Name = "李四", Age = 21, EnrollDate = new DateTime(2024, 9, 1) }
};

// 下载用
byte[] bytes = CsvHelper.ExportCsv(students);
// 输出：
// 姓名,年龄,入学日期
// 张三,20,2024-09-01 00:00:00
// 李四,21,2024-09-01 00:00:00

// 读回来（导出 → 导入 往返一致）
List<StudentDto> restored = CsvHelper.ReadCsv<StudentDto>(bytes);
```

### 7.1 导入校验示例

```csharp
using JBaseLibrary.Csv;

var result = CsvHelper.ReadCsvWithErrors<StudentDto>("students.csv");

if (result.HasErrors)
{
    // 一次性把所有错误整理成可读文本
    string errorText = result.Errors.FormatErrorsAsText();
    // 第 3 行：类型转换失败：期望 Int32，实际值 "abc"

    // 统计
    int errorCount = result.Errors.GetErrorCount();     // 错误条数
    int errorRows  = result.Errors.GetErrorRowCount();  // 涉及的行数
}
```

---

## 8. 相关文档

- [Excel模块](8-Excel模块) — Excel 导入导出
- [扩展方法](4-扩展方法) — `ToCsvText` / `ToCsvBytes` 等扩展方法
