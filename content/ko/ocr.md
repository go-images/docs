---
title: "OCR"
weight: 25
---

# ocr: 페이지의 텍스트 읽기 {#ocr-reading-a-page-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr)는 Tesseract LSTM 모델을 읽는 순수 Go(CGO=0) 구현입니다. `.traineddata` 파일을 파싱하여 **페이지**를 읽습니다. 단과 줄을 찾고, 각 줄을 인식하여 단어와 경계 상자를 Go 값 또는 hOCR로 돌려줍니다. C 라이브러리나 사전은 사용하지 않습니다.

## 동작하는 것 (v0.2.0) {#what-works}

- **페이지 레이아웃** (`layout`): 오츠 이진화, 기울기 측정과 보정, 연결 성분, 크기 필터, 런 길이 스미어링과 X-Y 컷으로 한 단 또는 두 단 페이지를 순서대로 읽습니다. 페이지 분할 모드는 3(단), 6(한 블록), 7(한 줄)입니다. 기울기를 잴 만큼 잉크가 없는 페이지는 그대로 두며, 잉크를 잃게 되는 회전은 하지 않습니다.
- **단어**: 경계 상자, 기준선, 신뢰도와 함께 제공됩니다. `ocr.Recognize`로 얻거나 `ocr.WriteHOCR`과 `ocrpage --hocr`로 hOCR을 출력합니다.
- **빔 서치**: recoder의 코드 공간 위에서 수행합니다 (`lstm.DecodeBeam`). 기록된 10줄 모두 `tesseract --psm 7`과 같습니다.
- 영어 `tessdata_fast`(int8)와 `tessdata_best`(float) 모델을 모두 지원합니다.
- **입력 상한**: 페이지 크기 상한과 함께 성분, 줄, 컷, 단어, 네트워크 열, 빔 단계에 상한이 있으며, 넘으면 모두 거부됩니다 (`ErrLimit`). `context`는 매 줄 앞에서 확인되고, `ocrpage`는 `--timeout`(기본 3분)이 지나면 멈춥니다. 파서, 레이아웃, 페이지 경로는 퍼징되어 있습니다.

```sh
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 page.png
go run github.com/go-images/ocr/cmd/ocrpage@v0.2.0 --hocr --psm 6 page.png
```

```go
m, err := traineddata.Parse(data)   // .traineddata 파일
rec, err := lstm.New(m)
page, err := ocr.Recognize(ctx, rec, img, ocr.Options{PSM: ocr.PSMAuto})
for _, w := range page.Words {
	fmt.Println(w.Text, w.Box, w.Conf)
}
```

## 상한과 예산 {#limits-and-budgets}

| 상한 | 기본값 | 설정 위치 |
|---|---|---|
| 페이지 크기 | 64 메가픽셀 (**js/wasm에서는 16**) | `layout.Limits.MaxPixels` |
| 연결 성분 | 262 144 | `layout.Limits.MaxComponents` |
| 줄 | 4 096 | `layout.Limits.MaxLines` |
| X-Y 컷 | 1 024 | `layout.Limits.MaxCuts` |
| 레이아웃 작업 메모리 | 픽셀당 2.77 바이트 | 실측, 아래 참고 |
| `ocrpage` 실행 시간 | 3분 | `--timeout` (`0`이면 무제한) |

레이아웃은 회색조로, 픽셀당 1바이트로 동작합니다. 페이지, 잉크 마스크, 스미어 마스크입니다. 오츠 임계값은 회색조 페이지에서 제자리로 읽으므로 픽셀당 4바이트의 RGBA 복사본이 만들어지지 않습니다. 최악의 경우인 기울어진 페이지에서 입력을 제외한 힙의 최대치는 픽셀당 2.77 바이트(복사본이 있을 때는 6.00)이며, 기본 64 메가픽셀에서는 177 MiB입니다. 32비트(`GOARCH=386`)와 `GOOS=js GOARCH=wasm`은 CI에서 빌드와 vet을 수행합니다.

## 정확도 {#accuracy}

줄 단위로는 tesseract 5.5.4의 `tessdata_fast`에 대해 기록된 10줄 중 10줄이 같습니다. 페이지 단위로는 **합성** 페이지 5장(Go Regular, 한 단과 두 단, 한 장은 1.5도 기울임)을 페이지에 담긴 텍스트와 비교하고, `tesseract --psm 3`을 나란히 두었습니다.

| 페이지 | 본 구현 CER | tesseract CER |
|---|---:|---:|
| prose1 | 0.00 % | 0.00 % |
| invoice1 | 0.69 % | 0.35 % |
| paragraphs | 0.00 % | 0.00 % |
| columns2 | 0.00 % | 42.89 % |
| skew2 | 0.22 % | 0.00 % |

페이지는 생성된 깨끗한 것이며 스캔이 아닙니다. **실제 스캔과의 비교는 아직 하지 않았고**, tesseract와의 속도 비교도 아직입니다. tesseract의 `columns2` 수치는 그 페이지의 두 단을 읽기 순서에서 섞은 결과이며 인식기의 오류가 아닙니다.

## 아직 동작하지 않는 것 {#what-does-not-work-yet}

- **PDF 파이프라인**: PDF 리더, 텍스트 레이어, 검색 가능한 PDF 출력이 아직 없어 스캔한 PDF를 처음부터 끝까지 읽을 수 없습니다.
- 표, 혼합 문자, 세로쓰기, 세 단 이상 페이지를 단으로 읽는 것, 사전(빔 서치만 있고 단어 목록 없음)은 지원하지 않습니다.
