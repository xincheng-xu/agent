# 桌面宠物企业 Agent MVP

这是一个面向企业内部知识查询与桌面工作的 Electron 桌面宠物 Agent，包含：

- 透明置顶桌面宠物窗口
- CSS 猫咪桌宠：睡觉、伸懒腰、玩毛球、奔跑、抓蝴蝶、提醒、工作等状态
- OpenPets/Codex Pets 兼容：放入 `spritesheet.webp/png` 后会优先使用真实像素宠物，缺失时回退 CSS 猫咪
- 聊天/资料查询助手面板
- 本地私有资料导入与检索
- 带引用来源的回答
- 可扩展 Connector 接口和 REST mock
- OpenAI-compatible、Claude、Ollama、GLM、Kimi、通义千问 Max 模型配置预留
- 宠物右键工具菜单
- 区域截图、截图编辑、复制、保存与 OCR 识别
- 区域录屏、WebM 保存与短片 GIF 导出
- 权限中心：截图、剪贴板、模型调用、企业 API 可控

## 启动

```bash
npm install
npm start
```

## 中断运行中的应用

```bash
npm run stop
```

这个脚本只会停止当前项目路径下启动的 Electron 进程。

## 使用建议

1. 点击桌面宠物打开助手面板。
2. 在“资料”页导入 PDF、Word、Excel `.xlsx`、CSV、Markdown 或 TXT。
3. 回到“对话”页提问，例如“查公司报销流程”。
4. 查看回答中的引用来源，宠物会根据状态切换表情和气泡。
5. 右键猫咪打开工具菜单，使用区域截图、截图 OCR、导入资料、快速总结、今日提醒。
6. 输入“帮我录屏”或右键猫咪选择“区域录制”，框选区域后录制 WebM，并可将短片导出 GIF。
7. 在“切换宠物形态”里触发玩毛球、抓蝴蝶、伸懒腰、跑一圈、睡一会儿。

## 猫咪交互

- 单击猫咪：打开助手。
- 双击猫咪：玩毛球。
- 点击猫咪头部/耳朵：摸摸头，增加亲密感反馈。
- 拖动猫咪：移动位置，并进入被拎起来的动画。
- 空闲一段时间：猫咪会自主伸懒腰、玩毛球、抓蝴蝶，长时间无操作会睡觉。
- 查询资料、截图、提醒、查询失败等 Agent 事件会自动切换猫咪状态。

## 猫咪动画预览

如果想先看动画方向，可以打开：

```text
demos/cat-animation-demo.html
```

在 VS Code 中可以用 Live Preview / Live Server 打开，也可以直接用浏览器打开这个 HTML 文件。预览页包含待机、睡觉、伸懒腰、转圈、玩毛球、工作、提醒、抓蝴蝶、成功和困惑状态。

## OpenPets 素材

默认目录：

```text
src/renderer/assets/pets/default/
```

支持文件：

```text
spritesheet.webp
spritesheet.png
pet.json
submission.json
```

播放器兼容 OpenPets/Codex Pets 常见 atlas：`8` 帧每行、`9` 行动作。没有素材时会自动回退到 CSS 猫咪。使用 OpenPets gallery 或其他 fan-made 素材前，请确认授权；避免在可分发版本里打包第三方 IP 角色。

## OpenWork / Open Deskmate 借鉴点

- 本地优先：资料索引默认保存在本机。
- BYOK/本地模型：设置页可配置 OpenAI-compatible、Claude、Ollama。
- 权限可见：截图、剪贴板、企业 API、模型调用都有开关。
- 工具入口明确：右键宠物即可调用常用桌面工具。
- 执行可控：无模型权限时只做本地检索摘要，不把私有资料发给云端。

## 截图 OCR / 视觉模型

截图结果工具条里提供“识别文字”。点击后会把当前截图（包含标注后的画面）发送给已配置的视觉模型，识别出的文字会自动填入助手输入框，方便继续总结、翻译、提取表格或生成待办。

设置页分为两套模型配置：

- LLM Provider：用于普通问答和资料总结，支持 OpenAI-compatible、Claude、Ollama、GLM、Kimi、通义千问 Max。
- Vision Provider：用于截图 OCR，支持 OpenAI-compatible、Claude Vision、Ollama Vision、GLM 视觉、Kimi 视觉、通义千问 Max 视觉。

使用截图 OCR 前，需要在设置页打开“允许发送给模型”，并为 Vision Provider 填写对应 API Key。默认 endpoint 已内置：GLM 使用智谱开放平台，Kimi 使用 Moonshot，通义千问 Max 使用 DashScope OpenAI-compatible 地址；如企业内部有代理网关，可覆盖 Base URL。

## 区域录屏 / GIF

右键猫咪选择“区域录制”，或在对话里输入“帮我录屏”“录一个 GIF”。框选区域后会出现录制控制条，支持开始、暂停、继续、停止和取消。停止后可以预览视频、保存 WebM，或者把 15 秒以内的短片导出为 GIF。

第一版只录屏幕画面，不录系统音频或麦克风。GIF 使用本地开源 `gif.js` 编码，长时间录制建议保存 WebM。

## 打包 Windows

```bash
npm run package:win
```

## 隐私边界

本地资料默认写入用户数据目录。查询时先在本地检索片段，再按配置决定是否调用云模型。没有 API Key 时会使用本地检索摘要回答，避免因为网络或密钥问题中断。
