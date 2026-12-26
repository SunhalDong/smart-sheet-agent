# Agent Tools (Python)

本目录用于存放下沉至工具侧的确定性处理与渲染能力（Python 3.10+）：
- `profiler`：数据结构自动探测（类型推断、空值率、取值范围、样例值、潜在关联字段）
- `loader`：大表分批读写、编码修复、日期歧义消解、前导零保护
- `formula_sandbox`：Excel 公式解析与沙箱校验（引用错误、类型不匹配、除零检测与修正建议）
- `xlsx_renderer`：基于 `openpyxl` 的原生 XLSX 生成（公式、数据验证、条件格式、图表、透视表、样式与增量刷新）
