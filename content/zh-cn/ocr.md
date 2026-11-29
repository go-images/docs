---
title: "OCR"
weight: 25
---

# ocr：读取一页文字 {#ocr-reading-a-page-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr) 是一个纯 Go（CGO=0）的 Tesseract LSTM 模型读取器。它解析 `.traineddata` 文件并读取**整页**：找出栏和行，识别每一行，把单词及其边界框以 Go 值或 hOCR 返回。不使用 C 库，也不使用词典。

## 已经可用 (v0.2.0) {#what-works}

- **页面布局** (`layout`)：大津二值化、倾斜测量与校正、连通分量、尺寸过滤、游程平滑和 X-Y 切分，按顺序读取一栏或两栏的页面。页面分割模式为 3（分栏）、6（单一文本块）和 7（单行）。墨迹太少、无法测量倾斜的页面保持原样，会丢失墨迹的旋转不会进行。
- **单词**：带边界框、基线和置信度。用 `ocr.Recognize` 获得，或用 `ocr.WriteHOCR` 和 `ocrpage --hocr` 输出 hOCR。
- **束搜索**：在 recoder 的码空间上进行 (`lstm.DecodeBeam`)；记录的 10 行全部与 `tesseract --psm 7` 相同。
- 支持英文 `tessdata_fast` (int8) 和 `tessdata_best` (float) 两种模型。
- **输入有界**：页面大小上限，以及分量、行、切分、单词、网络列和束搜索步数的上限，超出一律拒绝 (`ErrLimit`)；每一行之前都会检查 `context`，`ocrpage` 在 `--timeout`（默认 3 分钟）后停止。解析器、布局和页面路径都经过模糊测试。

```sh
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 page.png
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 --hocr --psm 6 page.png
```

```go
m, err := traineddata.Parse(data)   // .traineddata 文件
rec, err := lstm.New(m)
page, err := ocr.Recognize(ctx, rec, img, ocr.Options{PSM: ocr.PSMAuto})
for _, w := range page.Words {
	fmt.Println(w.Text, w.Box, w.Conf)
}
```

## 限制与预算 {#limits-and-budgets}

| 限制 | 默认值 | 设置位置 |
|---|---|---|
| 页面大小 | 64 兆像素（**js/wasm 上为 16**） | `layout.Limits.MaxPixels` |
| 连通分量 | 262 144 | `layout.Limits.MaxComponents` |
| 行 | 4 096 | `layout.Limits.MaxLines` |
| X-Y 切分 | 1 024 | `layout.Limits.MaxCuts` |
| 布局工作内存 | 每像素 2.77 字节 | 实测，见下 |
| `ocrpage` 运行时间 | 3 分钟 | `--timeout`（`0` 表示不限） |

布局在灰度上工作，每像素一个字节：页面、墨迹掩码和平滑掩码。大津阈值直接从灰度页面上读取 (`images.OtsuThresholdGray`)，因此不再生成每像素四字节的 RGBA 副本。在最坏情况，即倾斜的页面上，不含输入的堆峰值为每像素 2.77 字节（有副本时为 6.00），在默认的 64 兆像素下是 177 MiB。32 位构建 (`GOARCH=386`) 和 `GOOS=js GOARCH=wasm` 在 CI 中构建并做 vet 检查。

## 准确度 {#accuracy}

行级别，对照 tesseract 5.5.4 的 `tessdata_fast`：记录的 10 行中 10 行相同。页级别，用 5 页**合成**页面（Go Regular，一栏和两栏，其中一页倾斜 1.5 度），对照页面实际包含的文字，并列 `tesseract --psm 3`：

| 页面 | 本实现 CER | tesseract CER |
|---|---:|---:|
| prose1 | 0.00 % | 0.00 % |
| invoice1 | 0.69 % | 0.35 % |
| paragraphs | 0.00 % | 0.00 % |
| columns2 | 0.00 % | 42.89 % |
| skew2 | 0.22 % | 0.00 % |

这些页面干净且是生成的，不是扫描件：**尚未与真实扫描件比较**，也尚未与 tesseract 比较速度。tesseract 在 `columns2` 上的数字，是它的阅读顺序把该页的两栏合并了，不是识别器的错误。

## 尚未可用 {#what-does-not-work-yet}

- **PDF 流水线**：还没有 PDF 读取器、文字层和可搜索 PDF 输出，因此无法端到端读取扫描的 PDF。
- 表格、混合文字、竖排文字、按栏读取三栏及以上的页面，以及词典（只有束搜索，没有词表）。
