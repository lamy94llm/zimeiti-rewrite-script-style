# 自媒体改写脚本（通用版）

<p align="center">
  <img src="skill-icon.png" alt="图标" width="160">
</p>

简体中文 | [English](README_EN.md)

一个 [WorkBuddy](https://www.workbuddy.cn/) Skill：把一段剧情、分镜、画面描写或已有视频文案，加工成可直接投喂 **Seedance 2.5** 的分段视频提示词与全套资产图提示词。

不绑定任何账号、角色、题材、画风、时长或分段数 —— 画风、时长等全部由用户在对话中逐字确认。

## 核心特性

- **三步门控**：扩充剧情并确认画风 → 评估总时长 → 确认后按最长 15s 分段出脚本，每步停下来等用户确认
- **全套资产图**：主体各状态 + 群像 + 关键道具 + 每个场景各一张，每张提示词逐字写全用户确认的画风串
- **七条避坑规则**：脚本不把场景图当作一镜、天气不漂移、人物的手不要多；对话逐字加进脚本、人物长相与服装不跨段漂移、画面不出现文字字幕、单镜只一个主动作
- **通用适配**：任意题材、任意画风、任意时长

## 目录结构

```
zimeiti-rewrite-script-style/
├── SKILL.md                    # 技能定义（YAML frontmatter + 指令正文）
├── references/
│   ├── workflow.md             # 三步门控流程细则
│   ├── hard-rules.md           # 硬约束、三大避坑、迭代规则
│   ├── project-profile.md      # 本次任务变量表（每次从零收集，无默认值）
│   ├── seedance-spec.md        # Seedance 2.5 模板、≤15s 分段、资产图、质检
│   └── example-60s.md          # 中性占位的交付格式范例
└── skill-icon.png              # 技能图标（512×512）
```

## 安装

### 方式一：直接放到 WorkBuddy 技能目录

1. 下载或克隆本仓库
2. 把整个 `zimeiti-rewrite-script-style` 目录复制到：
   - Windows：`%USERPROFILE%\.workbuddy\skills\`
   - macOS / Linux：`~/.workbuddy/skills/`
3. 重启 WorkBuddy，在对话中用 `@skill:zimeiti-rewrite-script-style` 唤起

### 方式二：打包 zip 上传开放平台

1. 把本仓库的 `SKILL.md` + `references/` 打成 zip（图标单独选，不进包）
2. 登录 [WorkBuddy 开放平台](https://open.workbuddy.cn/) → 开发者认证 → 技能发布 → 上传 zip

## 用法

在对话里直接说「自媒体改写+脚本」，然后给出剧情 / 分镜 / 画面描写 / 视频文案即可。Skill 会先扩写剧情并请你确认画风，再给出时长评估，确认后才出分段脚本和资产图。

触发词：分镜脚本、画面描写、剧情扩充、时长评估、分段脚本、资产图、Seedance 2.5。

## 许可

MIT
