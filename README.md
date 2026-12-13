# windows-powershell-encoding-skill

A Codex skill for avoiding Unicode, UTF-8, and mojibake failures when Windows, PowerShell, terminal rendering, and Chinese/CJK text overlap.

## 先測試目前的環境

這是給 AI 助手的操作守則和診斷腳本。先在專案中用新建的測試檔寫入、再讀回一行繁體中文，核對字元和 UTF-8 位元組。通過就能繼續備課，不必另裝技能或更換 PowerShell。不要拿原本的教學筆記當測試檔。

遇到中文亂碼、舊版 Big5 檔或跨程式傳送文字時，再使用這份守則。從本專案執行下方診斷，查看 fileWriteTest.utf8RoundTripPassed。它只檢查本次 PowerShell 的檔案寫入，不代表其他工具或所有舊檔都正確。測試檔位置見 tempRoot。

診斷腳本需要 PowerShell 7.6.1 以上，可直接使用符合條件的內附版本。psHome 是執行中的主機，pwshCommandPath 是搜尋路徑解析的位置，兩者可能不同。codex-bundled 代表辨識到 Codex 內附路徑，不應只因 WindowsApps 目錄就推論安裝方式。若真的需要安裝，請查閱 [Microsoft 安裝說明](https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows)。

## Validation

Run the environment diagnostic and this repository's ASCII-only PowerShell source check with PowerShell 7.6.1+:

```powershell
pwsh -NoProfile -File .\scripts\diagnose-powershell-encoding.ps1
```

```powershell
pwsh -NoProfile -File .\scripts\assert-no-nonascii-ps1.ps1
```
