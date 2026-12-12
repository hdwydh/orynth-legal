# Orynth Legal · GitHub Pages

Orynth 的隐私政策与支持页静态站点，托管在 GitHub Pages：

- 仓库：`git@github.com:hdwydh/orynth-legal.git`
- 首页：`https://hdwydh.github.io/orynth-legal/`
- 隐私政策：`https://hdwydh.github.io/orynth-legal/privacy/`
- 支持：`https://hdwydh.github.io/orynth-legal/support/`

纯静态 HTML + CSS，无构建、无后端。中文和 English 在同一页，顶部可跳转；深色品牌样式，移动端可用。

> 这些页面**不包含任何 App 数据**，可以放在公开仓库。不要把 App 源码、证书或密钥放进这个站点。

![预览](preview.png)

## 1. 联系方式

- 支持邮箱：`hdwydh@outlook.com`
- GitHub Issues：`https://github.com/hdwydh/orynth-legal/issues`
- 隐私页/支持页都有 `#zh` / `#en` 锚点；App 内 About 会按当前语言打开对应段。中英文冲突时以中文版本为准。

如需更换邮箱，改 `privacy/index.html` 与 `support/index.html` 两处即可。

## 2. 推送站点

仓库已经创建，站点内容就是本目录（`legal-site/`）。把内容推送到仓库根目录：

```bash
# 在一个临时目录克隆空仓库
git clone git@github.com:hdwydh/orynth-legal.git /tmp/orynth-legal

# 复制站点内容（包含 .nojekyll）
cp -R /path/to/Orynth/legal-site/. /tmp/orynth-legal/

cd /tmp/orynth-legal
git add -A
git commit -m "Add Orynth privacy policy and support pages"
git push origin main
```

根目录应直接有 `index.html`、`privacy/`、`support/`、`assets/` 和 `.nojekyll`。

本地预览：

```bash
cd legal-site
python3 -m http.server 8765
# http://127.0.0.1:8765/
```

## 3. GitHub Pages（已启用）

Pages 已从 `main` / `(root)` 部署；push 到 `main` 后，GitHub 的 **pages build and deployment** 会自动构建并发布。

项目站点地址：

```text
https://hdwydh.github.io/orynth-legal/
https://hdwydh.github.io/orynth-legal/privacy/
https://hdwydh.github.io/orynth-legal/support/
```

如果以后需要重新启用：仓库 → **Settings** → **Pages** → **Source** 选 `Deploy from a branch` → `main` / `(root)` → Save。

> 站点内链接都是**相对路径**，使用 GitHub Pages 默认地址 `https://hdwydh.github.io/orynth-legal/`。

## 4. 填入 App Store Connect

| 字段 | 值 |
| --- | --- |
| Privacy Policy URL | `https://hdwydh.github.io/orynth-legal/privacy/` |
| Support URL | `https://hdwydh.github.io/orynth-legal/support/` |
| 反馈邮箱（TestFlight） | `hdwydh@outlook.com` |

外部 TestFlight 也需要 Privacy Policy URL。

## 5. 当前限制

- 页面是静态 HTML，不收集访问数据，不含分析脚本。
- `assets/icon.png` 是 App 图标，仅用于页面品牌展示。
- 隐私政策/支持页的可访问性检查：直接打开两个 URL，确认 HTTPS、手机宽度排版、`mailto:` 和 GitHub Issues 链接。
- 站点不绑定自定义域名，统一使用 GitHub Pages 默认地址。
