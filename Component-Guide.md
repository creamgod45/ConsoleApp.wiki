# Component Guide

這份指南是 ConsoleApp 共用元件庫的主要入口。元件實作位於 Compose Multiplatform commonMain，可供 Desktop JVM、JavaScript 與 Wasm 共用。

## 60 秒開始使用

一般元件匯入：

    import cg.creamgod.consoleapp.designsystem.components.*

表單元件另外匯入：

    import cg.creamgod.consoleapp.designsystem.components.form.*

接著直接使用短名稱：

    Column(verticalArrangement = Arrangement.spacedBy(12.dp)) {
        Alert("設定已更新", tone = Tone.Success)
        Badge("Beta", pill = true)
        Button("儲存", onClick = ::save)
        Progress(0.75f)
    }

如果同時使用 Material 3 的同名元件，請以 import alias 區分。

## 設計理念

### Compose-first

Bootstrap 提供團隊熟悉的分類、語意色與元件名稱，但實作不是 HTML、CSS class 或 Bootstrap JavaScript 的包裝。每個元件都是 Compose Multiplatform composable，使用 Material 3 與 Compose Foundation 提供焦點、鍵盤、動畫及無障礙基礎。

### 狀態由呼叫端擁有

Modal 是否開啟、Tab 選擇、表單內容與頁碼都由 screen 或 ViewModel 管理。元件接收目前狀態並透過 callback 回報事件，避免元件內部狀態與業務狀態不同步。

    var showDelete by remember { mutableStateOf(false) }

    Confirm(
        visible = showDelete,
        title = "刪除項目？",
        message = "這個動作無法復原。",
        destructive = true,
        onConfirm = {
            deleteItem()
            showDelete = false
        },
        onDismiss = { showDelete = false },
    )

少數純展示元件可以保有局部 UI 狀態，例如 Accordion 展開項目與 Carousel 目前頁；這些狀態不承載業務資料。

### 使用語意，不直接指定色碼

| Tone | 用途 |
| --- | --- |
| Primary | 主要操作、目前選擇 |
| Secondary | 次要資訊與操作 |
| Success | 成功、完成、有效狀態 |
| Danger | 錯誤、刪除與不可逆操作 |
| Warning | 需要注意但尚未失敗 |
| Info | 一般提示與說明 |
| Light / Dark | 中性明暗表面 |

顏色由 Material theme 決定，切換明暗模式時不需逐一修改元件。

### 短 API、清楚 model

Composable 使用 Bootstrap 熟悉的名稱，例如 Card、Modal、Tabs。列表型元件使用短 model：NavItem、ListItem、DropdownItem、AccordionItem。

### 平台功能留在 adapter

檔案、原生日期與時間選擇器不能假設每個平台具有相同 API。共用層負責外觀與狀態；jvmMain、jsMain、wasmJsMain adapter 負責開啟實際的系統或瀏覽器選擇器。

## 元件索引

### Actions

| API | 用途 |
| --- | --- |
| Button | Filled、Outline、Text 按鈕 |
| ButtonGroup | 單選式按鈕群組 |
| CloseButton | 具有關閉語意的圖示按鈕 |
| Dropdown | 按鈕觸發的選單 |

### Feedback

| API | 用途 |
| --- | --- |
| Alert | 簡短狀態訊息，可關閉 |
| Callout | 可放 icon、action、自訂內容的說明區塊 |
| Badge | 狀態或數量標籤 |
| Progress | 0 到 1 的線性進度 |
| Spinner | 未知完成時間的載入狀態 |
| Placeholder | 載入中的骨架區塊 |
| Toast | 單一可見訊息卡片 |
| ToastHost | 可排隊的全域 Toast/Snackbar host |

全域 Toast 應只放一個 host：

    val toast = rememberToastState()
    val scope = rememberCoroutineScope()
    Scaffold(snackbarHost = { ToastHost(toast) }) { padding ->
        Button("儲存", onClick = {
            scope.launch { toast.show("儲存完成") }
        })
    }

### Disclosure and surfaces

| API | 用途 |
| --- | --- |
| Accordion | 一個或多個可展開區塊 |
| Collapse | 受控的顯示／隱藏動畫 |
| Card | Header、title、body、footer 容器 |
| ListGroup | 可選擇且可 disabled 的列表 |
| Carousel | 前後切換與指示器 |

### Navigation

| API | 用途 |
| --- | --- |
| Breadcrumb | 顯示目前資訊階層 |
| Navbar | 品牌、主要導覽與 action |
| Nav | 水平或垂直導覽 |
| Tabs | 分頁內容切換 |
| Pagination | 頁碼與前後頁 |
| ScrollSpy | 由畫面回報 active section 的章節導覽 |

ScrollSpy 不直接讀取 DOM 或捲動容器；screen 根據自己的 scroll state 計算 active section，再傳入 active。這讓相同 API 能在 Desktop 與 Web 使用。

### Overlay

| API | 用途 |
| --- | --- |
| Popup | 自由配置的浮動內容 |
| Modal | 自訂 body 與 footer 的阻斷式視窗 |
| Confirm | 確認／取消問題 |
| Ask | 帶文字輸入的問題 |
| Choice | 單選問題 |
| Offcanvas | 從左右側顯示的面板 |
| Popover | 帶標題與內容的 anchored 說明 |
| Tooltip | 短文字提示；顯示狀態由呼叫端控制 |

Overlay 必須在所有結束路徑更新 visible：確認、取消、外部點擊及返回鍵都不應留下過期狀態。

## 表單

表單 API 保留 Form 前綴，避免在大型畫面中看不出欄位用途：

    var email by remember { mutableStateOf("") }
    val result = FormValidators.all(
        FormValidators.required(),
        FormValidators.email(),
    ).validate(email)

    FormTextInput(
        value = email,
        onValueChange = { email = it },
        label = "Email",
        type = FormInputType.Email,
        required = true,
        errorText = result.message,
    )

可用元件：

- FormTextInput、FormPasswordInput、FormTextArea
- FormSelect、FormMultiSelect
- FormCheckbox、FormRadioGroup、FormSwitch、FormRange
- FormInputGroup、FormFilePicker、FormSection、FormActions
- FormValidators.required/email/minLength/maxLength/pattern/all

驗證器不依賴 Compose，可放在 ViewModel 或 common test。

## App 內建指南

    import cg.creamgod.consoleapp.designsystem.catalog.ComponentGuide

    @Composable
    fun DesignSystemScreen() {
        ComponentGuide(Modifier.fillMaxSize())
    }

ComponentGuide 包含理念、引導文章、互動範例與 machine-readable catalog。

## 無障礙規則

- 可操作 icon 必須提供有意義的 contentDescription。
- 表單欄位必須有可見 label，不以 placeholder 取代名稱。
- 顏色不能是唯一的狀態訊號；錯誤同時顯示文字。
- 點擊目標保持足夠尺寸；列表整列可操作時讓整列可點擊。
- Popup、Modal 與 Tooltip 要有明確開啟與關閉流程。
- 動畫不可承載必要資訊。

## 新增元件檢查表

1. API 是否描述意圖，而不是綁定平台實作？
2. 業務狀態是否由呼叫端持有？
3. 是否共用 Tone、Variant 與既有 model？
4. 是否涵蓋 disabled、loading、empty、error 等狀態？
5. 是否具有 label、contentDescription、keyboard/focus 行為？
6. 是否更新 catalog、指南範例與 common tests？
7. 是否通過 JVM、JS、Wasm 編譯？

延伸閱讀：[[Guided Article Authoring]]、[[Component Library Reference]]。