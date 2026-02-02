# 基于YouMind的多平台内容分发工作流

## 一、核心架构调整

### 原方案 vs 新方案

| 环节 | 原方案 | 新方案(YouMind) |
|------|--------|----------------|
| **素材收集** | Jina Reader + Obsidian | Obsidian / 手动收集 |
| **内容生成** | Crew AI + Claude API | **YouMind生成Markdown** |
| **质量评估** | HKR评估器(自动) | **HKR评估器(自动)** + 人工审核 |
| **内容润色** | AI去AI化 | **GLM-4/MiniMax润色** |
| **平台适配** | AI生成多版本 | **Python脚本转换** |
| **自动发布** | social-poster | **social-poster** |

---

## 二、完整工作流设计

### 工作流程图

```
你在YouMind中创作
    ↓
导出Markdown文件 (content.md)
    ↓
放入监控目录 (/content-inbox/)
    ↓
[自动触发] Python脚本检测到新文件
    ↓
1. 解析Markdown (提取标题、正文、标签)
    ↓
2. HKR质量评估 (GLM-4 API)
    ├─ 分数 >= 7.0 → 继续
    └─ 分数 < 7.0 → 发送通知,等待修改
    ↓
3. 内容润色 (MiniMax API)
    ├─ 去AI化
    ├─ 优化表达
    └─ 调整语气
    ↓
4. 平台适配
    ├─ X版本 (280字以内,添加话题标签)
    ├─ 币安版本 (添加加密货币标签)
    └─ 长文版本 (保留完整内容)
    ↓
5. 自动发布
    ├─ sp post --platforms x
    └─ sp post --platforms binance
    ↓
6. 保存记录到SQLite
    ├─ 原始内容
    ├─ HKR评分
    ├─ 发布链接
    └─ 时间戳
```

---

## 三、技术实现

### 3.1 目录结构

```
content-distribution/
├── content-inbox/              # YouMind导出文件存放目录
│   └── 2026-02-01-web3-social.md
│
├── content-processed/          # 处理后的文件
│   ├── 2026-02-01-web3-social/
│   │   ├── original.md         # 原始文件
│   │   ├── polished.md         # 润色后
│   │   ├── x-version.txt       # X平台版本
│   │   └── binance-version.txt # 币安版本
│
├── scripts/
│   ├── watcher.py              # 文件监控脚本
│   ├── hkr_evaluator.py        # HKR评估器
│   ├── content_polisher.py     # 内容润色
│   ├── platform_adapter.py     # 平台适配
│   └── publisher.py            # 发布脚本
│
├── config.yaml                 # 配置文件
├── content.db                  # SQLite数据库
└── social-poster/              # Fork的social-poster
```

### 3.2 核心脚本

#### 文件监控脚本 (watcher.py)

```python
#!/usr/bin/env python3
"""
监控content-inbox目录,自动处理新的Markdown文件
"""
import os
import time
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler
from pathlib import Path
import subprocess

class ContentHandler(FileSystemEventHandler):
    def on_created(self, event):
        if event.is_directory:
            return
        
        if event.src_path.endswith('.md'):
            print(f"📝 检测到新文件: {event.src_path}")
            time.sleep(2)  # 等待文件写入完成
            self.process_content(event.src_path)
    
    def process_content(self, filepath):
        """处理内容的完整流程"""
        print("🚀 开始处理内容...")
        
        # 1. 解析Markdown
        content = self.parse_markdown(filepath)
        
        # 2. HKR评估
        hkr_score = self.evaluate_hkr(content)
        print(f"📊 HKR评分: {hkr_score}")
        
        if hkr_score < 7.0:
            print("⚠️  质量不达标,请修改后重新提交")
            self.send_notification(f"HKR评分{hkr_score},需要改进")
            return
        
        # 3. 内容润色
        polished = self.polish_content(content)
        
        # 4. 平台适配
        x_version = self.adapt_for_x(polished)
        binance_version = self.adapt_for_binance(polished)
        
        # 5. 发布
        self.publish_to_platforms(x_version, binance_version)
        
        # 6. 保存记录
        self.save_to_database(content, hkr_score, polished)
        
        print("✅ 处理完成!")
    
    def parse_markdown(self, filepath):
        """解析Markdown文件"""
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # 提取标题(第一个#)
        lines = content.split('\n')
        title = ""
        body = []
        
        for line in lines:
            if line.startswith('# ') and not title:
                title = line.replace('# ', '').strip()
            elif line.strip():
                body.append(line)
        
        return {
            'title': title,
            'body': '\n'.join(body),
            'filepath': filepath
        }
    
    def evaluate_hkr(self, content):
        """HKR质量评估"""
        from hkr_evaluator import HKREvaluator
        evaluator = HKREvaluator(api_type='glm')
        return evaluator.evaluate(content['body'])
    
    def polish_content(self, content):
        """内容润色"""
        from content_polisher import ContentPolisher
        polisher = ContentPolisher(api_type='minimax')
        return polisher.polish(content['body'])
    
    def adapt_for_x(self, content):
        """适配X平台(280字限制)"""
        from platform_adapter import XAdapter
        adapter = XAdapter()
        return adapter.adapt(content)
    
    def adapt_for_binance(self, content):
        """适配币安广场"""
        from platform_adapter import BinanceAdapter
        adapter = BinanceAdapter()
        return adapter.adapt(content)
    
    def publish_to_platforms(self, x_version, binance_version):
        """发布到各平台"""
        # 发布到X
        subprocess.run([
            'sp', 'post',
            '--text', x_version,
            '--platforms', 'x'
        ])
        
        # 发布到币安
        subprocess.run([
            'sp', 'post',
            '--text', binance_version,
            '--platforms', 'binance'
        ])
    
    def save_to_database(self, content, hkr_score, polished):
        """保存到数据库"""
        import sqlite3
        from datetime import datetime
        
        conn = sqlite3.connect('content.db')
        cursor = conn.cursor()
        
        cursor.execute('''
            INSERT INTO contents (title, original, polished, hkr_score, created_at)
            VALUES (?, ?, ?, ?, ?)
        ''', (content['title'], content['body'], polished, hkr_score, datetime.now()))
        
        conn.commit()
        conn.close()
    
    def send_notification(self, message):
        """发送通知(可选)"""
        print(f"📢 通知: {message}")
        # 可以集成企业微信、钉钉等

if __name__ == '__main__':
    inbox_dir = Path('content-inbox')
    inbox_dir.mkdir(exist_ok=True)
    
    event_handler = ContentHandler()
    observer = Observer()
    observer.schedule(event_handler, str(inbox_dir), recursive=False)
    observer.start()
    
    print(f"👀 监控目录: {inbox_dir.absolute()}")
    print("等待新文件...")
    
    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        observer.stop()
    observer.join()
```

#### HKR评估器 (hkr_evaluator.py)

```python
"""
HKR质量评估器
H(Hook) - 钩子/开头吸引力
K(Knowledge) - 知识密度
R(Resonance) - 情感共鸣
"""
import requests
import json

class HKREvaluator:
    def __init__(self, api_type='glm'):
        self.api_type = api_type
        if api_type == 'glm':
            self.api_url = "https://open.bigmodel.cn/api/paas/v4/chat/completions"
            self.api_key = "你的GLM-4密钥"
            self.model = "glm-4-plus"
    
    def evaluate(self, content):
        """评估内容质量,返回0-10分"""
        prompt = f"""
请对以下内容进行HKR质量评估(满分10分):

H(Hook钩子) - 开头是否吸引人,能否在3秒内抓住读者注意力
K(Knowledge知识) - 信息密度是否足够,是否提供有价值的知识
R(Resonance共鸣) - 是否能引发情感共鸣,让读者产生认同感

内容:
{content}

请以JSON格式返回评分:
{{
  "h_score": 8.5,
  "k_score": 7.0,
  "r_score": 8.0,
  "total_score": 7.8,
  "feedback": "开头很吸引人,但知识密度可以更高..."
}}
"""
        
        response = requests.post(
            self.api_url,
            headers={
                "Authorization": f"Bearer {self.api_key}",
                "Content-Type": "application/json"
            },
            json={
                "model": self.model,
                "messages": [{"role": "user", "content": prompt}],
                "temperature": 0.3
            }
        )
        
        result = response.json()
        content = result['choices'][0]['message']['content']
        
        # 解析JSON
        try:
            scores = json.loads(content)
            return scores['total_score']
        except:
            return 7.0  # 默认分数
```

#### 内容润色器 (content_polisher.py)

```python
"""
内容润色器 - 去AI化,优化表达
"""
import requests

class ContentPolisher:
    def __init__(self, api_type='minimax'):
        self.api_type = api_type
        if api_type == 'minimax':
            self.api_url = "https://api.minimax.chat/v1/text/chatcompletion_v2"
            self.api_key = "你的MiniMax密钥"
            self.model = "abab6.5-chat"
    
    def polish(self, content):
        """润色内容"""
        prompt = f"""
请对以下内容进行润色,要求:
1. 去除AI生成的痕迹(如"首先"、"其次"、"总之"等套话)
2. 使用更自然、口语化的表达
3. 保持原意,但让文字更有人情味
4. 适当增加个人观点和情感色彩
5. 保持700-900字

原内容:
{content}

请直接返回润色后的内容,不要添加任何解释。
"""
        
        response = requests.post(
            self.api_url,
            headers={
                "Authorization": f"Bearer {self.api_key}",
                "Content-Type": "application/json"
            },
            json={
                "model": self.model,
                "messages": [{"role": "user", "content": prompt}],
                "temperature": 0.7
            }
        )
        
        result = response.json()
        return result['choices'][0]['message']['content']
```

#### 平台适配器 (platform_adapter.py)

```python
"""
平台适配器 - 将内容转换为各平台格式
"""

class XAdapter:
    """X平台适配器(280字限制)"""
    def adapt(self, content):
        # 提取核心观点
        lines = content.split('\n')
        core_message = lines[0][:250]  # 取前250字
        
        # 添加话题标签
        hashtags = "#Web3 #加密货币 #区块链"
        
        return f"{core_message}... {hashtags}"

class BinanceAdapter:
    """币安广场适配器"""
    def adapt(self, content):
        # 币安广场支持更长内容
        # 添加币安相关标签
        hashtags = "\n\n#加密货币 #Web3 #DeFi #区块链"
        
        return content + hashtags
```

---

## 四、使用流程

### 日常使用步骤

1. **在YouMind中创作内容**
   - 写作、思考、整理
   - 完成后导出为Markdown

2. **导出文件到监控目录**
   ```bash
   # 将YouMind导出的文件移动到inbox
   mv ~/Downloads/我的文章.md ~/content-distribution/content-inbox/
   ```

3. **自动处理(后台运行)**
   ```bash
   # 启动监控脚本(只需运行一次)
   python watcher.py
   
   # 或者设置为系统服务,开机自启
   ```

4. **查看结果**
   - 收到通知:发布成功或需要修改
   - 查看数据库:历史记录和评分

### 手动触发(可选)

```bash
# 如果不想用文件监控,也可以手动执行
python process_content.py content-inbox/我的文章.md
```

---

## 五、配置文件

### config.yaml

```yaml
# API配置
apis:
  glm:
    url: "https://open.bigmodel.cn/api/paas/v4/chat/completions"
    key: "你的GLM-4密钥"
    model: "glm-4-plus"
  
  minimax:
    url: "https://api.minimax.chat/v1/text/chatcompletion_v2"
    key: "你的MiniMax密钥"
    model: "abab6.5-chat"

# HKR评估阈值
hkr:
  min_score: 7.0
  weights:
    h: 0.35  # Hook权重
    k: 0.35  # Knowledge权重
    r: 0.30  # Resonance权重

# 平台配置
platforms:
  x:
    enabled: true
    max_length: 280
  
  binance:
    enabled: true
    max_length: 5000

# 监控目录
directories:
  inbox: "./content-inbox"
  processed: "./content-processed"
  
# 数据库
database:
  path: "./content.db"
```

---

## 六、优势分析

### 与原方案对比

| 维度 | 原方案(Crew AI) | 新方案(YouMind) |
|------|----------------|----------------|
| **内容质量** | AI生成,需要大量调教 | 人工创作,质量更可控 |
| **创作体验** | 命令行,不够直观 | YouMind可视化,体验好 |
| **灵活性** | 受限于Prompt | 完全自由创作 |
| **成本** | 每篇¥1.5-2 | 每篇¥0.3-0.5(仅润色和评估) |
| **速度** | 2-3分钟 | 取决于写作速度 |
| **个人风格** | 难以保持 | 完全保留个人风格 |

### 核心优势

1. **保留创作主导权** - 你在YouMind中完全掌控内容
2. **降低AI依赖** - AI只用于评估和润色,不生成核心内容
3. **成本更低** - 只需调用API做评估和润色,节省70%成本
4. **质量更稳定** - 人工创作+AI辅助,质量更可控
5. **工作流顺畅** - YouMind导出→自动处理→发布,无缝衔接

---

## 七、实施计划

### Week 1: 基础搭建
- [ ] 安装social-poster
- [ ] 配置GLM-4和MiniMax API
- [ ] 测试API连通性
- [ ] 创建目录结构

### Week 2: 核心脚本开发
- [ ] 编写HKR评估器
- [ ] 编写内容润色器
- [ ] 编写平台适配器
- [ ] 测试各模块

### Week 3: 自动化集成
- [ ] 编写文件监控脚本
- [ ] 集成social-poster
- [ ] 创建SQLite数据库
- [ ] 测试完整流程

### Week 4: 优化和上线
- [ ] 添加通知功能
- [ ] 优化错误处理
- [ ] 编写使用文档
- [ ] 正式上线使用

---

## 八、成本估算(更新)

| 项目 | 原方案 | 新方案 | 节省 |
|------|--------|--------|------|
| **内容生成** | ¥1.2/篇 | ¥0 | 100% |
| **HKR评估** | ¥0.3/篇 | ¥0.1/篇 | 67% |
| **内容润色** | ¥0.5/篇 | ¥0.2/篇 | 60% |
| **平台适配** | ¥0.3/篇 | ¥0 | 100% |
| **月度总成本(30篇)** | ¥69 | ¥9 | **87%** |

**结论**: 使用YouMind+国产API,月成本从¥69降到¥9,节省87%!

---

## 九、下一步行动

### 立即可做

1. **测试YouMind导出**
   - 在YouMind中创建一篇测试文章
   - 导出为Markdown
   - 查看文件格式

2. **配置API**
   - 获取GLM-4 API密钥
   - 获取MiniMax API密钥
   - 测试API调用

3. **创建项目结构**
   ```bash
   mkdir -p content-distribution/{content-inbox,content-processed,scripts}
   cd content-distribution
   ```

### 需要确认

1. **YouMind导出的Markdown格式是什么样的?** (是否包含元数据、标签等)
2. **是否需要保留YouMind的思维导图结构?** (还是只要最终文章)
3. **发布频率?** (每天1篇,还是按需发布)

请告诉我这些信息,我可以帮你:
- 编写完整的脚本代码
- 调整工作流细节
- 创建使用文档
