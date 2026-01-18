---
id: "002-01-02"
epic_id: "002"
story_id: "002-01"
epic_title: "BookPins MVP"
story_title: "MD読み込みとデータ準備"
title: "Pin型定義と変換"
status: "pending"
created_at: "2026-01-19"
updated_at: "2026-01-19"
completed_at: null
---

# Subtask: Pin型定義と変換

## 親Story

[002-01: MD読み込みとデータ準備](./002-01-md-ingest.md)

## ユーザーストーリー

**ペルソナ**: 個人で記録したいユーザー
**目的**: Pinデータを型安全に扱う
**価値**: 地図表示や補完処理を安全に進められる
**理由**: 必須項目の欠落を早期に検知したい

> 個人で記録したいユーザーとして、Pinデータを型安全に扱って、地図表示や補完処理を安全に進めたい。なぜなら必須項目の欠落を早期に検知したいから。

## Acceptance Criteria

- [ ] `PinSource` と `Pin` の型定義があること
- [ ] `Pin` に `lat` と `lng` が必須であること
- [ ] `PinSource` から `Pin` への変換インターフェースがあること

## 実装メモ

### 調査結果

（実装時に記録）

### 決定事項

（実装時に記録）

### 技術的な注意点

（実装時に記録）

## テストケース（ACから導出）

```typescript
describe('Pin型定義と変換', () => {
  it('PinSourceとPinの型定義が存在する', () => {
    // 型が参照できる
  })

  it('Pinはlatとlngが必須', () => {
    // lat/lngが欠けると型エラー
  })

  it('PinSourceからPinへの変換が定義されている', () => {
    // 変換関数が存在する
  })
})
```

## 完了確認

- 確認日:
- 確認者:
- 備考:

## 参照ドキュメント

- [ワークフロー定義](../../../.ai/WORKFLOW.md)
- [仕様フォーマット](../../../.ai/SPEC_FORMAT.md)
