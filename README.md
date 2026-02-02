# 多平台内容分发系统

一个自动化的多平台内容发布系统,支持从YouMind导出的Markdown文件自动转换为各平台格式并发布。

## 项目概述

本项目旨在解决内容创作者在多个社交平台发布内容时的两大核心痛点:

1. **内容审核与AI打分** - 使用HKR评分框架自动评估内容质量
2. **多平台分发** - 自动适配各平台格式要求并发布

## 核心功能

### 1. 多平台格式转换

自动将Markdown文件转换为符合各平台要求的格式:

- **X (Twitter)**: 280字符,最多4张图片
- **币安广场**: 
  - 帖子: 2,100字符,紧凑格式
  - 文章: 80,000字符,保留Markdown
- **小红书**: 1,000字符,最多9张图片
- **微信公众号**: 完整Markdown格式

### 2. HKR内容评分系统

使用AI自动评估内容质量:

- **H (Hook)**: 开头吸引力 - 35%
- **K (Knowledge)**: 知识密度 - 35%
- **R (Resonance)**: 情感共鸣 - 30%

质量阈值: 7.0分

### 3. AI协作工作流

人机分工明确:

- **人类**: 内容创作、质量标准制定、最终决策
- **AI (Claude Code)**: 脚本开发、自动化执行、报告生成

## 项目结构

```
content-distribution-system/
├── docs/                                    # 技术文档
│   ├── platform-formatter.md               # 多平台格式转换器设计
│   ├── core-solutions.md                   # 核心问题解决方案
│   ├── ai-task-delegation.md               # AI分工协作指南
│   ├── platform-format-testing-guide.md    # 平台格式测试指南
│   ├── github-solutions-comparison.md      # 开源方案对比
│   └── youmind-workflow.md                 # YouMind工作流设计
├── scripts/                                 # 脚本目录(待开发)
│   ├── platform_formatter.py               # 格式转换器
│   ├── hkr_scorer.py                       # HKR评分器
│   └── publisher.py                        # 发布器
├── config/                                  # 配置文件(待创建)
│   └── config.yaml                         # 系统配置
├── tests/                                   # 测试文件(待创建)
│   └── test_article.md                     # 测试文章
└── README.md                               # 项目说明
```

## 技术栈

- **Python 3.11** - 核心脚本语言
- **GLM-4 API** - 内容评分和优化
- **MiniMax API** - 内容润色(可选)
- **social-poster** - 多平台发布工具
- **Git** - 版本控制

## 工作流程

```
YouMind创作
    ↓
导出Markdown + 图片
    ↓
格式转换器
    ├─ X格式 (280字)
    ├─ 币安帖子 (2100字)
    ├─ 币安文章 (80000字)
    └─ 小红书 (1000字)
    ↓
HKR评分 (可选)
    ↓
多平台发布
```

## 快速开始

### 前置要求

- Python 3.11+
- Git
- GitHub账号
- GLM-4 API密钥(可选)

### 安装

```bash
# 克隆仓库
git clone https://github.com/Jasoncong111/content-distribution-system.git
cd content-distribution-system

# 安装依赖
pip install -r requirements.txt

# 配置API密钥
cp config/config.yaml.example config/config.yaml
# 编辑config.yaml,填入你的API密钥
```

### 使用示例

```bash
# 1. 格式转换
python scripts/platform_formatter.py article.md ./images ./output

# 2. HKR评分
python scripts/hkr_scorer.py article.md

# 3. 自动发布
python scripts/publisher.py output/x/text.txt --platform x
```

## 开发计划

### Phase 1: 格式转换器 (当前阶段)
- [x] 设计各平台格式要求
- [x] 编写格式转换逻辑
- [ ] 实现Python脚本
- [ ] 测试和优化

### Phase 2: HKR评分系统
- [ ] 设计评分Prompt
- [ ] 集成GLM-4 API
- [ ] 实现评分脚本
- [ ] 批量评估功能

### Phase 3: 自动发布
- [ ] 集成social-poster
- [ ] 实现X平台发布
- [ ] 实现币安广场发布
- [ ] 添加发布日志

### Phase 4: 完整工作流
- [ ] 文件监控
- [ ] 自动化流程
- [ ] 定时任务
- [ ] Web界面(可选)

## 成本估算

### 使用国产API (推荐)

| 项目 | 月成本 |
|------|--------|
| GLM-4 API | ¥15-30 |
| 托管服务 | ¥0 (本地运行) |
| **总计** | **¥15-30/月** |

### 使用OpenAI API

| 项目 | 月成本 |
|------|--------|
| Claude API | $30-50 |
| 托管服务 | $0 (本地运行) |
| **总计** | **$30-50/月** |

## 贡献指南

本项目目前为个人项目,暂不接受外部贡献。

## 许可证

MIT License

## 联系方式

- GitHub: [@Jasoncong111](https://github.com/Jasoncong111)

## 更新日志

### 2026-02-01

- 初始化项目
- 完成技术方案设计
- 创建项目文档
- 推送到GitHub私有仓库

---

**注意**: 本项目处于早期开发阶段,脚本和功能正在逐步实现中。
