---
title: "OCR"
weight: 25
---

# ocr: 한 줄의 텍스트 읽기 {#ocr-reading-a-line-of-text}

[`go-images/ocr`](https://github.com/go-images/ocr)는 Tesseract LSTM 모델을 읽는 순수 Go(CGO=0) 구현입니다. `.traineddata` 파일을 파싱하여 C 라이브러리나 사전 없이 **한 줄**의 텍스트를 인식합니다.

## 동작하는 것 (v0.1.0) {#what-works}

- 한 줄 인식입니다. `tesseract --psm 7`에 해당하며, 디코딩은 탐욕적 CTC입니다.
- 영어 `tessdata_fast`(int8)와 `tessdata_best`(float) 모델을 모두 지원합니다. 허용하는 가장 넓은 줄(65,536픽셀)에서 `tessdata_best`는 연산 예산의 **27 %**, 메모리 예산의 19 %를 사용하고, `tessdata_fast`는 9 %와 17 %를 사용합니다.
- 입력에 한계가 있습니다. 모델이 선언한 모든 크기는 곱하기 전에 검사하고, 실행 비용은 무엇이든 할당하기 전에 계획하며, 예산은 설정할 수 있습니다(`lstm.NewWithLimits`, `lstm.Limits`). 모델 파서는 퍼징을 거쳤습니다.
- `tessdata_fast`로 tesseract 5.5.4와 비교한 결과, 기록한 10줄 중 9줄이 같고 323자에 대한 편집 거리는 1입니다(탐욕적 디코딩과 Tesseract의 빔 서치의 차이입니다).

```sh
go run github.com/go-images/ocr/cmd/ocrline@v0.1.0 line.png
```

```go
m, err := traineddata.Parse(data)   // .traineddata 파일
r, err := lstm.New(m)
text, err := r.Recognize(img)       // 한 줄의 텍스트
```

## 아직 동작하지 않는 것 {#what-does-not-work-yet}

- **페이지 레이아웃 분석**: 이미지는 한 줄로 취급합니다. 페이지는 호출하는 쪽에서 줄로 잘라야 합니다.
- **빔 서치와 사전**: 디코딩은 탐욕적이며, 위의 한 글자 차이가 여기서 나옵니다.
- **PDF 텍스트 레이어**: 검색 가능한 PDF 출력은 아직 없습니다. 스캔한 PDF의 OCR에는 먼저 레이아웃과 텍스트 레이어가 필요합니다.
