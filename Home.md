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
```

✅ 功能

* 按段落检测 AI 生成概率

* 输出风险等级（高风险 / 中风险 / 低风险）

📂 生成结果文件 ： `detection_results.csv` → 包含每个段落的检测概率和风险等级

### Step 2: 提取高风险段落
运行：
```bash
python extract_high_risk.py
```
✅ 功能

* 自动筛选出所有高风险段落（概率 ≥ 0.9）

📂 生成结果文件 ： `high_risk_paragraphs.txt`

* 包含所有高风险段落原文

* 附带段落编号，方便定位

* 汇总统计信息（平均概率 / 高风险比例 / 总段落数）

---

## 3. 输出文件说明

| 文件名                     | 功能说明 |
|-----------------------------|----------|
| my_thesis.txt               | 输入文件，必须为 UTF-8 编码，包含待检测的论文或文章内容 |
| detection_results.csv       | 检测结果表格，逐段列出概率和风险等级 |
| high_risk_paragraphs.txt    | 提取出的高风险段落，附带编号和统计信息 |



***

## 4. 如何更好的服用/食用？
运行`python detect_thesis_risk.py`后，生成`detection_results.csv`（可忽略此文件），
再进行`python extract_high_risk.py`，生成`high_risk_paragraphs.txt`

`high_risk_paragraphs.txt` 文件说明

### 📄 文件结构
1. **段落编号**  
   - 每个高风险段落都会标注其在原始 `my_thesis.txt` 中的行号或段落编号，方便快速定位。
    (即记事本中文字段落所对应的行数 例如：[段落编号: 12] -> `my_thesis.txt`的第12行)


2. **高风险段落原文**  
   - 原始文本内容（概率 ≥ 0.9 的段落）。  
   - 便于人工复查和改写。

3. **汇总统计信息**  
   - **总段落数**：论文中所有段落的数量。  
   - **高风险段落数**：被判定为高风险的段落数量。  
   - **高风险比例**：高风险段落占总段落的百分比。  
   - **平均概率**：所有段落的平均 AI 生成概率。

### 📊 示例内容

[段落编号: 12] 这是一个高风险段落的原文内容……

[段落编号: 45] 这是另一个高风险段落的原文内容……

--- 汇总统计 --- 
* 总段落数: 120 
* 高风险段落数: 18 
* 高风险比例: 15% 
* 平均概率: 0.62

注：配合`high_risk_paragraphs.txt`和`my_thesis.txt`进行定位，再加入Word中修改

***

## 致谢
https://github.com/YuchuanTian/AIGC_text_detector
* 在此基础上新增两个python文件 `detect_thesis_risk.py` `extract_hight_risk.py` ，提高可读性.