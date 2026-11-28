---
title: "OCR"
weight: 25
---

# ocr: 1 行のテキストを読む {#ocr-reading-a-line-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr) は、Tesseract の LSTM モデルを読み込む純粋な Go (CGO=0) の実装です。`.traineddata` ファイルを解析し、C ライブラリも辞書も使わずに **1 行** のテキストを認識します。

## 動作するもの (v0.1.0) {#what-works}

- 1 行の認識です。`tesseract --psm 7` に相当し、デコードは貪欲 CTC です。
- 英語の `tessdata_fast` (int8) と `tessdata_best` (float) の両モデルに対応します。受け付ける最大の行幅 (65 536 ピクセル) では、`tessdata_best` が演算予算の **27 %**、メモリ予算の 19 % を使い、`tessdata_fast` は 9 % と 17 % です。
- 入力は上限で縛られています。モデルが宣言するすべての寸法は乗算の前に検査され、実行のコストは何も確保する前に見積もられ、予算は設定できます (`lstm.NewWithLimits`、`lstm.Limits`)。モデルのパーサはファジングされています。
- `tessdata_fast` で tesseract 5.5.4 と比較した結果、記録した 10 行のうち 9 行が一致し、323 文字に対する編集距離は 1 です (貪欲デコードと Tesseract のビームサーチの差です)。

```sh
go run github.com/go-images/ocr/cmd/ocrline@v0.1.0 line.png
```

```go
m, err := traineddata.Parse(data)   // .traineddata ファイル
r, err := lstm.New(m)
text, err := r.Recognize(img)       // 1 行のテキスト
```

## まだ動作しないもの {#what-does-not-work-yet}

- **ページレイアウト解析**: 画像は 1 行として扱います。ページは呼び出し側で行に切り出す必要があります。
- **ビームサーチと辞書**: デコードは貪欲法で、上記の 1 文字の差はここから来ています。
- **PDF のテキストレイヤー**: 検索可能な PDF の出力はまだありません。スキャンした PDF の OCR には、先にレイアウトとテキストレイヤーが必要です。
