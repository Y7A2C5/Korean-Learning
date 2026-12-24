# 真人錄音來源與授權

預設僅播放真人錄音；使用者可明確選擇完整40音模式，連結現成的合成 MP3。本 App 不自行生成語音。播放時連結 Wikimedia Commons 上的原錄音，不重新分發或剪輯音檔。使用者調整播放器速度不修改原檔。

- Lingua Libre，錄音者 CHK2605：CC0 1.0，來源：https://commons.wikimedia.org/wiki/Category:Lingua_Libre_pronunciation_by_CHK2605 。已知檔名範例：https://commons.wikimedia.org/wiki/File:LL-Q9176_(kor)-CHK2605-사.wav 。
- Wikimedia Commons，HappyMidnight 自錄的韓文發音，CC BY-SA 4.0：https://commons.wikimedia.org/wiki/File:Ko-아.ogg 、https://commons.wikimedia.org/wiki/File:Ko-가.ogg 。
- 動態查找限於已知錄音者且 Commons metadata 顯示允許的 CC 授權；每個播放器會顯示個別來源與授權。未找到錄音時明確提示。開放錄音尚未逐一聽校，不保證所有音節有錄音或同一口音。
- CC0：https://creativecommons.org/publicdomain/zero/1.0/ ；CC BY-SA 4.0：https://creativecommons.org/licenses/by-sa/4.0/ 。
- 目前需要網路播放外部音檔。核心課程可在成功安裝 Service Worker 後離線使用。錄音只在裝置端暫存，不上傳。

## 選用的完整40音來源（非真人）
- Hangul Flash：https://github.com/biesnecker/hangulflash ，README 說明可自由使用及修改，音檔原先以 Azure ko-KR-SunHiNeural TTS 產生。本 App 僅連結來源專案既有 MP3，不複製、修改或重新產生。固定來源版本：83b3c18fae61b07b7a17af43351c61a3bd42aeee。字母對應與音檔清單已核對；未實際聽校。此模式預設關閉，聽力測驗仍只用真人錄音。
