# 📝 使用指南

## **1. 准备输入文件**

在仓库根目录下创建一个名为 `my_thesis.txt` 的文件。
(或者Word另存为txt，并保存在此仓库目录下)

**⚠️ 注意事项：**
文件必须保存为 **UTF-8** 编码格式。
在 Word 中 另存为 `my_thesis.txt` 编码为 UTF-8。

***

## **2. 执行检测脚本**

**运行风险检测**
`python detect_thesis_risk.py`

> **功能：**
* 按段落检测 AI 生成概率。
* 输出风险等级（高风险、中风险、低风险）。

> **生成结果文件：**
`* detection_results.csv`
* 注明：包含每个段落的检测概率和风险等级。可用于后续分析或人工复查。

> **提取高风险段落**
`python extract_high_risk.py`

***



