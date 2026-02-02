# 多平台内容分发的两大核心问题解决方案

## 问题定义

### 核心问题1: 内容审核与AI打分
**痛点**: 
- 如何客观评估内容质量?
- 如何避免发布低质量内容?
- 如何建立标准化的评分体系?

### 核心问题2: 多平台分发
**痛点**:
- 手动复制粘贴到多个平台,效率低
- 各平台格式要求不同(字数限制、标签格式)
- 登录状态管理麻烦
- 发布时间不统一

---

## 解决方案1: 内容审核与AI打分系统

### 1.1 HKR评分框架

**HKR模型**是我为内容质量评估设计的三维评分体系:

| 维度 | 英文 | 含义 | 权重 | 评分标准 |
|------|------|------|------|---------|
| **H** | Hook | 钩子/吸引力 | 35% | 开头3秒能否抓住注意力 |
| **K** | Knowledge | 知识密度 | 35% | 信息量是否足够,是否有价值 |
| **R** | Resonance | 情感共鸣 | 30% | 是否能引发读者共鸣 |

**总分计算**: `HKR = H×0.35 + K×0.35 + R×0.30`

**质量阈值**:
- **9-10分**: 爆款潜质,立即发布
- **7-9分**: 优质内容,可以发布
- **5-7分**: 需要修改,重新评估
- **<5分**: 不建议发布

---

### 1.2 技术实现

#### 方案A: API调用(推荐)

**优势**: 简单、快速、成本低

```python
#!/usr/bin/env python3
"""
HKR内容评分器 - 使用GLM-4 API
"""
import requests
import json
import sys

class HKRScorer:
    def __init__(self, api_key):
        self.api_url = "https://open.bigmodel.cn/api/paas/v4/chat/completions"
        self.api_key = api_key
        self.model = "glm-4-plus"
    
    def score(self, content):
        """
        评估内容质量,返回HKR评分
        """
        prompt = f"""
你是一位专业的内容质量评估专家。请对以下内容进行HKR评分(满分10分):

**评分维度**:
1. H(Hook钩子) - 开头吸引力
   - 是否在前3秒抓住读者注意力?
   - 是否有悬念、冲突、或强烈观点?
   - 标题和开头是否匹配?

2. K(Knowledge知识) - 信息密度
   - 是否提供有价值的新知识?
   - 论据是否充分,逻辑是否清晰?
   - 是否有独特见解或数据支撑?

3. R(Resonance共鸣) - 情感共鸣
   - 是否能引发读者情感共鸣?
   - 是否贴近读者痛点或需求?
   - 是否有真实案例或故事?

**内容**:
{content}

**输出格式**(必须严格按照JSON格式):
{{
  "h_score": 8.5,
  "h_feedback": "开头使用了反常识观点,吸引力强",
  "k_score": 7.0,
  "k_feedback": "信息密度中等,缺少数据支撑",
  "r_score": 8.0,
  "r_feedback": "案例真实,容易引发共鸣",
  "total_score": 7.8,
  "overall_feedback": "整体质量良好,建议增加更多数据支撑",
  "suggestions": ["增加行业数据", "补充案例细节", "优化结尾call-to-action"]
}}
"""
        
        try:
            response = requests.post(
                self.api_url,
                headers={
                    "Authorization": f"Bearer {self.api_key}",
                    "Content-Type": "application/json"
                },
                json={
                    "model": self.model,
                    "messages": [{"role": "user", "content": prompt}],
                    "temperature": 0.3  # 低温度保证评分一致性
                },
                timeout=30
            )
            
            result = response.json()
            
            if 'choices' not in result:
                return {"error": "API返回格式错误", "raw": result}
            
            content_text = result['choices'][0]['message']['content']
            
            # 提取JSON(处理markdown代码块)
            if '```json' in content_text:
                content_text = content_text.split('```json')[1].split('```')[0]
            elif '```' in content_text:
                content_text = content_text.split('```')[1].split('```')[0]
            
            scores = json.loads(content_text.strip())
            return scores
            
        except Exception as e:
            return {"error": str(e)}
    
    def format_report(self, scores):
        """格式化评分报告"""
        if 'error' in scores:
            return f"❌ 评分失败: {scores['error']}"
        
        report = f"""
╔══════════════════════════════════════════════════════════╗
║                    HKR 内容质量评分报告                    ║
╚══════════════════════════════════════════════════════════╝

📊 总分: {scores['total_score']:.1f}/10

📈 分项评分:
  • H(钩子): {scores['h_score']:.1f}/10
    └─ {scores['h_feedback']}
  
  • K(知识): {scores['k_score']:.1f}/10
    └─ {scores['k_feedback']}
  
  • R(共鸣): {scores['r_score']:.1f}/10
    └─ {scores['r_feedback']}

💡 综合评价:
{scores['overall_feedback']}

🎯 改进建议:
"""
        for i, suggestion in enumerate(scores['suggestions'], 1):
            report += f"  {i}. {suggestion}\n"
        
        # 质量判定
        total = scores['total_score']
        if total >= 9:
            report += "\n✅ 质量评级: 爆款潜质 - 立即发布!"
        elif total >= 7:
            report += "\n✅ 质量评级: 优质内容 - 可以发布"
        elif total >= 5:
            report += "\n⚠️  质量评级: 需要修改 - 建议优化后再发"
        else:
            report += "\n❌ 质量评级: 不建议发布"
        
        return report

# 使用示例
if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("用法: python hkr_scorer.py <文件路径>")
        sys.exit(1)
    
    # 读取内容
    with open(sys.argv[1], 'r', encoding='utf-8') as f:
        content = f.read()
    
    # 评分
    scorer = HKRScorer(api_key="你的GLM-4密钥")
    scores = scorer.score(content)
    
    # 打印报告
    print(scorer.format_report(scores))
    
    # 保存JSON结果
    with open(sys.argv[1] + '.score.json', 'w', encoding='utf-8') as f:
        json.dump(scores, f, ensure_ascii=False, indent=2)
```

**使用方法**:
```bash
# 评估单个文件
python hkr_scorer.py my-article.md

# 批量评估
for file in content/*.md; do
    python hkr_scorer.py "$file"
done
```

**成本**: 每次评估约¥0.05-0.1(GLM-4 API)

---

#### 方案B: 本地模型(高级)

**优势**: 无API成本,隐私性好,速度快

**实现**: 使用Ollama + Qwen2.5本地部署

```bash
# 安装Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 下载Qwen2.5模型(7B参数)
ollama pull qwen2.5:7b

# 使用本地模型评分
ollama run qwen2.5:7b "评估以下内容的HKR质量..."
```

**硬件要求**: 16GB内存,推荐有GPU

---

### 1.3 评分标准细化

#### H(Hook)评分细则

| 分数 | 标准 | 示例 |
|------|------|------|
| 9-10 | 强烈冲击,立即吸引 | "你以为Web3是去中心化?其实是..." |
| 7-8 | 有吸引力,引发好奇 | "为什么90%的DeFi项目都会失败?" |
| 5-6 | 平淡,需要改进 | "今天我们来聊聊Web3" |
| <5 | 无吸引力 | "Web3介绍" |

#### K(Knowledge)评分细则

| 分数 | 标准 | 特征 |
|------|------|------|
| 9-10 | 信息密度极高 | 数据+案例+独特见解 |
| 7-8 | 有价值的知识 | 有论据,逻辑清晰 |
| 5-6 | 信息量一般 | 多为常识,缺少深度 |
| <5 | 信息量不足 | 空洞,无实质内容 |

#### R(Resonance)评分细则

| 分数 | 标准 | 特征 |
|------|------|------|
| 9-10 | 强烈共鸣 | 真实故事+痛点+情感 |
| 7-8 | 能引发共鸣 | 贴近读者需求 |
| 5-6 | 共鸣一般 | 过于理性,缺少情感 |
| <5 | 无共鸣 | 自说自话 |

---

### 1.4 Web界面(可选)

如果你想要可视化的评分界面:

```python
# 使用Gradio快速搭建Web界面
import gradio as gr

def score_content(content):
    scorer = HKRScorer(api_key="你的密钥")
    scores = scorer.score(content)
    return scorer.format_report(scores)

# 创建界面
demo = gr.Interface(
    fn=score_content,
    inputs=gr.Textbox(lines=10, placeholder="粘贴你的内容..."),
    outputs=gr.Textbox(lines=15),
    title="HKR内容质量评分器",
    description="输入内容,获取HKR评分和改进建议"
)

demo.launch(server_name="0.0.0.0", server_port=7860)
```

访问 `http://localhost:7860` 即可使用

---

## 解决方案2: 多平台分发系统

### 2.1 技术选型对比

| 方案 | 优势 | 劣势 | 推荐度 |
|------|------|------|--------|
| **social-poster** | CLI工具,浏览器自动化 | 需要自己添加币安 | ⭐⭐⭐⭐⭐ |
| **Postiz** | 功能最全,Web界面 | 太重,不支持币安 | ⭐⭐⭐ |
| **自己写Puppeteer** | 完全可控 | 开发成本高 | ⭐⭐⭐⭐ |

**最终推荐**: **social-poster + 自己添加币安适配器**

---

### 2.2 social-poster快速上手

#### 安装和配置

```bash
# 1. 安装
pnpm install -g @profullstack/social-poster

# 2. 初始化配置
sp setup

# 3. 登录X
sp login x

# 4. 测试发布
sp post "Hello from social-poster! 🚀"
```

#### 核心功能

```bash
# 发布文本
sp post "你的内容"

# 发布带图片
sp post "你的内容" --media ./image.jpg

# 发布到指定平台
sp post "你的内容" --platforms x,linkedin

# AI生成内容后发布
sp post --prompt "写一篇关于Web3的推文" --link "https://example.com"

# 查看发布历史
sp history

# 查看登录状态
sp status
```

---

### 2.3 添加币安广场支持

**币安广场发布流程分析**:

1. 登录币安账号
2. 访问 `https://www.binance.com/zh-CN/square`
3. 点击"发布"按钮
4. 输入内容
5. 添加标签(#加密货币 #Web3等)
6. 点击"发布"

**Puppeteer实现**:

```javascript
// binance-adapter.js
import puppeteer from 'puppeteer';

class BinancePublisher {
  constructor() {
    this.browser = null;
    this.page = null;
  }

  async init() {
    // 使用持久化浏览器,保存登录状态
    this.browser = await puppeteer.launch({
      headless: false,  // 首次登录需要可见
      userDataDir: './browser-data/binance',  // 保存登录状态
      args: ['--no-sandbox']
    });
    
    this.page = await this.browser.newPage();
  }

  async login() {
    console.log('请在浏览器中登录币安账号...');
    await this.page.goto('https://www.binance.com/zh-CN/square');
    
    // 等待用户手动登录
    await this.page.waitForSelector('.post-button', { timeout: 300000 });
    console.log('✅ 登录成功!');
  }

  async publish(content) {
    await this.page.goto('https://www.binance.com/zh-CN/square');
    
    // 点击发布按钮
    await this.page.click('.post-button');
    
    // 等待编辑器加载
    await this.page.waitForSelector('.editor-input');
    
    // 输入内容
    await this.page.type('.editor-input', content);
    
    // 点击发布
    await this.page.click('.publish-button');
    
    // 等待发布成功
    await this.page.waitForSelector('.success-message', { timeout: 10000 });
    
    console.log('✅ 发布成功!');
  }

  async close() {
    if (this.browser) {
      await this.browser.close();
    }
  }
}

// 使用示例
async function main() {
  const publisher = new BinancePublisher();
  await publisher.init();
  
  // 首次使用需要登录
  // await publisher.login();
  
  // 发布内容
  await publisher.publish(`
你的内容...

#加密货币 #Web3 #DeFi
  `);
  
  await publisher.close();
}

main();
```

**集成到social-poster**:

```bash
# 在social-poster项目中添加币安适配器
cd social-poster
mkdir -p src/platforms/binance

# 复制上面的代码到 src/platforms/binance/index.js
# 然后在 src/platforms/index.js 中注册

# 使用
sp post "你的内容" --platforms binance
```

---

### 2.4 统一发布脚本

```python
#!/usr/bin/env python3
"""
统一发布脚本 - 一键发布到所有平台
"""
import subprocess
import sys

def publish_to_all(content, image_path=None):
    """
    发布到所有平台
    """
    platforms = ['x', 'binance']
    
    for platform in platforms:
        print(f"\n📤 正在发布到 {platform}...")
        
        cmd = ['sp', 'post', content, '--platforms', platform]
        
        if image_path:
            cmd.extend(['--media', image_path])
        
        try:
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                print(f"✅ {platform} 发布成功!")
            else:
                print(f"❌ {platform} 发布失败: {result.stderr}")
        
        except Exception as e:
            print(f"❌ {platform} 发布出错: {e}")

if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("用法: python publish.py <内容文件> [图片路径]")
        sys.exit(1)
    
    # 读取内容
    with open(sys.argv[1], 'r', encoding='utf-8') as f:
        content = f.read()
    
    # 图片路径(可选)
    image = sys.argv[2] if len(sys.argv) > 2 else None
    
    # 发布
    publish_to_all(content, image)
```

**使用**:
```bash
# 发布文本
python publish.py my-article.md

# 发布带图片
python publish.py my-article.md cover.jpg
```

---

### 2.5 平台适配规则

不同平台有不同的格式要求,需要自动适配:

```python
class PlatformAdapter:
    """平台内容适配器"""
    
    @staticmethod
    def adapt_for_x(content):
        """
        X平台适配
        - 限制280字
        - 添加话题标签
        """
        # 提取核心内容(前250字)
        core = content[:250]
        
        # 添加标签
        hashtags = "\n\n#Web3 #加密货币"
        
        if len(core) + len(hashtags) > 280:
            core = core[:280 - len(hashtags) - 3] + "..."
        
        return core + hashtags
    
    @staticmethod
    def adapt_for_binance(content):
        """
        币安广场适配
        - 支持更长内容(5000字)
        - 添加币安相关标签
        """
        hashtags = "\n\n#加密货币 #Web3 #DeFi #区块链 #币安广场"
        
        if len(content) + len(hashtags) > 5000:
            content = content[:5000 - len(hashtags)]
        
        return content + hashtags
```

---

## 完整工作流整合

### 最简工作流

```bash
# 1. 在YouMind中写作,导出为 article.md

# 2. HKR评分
python hkr_scorer.py article.md

# 3. 如果分数>=7,发布
python publish.py article.md
```

### 自动化工作流

```python
#!/usr/bin/env python3
"""
自动化工作流 - 评分+发布
"""
from hkr_scorer import HKRScorer
from publish import publish_to_all
import sys

def auto_workflow(filepath):
    # 1. 读取内容
    with open(filepath, 'r', encoding='utf-8') as f:
        content = f.read()
    
    # 2. HKR评分
    print("📊 正在评分...")
    scorer = HKRScorer(api_key="你的密钥")
    scores = scorer.score(content)
    
    print(scorer.format_report(scores))
    
    # 3. 判断是否发布
    if scores['total_score'] >= 7.0:
        print("\n✅ 质量达标,准备发布...")
        
        # 询问确认
        confirm = input("确认发布? (y/n): ")
        
        if confirm.lower() == 'y':
            publish_to_all(content)
            print("\n🎉 发布完成!")
        else:
            print("❌ 取消发布")
    else:
        print("\n⚠️  质量不达标,建议修改后再发布")
        print(f"改进建议: {scores['suggestions']}")

if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("用法: python auto_workflow.py <文件路径>")
        sys.exit(1)
    
    auto_workflow(sys.argv[1])
```

**使用**:
```bash
python auto_workflow.py article.md
```

---

## 成本分析

### 方案成本对比

| 项目 | 使用API | 使用本地模型 |
|------|---------|-------------|
| **HKR评分** | ¥0.05/次 | ¥0 |
| **内容润色**(可选) | ¥0.2/次 | ¥0 |
| **发布** | ¥0 | ¥0 |
| **月度成本(30篇)** | ¥7.5 | ¥0 |
| **硬件要求** | 无 | 16GB内存 |

**推荐**: 
- 如果你有好的硬件 → 使用本地模型(Ollama)
- 如果追求简单 → 使用GLM-4 API(成本很低)

---

## 实施计划

### Week 1: HKR评分系统
- [ ] 配置GLM-4 API
- [ ] 编写HKR评分脚本
- [ ] 测试评分准确性
- [ ] 调整评分Prompt

### Week 2: 多平台发布
- [ ] 安装social-poster
- [ ] 测试X平台发布
- [ ] 编写币安适配器
- [ ] 测试币安发布

### Week 3: 整合和自动化
- [ ] 编写统一发布脚本
- [ ] 集成HKR评分
- [ ] 测试完整流程
- [ ] 优化错误处理

### Week 4: 优化和上线
- [ ] 添加发布历史记录
- [ ] 创建Web界面(可选)
- [ ] 编写使用文档
- [ ] 正式上线

---

## 下一步行动

### 立即可做

1. **测试GLM-4 API**
   ```bash
   curl https://open.bigmodel.cn/api/paas/v4/chat/completions \
     -H "Authorization: Bearer 你的密钥" \
     -H "Content-Type: application/json" \
     -d '{"model":"glm-4-plus","messages":[{"role":"user","content":"测试"}]}'
   ```

2. **安装social-poster**
   ```bash
   pnpm install -g @profullstack/social-poster
   sp setup
   ```

3. **准备测试内容**
   - 从YouMind导出一篇文章
   - 准备用于测试评分和发布

### 需要确认

1. **是否需要内容润色功能?** (还是只要评分和发布)
2. **是否需要Web界面?** (还是纯命令行就够了)
3. **除了X和币安,还需要支持其他平台吗?**

请告诉我你的选择,我可以立即帮你:
- ✅ 编写完整的Python脚本
- ✅ 配置API和环境
- ✅ 测试完整流程
- ✅ 提供详细的使用文档
