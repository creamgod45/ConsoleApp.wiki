# Guided Article Authoring

GuideArticle 是元件庫內建的可組合式教學文章容器。它讓文件不只是長文字，而是可掃讀、可操作、可驗證的學習路徑。

## 為什麼需要文章元件

元件 catalog 回答「有哪些 API」，引導文章回答「現在該做什麼、為什麼、完成後如何知道是對的」。統一的文章結構也讓 Desktop、JS 與 Wasm 使用同一份教學內容。

## 支援的文章類型

| 類型 | 適合內容 | 讀者目標 |
| --- | --- | --- |
| Getting Started | 第一次安裝與最短路徑 | 在幾分鐘內看到成果 |
| Tutorial | 有順序的完整練習 | 跟著做出一個可運作結果 |
| How-to | 單一任務解法 | 解決眼前問題 |
| Concept | 原則與架構 | 建立正確心智模型 |
| Reference | API、參數、狀態表 | 快速查找精確資訊 |
| Troubleshooting | 症狀、原因、修復 | 從失敗回到可用狀態 |
| Migration | 舊版到新版 | 安全完成轉換 |

一篇文章只選一個主要類型。若內容同時需要概念與步驟，主文維持任務線，概念以 Callout 或延伸閱讀補充。

## 最小範例

    GuideArticle(
        title = "第一次使用 ConsoleApp 元件",
        summary = "在五分鐘內放入第一個 Button、Alert 與 Form 欄位。",
        type = GuideType.GettingStarted,
        estimatedMinutes = 5,
    ) {
        GuideSection("1. 匯入元件") {
            GuideCode("import cg.creamgod.consoleapp.designsystem.components.*")
        }
        GuideSection("2. 放入畫面") {
            GuideCode("""Button("儲存", onClick = ::save)""")
        }
        GuideCallout(
            title = "完成條件",
            text = "畫面顯示按鈕，點擊後會呼叫 save。",
            tone = Tone.Success,
        )
    }

## Building blocks

### GuideArticle

負責文章標題、摘要、類型、閱讀時間與整體版面。摘要寫成果，不重複標題。

### GuideSection

每段只處理一個問題。標題使用讀者能採取的動詞，例如「建立狀態」、「顯示錯誤」、「驗證完成」。

### GuideStep

適合有順序的操作。每一步包含一個明確動作與可觀察結果；避免把多個分支塞進同一步。

### GuideCode

展示最小可執行片段。範例需使用實際公開 API，不展示內部 helper，也不要省略理解必要的狀態與 callback。

### GuideCallout

用來標示前置條件、平台差異、風險、完成條件或常見誤解。Callout 是補充，不取代正文。

### GuideChecklist

在文章末尾提供可驗證的完成條件。每一項都應能由讀者自行判斷真偽。

### GuideLinks

把延伸閱讀集中在末尾，連到下一個自然步驟、API reference 或疑難排解。

## 各類型的建議結構

### Getting Started

1. 成果與時間預期
2. 最少前置條件
3. 最短安裝或 import
4. 第一個可見結果
5. 完成檢查
6. 下一步

### Tutorial

1. 最終成品
2. 逐步建立
3. 每一步驗證
4. 完整程式碼
5. 可自行延伸的小練習

### How-to

1. 問題描述
2. 直接可用的解法
3. 為何有效
4. 變體與限制
5. 相關任務

### Concept

1. 核心定義
2. 為何採用此設計
3. 狀態或資料如何流動
4. 正例與反例
5. 對 API 使用方式的影響

### Reference

1. 精確名稱與簽名
2. 參數、預設值、狀態
3. 最短範例
4. 平台差異
5. 相容性與限制

### Troubleshooting

1. 可辨識的症狀
2. 可能原因（依常見度排序）
3. 診斷方式
4. 修復步驟
5. 預防方式

### Migration

1. 變更摘要
2. 受影響 API
3. Before / After
4. 分階段遷移步驟
5. 回滾與驗證

## 寫作原則

- 先說結果，再說背景。
- 標題描述任務或決策，不使用模糊的「其他」、「進階」。
- 一個段落只推進一個概念。
- 範例使用短名稱與公開 API。
- 所有 callback 與 visible state 都示範完整結束路徑。
- 不以顏色作為唯一狀態訊號。
- 平台差異明確標示 Desktop、JS、Wasm。
- 不把尚未實作的 catalog 項目寫成可用。

## 發佈前檢查表

- [ ] 開頭清楚說明讀者最後會得到什麼
- [ ] 文章類型與內容結構一致
- [ ] 程式碼可複製並使用目前公開 API
- [ ] 每個步驟都有可觀察的結果
- [ ] 錯誤、空狀態、disabled 或 loading 有需要時已涵蓋
- [ ] 所有連結有效
- [ ] 文章在窄畫面與寬畫面皆可閱讀
- [ ] 對應的 JVM、JS、Wasm 範例已編譯驗證

## 在 App 內預覽

ComponentGuide 的「文章」分頁提供 Getting Started 實例。新增或修改文章後，先在 App 內確認層級、長度、程式碼換行與互動狀態，再同步到 Wiki。

返回 [[Component Guide]]；查看 [[Component Library Reference]]。