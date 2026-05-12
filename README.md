# 1133339_呂江秉叡_多媒體撥放器
<img width="1824" height="955" alt="image" src="https://github.com/user-attachments/assets/cbbaed02-f465-48cb-bf0f-a596bae98c03" />
這是一份為你的 C# 多媒體播放器專案準備的完整 README.md 內容。

mediaPLAY - 簡易多媒體播放器
這是一個基於 C# Windows Forms 開發的簡易多媒體播放器應用程式。透過整合 Windows Media Player (WMP) 控制項，讓使用者可以輕鬆地開啟、播放、暫停以及停止多種格式的影片檔案。

專案簡介
本專案利用 .NET 技術與 COM 元件互動，實作基礎的影音播放功能：

WMP 控制項整合：使用 AxWindowsMediaPlayer 組件作為核心播放引擎。

檔案篩選機制：透過 OpenFileDialog 過濾特定的影片格式（如 .wmv, .mp4, .avi）。

基礎控制邏輯：封裝播放、暫停、停止等常見的操作指令。

瀏覽檔案 (Browse)：

點擊「瀏覽」按鈕開啟檔案選擇視窗。

支援格式：WMV, MP4, AVI 以及所有檔案類型。

選擇後會載入影片並預設為停止狀態。

播放 (Play)：開始播放目前載入的影片檔案。

暫停 (Pause)：暫停當前播放進度。

停止 (Stop)：停止播放並將進度重置。
