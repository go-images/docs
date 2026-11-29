---
title: "OCR"
weight: 25
---

# ocr: reading a page of text {#ocr-reading-a-page-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr) is a pure-Go (CGO=0)
reader for Tesseract LSTM models. It parses a `.traineddata` file and reads a
**page**: it finds the columns and the lines, recognises each line and returns
the words with their boxes, as a Go value or as hOCR. There is no C library and
no dictionary.

## What works (v0.2.0) {#what-works}

- **Page layout** (`layout`): Otsu binarisation, skew measurement and
  straightening, connected components, size filter, run-length smearing and an
  X-Y cut, for one or two columns read in order. Page segmentation modes 3
  (columns), 6 (one block) and 7 (one line). A page with too little ink to
  measure a skew on is left as it is, and a turn that would lose ink is not
  made.
- **Words** with a box, a baseline and a confidence: `ocr.Recognize`, or hOCR
  with `ocr.WriteHOCR` and `ocrpage --hocr`.
- **Beam search** over the recoder's code space (`lstm.DecodeBeam`): all 10
  recorded lines equal `tesseract --psm 7`.
- The English `tessdata_fast` (int8) and `tessdata_best` (float) models.
- **Bounded input**: a page cap, and limits on components, lines, cuts, words,
  network columns and beam steps, all refusals (`ErrLimit`); a `context` is
  checked before every line, and `ocrpage` stops after `--timeout` (3 minutes
  by default). The parsers, the layout and the page path are fuzzed.

```sh
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 page.png
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 --hocr --psm 6 page.png
```

```go
m, err := traineddata.Parse(data)   // a .traineddata file
rec, err := lstm.New(m)
page, err := ocr.Recognize(ctx, rec, img, ocr.Options{PSM: ocr.PSMAuto})
for _, w := range page.Words {
	fmt.Println(w.Text, w.Box, w.Conf)
}
```

## Limits and budgets {#limits-and-budgets}

| bound | default | where |
|---|---|---|
| page size | 64 megapixels (**16 on js/wasm**) | `layout.Limits.MaxPixels` |
| connected components | 262 144 | `layout.Limits.MaxComponents` |
| lines | 4 096 | `layout.Limits.MaxLines` |
| X-Y cuts | 1 024 | `layout.Limits.MaxCuts` |
| layout working memory | 2.77 bytes per pixel | measured, see below |
| run time of `ocrpage` | 3 minutes | `--timeout`, `0` for none |

The layout works in grey, one byte per pixel: the page, its ink mask and the
smeared mask. The Otsu level is read from the grey page in place
(`images.OtsuThresholdGray`), so no four-byte-per-pixel RGBA copy is made. On a
tilted page, the worst case, the peak of the heap above the input is 2.77
bytes per pixel (it was 6.00 with the copy), which is 177 MiB at the
default 64 megapixels. The 32-bit builds (`GOARCH=386`) and `GOOS=js
GOARCH=wasm` are built and vetted in CI.

## Accuracy {#accuracy}

Line level, against tesseract 5.5.4 on `tessdata_fast`: 10 of 10 recorded lines
identical. Page level, five **synthetic** pages (Go Regular, one and two
columns, one skewed by 1.5 degrees) against the text the pages hold, with
`tesseract --psm 3` beside this package:

| page | ours CER | tesseract CER |
|---|---:|---:|
| prose1 | 0.00 % | 0.00 % |
| invoice1 | 0.69 % | 0.35 % |
| paragraphs | 0.00 % | 0.00 % |
| columns2 | 0.00 % | 42.89 % |
| skew2 | 0.22 % | 0.00 % |

The pages are clean and generated, not scans: **real scans have not been
compared yet**, nor the speed against tesseract. Tesseract's `columns2` figure
is its reading order merging the two columns of that page, not a recogniser
error.

## What does not work yet {#what-does-not-work-yet}

- **The PDF pipeline**: there is no PDF reader, no text layer and no
  searchable-PDF output yet, so a scanned PDF cannot be read end to end.
- Tables, mixed scripts, vertical text, pages with more than two columns read
  as such, and a dictionary (beam search only, no word list).
