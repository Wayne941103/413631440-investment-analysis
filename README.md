# 台股漲跌幅與近期大盤走向分析

本專案為「專業排版與設計」期末報告，使用 XeLaTeX 編譯 `main.tex`（於專案資料夾執行 `xelatex main.tex` 三次以建立目錄）；目前會自動載入專案根目錄的 `TKU-logo-3cm.png`，也可改放 `images/tku_logo.jpg`。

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

若編譯提示找不到 `xeCJK.sty`，請先透過 MiKTeX Console 的 Packages 頁面安裝 `xeCJK`，再重試。這台環境曾遇到 MiKTeX 套件下載 SSL 錯誤；套件安裝成功前無法產生 PDF。

## 建議的有效 commit

在專案資料夾執行 `git init` 後，可分別提交專案骨架、論文內容和編譯設定，避免空白或重複 commit：

1. `git add .gitignore README.md images/README.md`；提交訊息 `feat: 建立期末報告專案骨架`
2. `git add main.tex`；提交訊息 `feat: 完成投資分析論文與排版`
3. `git add .vscode/settings.json`；提交訊息 `build: 設定 LaTeX Workshop 使用 XeLaTeX`

完成實際校徽、PDF 或研究資料後，應再將相應檔案與修訂獨立提交；不要為湊數建立沒有內容差異的 commit。
