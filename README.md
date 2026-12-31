# UBEEGraphy

用 UNIZ UBEE 列印 Graphy 牙套（TA-28、TC-85DAC）的一鍵列印程式。加入 STL、選樹脂參數，一鍵完成網格修補、定向、擺盤、PreForm 式支撐與切片，再傳送到列印機。

## 下載安裝

到 [Releases](https://github.com/hsiehtsunglung/UBEEGraphy-releases/releases/latest) 下載 `UBEEGraphy-Setup-<版本>-Windows-x64.exe`，雙擊安裝。

- Windows 10／11 64 位元，不需系統管理員權限，預設安裝到 `C:\UBEEGraphy`。
- 安裝檔已內含 Python 與 Java 執行環境，安裝後不需網路也能使用。
- 內建 Graphy TA-28 與 TC-85DAC（0.05／0.1 mm）樹脂參數，也可另外匯入 `.xml`／`.zcfg`／`.mcfg`。
- 3D 預覽需要 Microsoft Edge WebView2 Runtime（Windows 11 內建）。
- 安裝檔沒有程式碼簽章，Windows SmartScreen 可能會跳出警告，按「其他資訊 → 仍要執行」。

## 更新

開啟 UBEEGraphy 時會自動檢查並下載新版，下載完成後詢問是否重新啟動安裝；選「否」則下次開啟時自動安裝。

## 注意

- 支撐是參考 Formlabs PreForm 的做法重新實作的，不是 PreForm 本身，結果不會逐點相同；列印前請看過 3D 預覽。
- 目前只支援 UBEE。本程式不是 UNIZ 或 Formlabs 的官方軟體。

本 repo 只放安裝檔與更新清單，不含原始碼。3D 檢視使用 three.js（MIT）。