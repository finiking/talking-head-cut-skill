# talking-head-cut-director

把满是口误停顿的真人或数字人口播原素材，按顶流知识博主节奏一键整理成可交给 **Renoise Cutting Room**（电脑 / 网页 / 手机 App / MCP 通用）的精剪指令、去口误规则与 `480P → 1080P` 省积分补拍工作流。

## 快速安装

### 方式 1：一行安装（Claude Code / Codex / Antigravity / OpenClaw 通用）

```bash
npx skills add finiking/talking-head-cut-skill --skill talking-head-cut-director
```

### 方式 2：接入 Renoise MCP 后直接联动 AI 剪辑室

```bash
claude mcp add --scope user --transport http renoise https://renoise.tv/api/public/mcp
```

## 怎么用

装好后直接跟你的 Agent 说一句：

> 「用 talking-head-cut-director 帮我把这段口播原素材按知识拆解流剪成 45 秒成片，自动去口误、补 1 段 B-roll、做好前后对比。」

## 包含内容

- `SKILL.md`：4 步口播精剪导演工作流（去口误规则 + 4 套顶流口播模板 + 480P 试抽再 1080P 超分省积分策略 + 可直接复制的 Cutting Room 一句话精剪指令 + 发前 5 条防翻车自检）

## License

MIT
