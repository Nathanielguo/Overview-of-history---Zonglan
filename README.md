<div align="center">

# 纵览 · 全球历史智能平台

**Zonglian — AI-Powered Global History Explorer**

输入任意年份，AI 实时生成覆盖全球的历史全景报告，让你快速了解历史全貌。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML](https://img.shields.io/badge/Built%20with-HTML%2FJS-orange)](https://github.com/)
[![DeepSeek](https://img.shields.io/badge/Powered%20by-DeepSeek%20API-blue)](https://platform.deepseek.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[**立即使用 →**](https://zonglan.gzl406633204.workers.dev/) &nbsp;·&nbsp; [报告问题](https://github.com/nathanielguo/zonglian/issues) &nbsp;·&nbsp; [提交建议](https://github.com/nathanielguo/zonglian/issues)

</div>

---

## ✨ 简介

**纵览**是一个单文件 HTML 历史学习工具，由 DeepSeek AI 驱动。无需安装、无需注册、无需服务器——配置自己的 API Key，即可探索人类五千年文明史。

核心理念：**全球视角，不止欧洲**。每次生成明确覆盖东亚、南亚、中东、非洲、美洲等地区，避免单一文明中心叙事。

> 🧭 **史料与 AI 边界**：生成内容用于建立探索线索，不等同于经过史学审校的定论。重要年代、引文、人物经历与争议观点，请回查博物馆、档案馆、学术出版物等可追溯来源；未提供可核验出处的内容应视为待核实信息。

---

## 🖥️ 功能

### 年代全景仪
输入任意年份（公元前后均可），AI 实时生成该年全球历史报告，涵盖 **9 个维度 × 全球 13 个地区**：

- **大事记** · **政治格局** · **战争冲突** · **科技发明**
- **文化艺术** · **宗教思想** · **经济贸易** · **社会生活** · **重要人物**

每条内容标注地区、时间、参与方，并附历史意义解读。

### 🗺️ 世界地图
14 个可交互历史地区的 SVG 地图，点击任意地区获取 AI 生成的地区概况，与当前年份数据实时联动。

### 👑 历史人物图鉴
搜索任意历史人物，生成结构化深度传记：早年生涯、崛起历程、成就年表、历史遗产、争议评价、代表名言，支持相关人物跳转。

### 📜 时间长河
4800px 横向时间轴，100+ 历史节点，从公元前 3500 年延伸至今。分段压缩比例坐标轴，近现代节点间距更宽，6层垂直布局智能防重叠。点击节点直接跳转对应年份全景。

### 🤖 AI 历史顾问
自由对话，多轮上下文，深度探讨任何历史问题。

### 📖 学习档案
浏览途中随手保存笔记，支持导出 Markdown，数据存于本地浏览器。

---

## 🔑 API Key 配置

本项目使用 [DeepSeek API](https://platform.deepseek.com)，所有请求**从你的浏览器直接发出**，不经过任何中间服务器。

| 步骤 | 说明 |
|------|------|
| 1. 注册 | 前往 [platform.deepseek.com](https://platform.deepseek.com) 创建账号 |
| 2. 创建 Key | 进入 API Keys 页面，点击 Create |
| 3. 填入工具 | 点击纵览右上角「🔑 API 密钥」，粘贴并保存 |

> **费用参考**：每次年代全景查询约消耗 3,000–5,000 tokens，人物传记约 1,500–2,500 tokens。DeepSeek 定价极低，日常学习使用费用可忽略不计。请在 DeepSeek 平台自行查阅最新定价。

---

## 🧱 技术架构

```
zonglian.html          # 完整应用，单文件，约 82KB
│
├── UI Layer           # 原生 HTML + CSS，无框架
│   ├── Canvas         # 星空粒子动画（240星 + 流星）
│   ├── SVG            # 可交互世界地图（14个地区）
│   └── CSS Animation  # 骨架屏 / 淡入 / 打字机效果
│
├── Data Layer
│   ├── sessionStorage # API 响应缓存（避免重复请求）
│   └── localStorage   # API Key + 学习笔记持久化
│
└── AI Layer           # DeepSeek Chat API
    ├── JSON Mode      # 结构化输出，response_format: json_object
    ├── JSON Repair    # 自动修复截断响应
    └── Fallback       # 解析失败自动降级重试
```

**无任何外部依赖**（仅加载 Google Fonts 字体文件）

---

## 📁 文件说明

```
zonglian/
├── zonglian.html    # 完整应用（单文件）
└── README.md
```

整个项目只有一个 HTML 文件。所有 CSS、JavaScript、SVG 均内联其中。

---

## 🗺️ Roadmap

- [ ] 支持 OpenAI / Claude / Gemini 等多模型切换
- [ ] 历史事件因果链可视化
- [ ] 跨年份横向对比（如同时查看 1914 与 1939）
- [ ] 将年代全景导出为 PDF / 图片分享
- [ ] 多语言界面（英文 / 日文）
- [ ] 离线模式（预置核心历史数据）

欢迎通过 [Issues](https://github.com/nathanielguo/zonglian/issues) 提交你期望的功能。

---

## 🤝 贡献

欢迎 PR。本项目为纯前端单文件，修改门槛极低：

```bash
git clone https://github.com/yourname/zonglian.git
# 编辑 zonglian.html
# 浏览器打开测试
# 提交 PR
```

贡献方向：
- 修复 Bug / 改善 UI
- 优化 AI Prompt 使输出更准确
- 补充时间长河的历史节点
- 改进世界地图的地区形状精度
- 完善文档与多语言支持

---

## 🔒 隐私

- 用户 API Key 不会上传至任何服务器
- 查询请求从浏览器**直接发往 DeepSeek**，不经过本项目任何后端（本项目无后端）
- 本项目不采集任何用户数据，不含任何追踪脚本

---

## 📄 License

[MIT License](LICENSE) — 自由使用、修改、分发，保留原作者署名即可。

---

<div align="center">
  <sub>如果这个项目对你有帮助，欢迎 ⭐ Star 支持一下</sub>
</div>
