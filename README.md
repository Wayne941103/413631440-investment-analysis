# 台股漲跌幅與近期大盤走向分析

本專案為「專業排版與設計」期末報告，使用 XeLaTeX 編譯 `main.tex`（於專案資料夾執行 `xelatex main.tex` 三次以建立目錄）；目前會自動載入專案根目錄的 `TKU-logo-3cm.png`，也可改放 `images/tku_logo.jpg`。

目前已產生 `main.pdf`（A4、9 頁），並以 Git 建立 4 筆有實際檔案差異的本機 commit。GitHub 推送仍需先建立遠端 repository，再設定 remote URL。

## 編譯環境

- Windows、MiKTeX 與 XeLaTeX
- TeX 套件：`fontspec`、`xeCJK`、`geometry`、`fancyhdr`、`lastpage`、`titlesec`、`caption`、`listings`、`hyperref`、`changepage`、`graphicx`、`booktabs`、`array`、`xcolor`
- 字型會依序選取可用字型；若 MiKTeX 提示缺少套件，請安裝後再編譯。

## 專案內容

- `main.tex`：論文原始碼
- `TKU-logo-3cm.png`：已提供的淡江大學校徽圖片，會用於 Figure 1 與 Figure 2；若改放 `images/tku_logo.jpg`，主文件也能讀取該檔。
- 論文中的市場行情表依考題提供的示例數字排版；日期未含年份，不能視為已查證的即時行情。Python listings 為示範範本，非實際研究程式或實證結果。

## VS Code 編譯

已在 `.vscode/settings.json` 設定 LaTeX Workshop 使用 XeLaTeX，並在存檔時執行三次以更新目錄、頁碼和交叉參照。命令列也可在此資料夾執行 `xelatex main.tex` 三次。

若編譯提示找不到 `xeCJK.sty`，請先透過 MiKTeX Console 的 Packages 頁面安裝 `xeCJK`，再重試。本專案使用 MiKTeX `xecjk` 套件安裝成功後，已完成三次編譯。

## 建議的有效 commit

本機已建立以下四筆有內容差異的提交：

1. `chore: 建立期末報告專案與加入校徽`
2. `feat: 完成投資分析論文與 MDPI 排版`
3. `build: 設定 LaTeX Workshop 使用 XeLaTeX`
4. `build: 加入九頁 XeLaTeX PDF 成品`

## GitHub 推送與 ZIP 打包

先在 GitHub 建立空白 repository，將下面的 URL 替換為自己的 repository URL，再於本資料夾執行：

```powershell
git remote add origin https://github.com/<username>/<repository>.git
git branch -M main
git push -u origin main
```

重建學號 ZIP（包含主檔、PDF、校徽、設定和 images 資料夾；不含 `.git` 與 LaTeX 暫存檔）：

```powershell
Compress-Archive -Path .gitignore,README.md,main.tex,main.pdf,TKU-logo-3cm.png,images,.vscode -DestinationPath ..\413631440.zip -Force
```

此工作目錄尚未設定 GitHub remote，因此遠端 repository 建立並提供 URL 後才能推送。
