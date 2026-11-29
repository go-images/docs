---
title: "OCR"
weight: 25
---

# ocr: ページのテキストを読む {#ocr-reading-a-page-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr) は、Tesseract の LSTM モデルを読み込む純粋な Go (CGO=0) の実装です。`.traineddata` ファイルを解析し、**ページ** を読みます。段と行を見つけ、各行を認識し、単語とその境界ボックスを Go の値または hOCR として返します。C ライブラリも辞書も使いません。

## 動作するもの (v0.2.0) {#what-works}

- **ページレイアウト** (`layout`): 大津の二値化、傾きの測定と補正、連結成分、サイズフィルタ、ランレングス平滑化と X-Y カットにより、1 段または 2 段のページを順に読みます。ページセグメンテーションモードは 3 (段)、6 (1 ブロック)、7 (1 行) です。傾きを測るにはインクが少なすぎるページはそのままにし、インクを失う回転は行いません。
- **単語**: 境界ボックス、ベースライン、信頼度つきです。`ocr.Recognize` で取得するか、`ocr.WriteHOCR` や `ocrpage --hocr` で hOCR として出力します。
- **ビームサーチ**: recoder のコード空間上で行います (`lstm.DecodeBeam`)。記録した 10 行すべてが `tesseract --psm 7` と一致します。
- 英語の `tessdata_fast` (int8) と `tessdata_best` (float) の両モデルに対応します。
- **入力の上限**: ページサイズの上限に加え、成分、行、カット、単語、ネットワークの列、ビームのステップに上限があり、超えるとすべて拒否されます (`ErrLimit`)。`context` は各行の前に確認され、`ocrpage` は `--timeout` (既定 3 分) で停止します。パーサ、レイアウト、ページ処理はファジングされています。

```sh
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 page.png
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 --hocr --psm 6 page.png
```

```go
m, err := traineddata.Parse(data)   // .traineddata ファイル
rec, err := lstm.New(m)
page, err := ocr.Recognize(ctx, rec, img, ocr.Options{PSM: ocr.PSMAuto})
for _, w := range page.Words {
	fmt.Println(w.Text, w.Box, w.Conf)
}
```

## 上限と予算 {#limits-and-budgets}

| 上限 | 既定値 | 設定場所 |
|---|---|---|
| ページサイズ | 64 メガピクセル (**js/wasm では 16**) | `layout.Limits.MaxPixels` |
| 連結成分 | 262 144 | `layout.Limits.MaxComponents` |
| 行 | 4 096 | `layout.Limits.MaxLines` |
| X-Y カット | 1 024 | `layout.Limits.MaxCuts` |
| レイアウトの作業メモリ | 1 ピクセルあたり 2.77 バイト | 実測、下記参照 |
| `ocrpage` の実行時間 | 3 分 | `--timeout` (`0` で無制限) |

レイアウトはグレーで、1 ピクセル 1 バイトで動作します。ページ、インクマスク、平滑化マスクです。大津のしきい値はグレーのページからその場で読み取ります (`images.OtsuThresholdGray`)。そのため 1 ピクセル 4 バイトの RGBA コピーは作られません。最悪の場合である傾いたページで、入力を除いたヒープのピークは 1 ピクセルあたり 2.77 バイト (コピーがあったときは 6.00) で、既定の 64 メガピクセルでは 177 MiB です。32 ビット (`GOARCH=386`) と `GOOS=js GOARCH=wasm` は CI でビルドと vet を行っています。

## 精度 {#accuracy}

行単位では、tesseract 5.5.4 の `tessdata_fast` に対して、記録した 10 行のうち 10 行が一致します。ページ単位では、**合成** ページ 5 枚 (Go Regular、1 段と 2 段、1 枚は 1.5 度傾斜) を、ページに書かれたテキストに対して評価し、`tesseract --psm 3` と並べています。

| ページ | 本実装 CER | tesseract CER |
|---|---:|---:|
| prose1 | 0.00 % | 0.00 % |
| invoice1 | 0.69 % | 0.35 % |
| paragraphs | 0.00 % | 0.00 % |
| columns2 | 0.00 % | 42.89 % |
| skew2 | 0.22 % | 0.00 % |

ページは生成された綺麗なもので、スキャンではありません。**実際のスキャンとの比較はまだ行っておらず**、tesseract との速度比較もまだです。tesseract の `columns2` の値は、そのページの 2 段を読み順で混ぜてしまうためであり、認識器の誤りではありません。

## まだ動作しないもの {#what-does-not-work-yet}

- **PDF パイプライン**: PDF リーダー、テキストレイヤー、検索可能な PDF の出力がまだなく、スキャンした PDF を端から端まで読むことはできません。
- 表、混在スクリプト、縦書き、3 段以上のページを段として読むこと、辞書 (ビームサーチのみで単語リストなし) には未対応です。
