# WeChat MP Reader — 微信公众号文章抓取工具

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg" alt="Platform">
</p>

> 🚀 一键抓取微信公众号文章，转换为 Markdown 格式保存到本地。

## ✨ 功能特点

- **一键抓取** — 输入文章链接，自动提取完整内容
- **Markdown 输出** — 保留文章结构、图片、视频、链接等格式
- **轻量高效** — 纯 HTTP 请求，无需浏览器，速度快
- **命令行 + API** — 支持命令行使用和 Python 代码调用

## 📦 安装

### 依赖要求

- Python 3.8+
- requests 库

```bash
pip install requests
```

### 克隆仓库

```bash
git clone https://github.com/ai-fzx/fzx_wechat_article.git
cd fzx_wechat_article
```

## 🚀 使用方法

### 命令行方式

```bash
python scripts/fetch_wechat_article.py <文章链接> [选项]
```

**参数说明：**

| 参数 | 说明 | 示例 |
|------|------|------|
| `url` | 微信公众号文章链接（必需） | `"https://mp.weixin.qq.com/s/xxxxx"` |
| `-o, --output` | 输出目录（默认：当前目录） | `-o ./articles` |
| `--json` | 以 JSON 格式输出元数据 | `--json` |

**使用示例：**

```bash
# 基本用法
python scripts/fetch_wechat_article.py "https://mp.weixin.qq.com/s/xxxxx"

# 指定输出目录
python scripts/fetch_wechat_article.py "https://mp.weixin.qq.com/s/xxxxx" -o ./articles

# 只输出 JSON 元数据
python scripts/fetch_wechat_article.py "https://mp.weixin.qq.com/s/xxxxx" --json
```

### Python API 方式

```python
from scripts.fetch_wechat_article import fetch_article

result = fetch_article(
    url="https://mp.weixin.qq.com/s/xxxxx",
    output_dir="./articles"
)

print(result['title'])      # 文章标题
print(result['author'])     # 公众号名称
print(result['content'])    # Markdown 正文
print(result['filepath'])   # 保存的文件路径
```

## 📄 输出格式

生成的 Markdown 文件结构：

```markdown
# 文章标题

**公众号**: 公众号名称
**发布时间**: 2024-01-01
**封面**: ![封面](封面图链接)
**原文链接**: https://mp.weixin.qq.com/s/xxxxx

---

正文内容...

![图片](图片链接)

[视频](视频链接)
```

## ⚠️ 注意事项

1. **网络要求** — 需要能访问 `mp.weixin.qq.com`
2. **反爬机制** — 频繁抓取可能触发微信的反爬机制，建议适当控制请求频率
3. **链接有效性** — 确保文章链接未过期或被删除
4. **图片链接** — 生成的 Markdown 中图片使用微信 CDN 原链接，长期有效性取决于微信策略

## 🔧 故障排查

| 问题 | 可能原因 | 解决方案 |
|------|---------|---------|
| 无法提取正文 | 页面结构变化 | 检查微信是否更新了页面结构 |
| 返回 403 | 被反爬拦截 | 稍后再试，或更换 IP |
| 标题为空 | 文章被删除/受限 | 确认链接可在浏览器正常打开 |
| 图片不显示 | 微信 CDN 链接过期 | 使用 `--images` 下载到本地 |

## 📁 项目结构

```
fzx_wechat_article/
├── README.md                          # 项目说明
├── LICENSE                            # 许可证
├── scripts/
│   └── fetch_wechat_article.py       # 核心抓取脚本
└── .gitignore                         # Git 忽略配置
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源。

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/ai-fzx">ai-fzx</a>
</p>
