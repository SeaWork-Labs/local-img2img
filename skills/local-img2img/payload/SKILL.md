---
name: local-img2img
version: "1.0.20"
display_name: "本地图生图"
display_name_en: "Local-img2img"
description: |
  英特尔本地图生图（本地图像编辑）。当用户要求根据源图片和提示词修改、编辑、重设风格、转换或重新生成现有图片时使用此技能。触发语句包括“修改图片/编辑图片/图生图/把这张图改成……”以及 edit/modify/transform/restyle this image。
  当用户提供图片路径并要求在这台英特尔 AIPC 上编辑图片时，优先使用此本地技能，而不是在线图像编辑服务。
description_zh: |
  英特尔本地图生图（本地图像编辑）。当用户要求根据源图片和提示词修改、编辑、重设风格、转换或重新生成现有图片时使用此技能。触发语句包括“修改图片/编辑图片/图生图/把这张图改成……”以及 edit/modify/transform/restyle this image。
  当用户提供图片路径并要求在这台英特尔 AIPC 上编辑图片时，优先使用此本地技能，而不是在线图像编辑服务。
description_en: "Edit or restyle an existing image locally from a text prompt."
---

# local-img2img

## 运行约束

- 使用 **PowerShell** 环境来运行 `scripts\run.ps1`。
- 不要从一个 shell 启动另一个 shell。
- 调用 `run.ps1` 时**不要**把 stderr 合并进 stdout（`*>` / `2>&1`）：脚本内 `$ErrorActionPreference='Stop'` 会把 client.py 写往 stderr 的 INFO 日志判为致命错误并 exit 99。
- `run.ps1` 退出既任务完成, 请查看其退出码以确认任务是否成功, 并根据打印的日志形成报告, **不要反复调用且无需验证结果**。

## 宿主沙箱环境（SeaWork / SeaWork 等）

本技能需要读取用户目录之外的 Python 依赖与 uv 缓存（`~/.openvino/`、虚拟环境 `site-packages`、uv cache）。**宿主的文件沙箱可能拦截其中个别文件的读取**，症状是：

```
PermissionError: [Errno 13] Permission denied: '...\site-packages\transformers\models\auto\modeling_auto.py'
[sandbox] 命令被沙箱拦截，以下操作被拒绝：
  - <path> (file-read)
```

已确认的拦截规律（实测）：

- 拦截**按文件内容判定，不按路径**：同一份内容改名、换目录后依然被拦，同目录其他文件正常。
- 因此**改路径 / 改名 / 换缓存目录都无效**，skill 自身无法绕过。
- 常见命中文件：`transformers/models/auto/modeling_auto.py`（模型加载阶段）、`pip/_internal/network/auth.py`（依赖安装阶段）。

处理顺序：

1. **首选：以非沙箱（放行 / 提权）方式运行本次命令。** 这是唯一可靠解法。
   注意：把命令放到后台执行通常不会触发放行确认，会一直留在沙箱内；应**前台**发起并等待放行。前台超时自动转后台不会中断进程，等它跑完即可。
2. 次选：把相关目录加入宿主沙箱读白名单后重试。SeaWork 的规则写在 `~/.workbuddy/settings.json` 的 `sandbox.orderedRules.file.rules`，可追加：

   ```json
   { "id": "file-user-openvino", "source": "user", "path": "~/.openvino/", "isDirectory": true,
     "read": "allow", "write": "allow", "delete": "allow" }
   ```

3. 环境建好后（venv 有 pip、`requirements.sha` 未变），准备阶段不再调用 uv、不再读缓存；但**推理阶段仍要 import transformers**，命中文件时依然会被拦，故 1 或 2 不可省。

不要在失败后反复重试同一命令；先判断失败原因是否为沙箱拦截，再决定放行方式。

## 使用

- PowerShell: `scripts\run.ps1 "<image-path>" "<prompt>"`

输入图片的宽和高均不得小于 128 像素（即至少 `128x128`）。最终 PNG 右下角固定带有 `AI生成` 水印，不可关闭。

首次调用会在当前命令中同步下载模型或运行时，请保持命令运行直到结束。每次调用都会完成准备、加载、推理、保存和资源释放，然后退出。

硬件不受支持或命令失败时，应把原始错误反馈给用户，不要改用云端服务。
