# 哈哈背單字 TOEIC 素材包

「哈哈背單字」App 的 TOEIC 課程素材（圖片＋發音），依 pack 分批發布於 GitHub Releases，每個 pack 100 字一個 zip，App 依使用者選擇的課程下載解壓。

## 結構（zip 內）
- `images/korean-webtoon/<word>.webp` 韓漫風配圖
- `images/realistic-korean/<word>.webp` 寫實風配圖
- `audio/<voice>/word/<word>.mp3` 單字發音（us-female/us-male/uk-female/uk-male）
- `audio/<voice>/example/<word>.mp3` 主例句發音
- `audio/<voice>/example-extra/<word>-1.mp3`、`-2.mp3` 出題式例句發音（每字 2 句）
- `audio/<voice>/dialogue/<word>-a.mp3`、`<word>-b.mp3` 對話實例發音（A/B 兩句）

每 pack 共 2,600 檔：雙風格圖各 100、四聲音各 600（單字 100＋主例句 100＋例句+ 200＋對話 200）。pack 清單與分卷 SHA256 見 INDEX.md。

## 標示與授權
- 圖片與語音為 AI 生成，例句與釋義為原創撰寫。
- 字表來源：NGSL 1.2 與 TSL 1.2（Browne, Culligan, Phillips），CC BY-SA 4.0，衍生字表依同授權釋出。
- TOEIC 為 ETS 商標；本專案為非官方學習工具，未經 ETS 背書或授權，題目與例句均為原創，非真題。
- AI 生成素材用於 App 分發之權利條款尚在確認中（未確認），上架前完成查證；若條款不允許，將切換至裝置 TTS／開源 TTS 方案。
