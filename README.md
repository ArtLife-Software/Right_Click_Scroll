# 🖱️ Right Click Scroll

![OS](https://img.shields.io/badge/OS-Windows-blue?style=flat-square&logo=windows)
![Language](https://img.shields.io/badge/Language-AutoHotkey_v2-green?style=flat-square&logo=autohotkey)
![Locale](https://img.shields.io/badge/Locale-多國語言_(20)-orange?style=flat-square)
![License](https://img.shields.io/badge/License-PolyForm--NC_1.0.0-red?style=flat-square)
![Latest Release](https://img.shields.io/github/v/release/ArtLife-Software/Right_Click_Scroll?style=flat-square&color=blue)
![Downloads](https://img.shields.io/github/downloads/ArtLife-Software/Right_Click_Scroll/total?style=flat-square&logo=github)

## 🚀 主要功能

這款工具能讓您的普通滑鼠瞬間進化，透過簡單的右鍵移動，實現高階滑鼠才有的全方位捲動體驗。

* **全方位捲動**：以「右鍵平移」代替實體滾輪，支援垂直與**水平**雙向捲動。
* **高階功能平民化**：無需購買昂貴的高階滑鼠，即可擁有橫向捲動功能。
* **速度感應加速**：拖曳越快，捲動幅度自動放大，甩動手感更直覺（甩得快最高可達 4 倍速）。
* **搭配修飾鍵**：按著 Ctrl、Shift、Alt 拖曳，就等於 Ctrl／Shift／Alt＋滾輪（例如 Ctrl＋拖曳可縮放頁面），先按後按都可以。
* **反向捲動**：可依個人習慣一鍵切換捲動方向，預設關閉。
* **一鍵暫停**：按 `Ctrl + Alt + R` 即可暫停，暫停時右鍵完全恢復原本的功能。
* **多國語言**：支援 20 種介面語言，依 Windows 顯示語言自動切換。
* **雙重方案**：
    * **替代方案**：實體滾輪損壞時的完美救星。
    * **加強方案**：實體滾輪完好時，提供更直覺、更大範圍的操控感。

---

## 🎮 操作方式

只需簡單的滑鼠組合動作，即可精準控制頁面：

1.  **基本捲動**：在目標視窗上 **按住右鍵** 並 **上下或左右移動**，即可觸發對應方向的捲動。
2.  **速度加速**：移動越快，捲動幅度會自動跟著放大，不需要額外按鍵，甩動速度即決定加速倍率。
3.  **一般右鍵點擊**：右鍵按下後沒有明顯拖曳就放開，會照常觸發右鍵選單。
4.  **修飾鍵組合**：按著 Ctrl、Shift 或 Alt 再右鍵拖曳，送出的是 Ctrl／Shift／Alt＋滾輪。
5.  **暫停／繼續**：按 `Ctrl + Alt + R`，或從系統匣選單點「暫停」。

---

## 🖥️ 系統匣選單

程式啟動後會常駐於系統匣（工作列通知區），右鍵點擊圖示可以：

| 分組 | 項目 | 說明 |
| :--- | :--- | :--- |
| 功能開關 | **暫停（Ctrl＋Alt＋R）** | 暫停／繼續右鍵捲動 |
| | **反向捲動** | 切換捲動方向，預設關閉 |
| 對外連結 | **贊助 / 支持開發** | 開啟 [Ko-fi](https://ko-fi.com/artlifesoftware) 頁面 |
| | **分享 Right Click Scroll** | 一鍵複製介紹文字與下載連結，貼到 LINE、Facebook、Email 都可以 |
| | **檢查更新** | 手動查詢 GitHub 上是否有新版本 |
| 資訊設定 | **語言** | 切換介面語言，立即生效 |
| | **使用說明** | 開啟簡易操作說明視窗 |
| | **關於** | 查看版本、授權等資訊 |
| | **結束** | 關閉程式 |

程式啟動後也會延遲數秒**自動靜默檢查一次更新**，只有偵測到新版本才會跳出提示，不會打擾正常使用。

---

## 🌐 多國語言

正體中文 · 简体中文 · 日本語 · 한국어 · Bahasa Indonesia · Filipino · Tiếng Việt · ไทย · Bahasa Melayu · हिन्दी · Türkçe · English · Español · Français · Русский · Português (Brasil) · Deutsch · Italiano · Polski · Українська

* 第一次執行時依 **Windows 顯示語言** 自動選擇；沒有對應的語言就使用英文。
* 從系統匣選單切換過的語言會被記住（存在 `Language\Apply\current.ini`）。
* 「關於」視窗裡的授權協議也會依語言開啟對應版本（英文、正體中文、簡體中文）。

### 新增或修正翻譯

每種語言是 `Language` 資料夾裡的一個 **UTF-8** 檔案，檔名就是語系代碼（例如 `en.ini`、`zh.ini`、`pt-br.ini`）：

```ini
[Language]
Name=正體中文
Author=

[Strings]
menu_pause=暫停（Ctrl＋Alt＋R）
...
```

* `\n` 代表換行；`{1}`、`{2}` 是程式會填入的數值，翻譯時請保留。
* 缺少的字串會自動從英文補上，並標記 `[auto-filled from built-in English]`，打開檔案就知道還有哪些沒翻。
* 新增語言時，檔名用 Windows 的語言標籤即可被自動偵測：
    * 一般語言用前段，例如荷蘭文 `nl-NL` 用 `nl.ini`。
    * 地區版本可用完整標籤，例如墨西哥西班牙文 `es-MX` 用 `es-mx.ini`、英式英文 `en-GB` 用 `en-gb.ini`；有完整標籤的檔案會優先使用，沒有就退回前段（`es.ini`）。
* 歡迎發 Pull Request 或來信提供翻譯！

---

## 📥 下載說明

請至右側的 [Releases](../../releases/latest) 下載最新版壓縮檔，解壓縮後執行 `.exe` 即可。

解壓縮後的檔案請放在一起，**`Language` 資料夾必須和執行檔在同一個資料夾**（少了它程式仍可執行，但只會顯示英文）：

```text
.
├── Right_Click_Scroll.exe
├── Right_Click_Scroll_License.txt          # 授權條款（英文）
├── Right_Click_Scroll_License_zh.txt       # 正體中文參考譯本
├── Right_Click_Scroll_License_zh-cn.txt    # 簡體中文參考譯本
└── Language/
    ├── zh.ini、zh-cn.ini、en.ini、ja.ini…   # 各語言介面文字
    └── Apply/current.ini                    # 記住的語言（自動建立）
```

---

## ⚙️ 進階調整（使用原始碼時）

若直接執行 `.ahk` 原始碼（需安裝 [AutoHotkey v2](https://www.autohotkey.com/)），可在程式碼的「設定區」調整手感：

| 參數 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `ScrollSensitivity` | 0.8 | 捲動幅度的基礎倍率，數字越大捲越多 |
| `ScrollThreshold` | 5 | 滑鼠移動超過幾像素才算拖曳，否則視為一般右鍵 |
| `BaseSpeed` | 0.2 | 拖曳速度（px/ms）低於此值時不加速 |
| `SpeedAccelRate` | 1.5 | 速度每超出 `BaseSpeed` 1 px/ms，倍率增加多少 |
| `MaxMultiplier` | 4.0 | 加速倍率上限 |
| `SpeedSmoothingFactor` | 0.7 | 速度平滑係數（0～1），越高越平滑但反應越慢 |

---

## ⚠️ 注意事項

* 本工具僅攔截捲動動作，不影響正常的右鍵選單功能（通常透過短按右鍵觸發）。
* 程式需要系統管理員權限才能在所有應用程式視窗中正常運作，執行時會自動彈出 UAC 提示，請選擇「是」。
* 需要在某個程式裡使用原本的右鍵拖曳（例如繪圖軟體）時，可以先按 `Ctrl + Alt + R` 暫停。

---

## ❤️ 支持開發

如果 Right Click Scroll 對你有幫助，歡迎到 [Ko-fi](https://ko-fi.com/artlifesoftware) 請我喝杯咖啡，或分享給需要的朋友！

---

## 📜 使用條款

* **開發者**：林彥丞 (ArtLife Software)
* **授權**：[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)，非商業用途（個人、教育、公益等）可免費使用，商業用途請與作者聯繫。中文授權檔為參考譯本，法律效力以英文原文為準。
* **免責聲明**：軟體按「現狀」提供，作者不對使用本工具產生的任何系統衝突負責。
* **聯絡方式**：[lin.yancheng@outlook.com](mailto:lin.yancheng@outlook.com) · [O & C VBA研究社](https://www.facebook.com/groups/vba.club)
