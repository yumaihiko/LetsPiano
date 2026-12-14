# LetsPiano 🎹

用電腦鍵盤跟住彩色音符練琴。直接打開 index.html 即可離線使用，無需安裝套件。

- Space 播放或暫停，Esc 重新開始。跟彈模式等你按啱先繼續，和弦可逐粒彈。
- 白鍵由 C3 至 C5 分別為 Z X C V B N M 和 Q W E R T Y U I。黑鍵為 S D G H J 和 2 3 5 6 7。
- 可調節速度、音量、進度及循環播放。手機可直接觸控琴鍵。
- 本機讀取 MIDI 0/1（PPQ，略過鼓軌）及未壓縮 MusicXML score-partwise。最多 5 MB、50,000 個音符。超出音域會移八度，重疊同音可能合併。MusicXML 使用第一個 sound tempo，未展開反覆、連結線或踏板。音色由 Web Audio 合成。
- GitHub Pages 選擇 Deploy from a branch，使用 main 分支的根目錄。無需建置。
