---
name: yijian
description: 一键生成 AI 小工具项目。Python引擎 + Electron前端 + LLM API调用 + 打包 + 激活码系统。输入需求描述，自动生成完整可运行的桌面应用。
user_invocable: true
---

# 一键 AI 工具生成器

输入一句话需求，生成完整的桌面应用项目：Python 后端引擎 + Electron 前端 + LLM API 调用 + 跨平台打包 + 激活码系统。

## 触发词

`/yijian`、`/yijian 做一个XX工具`、`一键生成`

## 用法

```
/yijian 做一个T恤印花提取工具
/yijian 做一个商品主图自动生成白底图的工具
/yijian 做一个批量翻译Excel表格的工具
/yijian 做一个视频字幕自动生成工具
```

## 交互流程

### Step 1: 需求确认

如果用户没有提供足够信息，用 AskUserQuestion 收集：

| # | 问题 | 示例 |
|---|------|------|
| 1 | 这个工具做什么？（一句话描述核心功能） | "批量将T恤照片中的印花图案提取为透明PNG" |
| 2 | 输入是什么？（文件类型/数据源） | "JPG/PNG 图片文件夹" |
| 3 | 输出是什么？（文件类型/结果） | "透明背景 PNG 图片" |
| 4 | 用哪个 LLM？（Gemini/OpenAI/Claude） | "Gemini（支持中转）" |
| 5 | 产品名称？ | "英纳抠图王" |
| 6 | 项目目录？ | "~/Desktop/我的工具" |

如果用户在 `/yijian` 后面直接写了需求描述，从描述中推断尽可能多的答案，只问缺失的。

### Step 2: 生成项目

在目标目录下生成完整项目结构：

```
{project}/
├── engine/                     # Python FastAPI 后端
│   ├── __init__.py
│   ├── __main__.py             # 引擎入口 (uvicorn)
│   ├── app.py                  # FastAPI 应用 + 路由
│   ├── config/
│   │   └── database.py         # SQLite WAL 模式
│   ├── models/
│   │   └── schemas.py          # Pydantic 数据模型
│   ├── routes/
│   │   ├── tasks.py            # 任务 CRUD + 提交
│   │   └── license.py          # 激活码验证路由
│   ├── pipeline/
│   │   ├── scheduler.py        # 任务调度器 + Worker Pool
│   │   └── steps/
│   │       └── {core_step}.py  # 核心处理步骤（LLM调用在这里）
│   ├── services/
│   │   ├── license.py          # 机器码 + HMAC 激活码验证
│   │   └── gate.py             # 功能限制（免费/Pro/企业）
│   └── errors.py               # 统一错误码
│
├── electron/                   # Electron 前端
│   ├── main.js                 # 主进程（窗口管理+引擎启动）
│   ├── preload.js              # 安全桥接
│   ├── updater.js              # 自动更新
│   └── renderer/
│       ├── index.html
│       ├── js/
│       │   ├── api.js          # HTTP/WS 客户端
│       │   ├── app.js          # 3页SPA（处理+历史+设置）
│       │   ├── queue.js        # 处理页（选文件夹+进度+结果网格）
│       │   ├── profiles.js     # 设置页（AI配置+激活码）
│       │   ├── history.js      # 历史页
│       │   ├── wizard.js       # 引导向导（3步）
│       │   └── i18n.js         # 国际化
│       └── styles/
│           ├── styles.css      # 主样式
│           ├── queue.css       # 处理页样式
│           └── wizard.css      # 向导样式
│
├── scripts/
│   ├── keygen.py               # CLI 激活码生成器
│   └── keygen_app.py           # Web GUI 激活码生成器
│
├── hooks/
│   └── hook-ssl.py             # PyInstaller SSL 证书 hook
│
├── locales/
│   ├── zh-CN.json
│   └── en.json
│
├── .github/
│   └── workflows/
│       └── build.yml           # GitHub Actions: 双平台打包
│
├── package.json                # Electron + electron-builder 配置
├── requirements.txt            # Python 依赖
├── requirements-ci.txt         # CI 精简依赖
├── engine.spec                 # PyInstaller 打包配置
├── build_license.py            # Cython 编译激活码模块
└── CLAUDE.md                   # AI 协作规范
```

### Step 3: 定制核心逻辑

根据用户需求，生成核心处理步骤：

1. **LLM 调用封装** — 在 `engine/pipeline/steps/{core_step}.py` 中：
   - 支持 Gemini 官方 API + OpenAI 兼容中转
   - `proxy=None` 绕过系统代理
   - 重试机制（3次）
   - 超时处理（60s）
   - 结果验证

2. **Prompt 模板** — 根据具体任务生成中文 prompt

3. **后处理** — 根据输出类型生成后处理逻辑

### Step 4: 验证 & 启动

1. 安装依赖：`pip install -r requirements.txt && npm install`
2. 启动验证：`npx electron .`
3. 确认所有页面可用

## 关键模式（从英纳抠图王提炼）

### LLM 调用模式

```python
import httpx

async def call_llm(prompt, image=None, api_config=None):
    """统一的 LLM 调用，支持 Gemini 官方 + OpenAI 兼容中转"""
    provider = api_config.get("provider", "gemini")
    api_key = api_config.get("api_key", "")
    base_url = api_config.get("base_url", "")
    model = api_config.get("model", "gemini-3.1-flash-image-preview")

    if not api_key:
        raise ValueError("未配置 API Key，请在设置中填写")

    if provider == "gemini":
        # Gemini 原生 API
        url = f"https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={api_key}"
        body = {"contents": [{"parts": [{"text": prompt}]}]}
        if image:
            body["contents"][0]["parts"].insert(0, {
                "inline_data": {"mime_type": "image/jpeg", "data": image_to_base64(image)}
            })
    else:
        # OpenAI 兼容（中转站）
        url = f"{base_url}/chat/completions"
        headers = {"Authorization": f"Bearer {api_key}"}
        body = {"model": model, "messages": [{"role": "user", "content": prompt}]}

    async with httpx.AsyncClient(timeout=60, proxy=None) as client:
        resp = await client.post(url, json=body, headers=headers)
        return parse_response(resp.json(), provider)
```

### 前端 3 页架构

```
处理页: 选文件夹 → 开始处理 → 进度条 → 结果网格（输入→输出对比）
设置页: AI 服务配置 + 输出设置 + 激活码（扁平化，无 Profile 概念）
历史页: 按日期分组 + 搜索 + 重试失败
```

### 激活码系统

```
格式: TIER-EXPIRY-MACHINEID-SIGNATURE
示例: PRO-20270101-C95FA9A1-11553069086F

机器码: SHA256(硬件UUID + CPU + 磁盘序列号 + MAC地址)[:8]
签名: HMAC-SHA256(secret, "TIER-EXPIRY-MACHINEID")[:12]
验证: 网络时间（worldtimeapi → Google → Apple 回退）
```

### 打包流水线

```
1. Cython 编译 license.py → .so/.pyd（保护 HMAC 密钥）
2. PyInstaller 打包 Python 引擎 → 原生二进制
3. electron-builder 打包 Electron + 引擎 → .dmg/.exe
4. GitHub Actions 自动构建双平台
```

### macOS 标题栏

```css
/* 隐藏原生标题文字 */
--titlebar-height: 0px;
```

```js
// main.js
titleBarStyle: 'hiddenInset',
trafficLightPosition: { x: 14, y: 14 },
```

### 图片代理

```python
# Electron file:// 有 CORS 限制，用 HTTP 代理本地文件
@app.get("/api/file")
async def serve_local_file(path: str):
    from fastapi.responses import FileResponse
    return FileResponse(path)
```

CSP 需要加 `img-src http://127.0.0.1:*`

## 不做什么

- 不做 Profile 多配置系统（一个设置页搞定）
- 不做审核/统计页面（YAGNI）
- 不做传统算法回退（没 API key 就报错）
- 不做 rembg/OpenCV 本地处理（全靠 LLM）
- 不加 `@ts-ignore`、`eslint-disable` 等抑制方案

## 模板文件

模板文件在 `~/.claude/skills/yijian/templates/` 目录下。生成项目时从模板复制并替换占位符：

- `{{PROJECT_NAME}}` — 产品中文名
- `{{PROJECT_ID}}` — 英文标识符（小写，用于 package.json name）
- `{{DESCRIPTION}}` — 一句话功能描述
- `{{LLM_PROVIDER}}` — gemini / openai
- `{{DEFAULT_MODEL}}` — 默认模型名
- `{{CORE_STEP}}` — 核心处理步骤文件名
- `{{INPUT_TYPE}}` — 输入文件类型
- `{{OUTPUT_TYPE}}` — 输出文件类型
