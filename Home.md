# 📝 使用指南

## 1. 准备输入文件

在仓库根目录下创建一个名为 `my_thesis.txt` 的文件  
（或者在 Word 中另存为 `.txt` 并放入仓库目录）。

⚠️ **注意事项**  
- 文件必须保存为 **UTF-8 编码格式**。  
- 在 Word 中另存为时，选择编码为 **UTF-8**。  
- 每个段落换行保存，脚本会按行进行检测。  

---

## 2. 执行检测脚本

### Step 1: 风险检测
运行：
```bash
python detect_thesis_risk.py
✅ 功能

按段落检测 AI 生成概率

输出风险等级（高风险 / 中风险 / 低风险）

📂 生成结果文件

detection_results.csv → 包含每个段落的检测概率和风险等级

Step 2: 提取高风险段落
运行：
python extract_high_risk.py
✅ 功能

自动筛选出所有高风险段落（概率 ≥ 0.9）

📂 生成结果文件

high_risk_paragraphs.txt

包含所有高风险段落原文

附带段落编号，方便定位

汇总统计信息（平均概率 / 高风险比例 / 总段落数）

| 文件名 | 功能说明 |
|:-------|:---------|
| my_thesis.txt | 左对齐 |
| detection_results.csv | 左对齐 |
