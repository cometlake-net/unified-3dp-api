# API リファレンス

初期版の REST API 設計です。同じホスト上で動く Discord Bot から、プリンタの状態を取得します。

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/printers/{id}/status` | 設定済みのプリンタの最新の状態を取得する |

## プリンタの状態を取得する

`GET /printers/{id}/status`

`id` は API の設定でプリンタごとに指定する識別子です。応答にはバックグラウンドで収集した最新の状態が入ります。

| HTTP ステータス | 条件 |
|---|---|
| `200 OK` | プリンタ ID が登録済み。初回取得前や通信断の場合も、接続状態を含む JSON を返す |
| `404 Not Found` | プリンタ ID が未登録 |

### 応答項目

| 項目 | 型 | 内容 |
|---|---|---|
| `connectionState` | 文字列 | `unknown`（初回取得前）、`online`（有効な状態を取得済み）、`offline`（通信失敗または状態の鮮度期限超過） |
| `operatingState` | 文字列 | `unknown`（不明）、`idle`（待機）、`preparing`（準備中）、`printing`（印刷中）、`paused`（一時停止）、`completed`（完了）、`failed`（失敗）、`busy`（処理中） |
| `progressPercent` | 数値または `null` | 0〜100 の印刷進捗率。印刷中・一時停止中・完了時に有効な値があれば返す |
| `temperatures` | オブジェクト | ノズルとベッドの現在温度・目標温度。単位は摂氏。取得できない値は個別に `null` |

`connectionState` が `unknown` または `offline` の場合、`operatingState` は `unknown`、`progressPercent` と各温度は `null` になります。

### 応答例

温度オブジェクト内のキー名はこのリファレンスでの提案です。

```json
{
  "connectionState": "online",
  "operatingState": "printing",
  "progressPercent": 42,
  "temperatures": {
    "nozzle": {
      "currentCelsius": 218.5,
      "targetCelsius": 220
    },
    "bed": {
      "currentCelsius": 59.8,
      "targetCelsius": 60
    }
  }
}
```

[初期版の設計書](docs/superpowers/specs/2026-12-04-printer-status-design.md)
