# ConsoleApp Wiki

ConsoleApp 是以 Compose Multiplatform 建立的共用 UI 專案，支援 Desktop JVM、JavaScript 與 Wasm。

## 文件導覽

- [[Component Guide]] — 元件庫理念、快速開始、API 索引與使用範例。
- [[Guided Article Authoring]] — 引導文章類型、結構、building blocks 與寫作檢查表。
- [[Component Library Reference]] — 目錄架構、表單覆蓋與 Bootstrap 元件對照。

## 快速開始

```kotlin
import cg.creamgod.consoleapp.designsystem.components.*

Button("儲存", onClick = ::save)
Alert("設定已更新", tone = Tone.Success)
```

App 內亦可直接使用 `ComponentGuide()` 查看理念、文章範例、互動元件及 catalog。
