# 作業檢查表 Homework Checking List

給 A Plus 英語部老師用的紙本作業檢查表產生器。老師設定班級、作業（A.P.O. / H.H.H. / LHW）和學生名單，下載 PDF 印出來手寫打勾。

網址：https://englishmanageragent-lab.github.io/homework-checklist/

整個網站只有一個檔案：`index.html`。

## 資料存在哪裡

| 網站放在哪裡 | 登入方式 | 資料 |
|---|---|---|
| A Plus 平台（aplus-english-perf.web.app/homework.html） | 自動沿用平台登入 | 存在平台的 Firestore，老師們共用 |
| GitHub Pages | 按「用 Google 帳號登入」 | 同上（要先做下面的設定） |
| 沒有登入，或按「先不登入」 | 不用 | 只存在這台電腦的瀏覽器 |

Firestore 裡每個班級是一份文件：`homeworkSheets/{班級 id}`。

## 管理員要做的設定

1. Firestore 規則加上這一段，然後發布：

```
match /homeworkSheets/{id} {
  allow read, write: if request.auth != null
    && request.auth.token.email.matches('.*@apexagonacademy[.]org$');
}
```

2. 用 GitHub Pages 網址的話：Firebase Console → Authentication → Settings → Authorized domains，加入 `englishmanageragent-lab.github.io`。
3. 在平台側邊欄「切換平台」加一個「作業檢查表」連結，指到上面的網址。

## 想直接放進平台（不用另外登入）

把 `index.html` 改名成 `homework.html`，放進平台的 Firebase Hosting 資料夾（和 `board.html` 放在一起），`firebase deploy --only hosting`，側邊欄連結改成 `/homework.html`。

範例班的學生名字都是虛構的。
