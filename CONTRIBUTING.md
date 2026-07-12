# 一起收集等待煎熬 ⏳

**繁體中文** · [English](CONTRIBUTING.en.md)

歡迎把你等審查時的內心 OS 貢獻上來。

**所有貢獻一律透過 Pull Request**——不直接改 `main`,讓大家一起看過再合併。

所有內容都拆成獨立的資料檔,**你完全不用動到 `index.html`**:

| 檔案 | 內容 |
| --- | --- |
| `quotes.js` | 等待煎熬語錄 |
| `reasons.js` | 為什麼還沒有消息 |

<br>

## 怎麼加一句語錄

1. 按右上角的 **Fork**,把這個專案複製到你自己的帳號底下。
2. 打開 **`quotes.js`**,在 `window.QUOTES` 陣列的最後加上一筆:
   ```js
   { en: "Status: Under Review. Same as yesterday.", zh: "每天登入,狀態還是那三個字。" },
   ```
   - `en`:一句等審查時的內心 OS(英文)。
   - `zh`:一句中文旁白。
3. Commit 之後送出 **Pull Request**,標題簡單說明你加了什麼。

想補充「為什麼還沒有消息」就改 **`reasons.js`**,格式如下:

```js
{ title: "Short title", en: "English explanation", zh: "中文旁白(帶一點安慰)" },
```

<br>

## 在本機確認

直接用瀏覽器打開 `index.html` 就能看到效果——資料是透過 `<script src>` 載入的,不需要架伺服器。

<br>

## 幾個小規矩

- 保持自嘲、療癒,**別酸別人**,也不點名真實的人、期刊或投稿編號。
- 一次 Pull Request 加一到數句就好,方便大家 review。
- 中英各一句,維持全站的雙語風格。
- 不確定要不要加?先開一個 Issue 討論也可以。

<br>

## 想改功能

介面、動畫、分享、深淺色主題之類的改動同樣歡迎,一樣送 Pull Request、附上簡短說明就好。

謝謝你讓漫長的等待多一點陪伴。結果不在你手上,但下一份稿在。⏳
