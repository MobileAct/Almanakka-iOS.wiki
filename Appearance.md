#### TODO:
- デフォルト色を決める

## 機能一覧

| 機能名 | 概要 | スクショ |
| - | - | - |
| 単一日付選択 |一つの日付を選択する | [[images/singleSelection.png]] |
| 範囲日付選択 |日付を範囲選択 | [[images/rangeSelection.png]]|
| スクロール方向 |カレンダーのスクロール方向を縦か横に指定する | |

## カレンダの種類
| Popup| FullScreen |
| - | - |
| [[images/popup.png]] | [[images/fullscreen.png]] |


## カスタマイズ
[[images/textStyle.png]]

### テキストスタイル

| スクショ |  項目名 |対応パラメータ | デフォルト値 |
| - | - | - | - |
| 1 | 月(ラベル) | - | - |
| 2 | 平日(ラベル) | - | - |
| 3 | 土曜(ラベル) | - | - |
| 4 | 日曜(ラベル) | - | - |
| 5 | 通常時の平日の文字色 | dayTextColor |黒|
| 6 | 通常時の土曜日の文字色 | weekendTextColor |黒|
| 7 | 通常時の日曜日の文字色 | weekendTextColor|黒|
| 8 | 選択時の平日の文字色 | selectedCellTextColor |黒|
| 9 | 選択時の土曜日の文字色 | selectedCellTextColor |黒|
| 10 | 選択時の日曜日の文字色 | selectedCellTextColor |黒| 
| 11 | 前後の月の平日の文字色 | belongsToDifferentMonthTextColor |黒| 
| 12 | 前後の月の土曜日の文字色 | belongsToDifferentMonthTextColor |黒| 
| 13 | 前後の月の日曜日の文字色 | belongsToDifferentMonthTextColor |黒| 
| 14 | 今日の日付の文字色 | todayIndicatorTextColor |赤| 
| 14 | 日付フォント | dayTextFont | システムフォント(17pt) | 

### 背景色

| スクショ |  項目名 |対応パラメータ | デフォルト値 |
| - | - | - | - |
| 1 | 月(ラベル) | - | - | |
| 2 | 平日(ラベル) | - | - |
| 3 | 土曜(ラベル) | - | - |
| 4 | 日曜(ラベル) | - | - |
| 5 | 通常時の平日の背景色 | dayCellBackgroundColor | 透明|
| 6 | 通常時の土曜日の背景色 | dayCellBackgroundColor | 透明 |
| 7| 通常時の日曜日の背景色 | dayCellBackgroundColor | 透明 |
| 8| 選択時の平日の背景色 | selectedCellColor | 透明 |
| 9| 選択時の土曜日の背景色 | selectedCellColor | 透明 |
| 10| 選択時の日曜日の背景色 | selectedCellColor | 透明 |
| 11| 前後の月の平日の背景色 | dayCellBackgroundColor | 透明|
| 12| 前後の月の土曜日の背景色 | dayCellBackgroundColor | 透明 |
| 13 | 前後の月の日曜日の背景色 | dayCellBackgroundColor | 透明 |
| 5 | 日付セルの枠線の太さ | dayCellBorderWidth | 0（枠線なし）|
| 5 | 日付セルの枠線の色 | dayCellBorderColor | 透明 |
| 14 | 今日の日付セルの枠線の太さ | todayIndicatorBorderWidth | 1.0 |
| 14 | 今日の日付セルの背景色 | todayIndicatorBackgroundColor | 透明 |
| 14 | 今日の日付セルの枠線の色| todayIndicatorBorderColor | 赤 |

### パディング、マージン

| 項目名 | 対応パラメータ | デフォルト値 | スクショ |
| - | - | - | - |
| - | - | - | - |


### その他

| 項目名 | 対応パラメータ | デフォルト値 | スクショ |
| - | - | - | - |
| カレンダーのメインの色 | calendarPrimaryColor | 白| 15 |
| カレンダーの二次色 | calendarSecondaryColor | 白 | 16 |
| カレンダーのtint | calendarTintColor | 黒 | 1(現在月のラベルに利用、月(ラベル)が定義されたら不要) |