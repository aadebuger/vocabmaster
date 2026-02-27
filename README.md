# VocabMaster 词力大师 - 官方网站

App Store 上架所需的三个页面：营销落地页、技术支持、隐私政策。

## 页面结构

```
index.html      → 营销落地页（产品介绍）
support.html    → 技术支持（FAQ + 联系方式）
privacy.html    → 隐私政策（完整隐私声明）
```

## 部署到 GitHub Pages

### 方法一：GitHub 网页操作

1. 在 GitHub 创建仓库，命名为 `vocabmaster` （或其他名称）
2. 上传这三个 HTML 文件到仓库根目录
3. 进入仓库 **Settings → Pages**
4. Source 选择 **Deploy from a branch**
5. Branch 选择 **main**，文件夹选择 **/ (root)**
6. 点击 Save

### 方法二：命令行

```bash
cd vocabmaster-pages
git init
git add .
git commit -m "VocabMaster website"
git remote add origin https://github.com/你的用户名/vocabmaster.git
git push -u origin main
```

然后在 GitHub 仓库 Settings → Pages 中启用。

### 访问地址

部署后访问地址为：
- 营销页：`https://你的用户名.github.io/vocabmaster/`
- 技术支持：`https://你的用户名.github.io/vocabmaster/support.html`
- 隐私政策：`https://你的用户名.github.io/vocabmaster/privacy.html`

## App Store Connect 填写

在 App Store Connect 中填入：
- **隐私政策 URL**：`https://你的用户名.github.io/vocabmaster/privacy.html`
- **技术支持 URL**：`https://你的用户名.github.io/vocabmaster/support.html`
- **营销 URL**（可选）：`https://你的用户名.github.io/vocabmaster/`

## 自定义

- 替换 `support@vocabmaster.app` 和 `privacy@vocabmaster.app` 为真实邮箱
- 替换 App Store 下载链接（`href="#"`）为真实链接
- 修改 `© 2026` 后的版权信息
