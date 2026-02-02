# 多平台格式转换系统

## 目标

从YouMind导出的Markdown文件 → 自动生成符合各平台要求的格式化内容(文本+图片)

---

## 一、各平台格式要求分析

### 平台对比表

| 平台 | 字数限制 | 图片数量 | 图片格式 | 标签格式 | 特殊要求 |
|------|---------|---------|---------|---------|---------|
| **X (Twitter)** | 280字符 | 最多4张 | JPG/PNG/GIF | #话题 空格分隔 | 图片会自动压缩 |
| **币安广场** | 5000字符 | 最多9张 | JPG/PNG | #标签 空格分隔 | 支持Markdown部分语法 |
| **小红书** | 1000字 | 最多9张 | JPG/PNG | #话题 换行分隔 | 第一张图是封面 |
| **微信公众号** | 无限制 | 无限制 | JPG/PNG | 无标签 | 需要图文排版 |

### 核心挑战

1. **字数限制处理** - 如何智能截断长文本
2. **图片位置** - 不同平台对图片位置的要求不同
3. **格式转换** - Markdown → 纯文本/富文本
4. **标签适配** - 不同平台的标签格式不同

---

## 二、系统架构设计

### 输入输出

```
输入:
  content.md          # YouMind导出的Markdown
  images/             # 文章配图目录
    - cover.jpg
    - chart1.png
    - photo1.jpg

输出:
  output/
    ├── x/
    │   ├── text.txt        # 280字以内的文本
    │   └── images/         # 最多4张图
    │       ├── 1.jpg
    │       └── 2.jpg
    │
    ├── binance/
    │   ├── text.txt        # 5000字以内的文本
    │   └── images/         # 最多9张图
    │       ├── 1.jpg
    │       ├── 2.jpg
    │       └── 3.jpg
    │
    └── xiaohongshu/
        ├── text.txt        # 1000字以内的文本
        └── images/         # 最多9张图,第一张是封面
            ├── cover.jpg
            ├── 1.jpg
            └── 2.jpg
```

---

## 三、核心脚本实现

### 3.1 平台格式转换器

```python
#!/usr/bin/env python3
"""
platform_formatter.py - 多平台格式转换器
"""
import os
import re
import shutil
from pathlib import Path
from typing import List, Dict
import yaml

class PlatformFormatter:
    """多平台内容格式转换器"""
    
    def __init__(self, config_path='config.yaml'):
        with open(config_path, 'r', encoding='utf-8') as f:
            self.config = yaml.safe_load(f)
        
        self.platforms = {
            'x': XFormatter(),
            'binance': BinanceFormatter(),
            'xiaohongshu': XiaohongshuFormatter(),
            'wechat': WechatFormatter()
        }
    
    def format_all(self, md_file: str, image_dir: str, output_dir: str):
        """
        转换为所有平台格式
        
        Args:
            md_file: Markdown文件路径
            image_dir: 图片目录路径
            output_dir: 输出目录路径
        """
        # 解析Markdown
        content = self._parse_markdown(md_file)
        
        # 获取图片列表
        images = self._get_images(image_dir)
        
        # 为每个平台生成格式化内容
        for platform_name, formatter in self.platforms.items():
            print(f"\n📝 正在生成 {platform_name} 格式...")
            
            platform_output = Path(output_dir) / platform_name
            platform_output.mkdir(parents=True, exist_ok=True)
            
            # 格式化文本
            formatted_text = formatter.format_text(content)
            
            # 处理图片
            formatted_images = formatter.format_images(images, platform_output / 'images')
            
            # 保存文本
            text_file = platform_output / 'text.txt'
            with open(text_file, 'w', encoding='utf-8') as f:
                f.write(formatted_text)
            
            print(f"✅ {platform_name} 格式生成完成:")
            print(f"   文本: {text_file}")
            print(f"   图片: {len(formatted_images)} 张")
    
    def _parse_markdown(self, md_file: str) -> Dict:
        """解析Markdown文件"""
        with open(md_file, 'r', encoding='utf-8') as f:
            raw_content = f.read()
        
        # 提取标题(第一个 # )
        title_match = re.search(r'^#\s+(.+)$', raw_content, re.MULTILINE)
        title = title_match.group(1) if title_match else ""
        
        # 移除标题,获取正文
        body = re.sub(r'^#\s+.+$', '', raw_content, count=1, flags=re.MULTILINE).strip()
        
        # 移除Markdown语法,获取纯文本
        plain_text = self._markdown_to_plain(body)
        
        # 提取关键词(用于生成标签)
        keywords = self._extract_keywords(plain_text)
        
        return {
            'title': title,
            'body': body,
            'plain_text': plain_text,
            'keywords': keywords,
            'raw': raw_content
        }
    
    def _markdown_to_plain(self, markdown: str) -> str:
        """Markdown转纯文本"""
        text = markdown
        
        # 移除代码块
        text = re.sub(r'```[\s\S]*?```', '', text)
        
        # 移除行内代码
        text = re.sub(r'`[^`]+`', '', text)
        
        # 移除链接,保留文本
        text = re.sub(r'\[([^\]]+)\]\([^\)]+\)', r'\1', text)
        
        # 移除图片
        text = re.sub(r'!\[([^\]]*)\]\([^\)]+\)', '', text)
        
        # 移除粗体/斜体标记
        text = re.sub(r'\*\*([^\*]+)\*\*', r'\1', text)
        text = re.sub(r'\*([^\*]+)\*', r'\1', text)
        
        # 移除标题标记
        text = re.sub(r'^#+\s+', '', text, flags=re.MULTILINE)
        
        # 移除多余空行
        text = re.sub(r'\n{3,}', '\n\n', text)
        
        return text.strip()
    
    def _extract_keywords(self, text: str) -> List[str]:
        """提取关键词(简单实现,可用NLP优化)"""
        # 这里简化处理,实际可以用jieba分词+TF-IDF
        # 暂时返回预设的Web3相关关键词
        return ['Web3', '加密货币', '区块链', 'DeFi']
    
    def _get_images(self, image_dir: str) -> List[str]:
        """获取图片列表"""
        if not os.path.exists(image_dir):
            return []
        
        image_extensions = ['.jpg', '.jpeg', '.png', '.gif']
        images = []
        
        for file in Path(image_dir).iterdir():
            if file.suffix.lower() in image_extensions:
                images.append(str(file))
        
        # 按文件名排序
        images.sort()
        return images


class XFormatter:
    """X (Twitter) 格式转换器"""
    
    MAX_LENGTH = 280
    MAX_IMAGES = 4
    
    def format_text(self, content: Dict) -> str:
        """格式化文本为X格式"""
        title = content['title']
        plain_text = content['plain_text']
        keywords = content['keywords']
        
        # 生成标签
        hashtags = ' '.join([f'#{kw}' for kw in keywords[:3]])
        
        # 计算可用字符数
        available_length = self.MAX_LENGTH - len(hashtags) - 5  # 留5个字符的缓冲
        
        # 优先使用标题+摘要
        if len(title) < available_length:
            # 标题 + 正文摘要
            summary_length = available_length - len(title) - 3  # 3个字符用于"..."
            summary = plain_text[:summary_length]
            
            # 确保不在单词中间截断(如果是英文)
            if summary and not summary[-1].isspace():
                summary = summary.rsplit(' ', 1)[0] if ' ' in summary else summary
            
            text = f"{title}\n\n{summary}..."
        else:
            # 只用标题
            text = title[:available_length] + "..."
        
        # 添加标签
        result = f"{text}\n\n{hashtags}"
        
        # 确保不超过限制
        if len(result) > self.MAX_LENGTH:
            result = result[:self.MAX_LENGTH-3] + "..."
        
        return result
    
    def format_images(self, images: List[str], output_dir: Path) -> List[str]:
        """处理图片"""
        output_dir.mkdir(parents=True, exist_ok=True)
        
        # 最多4张图
        selected_images = images[:self.MAX_IMAGES]
        
        formatted = []
        for i, img in enumerate(selected_images, 1):
            output_path = output_dir / f"{i}{Path(img).suffix}"
            shutil.copy2(img, output_path)
            formatted.append(str(output_path))
        
        return formatted


class BinanceFormatter:
    """币安广场格式转换器"""
    
    MAX_LENGTH = 5000
    MAX_IMAGES = 9
    
    def format_text(self, content: Dict) -> str:
        """格式化文本为币安广场格式"""
        title = content['title']
        body = content['body']
        keywords = content['keywords']
        
        # 币安广场支持部分Markdown,保留一些格式
        formatted_body = self._preserve_markdown(body)
        
        # 生成标签(币安广场相关)
        crypto_tags = ['加密货币', 'Web3', 'DeFi', '区块链', '币安广场']
        hashtags = '\n\n' + ' '.join([f'#{tag}' for tag in crypto_tags])
        
        # 组合内容
        full_text = f"# {title}\n\n{formatted_body}{hashtags}"
        
        # 确保不超过限制
        if len(full_text) > self.MAX_LENGTH:
            # 截断正文
            available = self.MAX_LENGTH - len(title) - len(hashtags) - 10
            formatted_body = formatted_body[:available] + "\n\n..."
            full_text = f"# {title}\n\n{formatted_body}{hashtags}"
        
        return full_text
    
    def _preserve_markdown(self, markdown: str) -> str:
        """保留部分Markdown格式"""
        # 币安广场支持:标题、粗体、列表
        # 移除不支持的:代码块、链接
        
        text = markdown
        
        # 移除代码块
        text = re.sub(r'```[\s\S]*?```', '', text)
        
        # 移除图片引用
        text = re.sub(r'!\[([^\]]*)\]\([^\)]+\)', '', text)
        
        # 保留粗体、标题、列表
        return text.strip()
    
    def format_images(self, images: List[str], output_dir: Path) -> List[str]:
        """处理图片"""
        output_dir.mkdir(parents=True, exist_ok=True)
        
        # 最多9张图
        selected_images = images[:self.MAX_IMAGES]
        
        formatted = []
        for i, img in enumerate(selected_images, 1):
            output_path = output_dir / f"{i}{Path(img).suffix}"
            shutil.copy2(img, output_path)
            formatted.append(str(output_path))
        
        return formatted


class XiaohongshuFormatter:
    """小红书格式转换器"""
    
    MAX_LENGTH = 1000
    MAX_IMAGES = 9
    
    def format_text(self, content: Dict) -> str:
        """格式化文本为小红书格式"""
        title = content['title']
        plain_text = content['plain_text']
        keywords = content['keywords']
        
        # 小红书风格:emoji + 标题 + 正文 + 标签
        emoji = "✨"  # 可以根据内容类型选择
        
        # 生成标签(小红书用换行分隔)
        hashtags = '\n\n' + '\n'.join([f'#{kw}' for kw in keywords])
        
        # 计算可用长度
        header = f"{emoji} {title}\n\n"
        available = self.MAX_LENGTH - len(header) - len(hashtags) - 10
        
        # 截取正文
        summary = plain_text[:available]
        if len(plain_text) > available:
            summary += "..."
        
        result = f"{header}{summary}{hashtags}"
        
        return result
    
    def format_images(self, images: List[str], output_dir: Path) -> List[str]:
        """处理图片(第一张作为封面)"""
        output_dir.mkdir(parents=True, exist_ok=True)
        
        if not images:
            return []
        
        # 第一张图作为封面
        cover = images[0]
        cover_output = output_dir / f"cover{Path(cover).suffix}"
        shutil.copy2(cover, cover_output)
        
        formatted = [str(cover_output)]
        
        # 其他图片(最多8张)
        for i, img in enumerate(images[1:self.MAX_IMAGES], 1):
            output_path = output_dir / f"{i}{Path(img).suffix}"
            shutil.copy2(img, output_path)
            formatted.append(str(output_path))
        
        return formatted


class WechatFormatter:
    """微信公众号格式转换器"""
    
    def format_text(self, content: Dict) -> str:
        """格式化文本为微信公众号格式(保留完整Markdown)"""
        # 微信公众号支持富文本,保留完整内容
        return content['raw']
    
    def format_images(self, images: List[str], output_dir: Path) -> List[str]:
        """处理图片(保留所有)"""
        output_dir.mkdir(parents=True, exist_ok=True)
        
        formatted = []
        for i, img in enumerate(images, 1):
            output_path = output_dir / f"{i}{Path(img).suffix}"
            shutil.copy2(img, output_path)
            formatted.append(str(output_path))
        
        return formatted


# 命令行使用
if __name__ == '__main__':
    import sys
    
    if len(sys.argv) < 3:
        print("用法: python platform_formatter.py <markdown文件> <图片目录> [输出目录]")
        print("\n示例:")
        print("  python platform_formatter.py article.md ./images ./output")
        sys.exit(1)
    
    md_file = sys.argv[1]
    image_dir = sys.argv[2]
    output_dir = sys.argv[3] if len(sys.argv) > 3 else './output'
    
    formatter = PlatformFormatter()
    formatter.format_all(md_file, image_dir, output_dir)
    
    print("\n✅ 所有平台格式生成完成!")
    print(f"📁 输出目录: {output_dir}")
```

---

### 3.2 配置文件

```yaml
# config.yaml

platforms:
  x:
    enabled: true
    max_length: 280
    max_images: 4
    hashtag_format: "#{keyword}"
    hashtag_separator: " "
    
  binance:
    enabled: true
    max_length: 5000
    max_images: 9
    hashtag_format: "#{keyword}"
    hashtag_separator: " "
    preserve_markdown: true
    
  xiaohongshu:
    enabled: true
    max_length: 1000
    max_images: 9
    hashtag_format: "#{keyword}"
    hashtag_separator: "\n"
    use_emoji: true
    
  wechat:
    enabled: false
    max_length: null  # 无限制
    max_images: null
    preserve_markdown: true

# 默认关键词(如果无法自动提取)
default_keywords:
  - Web3
  - 加密货币
  - 区块链
  - DeFi
```

---

## 四、使用示例

### 4.1 目录结构

```
my-article/
├── content.md          # YouMind导出的Markdown
└── images/             # 文章配图
    ├── cover.jpg
    ├── chart1.png
    └── photo1.jpg
```

### 4.2 执行转换

```bash
# 转换为所有平台格式
python platform_formatter.py my-article/content.md my-article/images output

# 输出结果
output/
├── x/
│   ├── text.txt
│   └── images/
│       ├── 1.jpg
│       └── 2.jpg
│
├── binance/
│   ├── text.txt
│   └── images/
│       ├── 1.jpg
│       ├── 2.jpg
│       └── 3.jpg
│
└── xiaohongshu/
    ├── text.txt
    └── images/
        ├── cover.jpg
        ├── 1.jpg
        └── 2.jpg
```

### 4.3 查看生成的文本

```bash
# X平台版本
cat output/x/text.txt

# 币安广场版本
cat output/binance/text.txt

# 小红书版本
cat output/xiaohongshu/text.txt
```

---

## 五、高级功能

### 5.1 智能图片选择

```python
class SmartImageSelector:
    """智能图片选择器"""
    
    def select_best_images(self, images: List[str], max_count: int, 
                          platform: str) -> List[str]:
        """
        根据平台特点选择最佳图片
        
        策略:
        - X: 选择最吸引眼球的图片
        - 币安: 选择包含数据/图表的图片
        - 小红书: 第一张必须是高质量封面
        """
        if platform == 'x':
            # X平台:优先选择高对比度、色彩鲜艳的图片
            return self._select_eye_catching(images, max_count)
        
        elif platform == 'binance':
            # 币安:优先选择图表、数据可视化
            return self._select_informative(images, max_count)
        
        elif platform == 'xiaohongshu':
            # 小红书:第一张必须是精美封面
            return self._select_aesthetic(images, max_count)
        
        return images[:max_count]
    
    def _select_eye_catching(self, images, max_count):
        """选择视觉冲击力强的图片"""
        # 可以用PIL分析图片的色彩饱和度、对比度
        # 这里简化处理
        return images[:max_count]
    
    def _select_informative(self, images, max_count):
        """选择信息量大的图片"""
        # 可以用OCR识别图片中的文字/数字
        # 优先选择包含图表的图片
        return images[:max_count]
    
    def _select_aesthetic(self, images, max_count):
        """选择美观的图片"""
        # 可以用美学评分模型
        # 确保第一张是最精美的
        return images[:max_count]
```

### 5.2 自动生成封面图

```python
from PIL import Image, ImageDraw, ImageFont

class CoverGenerator:
    """封面图生成器"""
    
    def generate_cover(self, title: str, output_path: str):
        """
        自动生成封面图
        
        适用场景:
        - 文章没有配图
        - 需要统一的视觉风格
        """
        # 创建画布
        width, height = 1200, 630  # 适合社交媒体的尺寸
        img = Image.new('RGB', (width, height), color='#1e3a5f')
        
        draw = ImageDraw.Draw(img)
        
        # 加载字体
        try:
            font = ImageFont.truetype('/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf', 60)
        except:
            font = ImageFont.load_default()
        
        # 绘制标题(居中)
        bbox = draw.textbbox((0, 0), title, font=font)
        text_width = bbox[2] - bbox[0]
        text_height = bbox[3] - bbox[1]
        
        x = (width - text_width) / 2
        y = (height - text_height) / 2
        
        draw.text((x, y), title, fill='white', font=font)
        
        # 保存
        img.save(output_path)
        print(f"✅ 封面图生成: {output_path}")
```

### 5.3 图片压缩和优化

```python
from PIL import Image

class ImageOptimizer:
    """图片优化器"""
    
    def optimize_for_platform(self, image_path: str, platform: str, 
                             output_path: str):
        """
        根据平台要求优化图片
        
        优化策略:
        - X: 压缩到<5MB,宽度≤1200px
        - 币安: 压缩到<10MB
        - 小红书: 压缩到<20MB,保持高质量
        """
        img = Image.open(image_path)
        
        # 根据平台调整尺寸
        if platform == 'x':
            max_width = 1200
        elif platform == 'binance':
            max_width = 1600
        elif platform == 'xiaohongshu':
            max_width = 2000
        else:
            max_width = 1200
        
        # 等比例缩放
        if img.width > max_width:
            ratio = max_width / img.width
            new_height = int(img.height * ratio)
            img = img.resize((max_width, new_height), Image.LANCZOS)
        
        # 压缩保存
        img.save(output_path, quality=85, optimize=True)
        
        print(f"✅ 图片优化完成: {output_path}")
```

---

## 六、给Claude Code的任务指令

### 任务:实现多平台格式转换器

```markdown
# 任务:实现多平台格式转换器

## 目标
从YouMind导出的Markdown文件,自动生成符合X、币安广场、小红书格式要求的内容(文本+图片)

## 需求

### 1. 核心功能
- 解析Markdown文件(提取标题、正文、关键词)
- 转换为各平台格式:
  * X: 280字以内,最多4张图
  * 币安广场: 5000字以内,最多9张图,保留部分Markdown
  * 小红书: 1000字以内,最多9张图,第一张作为封面

### 2. 图片处理
- 自动复制图片到对应平台目录
- 按平台限制选择图片数量
- 保持原始文件名或重命名为序号

### 3. 输出格式
```
output/
├── x/
│   ├── text.txt
│   └── images/
├── binance/
│   ├── text.txt
│   └── images/
└── xiaohongshu/
    ├── text.txt
    └── images/
```

## 技术要求
- Python 3.11
- 使用标准库(re, pathlib, shutil)
- 配置文件: config.yaml
- 支持命令行调用

## 使用示例
```bash
python platform_formatter.py article.md ./images ./output
```

## 交付物
1. platform_formatter.py (主脚本)
2. config.yaml (配置文件)
3. requirements.txt (依赖列表)
4. README.md (使用文档)
5. test_article.md (测试文件)

## 测试要求
请创建一个测试文章(test_article.md),包含:
- 标题
- 500字正文
- 3张测试图片

运行脚本后,验证:
- X版本是否≤280字
- 币安版本是否≤5000字
- 小红书版本是否≤1000字
- 图片是否正确复制

请开始执行。
```

---

## 七、预期输出示例

### X平台版本 (output/x/text.txt)

```
Web3社交的未来:去中心化还是伪命题?

传统社交媒体的中心化问题日益严重,Web3社交平台声称要解决这个问题。但现实是,大多数Web3社交平台仍然依赖中心化的基础设施...

#Web3 #加密货币 #区块链
```

### 币安广场版本 (output/binance/text.txt)

```
# Web3社交的未来:去中心化还是伪命题?

## 背景

传统社交媒体的中心化问题日益严重,用户数据被平台垄断,内容审查不透明,创作者收益被平台抽成。Web3社交平台声称要解决这些问题,但现实如何?

## 现状分析

**去中心化的困境**

目前的Web3社交平台,如Lens Protocol、Farcaster等,虽然在技术架构上实现了部分去中心化,但仍然面临:

1. 用户体验差 - 需要钱包、Gas费等门槛
2. 内容存储成本高 - 链上存储昂贵
3. 网络效应弱 - 用户基数小

## 未来展望

真正的Web3社交需要在去中心化和用户体验之间找到平衡...

#加密货币 #Web3 #DeFi #区块链 #币安广场
```

### 小红书版本 (output/xiaohongshu/text.txt)

```
✨ Web3社交的未来:去中心化还是伪命题?

姐妹们,今天来聊聊Web3社交!

传统社交媒体的问题大家都知道吧:数据被平台控制,内容审查不透明,创作者赚不到钱。Web3社交说要解决这些问题,但真的靠谱吗?

我研究了Lens Protocol、Farcaster这些Web3社交平台,发现了一些有意思的事情...

(篇幅限制,详细内容看我的长文👆)

#Web3
#加密货币
#区块链
#DeFi
```

---

## 八、下一步优化方向

### 优化1: AI辅助关键词提取

使用GLM-4提取更精准的关键词:

```python
def extract_keywords_with_ai(text: str) -> List[str]:
    """使用AI提取关键词"""
    prompt = f"请从以下文本中提取3-5个最重要的关键词:\n\n{text}"
    # 调用GLM-4 API
    keywords = call_glm4_api(prompt)
    return keywords
```

### 优化2: 智能摘要生成

使用AI生成更好的摘要:

```python
def generate_summary(text: str, max_length: int) -> str:
    """使用AI生成摘要"""
    prompt = f"请将以下文本压缩到{max_length}字以内,保留核心观点:\n\n{text}"
    summary = call_glm4_api(prompt)
    return summary
```

### 优化3: 图片智能选择

使用视觉AI选择最佳图片:

```python
def select_best_images_with_ai(images: List[str], platform: str) -> List[str]:
    """使用视觉AI选择最佳图片"""
    # 可以集成MiniMax的视觉模型
    # 根据平台特点选择最合适的图片
    pass
```

---

## 九、总结

### 核心价值

1. **自动化** - 一键生成所有平台格式,节省90%时间
2. **标准化** - 确保每个平台的格式都符合要求
3. **可扩展** - 轻松添加新平台支持

### 使用流程

```
YouMind创作 → 导出Markdown → 运行格式转换器 → 获得各平台格式 → 手动发布
```

下一阶段可以集成social-poster,实现自动发布。

---

## 立即开始

请将上面的"任务指令"发给Claude Code,让它开始实现这个系统!
