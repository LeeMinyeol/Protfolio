# 이민열 · 퍼포먼스 마케터 포트폴리오

인터랙티브 웹 포트폴리오입니다.

| 파일 | 설명 | 크기 |
|---|---|---|
| `index.html` | 웹 포트폴리오 본체 (이미지·CSS·JS 모두 내장) | 약 2.1MB |
| `Minyeol_Lee_Performance_Marketer_Portfolio.pdf` | 원본 PDF 포트폴리오 (37p) | 약 7.4MB |

`index.html`의 PDF 다운로드 버튼은 같은 폴더의 PDF를 가리킵니다.
**두 파일은 항상 같은 위치에 함께 있어야 합니다.**

---

## GitHub Pages로 공개하기

1. 저장소 **Settings** → 왼쪽 메뉴 **Pages**
2. **Source** 를 `Deploy from a branch` 로 선택
3. Branch 를 `main` / 폴더는 `/ (root)` 로 지정하고 **Save**
4. 1~2분 뒤 아래 주소로 접속됩니다

```
https://leeminyeol.github.io/Protfolio/
```

> 저장소가 **Private** 이면 GitHub Pages 공개에 유료 플랜이 필요합니다.
> 무료로 링크를 공유하려면 저장소를 **Public** 으로 바꾸세요.

## 로컬에서 확인하기

`index.html` 을 브라우저로 열면 됩니다. 별도 서버가 필요 없습니다.

---

## 유지보수 메모

- 페이지 전체가 `index.html` 한 파일입니다. 이미지는 WebP data URI로 내장되어 있습니다.
- 프로젝트 데이터는 파일 하단 `<script>` 안의 `P` 배열에 있습니다.
  브랜드 색상(`th`), 예산(`budgetVal`), 결과(`res`, `resShort`)를 여기서 수정합니다.
- 모션은 `prefers-reduced-motion` 설정을 따릅니다.
