# 咖啡店 POS 系統

為台灣一家小型咖啡店開發的點餐系統：櫃檯點餐、客人掃桌上的 QR code 點餐後到櫃檯付款、折扣與現金找零、熱感印表機出單，**店內斷網時櫃檯仍然可以點餐、結帳、列印**。

> 這是實際店家要使用的系統，原始碼放在私有 repo。這個 repo 是作品介紹：需求、技術架構、設計決策與畫面截圖。

![後台品項管理](screenshots/admin-items.png)

---

## 目前進度

| 階段 | 內容 | 狀態 |
|---|---|---|
| Phase 0 | 專案骨架、資料庫 schema、計價模組與規格測試 | ✅ 完成 |
| Phase 1 | 後台：菜單、選項、折扣、桌位與 QR code、admin／店員權限 | ✅ 完成 |
| Phase 2 | 櫃檯點餐：購物車、折扣、現金結帳、作廢、單據預覽 | ⏭ 下一步 |
| Phase 3 | 離線：斷網點餐、本機發號、恢復連線後同步 | 規劃中 |
| Phase 4 | 客人 QR 點餐：手機點餐頁、送單驗證、櫃檯結帳 | 規劃中 |
| Phase 5 | 實機熱感列印（ESC/POS） | 等印表機到貨 |

---

## 店家情境與需求

- **硬體**：櫃檯一台平板、一台熱感印表機。不需要看單螢幕，也不需要杯貼。
- **付款**：第一版只收現金，要算找零；不開發票，也不串接金流（LINE Pay、街口之後再加成付款方式選項）。
- **點餐**：櫃檯人員點餐，或客人掃 QR code 自己點。QR code 每桌一個（帶桌號），外帶另外一個。
- **出餐**：叫號自取。結帳後印「製作單」給吧台，印「取餐號碼條」給客人。
- **網路**：店內網路不穩也要能營業，斷網時櫃檯照常點餐、結帳、列印，QR 點餐自動暫停。

---

## 畫面

### 後台（已完成）

| 品項編輯：必選單選群組＋多選加料群組 | 選項群組與規則 |
|---|---|
| ![品項編輯](screenshots/admin-item-form.png) | ![選項群組](screenshots/admin-option-groups.png) |

| 預設折扣：輸入折數，直接預覽「九折」 | 桌位、店名與 QR 點餐總開關 |
|---|---|
| ![折扣表單](screenshots/admin-discount-form.png) | ![桌位與 QR](screenshots/admin-tables.png) |

**QR code A4 列印**：一頁 3 × 4 張，上方店名、下方桌號，虛線方便裁切。

<img src="screenshots/qr-print-a4.png" alt="QR code A4 列印" width="560">

### 設計稿（Phase 2、Phase 4 實作）

風格定為「極簡黑白＋銀灰」：**黑色代表要按或要注意，銀灰代表正常**。

| 櫃檯點餐（10 吋平板橫放） | 客人 QR 點餐（手機直式） |
|---|---|
| ![櫃檯點餐設計稿](screenshots/design-counter.png) | <img src="screenshots/design-qr.png" alt="客人 QR 點餐設計稿" width="300"> |

---

## 功能

**後台**（已完成）
- 分類、品項、選項群組、選項：新增、編輯、排序、封存
- 選項群組規則：單選／多選、必選、可選數量上下限；冷熱和冰量合成一組（熱／溫／正常冰／少冰／微冰／去冰），不做條件式選項
- 品項和選項都能即時「暫停販售」（例如燕麥奶用完）
- 預設折扣按鈕：單品或整單、折抵金額或打折，畫面上一律用「折數」顯示，避免 9 折和 9% 混淆
- 桌位管理、QR code A4 列印、QR 點餐總開關、店名設定
- 兩種角色：店員可以使用所有功能，只有「取消封存」限 admin

**櫃檯點餐**（Phase 2，規劃中）
- 選項依群組規則驗證後加入購物車；內用選桌號或外帶
- 單品折扣、整單折扣，套用前先預覽折扣前後金額
- 現金結帳：快捷鍵 100／500／1000／剛好，自動算找零
- 訂單列表、補印、作廢（必須填原因）

**客人 QR 點餐**（Phase 4，規劃中）
- 手機點餐，送出後到櫃檯結帳；頁面顯示 4 位數代碼，結帳後自動顯示取餐號碼
- 伺服器重新驗證品項、選項、暫停狀態，並重新計價

---

## 技術架構

| | |
|---|---|
| 前端 | Vite 8、React 19、TypeScript 7、Tailwind CSS 4、React Router 7 |
| 後端 | Supabase：Postgres 17、Auth、Row Level Security、RPC、Edge Functions |
| 離線（規劃中） | vite-plugin-pwa（Service Worker 快取整個 App）、Dexie（IndexedDB） |
| 測試 | Vitest（計價規格）、pgTAP（資料庫權限） |

目標架構：

```mermaid
flowchart LR
  subgraph store["店內"]
    pos["櫃檯平板 /pos<br/>PWA・離線優先"]
    idb[("IndexedDB<br/>菜單快取・同步佇列")]
    printer["熱感印表機"]
    pos <--> idb
    pos -->|點陣圖| printer
  end
  phone["客人手機 /q/:token"]
  admin["後台 /admin"]
  subgraph supabase["Supabase"]
    db[("Postgres + RLS")]
    fn["Edge Function<br/>submit-qr-order"]
  end
  pricing{{"pricing.ts<br/>唯一的計價邏輯"}}
  pos <-->|RPC・同步| db
  admin --> db
  phone -->|查菜單、查訂單狀態| db
  phone -->|送單| fn
  fn --> db
  pricing -.-|共用| pos
  pricing -.-|共用| fn
```

---

## 技術重點

### 1. 計價邏輯只有一份，前端和伺服器共用

- 計價寫成一個純 TypeScript 模組，不依賴 Deno 或 Node 的 API。前端用 path alias import，Edge Function 直接 import 同一個檔案，兩邊不可能算出不同的金額。
- 金額一律用整數（新台幣元），不做浮點運算。
- **無條件捨去的是「應付金額」，不是折扣金額。** 135 元打九折是 121.5 元：應付 121、折扣 14。如果把折扣 13.5 捨去成 13，客人反而要付 122。

```ts
// 打折：先算應付金額再捨去，折扣 = 原價 − 應付
const total = Math.floor((afterItems * (100 - percentOff)) / 100) // 135 × 90 / 100 → 121
const orderDiscount = afterItems - total                          // 135 − 121 = 14
```

- 客人 QR 送單時，伺服器完全不採用前端傳來的價格，用同一份模組重新計算（Phase 4）。

### 2. 權限在資料庫層把關

- **所有資料表都開啟 Row Level Security。** 客人（anon）不能直接讀寫任何資料表，連 QR code 的 token 都查不到，只能呼叫指定的 RPC 和 Edge Function。
- **關閉公開註冊。** 登入就有讀寫權，開放註冊等於任何人都能拿到完整權限，RLS 形同虛設。帳號只能由管理端建立。
- **admin 角色記在 Supabase Auth 的 `app_metadata`**，只有伺服器端能改，使用者自己改不了。「已封存的資料只有 admin 能修改」寫在 RLS policy 的 `USING` 條件裡（檢查的是修改前那一列），就算直接呼叫 API 也繞不過去。
- **不能硬刪。** 菜單只能封存、訂單只能作廢或取消，資料庫直接收回 DELETE 權限。

### 3. 資料完整性交給 CHECK constraint

- 訂單金額必須加總一致（小計 − 單品折扣 − 整單折扣 = 應付），找零必須等於收到的現金 − 應付。
- 作廢、取消必須填原因；每一行最多一個單品折扣、每張單最多一個整單折扣；同一個營業日的取餐號碼不能重複。
- 訂單保存下單當下的品名和價格快照，之後菜單改名、改價都不影響舊訂單。

### 4. 為斷網設計（Phase 3，schema 已預留）

- 櫃檯單的 id 由前端產生 UUID。同步時就算重送，伺服器也能以 id 判斷是否已存在，不會重複建單。
- **取餐號碼由櫃檯在本機發號**：外帶 `T`、內用 `F`，兩者共用同一個流水號（T001、F002、T003…），叫號時就算前綴聽錯也不會叫錯人。每個營業日（台北時間）從 001 開始，跳過 400–499，399 的下一號直接是 500。
- 暫停販售的開關以 `updated_at` 較新的為準。資料庫 trigger 只在更新時沒有指定 `updated_at` 才自動填現在時間，保留離線裝置當時的時間。
- 櫃檯每 15 秒送一次心跳，超過 45 秒沒收到就自動暫停 QR 點餐，避免客人在店家斷網時下單。

### 5. 熱感列印避開繁體中文字集問題（Phase 2、Phase 5）

- 熱感印表機內建的中文字集常常不支援繁體，所以單據先畫在 canvas 上，輸出成黑白點陣圖再列印。
- 傳輸層抽象成介面（WebUSB、Web Bluetooth 或區網列印程式），等實機到貨再決定；在那之前先做畫面預覽與下載 PNG。

### 6. 設計系統：只能用 design tokens

- 顏色、字型、圓角全部定義成 CSS 變數，再接到 Tailwind theme，並**移除 Tailwind 預設色票**，元件裡寫不出寫死的顏色。
- 「黑色＝要按或要注意、銀灰＝正常」。異常狀態反過來用黑底凸顯，例如「QR 點餐已關閉」。暫停販售的品項用銀灰底和標籤表示，不用刪除線。
- 文字與底色對比至少 4.5:1；以 10 吋平板為準，可點擊區塊至少 44 px，主要按鈕 48 px。
- 英數字用 Space Grotesk，字型檔放在專案內；中文用系統字型。不依賴網路字型，斷網也能正常顯示。

### 7. QR code A4 列印

- 用 CSS 的 named page（`@page`）搭配 mm 實體尺寸排版：A4 一頁 3 × 4 張，每張上方印店名、下方印桌號。
- 驗收時把印出來的每一張 QR code 解碼，逐一比對資料庫裡的 token。

---

## 測試與驗收

- **Vitest**：規格裡列出的 11 個計價必測案例，包括選項加價、單品折抵按件數計算、九折與 85 折的捨去、折抵超過小計、現金找零、必選與單選群組驗證，加上折數顯示。
- **pgTAP**：47 項資料庫權限測試，涵蓋沒登入一律被拒、店員可以讀寫、不能硬刪、只有 admin 能取消封存。
- **人工驗收**：每個階段都在瀏覽器實際操作規格裡的驗收項目，並維護一份人工測試清單。

---

## 開發方式

- **規格先行**：先寫規格文件，包括已確認的決策、可調整的預設值、計價規則、必測案例和每個階段的驗收標準。規格不清楚或前後矛盾時，先釐清再寫程式。
- **分階段開發**：一次只做一個階段，完成後 review，通過才進下一階段。需求變更（例如加入 admin 角色）時，先改規格、確認後再實作。
- **小顆粒 commit**：一個 commit 只做一件事，使用 Conventional Commits 格式。
- **AI 協作**：使用 Claude Code 協作開發；規格、決策與每個階段的 review 由我負責。

---

## 專案結構（私有 repo）

```
apps/web/                              前端（/pos 櫃檯、/admin 後台、/q 客人點餐頁）
supabase/migrations/                   資料庫 migration
supabase/seed.sql                      範例菜單
supabase/functions/_shared/pricing.ts  唯一的計價邏輯（前端與 Edge Function 共用）
supabase/functions/submit-qr-order/    QR 送單的 Edge Function
supabase/tests/database/               pgTAP 權限測試
```

---

原始碼不公開；本 repo 的文字與截圖僅供展示。
