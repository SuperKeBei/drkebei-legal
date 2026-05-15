# 微醺診間 — 法律資訊頁面（GitHub Pages 部署用）

這個資料夾是「科北醫生的微醺診間」三份法律文件的可部署版本。
推到 GitHub 後啟用 Pages 即可獲得公開 HTTPS 網址，給 Meta App Review 使用。

---

## 📂 資料夾結構

```
legal-site/
├── _config.yml              # Jekyll 設定（GitHub Pages 自動讀取）
├── index.md                 # 首頁（連往三份文件）
├── privacy-policy.md        # 隱私權政策
├── terms-of-service.md      # 服務條款
├── data-deletion.md         # 資料刪除說明
└── README.md                # 本檔案
```

---

## 🚀 部署步驟（10 分鐘搞定）

### 步驟 1：建立 GitHub Repo

到 [github.com](https://github.com) 建立新 repo：

- **Repo 名稱**：`drkebei-legal`（或你喜歡的名字）
- **可見性**：選 **Public**（私有 repo 的 Pages 要付費）
- **不要** 勾選「Add README」、「Add .gitignore」、「Add license」（會跟我們本地檔案衝突）

### 步驟 2：把這個資料夾推上去

在終端機跑：

```bash
cd ~/Documents/Claude/Projects/DrKeBeiandCat/legal-site

git init
git add .
git commit -m "初版法律文件"
git branch -M main
git remote add origin https://github.com/SuperKeBei/drkebei-legal.git
git push -u origin main
```

> ⚠️ 把 `<你的GitHub帳號>` 換成你實際的 GitHub username

### 步驟 3：啟用 GitHub Pages

到 repo 頁面：

1. 點 **Settings** → 左側選單 **Pages**
2. 在 **Source** 下：
   - Branch：選 **main**
   - Folder：選 **/ (root)**
3. 點 **Save**
4. 等 1-2 分鐘讓 GitHub 部署

部署完成後會顯示綠色提示：
`Your site is live at https://superkebei.github.io/drkebei-legal/`

### 步驟 4：取得三份文件的公開 URL

部署完成後，Meta App Review 用以下 URL：

| 文件 | URL |
|---|---|
| 首頁 | `https://superkebei.github.io/drkebei-legal/` |
| 隱私權政策 | `https://superkebei.github.io/drkebei-legal/privacy-policy.html` |
| 服務條款 | `https://superkebei.github.io/drkebei-legal/terms-of-service.html` |
| 資料刪除說明 | `https://superkebei.github.io/drkebei-legal/data-deletion.html` |

---

## ✏️ 日後更新文件

如要修改文件內容：

```bash
cd ~/Documents/Claude/Projects/DrKeBeiandCat/legal-site
# 編輯 .md 檔案
git add .
git commit -m "更新隱私政策 - 2026-XX-XX"
git push
```

GitHub Pages 會在 1-2 分鐘內自動重新部署。

---

## 🌐 進階：綁定自訂網域（選用）

如想用 `legal.drkebei.com` 之類的網址：

1. 在 repo 根目錄建立 `CNAME` 檔案，內容寫網域名
2. 在你的網域 DNS 設定加 CNAME 紀錄指向 `<你的帳號>.github.io`
3. 在 Settings → Pages → Custom domain 填入網域並勾選 Enforce HTTPS

---

## 🔍 本機預覽（選用）

想在推上 GitHub 前先看效果：

```bash
cd ~/Documents/Claude/Projects/DrKeBeiandCat/legal-site
# 需要先裝 ruby 與 bundler
gem install jekyll bundler
bundle init
bundle add jekyll
bundle add jekyll-theme-cayman
bundle exec jekyll serve
```

開 <http://localhost:4000>。

---

## ⚠️ 注意事項

- **法律審閱**：上線前**強烈建議**請律師審閱三份文件，尤其醫療法規部分
- **聯絡 Email**：目前所有文件均使用 `tmukebei@gmail.com`，若要改成專用信箱請於三份 `.md` 內全文取代
- **單一資料來源**：以 `legal-site/` 為準。如同時改 `docs/legal/` 與 `legal-site/`，會造成版本不一致
