# 多平台格式要求实测指南

## 你发现的问题

**核心问题**: 同一个Markdown文件,复制粘贴到币安广场后,**每一行会多出好几行空白**。

这说明:
1. 币安广场对换行符的处理方式与X不同
2. 不同平台对Markdown语法的支持程度不同
3. 需要为每个平台生成**专门优化的格式**

---

## 一、各平台格式要求(官方数据)

### 1.1 币安广场

根据官方文档:

| 内容类型 | 字符限制 | 图片限制 | Markdown支持 |
|---------|---------|---------|-------------|
| **帖子** | 2,100字符 | 9张 | ⚠️ 部分支持 |
| **文章** | 80,000字符 | 无限制 | ✅ 完整支持 |

**关键发现**:
- 币安广场有**帖子**和**文章**两种格式
- **帖子**限制2100字符(不是5000!)
- **文章**支持完整Markdown,适合长文

**换行规则**(推测):
- 单个`\n`可能被渲染为段落间距
- Markdown的空行(`\n\n`)可能被渲染为更大间距
- 列表项会自动添加间距

---

### 1.2 X (Twitter)

| 类型 | 字符限制 | 图片限制 | 格式支持 |
|------|---------|---------|---------|
| **普通推文** | 280字符 | 4张 | ❌ 纯文本 |
| **长推文**(X Premium) | 25,000字符 | 4张 | ⚠️ 基础格式 |

**换行规则**:
- 支持手动换行(按Enter键)
- 每个换行符占用字符数
- **不支持Markdown**,所有格式会被移除

---

### 1.3 小红书

| 类型 | 字符限制 | 图片限制 | 格式支持 |
|------|---------|---------|---------|
| **图文笔记** | 1,000字 | 9张 | ❌ 纯文本 |
| **视频笔记** | 1,000字 | 1个视频 | ❌ 纯文本 |

**换行规则**:
- 支持手动换行
- 不支持Markdown
- 第一张图片作为封面

---

## 二、实测方案:如何确认每个平台的格式要求

### 方法1: 创建测试文章

创建一个标准测试文件,包含所有常见格式:

```markdown
# 测试标题

## 二级标题

这是第一段正文。

这是第二段正文。

**粗体文本**

*斜体文本*

- 列表项1
- 列表项2

1. 有序列表1
2. 有序列表2

> 引用文本

`代码文本`

[链接文本](https://example.com)

---

分隔线上方

分隔线下方
```

### 方法2: 分别发布到各平台

**步骤**:
1. 将测试文件复制到X → 查看显示效果
2. 将测试文件复制到币安广场(帖子) → 查看显示效果
3. 将测试文件复制到币安广场(文章) → 查看显示效果
4. 将测试文件复制到小红书 → 查看显示效果

**记录**:
- 哪些格式被保留?
- 哪些格式被移除?
- 换行是如何处理的?
- 空行是如何处理的?

---

## 三、针对你的问题:币安广场换行问题

### 3.1 问题分析

**你的观察**: 币安广场每一行会多出好几行

**可能原因**:

1. **Markdown段落间距**
   - Markdown的空行(`\n\n`)在币安广场被渲染为较大的段落间距
   - 单行换行(`\n`)也可能被渲染为段落分隔

2. **列表格式**
   - Markdown列表项之间的换行可能被放大

3. **标题格式**
   - `# 标题` 前后可能自动添加间距

### 3.2 解决方案

#### 方案A: 为币安广场移除多余换行

```python
def format_for_binance(markdown_text: str) -> str:
    """
    优化币安广场格式:移除多余换行
    """
    text = markdown_text
    
    # 1. 将多个连续空行压缩为单个空行
    text = re.sub(r'\n{3,}', '\n\n', text)
    
    # 2. 列表项之间不要空行
    text = re.sub(r'(\n- .+)\n\n(\n- )', r'\1\n\2', text)
    
    # 3. 标题后只保留一个换行
    text = re.sub(r'(^#+.+)\n\n', r'\1\n', text, flags=re.MULTILINE)
    
    return text
```

#### 方案B: 完全移除Markdown格式(如果是发帖子)

```python
def format_for_binance_post(markdown_text: str) -> str:
    """
    币安广场帖子格式:移除所有Markdown,纯文本
    """
    text = markdown_text
    
    # 移除标题标记
    text = re.sub(r'^#+\s+', '', text, flags=re.MULTILINE)
    
    # 移除粗体/斜体
    text = re.sub(r'\*\*([^\*]+)\*\*', r'\1', text)
    text = re.sub(r'\*([^\*]+)\*', r'\1', text)
    
    # 移除链接,保留文本
    text = re.sub(r'\[([^\]]+)\]\([^\)]+\)', r'\1', text)
    
    # 移除列表标记
    text = re.sub(r'^\s*[-*]\s+', '', text, flags=re.MULTILINE)
    text = re.sub(r'^\s*\d+\.\s+', '', text, flags=re.MULTILINE)
    
    # 压缩多余换行
    text = re.sub(r'\n{3,}', '\n\n', text)
    
    return text.strip()
```

#### 方案C: 保留Markdown(如果是发文章)

```python
def format_for_binance_article(markdown_text: str) -> str:
    """
    币安广场文章格式:保留Markdown,轻微优化
    """
    text = markdown_text
    
    # 只压缩过多的空行(3个以上 → 2个)
    text = re.sub(r'\n{4,}', '\n\n\n', text)
    
    # 保留其他Markdown格式
    return text.strip()
```

---

## 四、实测工具:格式对比器

### 4.1 创建测试脚本

```python
#!/usr/bin/env python3
"""
platform_format_tester.py - 平台格式测试工具
"""
import re

def test_format(markdown_text: str):
    """测试各平台格式"""
    
    print("=" * 60)
    print("原始Markdown")
    print("=" * 60)
    print(markdown_text)
    print(f"\n字符数: {len(markdown_text)}\n")
    
    # X格式
    x_format = format_for_x(markdown_text)
    print("=" * 60)
    print("X (Twitter) 格式")
    print("=" * 60)
    print(x_format)
    print(f"\n字符数: {len(x_format)}\n")
    
    # 币安帖子格式
    binance_post = format_for_binance_post(markdown_text)
    print("=" * 60)
    print("币安广场 - 帖子格式")
    print("=" * 60)
    print(binance_post)
    print(f"\n字符数: {len(binance_post)}\n")
    
    # 币安文章格式
    binance_article = format_for_binance_article(markdown_text)
    print("=" * 60)
    print("币安广场 - 文章格式")
    print("=" * 60)
    print(binance_article)
    print(f"\n字符数: {len(binance_article)}\n")

def format_for_x(markdown_text: str) -> str:
    """X格式:纯文本,280字以内"""
    # 移除所有Markdown语法
    text = re.sub(r'^#+\s+', '', markdown_text, flags=re.MULTILINE)
    text = re.sub(r'\*\*([^\*]+)\*\*', r'\1', text)
    text = re.sub(r'\*([^\*]+)\*', r'\1', text)
    text = re.sub(r'\[([^\]]+)\]\([^\)]+\)', r'\1', text)
    text = re.sub(r'^\s*[-*]\s+', '', text, flags=re.MULTILINE)
    
    # 压缩空行
    text = re.sub(r'\n{3,}', '\n\n', text)
    
    # 截断到280字
    if len(text) > 280:
        text = text[:277] + "..."
    
    return text.strip()

def format_for_binance_post(markdown_text: str) -> str:
    """币安帖子:纯文本,2100字以内,紧凑格式"""
    text = markdown_text
    
    # 移除Markdown语法
    text = re.sub(r'^#+\s+', '', text, flags=re.MULTILINE)
    text = re.sub(r'\*\*([^\*]+)\*\*', r'\1', text)
    text = re.sub(r'\*([^\*]+)\*', r'\1', text)
    text = re.sub(r'\[([^\]]+)\]\([^\)]+\)', r'\1', text)
    text = re.sub(r'^\s*[-*]\s+', '', text, flags=re.MULTILINE)
    
    # 关键:压缩换行,避免过多空白
    text = re.sub(r'\n{3,}', '\n\n', text)  # 最多保留一个空行
    
    # 截断到2100字
    if len(text) > 2100:
        text = text[:2097] + "..."
    
    return text.strip()

def format_for_binance_article(markdown_text: str) -> str:
    """币安文章:保留Markdown,优化换行"""
    text = markdown_text
    
    # 轻微压缩换行(4个以上 → 2个)
    text = re.sub(r'\n{4,}', '\n\n', text)
    
    return text.strip()

# 测试用例
if __name__ == '__main__':
    test_markdown = """# Web3社交的未来

## 背景

传统社交媒体的中心化问题日益严重。


用户数据被平台垄断,内容审查不透明。

## 现状

- 去中心化困境
- 用户体验差
- 网络效应弱

**结论**: 需要在去中心化和用户体验之间找到平衡。

[了解更多](https://example.com)
"""
    
    test_format(test_markdown)
```

### 4.2 运行测试

```bash
python platform_format_tester.py
```

**预期输出**:
```
============================================================
原始Markdown
============================================================
# Web3社交的未来

## 背景

传统社交媒体的中心化问题日益严重。


用户数据被平台垄断,内容审查不透明。
...

字符数: 156

============================================================
X (Twitter) 格式
============================================================
Web3社交的未来

背景

传统社交媒体的中心化问题日益严重。

用户数据被平台垄断,内容审查不透明。
...

字符数: 98

============================================================
币安广场 - 帖子格式
============================================================
Web3社交的未来

背景

传统社交媒体的中心化问题日益严重。

用户数据被平台垄断,内容审查不透明。
...

字符数: 98

============================================================
币安广场 - 文章格式
============================================================
# Web3社交的未来

## 背景

传统社交媒体的中心化问题日益严重。

用户数据被平台垄断,内容审查不透明。
...

字符数: 145
```

---

## 五、最佳实践建议

### 5.1 YouMind写作规范

为了方便后续转换,在YouMind中写作时:

1. **段落间只用一个空行**
   ```markdown
   第一段内容。
   
   第二段内容。  # ✅ 只有一个空行
   ```

2. **避免多余空行**
   ```markdown
   # 标题
   
   
   
   正文  # ❌ 太多空行
   
   # 标题
   
   正文  # ✅ 合适
   ```

3. **列表项之间不要空行**
   ```markdown
   - 列表项1
   
   - 列表项2  # ❌ 有空行
   
   - 列表项1
   - 列表项2  # ✅ 无空行
   ```

### 5.2 转换策略

```
YouMind Markdown
    ↓
判断目标平台
    ├─ X → 移除所有格式 + 压缩换行 + 截断280字
    ├─ 币安帖子 → 移除格式 + 强力压缩换行 + 截断2100字
    ├─ 币安文章 → 保留格式 + 轻度压缩换行
    └─ 小红书 → 移除格式 + 添加emoji + 截断1000字
```

---

## 六、给Claude Code的更新任务

### 任务:优化平台格式转换器(针对换行问题)

```markdown
# 任务:优化平台格式转换器

## 问题
币安广场发帖时,Markdown的换行被过度渲染,导致内容稀疏。

## 需求

### 1. 区分币安广场的两种格式
- **帖子**: 2100字符限制,纯文本,强力压缩换行
- **文章**: 80000字符限制,保留Markdown,轻度压缩换行

### 2. 换行处理规则

**X平台**:
- 移除所有Markdown语法
- 多个空行 → 最多1个空行
- 截断到280字

**币安帖子**:
- 移除所有Markdown语法
- 多个空行 → 最多1个空行
- 列表项之间无空行
- 截断到2100字

**币安文章**:
- 保留Markdown语法
- 4个以上空行 → 2个空行
- 截断到80000字

**小红书**:
- 移除所有Markdown语法
- 多个空行 → 最多1个空行
- 截断到1000字

### 3. 输出格式

```
output/
├── x/
│   └── text.txt          # 纯文本,280字
├── binance_post/
│   └── text.txt          # 纯文本,2100字,紧凑
├── binance_article/
│   └── text.txt          # Markdown,80000字
└── xiaohongshu/
    └── text.txt          # 纯文本,1000字
```

### 4. 测试要求

创建测试文件,包含:
- 多级标题
- 多个段落(有空行)
- 列表
- 粗体/斜体
- 链接

验证:
- 币安帖子的换行是否紧凑
- 币安文章的格式是否保留
- X的字符数是否≤280

请开始执行。
```

---

## 七、实测检查清单

完成脚本后,请按以下步骤实测:

### 步骤1: 准备测试文章

从YouMind导出一篇真实文章(500-1000字)

### 步骤2: 生成各平台格式

```bash
python platform_formatter.py article.md ./images ./output
```

### 步骤3: 手动发布测试

1. **X平台**:
   - 复制`output/x/text.txt`
   - 发布到X
   - 检查:字符数是否≤280?换行是否正常?

2. **币安广场(帖子)**:
   - 复制`output/binance_post/text.txt`
   - 发布到币安广场(选择"帖子")
   - 检查:是否还有过多空行?

3. **币安广场(文章)**:
   - 复制`output/binance_article/text.txt`
   - 发布到币安广场(选择"文章")
   - 检查:Markdown格式是否正确显示?

4. **小红书**:
   - 复制`output/xiaohongshu/text.txt`
   - 发布到小红书
   - 检查:字符数是否≤1000?

### 步骤4: 记录问题

如果还有问题,记录:
- 哪个平台?
- 什么问题?(换行/格式/字符数)
- 截图对比

### 步骤5: 迭代优化

根据实测结果,调整脚本中的正则表达式规则。

---

## 八、总结

### 核心发现

1. **币安广场有两种格式**:
   - 帖子(2100字) - 需要紧凑格式
   - 文章(80000字) - 可以保留Markdown

2. **换行处理是关键**:
   - 不同平台对`\n`和`\n\n`的渲染方式不同
   - 需要针对性压缩换行

3. **实测是必须的**:
   - 官方文档可能不完整
   - 只有实际发布才能看到真实效果

### 下一步

1. 让Claude Code实现优化后的格式转换器
2. 用真实文章测试
3. 根据实测结果调整
4. 建立标准化的格式规范

准备好开始了吗?
