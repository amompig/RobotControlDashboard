<div align="center">

<img src="docs/icon.png" width="96" alt="">

# Robot Control Dashboard Updater

一個 exe，把已安裝的看板升到最新版。不用打指令、不用裝 Python。

[![Release](https://img.shields.io/github/v/release/amompig/RobotControlDashboard?label=%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/amompig/RobotControlDashboard/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/amompig/RobotControlDashboard/total?label=%E4%B8%8B%E8%BC%89)](https://github.com/amompig/RobotControlDashboard/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)

### [⬇ 下載最新版](https://github.com/amompig/RobotControlDashboard/releases/latest)

</div>

---

## 快速開始

| | |
|---|---|
| **1. 下載** | 到 [Releases](https://github.com/amompig/RobotControlDashboard/releases/latest) 下載 `RobotDashboard_Update_*.exe`（約 110 MB） |
| **2. 雙擊** | 出現「Windows 已保護您的電腦」→ 按「其他資訊」→「仍要執行」 |
| **3. 關看板** | 按看板**整個視窗**最右上角的 ✕，「開始更新」會自己亮起 |
| **4. 開始更新** | 約 2 分鐘，完成後新版看板自己打開 |
| **5. 啟動機器人** | 在新版看板逐台按 ▶ |

> [!WARNING]
> 更新時要關掉看板，所有機器人會暫停。挑沒有機器人在做事的時間。對話記錄不會不見。

## 特色

- **自動找看板**：常見位置都找；找不到就讓你選資料夾。
- **先檢查再動手**：核對新版檔案、磁碟空間、看板有沒有開著。
- **自動備份**：舊版看板、機器人設定都留一份，不刪任何舊備份。
- **可退回**：出問題照下面步驟換回舊版。
- **只更新、不安裝**：沒裝過看板的電腦不會被改動。

## 常見問題

<details>
<summary>畫面出現的結果是什麼意思？</summary>

| 畫面寫 | 意思 | 怎麼做 |
|---|---|---|
| 更新完成，新版看板已打開 | 成功 | 逐台啟動機器人 |
| 沒有更動（…） | 什麼都沒改，舊版照常可用 | 照括號裡的原因處理，按「重新檢查」 |
| 部分步驟失敗（…） | 新版已換上，但有步驟沒做好 | 寫「新版看板沒有起來」→ 手動雙擊看板資料夾裡的 `RobotDashboard.exe`；還是不行就退回舊版 |
| 這台電腦沒有找到看板 | 看板不在常見位置 | 按「選擇看板資料夾…」，選放 `RobotDashboard.exe` 的資料夾 |
| 列出好幾個資料夾 | 找到不只一個看板 | 選你平常用的那個，按「用選取的資料夾」 |
| 更新程式已經開著了 | 開了兩次 | 用已經開著的那個視窗 |
| 有 N 條看板 hook 寫法不同沒改到 | 小問題 | 更新完在看板按「更新」修 |

每個結果畫面都有「打開記錄」：`<看板資料夾>\logs\update-p10.log`。
</details>

<details>
<summary>為什麼 Windows 或防毒軟體會擋？</summary>

程式沒有數位簽章。Windows 藍色畫面按「其他資訊 → 仍要執行」；防毒軟體擋下時選「允許」，或從隔離區還原。想確認檔案沒被改過，見「核對檔案」。
</details>

<details>
<summary>自動備份放在哪？</summary>

- 舊版看板：`<看板資料夾>\RobotDashboard.exe.bak.<日期>`
- 機器人設定：`<看板資料夾>\state.json.bak.<日期>`
- Claude 設定（只有真的要改時）：`%USERPROFILE%\.claude\settings.json.bak-hookguard-<日期>`

同一天重跑也不會蓋掉第一次的備份。
</details>

<details>
<summary>怎麼退回舊版？</summary>

1. 關掉看板。
2. 在看板資料夾：把 `RobotDashboard.exe` 改名成 `RobotDashboard.exe.failed`；把 `RobotDashboard.exe.bak.<日期>` 複製一份，改名成 `RobotDashboard.exe`。
3. `state.json` 通常不用退。只有舊版打開後機器人不見或設定怪怪的，才把現在的 `state.json` 改名成 `state.json.new`，再把 `state.json.bak.<日期>` 複製一份改名成 `state.json`。
4. Claude 設定不用退（新舊版都相容）。
5. 雙擊 `RobotDashboard.exe`，逐台啟動機器人。
6. 有「RobotDashboard 任務同步」排程的話：開「工作排程器」確認它是「已啟用」。
</details>

<details>
<summary>核對檔案</summary>

在 exe 上按右鍵 → 內容看大小，或用 PowerShell `Get-FileHash` 對照 Release 頁面寫的 SHA256。
</details>

<details>
<summary>Release 頁的「Source code (zip)」是什麼？</summary>

GitHub 自動附在每個 Release 上，內容只是本頁說明，不含程式。下載 exe 就好。
</details>
