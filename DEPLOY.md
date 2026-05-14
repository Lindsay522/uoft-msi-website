# 把网站发布到 GitHub Pages（对外链接）

发布后你会得到：`https://你的GitHub用户名.github.io/仓库名/`

---

## 方法一：不用 Git（适合你现在电脑装不了 git 的情况）

1. 打开 [GitHub](https://github.com) 并登录。
2. 右上角 **+** → **New repository**。
3. **Repository name** 填一个名字，例如：`msi-support-website`（记下这个名字，链接里会用到）。
4. 选 **Public**，勾选 **Add a README** 也可以不勾，点 **Create repository**。
5. 在新仓库页面点 **Add file** → **Upload files**。
6. 把本机项目里的这些一起拖进去（保持目录结构）：
   - `index.html`
   - 整个文件夹 `css/`（里面有 `styles.css`）
   - 整个文件夹 `js/`（里面有 `main.js`）
7. 页面下方 **Commit changes** 填说明（如 `Add site`）→ **Commit changes**。
8. 打开仓库 **Settings** → 左侧 **Pages**。
9. **Build and deployment** 里 **Source** 选 **Deploy from a branch**。
10. **Branch** 选 `main` 和 **`/ (root)`** → **Save**。
11. 等 1～3 分钟，同一页会显示 **Your site is live at …** 那就是对外宣传用的链接。

以后改网页：在 GitHub 上对应文件点 **铅笔** 编辑，或重新 **Upload files** 覆盖。

---

## 方法二：用 Git（以后改起来更方便）

先在本机安装命令行工具：弹出提示时安装 **Xcode Command Line Tools**（终端执行 `xcode-select --install` 或按系统提示操作）。

然后在终端执行（把 `你的用户名` 和 `仓库名` 换成你的）：

```bash
cd /Users/lindsaylin/projects/msi-support-website
git init
git add .
git commit -m "Initial MSI site"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

再到仓库 **Settings → Pages**，同上选 **`main`** + **`/ (root)`**。

若 `git push` 要求登录，按 GitHub 说明用 **Personal Access Token** 或 **GitHub CLI** 登录即可。

---

## 宣传时建议

- 对外材料里可同时放上学校门户小组页：  
  https://sop.utoronto.ca/group/mathematics-support-initiative-msi/
