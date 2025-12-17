# 📝 使用指南

## ****1. 准备输入文件****

在仓库根目录下创建一个名为 `my_thesis.txt` 的文件。
(或者Word另存为txt，并保存在此仓库目录下)

**⚠️ 注意事项：**
文件必须保存为 **UTF-8** 编码格式。
在 Word 中 另存为 `my_thesis.txt` 编码为 **UTF-8**。


***


## ****2. 执行检测脚本****

### PAT1:
**运行风险检测** : `python detect_thesis_risk.py`

> **功能：**
> > * 按段落检测 AI 生成概率。
> > * 输出风险等级（高风险、中风险、低风险）。

> **生成结果文件：** : `detection_results.csv`



### PAT2:
**提取高风险段落** : `python extract_high_risk.py`
> **功能：**
> > * 自动筛选出所有高风险段落（概率 ≥ 0.9）。

> **生成结果文件：** : `high_risk_paragraphs.txt`

> * 注明：
> > * 包含所有高风险段落的原文。
> > * 附带段落编号，方便定位。
> > * 汇总统计信息
> > * 平均概率
> > * 高风险段落比例
> > * 总段落数


***

## ****3. 输出文件说明****
<html>
<body>
<!--StartFragment-->
文件名 | 功能说明
-- | --
my_thesis.txt | 输入文件，必须为 UTF-8 编码，包含待检测的论文或文章内容
detection_results.csv | 检测结果表格，逐段列出概率和风险等级
high_risk_paragraphs.txt | 提取出的高风险段落，附带编号和统计信息

<!--EndFragment-->
</body>
</html>
