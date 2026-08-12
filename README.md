# 心之住｜包租投報率計算機

這是一個純靜態網站，不需要資料庫、登入或後端。案場資料只會儲存在使用者自己的瀏覽器中。

## 部署到 Vercel（建議）

1. 建立 GitHub repository，並將這個 `rental-calculator` 資料夾中的所有檔案上傳到 repository 根目錄。
2. 登入 [Vercel](https://vercel.com)，選擇 **Add New → Project**，匯入該 GitHub repository。
3. Framework Preset 選擇 **Other**；不需 Build Command，也不需 Output Directory。
4. 點選 **Deploy**，即可取得免費公開網址。

## 部署到 GitHub Pages

1. 建立 GitHub repository，並將這個資料夾中的所有檔案上傳到 repository 根目錄。
2. GitHub repository → **Settings → Pages**。
3. 在 **Build and deployment** 選擇 **Deploy from a branch**，指定 `main` branch 與 `/(root)`。
4. 儲存後，GitHub 會顯示公開網址。

## 檔案

- `index.html`：主程式。
- `assets/brand-logo-transparent.png`：心之住品牌 Logo。
- `vercel.json`：Vercel 部署設定。

部署後可直接使用手機或電腦瀏覽器開啟。若清除瀏覽器網站資料，已儲存的案場試算也會一併移除。
