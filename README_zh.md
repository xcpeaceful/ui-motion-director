# UI Motion Director

**让静态截图，变成有叙事、有运镜的产品宣传片。**

[English](README.md)

UI Motion Director 是一个面向 AI Agent 的产品视频导演 Skill。用户只需提供产品截图和简短描述，它就能理解界面内容、规划视频叙事、设计镜头运动与动态图形，并通过 Remotion 自动生成和渲染产品宣传视频。

## 为什么选择 UI Motion Director？

它不只是一个把图片排列起来的幻灯片工具，而是把截图当作视频素材，按照产品宣传片的方式进行导演：

- **AI 叙事规划** — 理解产品描述和截图中的界面内容，自动安排合理的视频叙事顺序。
- **专业 UI 运镜** — 通过平滑缩放、平移、局部特写和全景回归，引导观众关注重要内容。
- **有目的的动态设计** — 加入克制的转场、标题、标签、重点标注和分层构图。
- **截图优先工作流** — 只需提供截图和简短描述，不需要手动剪辑时间轴或编写正式分镜。
- **Remotion 本地渲染** — 使用 Remotion 程序化制作视频，不需要云端视频生成 API 或独立 GPU。

## 使用条件

- 支持读取和写入工作区文件、执行终端命令的 AI Agent。
- Node.js 和 npm。
- 首次安装 npm 依赖时需要网络连接。
- 兼容 Remotion 的渲染环境。部分 Linux 环境可能需要额外安装系统依赖。

不需要 Python 环境、AI API Key、数据库、固定本地目录或其他专业 Skill。

## 快速开始

使用你的 Agent 所支持的 Skill 安装方式安装本 Skill。Skill 入口文件为：

```text
skills/ui-motion-director/SKILL.md
```

然后上传截图并输入一段简短提示，例如：

```text
请使用 UI Motion Director 制作一条 40 秒的竖屏产品宣传视频。

这些截图展示的是一个 AI 金融情报平台，可以采集财经新闻、
提炼重要信息并生成每日简报。

采用高级深色视觉风格，使用平滑缩放、局部特写和优雅转场。
输出 9:16 MP4，不需要配音和背景音乐。
```

可以直接在 Agent 对话中上传截图，也可以提供本地文件夹路径，再补充产品用途和期望的视频风格。不需要手工编写分镜或 JSON 配置。

## 默认视频规格

| 项目 | 默认值 |
|---|---|
| 画幅 | 9:16 竖屏 |
| 分辨率 | 1080 × 1920 |
| 帧率 | 30 fps |
| 时长 | 30–45 秒 |
| 格式 | MP4（H.264） |
| 音频 | 默认静音 |
| 风格 | 简洁、现代的产品展示风格 |

如果用于桌面端演示、YouTube 或网站视频，可以使用 16:9。用户可以覆盖所有默认设置。

## 仓库目录

```text
ui-motion-director/
├── README.md
├── README_zh.md
├── skills/
│   └── ui-motion-director/
│       ├── SKILL.md
│       ├── README.md
│       └── references/
├── examples/
│   ├── example-brief.md
│   └── demo-screenshots/
├── assets/
├── LICENSE
```

当前初始压缩包不包含演示视频。完成真实样片制作和质量检查后，可以将其放入 `assets/demo-video.mp4`。

## 准确性与安全

- 保留原始截图，不覆盖或修改源文件。
- 不虚构产品功能、数据指标、客户案例或界面元素。
- 区分截图中可见的信息与用户明确提供的产品描述。
- 修改已有项目之前先检查，不重置或覆盖无关工程。
- 如实报告渲染和质量检查结果，不得在未验证时宣称成功。
- 使用者需自行确认符合 Remotion 的授权要求。

## 相关文档

- [Skill 执行规范](skills/ui-motion-director/SKILL.md)
- [Skill 介绍](skills/ui-motion-director/README.md)
- [输入示例](examples/example-brief.md)
- [Remotion 实现参考](skills/ui-motion-director/references/remotion-implementation.md)
- [镜头规划参考](skills/ui-motion-director/references/shot-planning.md)

## 许可证

MIT License，详见 [LICENSE](LICENSE)。
