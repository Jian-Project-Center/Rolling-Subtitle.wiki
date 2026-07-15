# Wiki 上传说明

本目录包含 Rolling-Subtitle Wiki 的页面源文件，需同步到：

- GitHub：https://github.com/Jian11323/Rolling-Subtitle/wiki
- Gitee：https://gitee.com/jian0786/Rolling-Subtitle/wikis

## 页面结构

| 文件 | Wiki 页面 |
|------|-----------|
| `Home.md` | 首页 |
| `_Sidebar.md` | 侧边栏导航（GitHub；Gitee 视平台支持情况而定） |
| `主界面与基本操作.md` | 主界面与基本操作 |
| `显示内容说明.md` | 显示内容说明 |
| `设置-外观与显示.md` | 设置 · 外观与显示 |
| `设置-音频与语音播报.md` | 设置 · 音频与语音播报 |
| `设置-数据源.md` | 设置 · 数据源 |
| `设置-高级.md` | 设置 · 高级 |
| `常见问题.md` | 常见问题 |

## 上传到 GitHub Wiki

```bash
git clone https://github.com/Jian11323/Rolling-Subtitle.wiki.git
# 复制本目录下所有 .md 文件到克隆目录后
cd Rolling-Subtitle.wiki
git add .
git commit -m "docs(wiki): 同步 3.0.0 使用说明书"
git push origin master
```

## 上传到 Gitee Wiki

```bash
git clone https://gitee.com/jian0786/Rolling-Subtitle.wiki.git
# 同步相同 .md 文件后
cd Rolling-Subtitle.wiki
git add .
git commit -m "docs(wiki): 同步 3.0.0 使用说明书"
git push origin master
```

## 注意事项

- GitHub Wiki 使用 `Home` 作为首页（对应 `Home.md`）
- `_Sidebar.md` 控制 GitHub 左侧导航栏
- 页面间链接使用 `[文字](页面名)` 格式，不含 `.md` 后缀
- 两站内容应保持一致；发行说明以 `CHANGELOG.md` / `app/version.py` 为准
