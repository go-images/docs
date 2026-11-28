---
title: "OCR"
weight: 25
---

# ocr：读取一行文字 {#ocr-reading-a-line-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr) 是一个纯 Go（CGO=0）的 Tesseract LSTM 模型读取器。它解析 `.traineddata` 文件，在不使用 C 库、也不使用词典的情况下识别**一行**文字。

## 已经可用 (v0.1.0) {#what-works}

- 单行识别，相当于 `tesseract --psm 7`，解码为贪心 CTC。
- 支持英文 `tessdata_fast`（int8）和 `tessdata_best`（float）两种模型。在允许的最宽行（65 536 像素）上，`tessdata_best` 占用运算预算的 **27 %**、内存预算的 19 %，`tessdata_fast` 为 9 % 和 17 %。
- 输入有界：模型声明的每一个维度在相乘之前先检查，一次运行的开销在分配任何内存之前先估算，预算可以配置（`lstm.NewWithLimits`、`lstm.Limits`）。模型解析器经过模糊测试。
- 在 `tessdata_fast` 上与 tesseract 5.5.4 对比：记录的 10 行中有 9 行完全一致，323 个字符的编辑距离为 1（贪心解码与 Tesseract 束搜索的差别）。

```sh
go run github.com/go-images/ocr/cmd/ocrline@v0.1.0 line.png
```

```go
m, err := traineddata.Parse(data)   // 一个 .traineddata 文件
r, err := lstm.New(m)
text, err := r.Recognize(img)       // 一行文字
```

## 尚未可用 {#what-does-not-work-yet}

- **页面版面分析**：一幅图像就是一行。整页需要由调用方先切成行。
- **束搜索与词典**：解码是贪心的，上面那 1 个字符的差别即来源于此。
- **PDF 文本层**：目前还没有可检索 PDF 的输出，因此扫描 PDF 的 OCR 需要先有版面分析和文本层。
