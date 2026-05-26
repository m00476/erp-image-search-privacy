# ERP 图片搜索扩展隐私政策

这是一个用于 Microsoft Edge 扩展上架审核的静态隐私政策页面项目。

扩展名称：ERP 图片搜索

页面文件：`index.html`

## 本地查看

直接用浏览器打开 `index.html` 即可查看隐私政策页面。

## 部署到 GitHub Pages

### 1. 创建 GitHub 仓库

1. 登录 GitHub。
2. 点击右上角 `+`，选择 `New repository`。
3. 填写仓库名称，例如：`erp-image-search-privacy`。
4. 仓库可选择 `Public`。
5. 点击 `Create repository`。

### 2. 上传项目文件

在当前项目目录中执行以下命令：

```bash
git init
git add index.html README.md
git commit -m "Add privacy policy page"
git branch -M main
git remote add origin https://github.com/你的用户名/erp-image-search-privacy.git
git push -u origin main
```

请将命令中的 `你的用户名` 替换为你的 GitHub 用户名。

如果你已经创建过本地 Git 仓库，只需要确认远程地址后执行：

```bash
git add index.html README.md
git commit -m "Add privacy policy page"
git push
```

### 3. 启用 GitHub Pages

1. 打开 GitHub 仓库页面。
2. 点击 `Settings`。
3. 在左侧菜单点击 `Pages`。
4. 在 `Build and deployment` 区域中，`Source` 选择 `Deploy from a branch`。
5. `Branch` 选择 `main`，目录选择 `/root`。
6. 点击 `Save`。
7. 等待 GitHub Pages 完成部署，通常需要几十秒到几分钟。

### 4. 获取公开隐私政策网址

启用 GitHub Pages 后，隐私政策页面网址通常为：

```text
https://你的用户名.github.io/erp-image-search-privacy/
```

如果你的仓库名称不同，请将上方网址中的 `erp-image-search-privacy` 替换为实际仓库名称。

这个公开网址可以填写到 Microsoft Edge 开发者后台的“隐私策略”输入框中。

## 文件结构

```text
erp-image-search-privacy/
├── index.html
└── README.md
```
