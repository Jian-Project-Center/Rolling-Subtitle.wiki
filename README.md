# Wiki 上传说明

本目录包含 [Rolling-Subtitle Wiki](https://github.com/Jian11323/Rolling-Subtitle/wiki) 的页面源文件。

## 页面结构

| 文件 | Wiki 页面 |
|------|-----------|
| `Home.md` | 首页 |
| `_Sidebar.md` | 侧边栏导航 |
| `主界面与基本操作.md` | 主界面与基本操作 |
| `显示内容说明.md` | 显示内容说明 |
| `设置-外观与显示.md` | 设置 · 外观与显示 |
| `设置-音频与语音播报.md` | 设置 · 音频与语音播报 |
| `设置-数据源.md` | 设置 · 数据源 |
| `设置-高级.md` | 设置 · 高级 |
| `常见问题.md` | 常见问题 |

## 上传到 GitHub Wiki

```bash
# 1. 克隆 Wiki 仓库（需已配置 GitHub 访问权限）
git clone https://github.com/Jian11323/Rolling-Subtitle.wiki.git

# 2. 复制本目录下所有 .md 文件到克隆目录
cp wiki/*.md Rolling-Subtitle.wiki/

# 3. 提交并推送
cd Rolling-Subtitle.wiki
git add .
git commit -m "更新使用说明书"
git push origin master
```

也可在 GitHub 网页端 **Wiki → New Page** 逐页粘贴各 `.md` 文件内容。

## 注意事项

- GitHub Wiki 使用 `Home` 作为首页（对应 `Home.md`）
- `_Sidebar.md` 控制左侧导航栏
- 页面间链接使用 `[文字](页面名)` 格式，不含 `.md` 后缀
