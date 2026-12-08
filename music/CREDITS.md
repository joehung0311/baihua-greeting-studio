# 祝福柑仔店 V1.2.1｜音樂授權紀錄

兩首曲目皆為 Kevin MacLeod 作品，以 CC BY 4.0 授權。檔案為官方 MP3 原檔，未剪輯、未重新壓縮。

| 節日 | 檔案 | 曲名 | ISRC | SHA-256 |
|---|---|---|---|---|
| 聖誕 | `nouvelle-noel.mp3` | Nouvelle Noel | USUAN1700072 | `f65bcaaffa386f4b719bc3cfc8c89e5ac19804f2fdeb94940559790c4645bff7` |
| 跨年 | `local-forecast.mp3` | Local Forecast | USUAN1300010 | `c0b120cb91a62468f5024162c8942dd2310696c076b6a1df2b88892350575b87` |

## 署名（依 incompetech 官方格式）

```
Nouvelle Noel Kevin MacLeod (incompetech.com)
Licensed under Creative Commons: By Attribution 4.0
https://creativecommons.org/licenses/by/4.0/

Local Forecast Kevin MacLeod (incompetech.com)
Licensed under Creative Commons: By Attribution 4.0
https://creativecommons.org/licenses/by/4.0/
```

- 曲目頁：https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700072 、 https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1300010
- 官方音檔（網站備援來源）：https://incompetech.com/music/royalty-free/mp3-royaltyfree/

## 為何自架而不只外連

網站優先播放本資料夾的檔案（與網站同網域），官方網址作為自動備援。原因：

1. 同網域才能經由 Web Audio 控制音量與淡入淡出；iPhone／iPad 的 Safari 不允許網頁直接改 `<audio>` 音量。
2. incompetech 未公開說明外連政策、跨網域（CORS）與分段下載支援，無法保證手機穩定播放。
3. GitHub Pages 支援分段下載，播放可邊下載邊開始。

## 檔案驗證方式

- Nouvelle Noel：雜湊值與兩份獨立公開清單記錄的官方檔雜湊相同（FavioVazquez/showtime `library_manifest.json`、dolphinigle/airaider `library.json`，兩者皆從 incompetech 官方網址下載後計算）。
- Local Forecast：兩個互不相關的公開專案保存位元組完全相同的檔案（apollo-ullah/Aircade、UPB-SysSec/Machination 的 Git LFS 物件），內含 incompetech 原始 iTunes 標籤（Kevin MacLeod、2013、TBP 93）。
