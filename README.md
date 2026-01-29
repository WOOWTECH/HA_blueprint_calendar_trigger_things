# 行事曆行程觸發多場景 / 多腳本 Blueprint

Home Assistant 自動化藍圖，可依行事曆行程的「開始」或「結束」時間點觸發場景與腳本。

## 功能特色

- **Duration Offset 支援**：可設定行程開始前 N 分鐘或結束後 N 分鐘觸發
- **批次執行**：一次觸發多個 Scene 與 Script
- **條件過濾**：支援時間範圍、星期幾、以及自訂 Global Conditions
- **通知整合**：自動產生持久通知，並可選擇推送至 notify.notify

## 需求

- Home Assistant 2023.12 或更新版本
- 已設定的行事曆實體（如 Google Calendar、CalDAV 等）

## 輸入參數

### 行事曆設定

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `my_calendar_entity` | 要監聽的行事曆實體 | (必填) |
| `offset_time_event_start` | 行程開始 Offset（負值=提前） | 0:00:00 |
| `offset_time_event_end` | 行程結束 Offset（正值=延後） | 0:00:00 |

### 動作設定

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `target_entities_start` | 行程開始時要執行的 Scene/Script | [] |
| `target_entities_end` | 行程結束時要執行的 Scene/Script | [] |

### 條件設定（選填）

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `after_this_time` | 開始時間 | 00:00:00 |
| `before_this_time` | 結束時間 | 23:59:59 |
| `condition_weekday` | 生效星期 | 全選 |
| `global_conditions` | 額外條件 | [] |

### 通知設定

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `send_push_notify` | 是否推送通知 | 是 |
| `notify_title` | 通知標題（留空自動產生） | "" |
| `notify_message` | 通知內容（支援 Jinja） | "" |

## 使用範例

### 範例 1：會議開始前 5 分鐘開燈

1. 選擇會議行事曆
2. 設定 `offset_time_event_start` 為 `-5` 分鐘
3. 在「行程開始動作」選擇開燈的 Scene

### 範例 2：下班後自動關閉辦公室設備

1. 選擇工作行事曆
2. 設定 `offset_time_event_end` 為 `10` 分鐘（下班後 10 分鐘）
3. 在「行程結束動作」選擇關閉設備的 Script
4. 設定條件：僅週一至週五生效

## 安裝方式

1. 複製 `calendar_trigger_things.yaml` 至 `/config/blueprints/automation/woowtech/`
2. 重新載入自動化：設定 → 伺服器控制 → 重新載入自動化
3. 新增自動化時選擇此藍圖

## 注意事項

- Offset 使用 Duration 格式，負值表示提前、正值表示延後
- 若未選擇任何 Scene/Script，該觸發點將不執行任何動作（但仍會產生通知）
- Global Conditions 留空時表示無額外條件限制

## 授權

WOOW TECH CO., LTD.
