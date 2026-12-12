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

- 支持邮箱：`hdwydh@163.com`
- GitHub Issues：`https://github.com/hdwydh/orynth-legal/issues`

如需更换邮箱，改 `privacy/index.html` 与 `support/index.html` 两处即可。

## 2. 推送站点

仓库已经创建，站点内容就是本目录（`legal-site/`）。把内容推送到仓库根目录：

```bash
# 在一个临时目录克隆空仓库
git clone git@github.com:hdwydh/orynth-legal.git /tmp/orynth-legal

# 复制站点内容（包含 .nojekyll 和 .github/workflows/pages.yml）
cp -R /path/to/Orynth/legal-site/. /tmp/orynth-legal/

cd /tmp/orynth-legal
git add -A
git commit -m "Add Orynth privacy policy and support pages"
git push origin main
```

根目录应直接有 `index.html`、`privacy/`、`support/`、`assets/`、`.nojekyll` 和 `.github/workflows/pages.yml`。

本地预览：

```bash
cd legal-site
python3 -m http.server 8765
# http://127.0.0.1:8765/
```

## 3. 开启 GitHub Pages

仓库已包含 `.github/workflows/pages.yml`，push 到 `main` 后会自动部署。

- 如果 Actions 的 **Deploy GitHub Pages** 成功，URL 在 Actions run 的 `page_url` 或 Settings → Pages 中。
- 如果第一次运行提示 Pages 未启用：
  1. 打开仓库 → **Settings** → **Pages**；
  2. **Build and deployment** → **Source** 选 **GitHub Actions**；
  3. 回到 **Actions** → **Deploy GitHub Pages** → **Run workflow**。

也可以改用分支部署：Settings → Pages → Source `Deploy from a branch` → `main` / `(root)`。

项目站点默认地址：

```text
https://hdwydh.github.io/orynth-legal/
https://hdwydh.github.io/orynth-legal/privacy/
https://hdwydh.github.io/orynth-legal/support/
```

> 站点内链接都是**相对路径**，项目站点（带 `/orynth-legal/` 前缀）和自定义域名都能正常工作。

## 4. 填入 App Store Connect

| 字段 | 值 |
| --- | --- |
| Privacy Policy URL | `https://hdwydh.github.io/orynth-legal/privacy/` |
| Support URL | `https://hdwydh.github.io/orynth-legal/support/` |
| 反馈邮箱（TestFlight） | `hdwydh@163.com` |

外部 TestFlight 也需要 Privacy Policy URL。

## 5. 可选：绑定 `orynth.app`

如果 `orynth.app` 归你所有：

1. 在仓库根目录添加 `CNAME` 文件，内容为：

   ```text
   orynth.app
   ```

2. 在域名 DNS 服务商配置 GitHub Pages：
   - 根域名 `@` 的 A 记录：`185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
   - `www` 的 CNAME：`hdwydh.github.io`
3. 回到 GitHub Pages 设置，填写 Custom domain `orynth.app`，勾选 **Enforce HTTPS**。
4. 生效后使用：

   ```text
   https://orynth.app/privacy/
   https://orynth.app/support/
   ```

## 6. 当前限制

- 页面是静态 HTML，不收集访问数据，不含分析脚本。
- `assets/icon.png` 是 App 图标，仅用于页面品牌展示。
- 隐私政策/支持页的可访问性检查：直接打开两个 URL，确认 HTTPS、手机宽度排版、`mailto:` 和 GitHub Issues 链接。
