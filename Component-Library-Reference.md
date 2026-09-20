# Component Library Reference

這份參考說明元件庫的資料夾邊界、表單覆蓋、Bootstrap 5.3 對照與公開 API 命名。

## 資料夾分類

    designsystem/
    ├── foundation/        # Tone、Variant、尺寸、theme 語意
    ├── components/        # 共用短名稱元件
    │   ├── actions/       # Button、ButtonGroup、CloseButton、Dropdown
    │   ├── feedback/      # Alert、Badge、Callout、Progress、Spinner、Toast
    │   ├── disclosure/    # Accordion、Collapse、Carousel、ListGroup
    │   ├── navigation/    # Breadcrumb、Nav、Navbar、Tabs、Pagination、ScrollSpy
    │   ├── overlay/       # Popup、Modal、Confirm、Ask、Choice、Offcanvas
    │   ├── surfaces/      # Card、Placeholder
    │   └── form/          # 所有 Form* 元件與驗證器
    ├── patterns/
    │   └── article/       # GuideArticle 與文章 building blocks
    └── catalog/           # 狀態、分類與 ComponentGuide

實際 public import 透過 components facade 保持簡短；資料夾分類用於維護，不要求使用者記住內部檔案位置。

## 命名規則

- 一般 UI 使用短名稱：Button、Card、Alert、Modal、Tabs。
- 表單欄位保留 Form 前綴：FormTextInput、FormSelect、FormCheckbox。
- 問答 overlay 使用動詞語意：Confirm、Ask、Choice。
- 多項資料使用短 model：NavItem、ListItem、DropdownItem、AccordionItem。
- 變體共用 Tone 與 Variant，不為每個顏色建立新元件。
- 使用 Choice，不使用語意含糊且拼字不穩定的 Chose。

## Form 基本元件

| API | 用途 | 重要狀態 |
| --- | --- | --- |
| FormTextInput | 單行文字、email、number | value、error、disabled、required |
| FormPasswordInput | 密碼與顯示切換 | value、visible、error |
| FormTextArea | 多行內容 | value、rows、limit、error |
| FormSelect | 單選選單 | selected、options、disabled |
| FormMultiSelect | 多選選單 | selected set、options |
| FormCheckbox | 布林或同意項目 | checked、indeterminate、error |
| FormRadioGroup | 互斥選項 | selected、options |
| FormSwitch | 即時開關 | checked、enabled |
| FormRange | 數值範圍 | value、range、steps |
| FormInputGroup | prefix/suffix/action | content |
| FormFilePicker | 共用外觀與 adapter 入口 | files、accept、multiple |
| FormSection | 欄位群組與說明 | title、description |
| FormActions | submit/cancel 操作列 | loading、enabled |

驗證器：required、email、minLength、maxLength、pattern、all。驗證邏輯不依賴 Compose，因此能放入 ViewModel 並在 commonTest 測試。

## Bootstrap 5.3 元件對照

| Bootstrap | ConsoleApp API | 分類 | 狀態 |
| --- | --- | --- | --- |
| Accordion | Accordion | Disclosure | Ready |
| Alerts | Alert / Callout | Feedback | Ready |
| Badge | Badge | Feedback | Ready |
| Breadcrumb | Breadcrumb | Navigation | Ready |
| Buttons | Button | Actions | Ready |
| Button group | ButtonGroup | Actions | Ready |
| Card | Card | Surfaces | Ready |
| Carousel | Carousel | Disclosure | Ready |
| Close button | CloseButton | Actions | Ready |
| Collapse | Collapse | Disclosure | Ready |
| Dropdowns | Dropdown | Actions | Ready |
| List group | ListGroup | Disclosure | Ready |
| Modal | Modal / Confirm / Ask / Choice | Overlay | Ready |
| Navbar | Navbar | Navigation | Ready |
| Navs & tabs | Nav / Tabs | Navigation | Ready |
| Offcanvas | Offcanvas | Overlay | Ready |
| Pagination | Pagination | Navigation | Ready |
| Placeholders | Placeholder | Surfaces | Ready |
| Popovers | Popover | Overlay | Ready |
| Progress | Progress | Feedback | Ready |
| Scrollspy | ScrollSpy | Navigation | Ready |
| Spinners | Spinner | Feedback | Ready |
| Toasts | Toast / ToastHost | Feedback | Ready |
| Tooltips | Tooltip | Overlay | Ready |

Bootstrap 名稱只提供熟悉的資訊架構。行為仍遵循 Compose Multiplatform：由呼叫端持有狀態、以 callback 回報事件、以 Material theme 決定視覺。

## Feedback 與 Overlay 選型

| 需求 | 使用 |
| --- | --- |
| 頁面內持續顯示的狀態 | Alert |
| 帶背景脈絡、action 或自訂內容 | Callout |
| 完成後短暫通知 | Toast / ToastHost |
| 任意 anchored 浮動內容 | Popup |
| 需要完整自訂內容與 footer | Modal |
| 是／否決策 | Confirm |
| 要求輸入文字 | Ask |
| 從選項中擇一 | Choice |
| 次要工作區從側邊進入 | Offcanvas |
| anchored 補充說明 | Popover |
| 極短的 hover/focus 說明 | Tooltip |

## 快速使用

    import cg.creamgod.consoleapp.designsystem.components.*
    import cg.creamgod.consoleapp.designsystem.components.form.*

    Alert("已連線", tone = Tone.Success)
    Button("繼續", onClick = ::next)

    FormTextInput(
        value = name,
        onValueChange = { name = it },
        label = "名稱",
    )

    Confirm(
        visible = showConfirm,
        title = "送出表單？",
        message = "送出後仍可再次編輯。",
        onConfirm = ::submit,
        onDismiss = { showConfirm = false },
    )

## 狀態與相容性

- Ready：共用 API 與 UI 已可使用。
- Adapter：共用 UI 已完成，但檔案或原生 picker 需平台 adapter。
- Planned：只存在 catalog 規格，不能在文件中當作可用 API。
- 所有核心元件需通過 Desktop JVM、JS 與 Wasm 編譯。
- 互動元件需測試 disabled、focus、keyboard、dismiss 與錯誤狀態。

## 擴充原則

新增元件前先確認是否能由既有 primitive 組合。若新元件只是特定頁面的版面，放在 feature；只有具備跨畫面語意、狀態契約與無障礙規則時才進入 design system。

閱讀 [[Component Guide]]；撰寫教學請看 [[Guided Article Authoring]]。