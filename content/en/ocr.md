---
title: "OCR"
weight: 25
---

# ocr: reading a line of text {#ocr-reading-a-line-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr) is a pure-Go (CGO=0)
reader for Tesseract LSTM models. It parses a `.traineddata` file and
recognises **one line** of text, with no C library and no dictionary.

## What works (v0.1.0) {#what-works}

- Single-line recognition, the equivalent of `tesseract --psm 7`, with a greedy
  CTC decode.
- The English `tessdata_fast` (int8) and `tessdata_best` (float) models. At the
  widest line the library admits (65 536 pixels), `tessdata_best` costs
  **27 %** of the work budget and 19 % of the memory budget, and
  `tessdata_fast` 9 % and 17 %.
- Bounded input: every dimension a model states is checked before it is
  multiplied, the cost of a run is planned before anything is allocated, and
  the budget is configurable (`lstm.NewWithLimits`, `lstm.Limits`). The model
  parser is fuzzed.
- Judged against tesseract 5.5.4 on `tessdata_fast`: 9 of 10 recorded lines
  identical, an edit distance of 1 over 323 characters (greedy decode against
  Tesseract's beam search).

```sh
go run github.com/go-images/ocr/cmd/ocrline@v0.1.0 line.png
```

```go
m, err := traineddata.Parse(data)   // a .traineddata file
r, err := lstm.New(m)
text, err := r.Recognize(img)       // one line of text
```

## What does not work yet {#what-does-not-work-yet}

- **Page layout analysis**: an image is one line. A page has to be cut into
  lines by the caller.
- **Beam search and the dictionary**: the decode is greedy, which is where the
  one character of difference above comes from.
- **The PDF text layer**: there is no searchable-PDF output yet, so OCR of a
  scanned PDF needs the layout and the text layer first.
