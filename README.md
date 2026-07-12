# Still Under Review… ⏳

**繁體中文** · [English](README.en.md)

> 獻給每一個每天登入投稿系統、狀態還是那三個字的人。

一個關於「等審查」的小站——按一下,就再刷新一次那個永遠不變的狀態列。這裡收集了投稿等待時最真實的煎熬,也解釋了為什麼還沒有消息,陪你把漫長的等待熬成一個梗。

這是拒稿系列的「等待階段」:先在這裡等,然後去 [恭喜錄取版](https://we-are-pleased-to-inform-you.sectools.tw) 或 [被拒絕暖身版](https://we-regret-to-inform-you.sectools.tw);還在寫的話,還有 [寫不出來版](https://cant-write-my-paper.sectools.tw)。

🔗 **線上看:** <https://stwater20.github.io/still-under-review/>

<br>

## 這裡有什麼

- **等待煎熬產生器**——按一下,隨機跳出一句投稿等待時的內心 OS,搭配一句中文旁白,還有一條永遠停在 68% 的進度條。
- **為什麼還沒有消息?**——用真實的審稿流程解釋等待為什麼這麼久,順便安慰你:沉默通常不是壞消息。
- **一鍵分享**——支援 X、Facebook、LINE、Threads 與複製連結,手機還能用系統原生分享。
- **存成圖片**——把當下這份煎熬存成圖片,存證你今天又等了一天。
- **深色 / 淺色主題**——右上角一鍵切換,選擇會自動記住。
- **免安裝、純前端**——單一 HTML 檔搭配兩個資料檔就能運作。

<br>

## 在本機開啟

用瀏覽器直接打開 `index.html` 就好,不需要架伺服器。

<br>

## 一起貢獻等待語錄

歡迎把你等審查時的內心 OS 加進來。所有內容都放在獨立的資料檔裡,**你完全不用動到 `index.html`**:

| 檔案 | 內容 |
| --- | --- |
| `quotes.js` | 等待煎熬語錄 |
| `reasons.js` | 為什麼還沒有消息(帶安慰) |

流程很單純:**Fork → 編輯 `quotes.js` → 送出 Pull Request**。詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。

> 所有貢獻一律透過 Pull Request 進來,不直接改 `main`,讓每一句都有人再看過一次才合併。

<br>

## 專案結構

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 主頁面,包含所有樣式與互動 |
| `quotes.js` | 等待煎熬語錄資料 |
| `reasons.js` | 「為什麼還沒有消息」資料 |
| `CONTRIBUTING.md` | 貢獻指南 |
| `PULL_REQUEST_TEMPLATE.md` | Pull Request 範本 |

<br>

## 部署到 GitHub Pages

前往 **Settings → Pages**,把 Source 設為「Deploy from a branch」,分支選 `main`、資料夾選 `/ (root)`,存檔後即會發布。

<br>

## 免責聲明

站上的句子是取材自研究生日常的再創作,純粹用來自嘲與打氣。同儕審查很慢是常態,沉默多半只代表『還在流程裡』——如果超過期刊公告的一般時程,禮貌寄信問進度是合理的;在那之前,關掉投稿系統、去寫下一篇,對心情最好。結果不在你手上,但下一份稿在。

<br>

## 更多工具

想找更多實用小工具?歡迎逛逛 → <https://sectools.tw/tools>

---

<sub>Made for everyone still refreshing the submission portal. ⏳</sub>
