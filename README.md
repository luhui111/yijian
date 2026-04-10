# /yijian — 一键 AI 工具生成器

> 一句话需求，生成完整桌面应用。Python 引擎 + Electron 前端 + LLM API + 打包 + 激活码。

## 这是什么

`/yijian` 是一个 [Claude Code](https://claude.ai/claude-code) 的 Skill，用于快速生成基于大模型的桌面工具应用。

输入一句话描述你想要的工具，它会生成一个完整的、可运行的、可打包分发的桌面应用项目。

## 快速开始

在 Claude Code 中：

```
/yijian 做一个T恤印花提取工具
```

就这样。它会问你几个问题，然后生成完整项目。

## 生成的项目包含什么

```
你的工具/
├── engine/          # Python FastAPI 后端（任务调度 + LLM 调用 + 数据库）
├── electron/        # Electron 前端（3页：处理 + 历史 + 设置）
├── scripts/         # 激活码生成器（CLI + Web GUI）
├── .github/         # GitHub Actions 双平台自动打包
├── package.json     # 一键 npm start 启动
└── ...
```

### 技术栈

| 层 | 技术 | 说明 |
|---|------|------|
| 后端 | Python + FastAPI + SQLite | 任务队列、WebSocket 实时进度、REST API |
| 前端 | Electron + 原生 JS | 3 页 SPA（处理页 / 历史页 / 设置页）+ 引导向导 |
| AI | Gemini / OpenAI 兼容 | 支持官方 API + 中转站，自动重试 |
| 打包 | PyInstaller + electron-builder | macOS .dmg + Windows .exe，一键构建 |
| 保护 | Cython + HMAC 激活码 | 核心逻辑编译为 C，机器码绑定 |
| CI/CD | GitHub Actions | push tag 自动构建双平台安装包 |

### 前端 3 页架构

- **处理页** — 选文件夹 → 开始处理 → 进度条 → 输入/输出对比网格
- **历史页** — 按日期分组 + 搜索 + 重试失败项
- **设置页** — AI 服务配置 + 输出设置 + 激活码管理

### 激活码系统

```
格式: TIER-EXPIRY-MACHINEID-SIGNATURE
示例: PRO-20270101-C95FA9A1-11553069086F
```

- 机器码：SHA256(硬件 UUID + CPU + 磁盘 + MAC 地址)
- 签名：HMAC-SHA256，Cython 编译保护密钥
- 验证：网络时间防篡改（worldtimeapi → Google → Apple 回退）
- 附带注册机（CLI + Web GUI），Nuitka 编译为独立二进制

## 用法示例

```bash
# 图片处理类
/yijian 做一个商品白底图自动生成工具
/yijian 做一个批量去水印工具
/yijian 做一个证件照自动裁剪工具

# 文本处理类
/yijian 做一个批量翻译 Excel 表格的工具
/yijian 做一个合同关键条款提取工具
/yijian 做一个简历自动筛选工具

# 视频/音频类
/yijian 做一个视频字幕自动生成工具
/yijian 做一个播客转文字工具

# 数据处理类
/yijian 做一个 PDF 表格识别导出 Excel 的工具
/yijian 做一个电商商品信息批量采集工具
```

## 安装

### 方法 1：Clone 到 Claude Code skills 目录

```bash
git clone https://github.com/luhui111/yijian.git ~/.claude/skills/yijian
```

### 方法 2：手动复制

1. 下载本仓库
2. 放到 `~/.claude/skills/yijian/`
3. 确保 `SKILL.md` 在根目录

安装后在 Claude Code 中输入 `/yijian` 即可使用。

## 从实战中提炼

这个 Skill 从 [英纳抠图王](https://github.com/luhui111/-) 项目中提炼而来。该项目是一个 AI T 恤印花提取桌面工具，经历了完整的开发周期：

- 从 OpenCV 传统算法 → Gemini AI 直出的技术演进
- 从 6 页复杂 UI → 3 页精简架构的产品重构
- 30+ 轮 bug 修复和代码审计
- macOS + Windows 双平台打包和分发

所有踩过的坑都沉淀在了这个 Skill 里：

- `proxy=None` 绕过 macOS 系统代理
- `--titlebar-height: 0px` 隐藏 macOS 原生标题文字
- `/api/file` 代理解决 Electron `file://` CORS 限制
- PyInstaller `strip=False` 防止 Windows DLL 损坏
- `certifi` SSL 证书捆绑解决 Windows HTTPS 问题
- PowerShell 替代 wmic 获取 Windows 10+ 机器码

## 目录结构

```
yijian/
├── SKILL.md                    # Skill 主文件（Claude Code 读取）
├── README.md                   # 本文件
└── templates/                  # 项目模板
    ├── package.json.tmpl       # Electron + builder 配置
    ├── requirements-ci.txt.tmpl # CI Python 依赖
    └── build.yml.tmpl          # GitHub Actions 打包流水线
```

## 开发者

Developed by 芦荟

## License

MIT
