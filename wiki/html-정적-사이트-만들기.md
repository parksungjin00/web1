# HTML 정적 사이트 만들기

순수 HTML로 작은 기록용 사이트를 만들 때의 핵심.

## 기본 뼈대

- `<!doctype html>` → `<html>` → `<head>`(charset, style) → `<body>` 순서.
  `<title>`은 `<head>` 안에 있어야 브라우저 탭에 제대로 뜬다.
- 한글 페이지는 `<meta charset="utf-8">` 필수. 빠지면 글자가 깨진다.

## 링크와 이미지

- 외부 링크는 `target="blank"`가 아니라 `target="_blank"`가 표준
  (언더스코어 누락은 흔한 실수).
- 이미지는 `width="50%"`처럼 상대 크기로 넣으면 모바일에서도 봐줄 만하다.
- 사진 파일은 처음부터 `images/` 같은 폴더로 분리할 것.
  루트에 섞이면 나중에 못 옮긴다 (링크가 다 깨져서).

## 측정

- Google Analytics는 gtag 스니펫을 `<head>`에 넣는다.
  `new Date()`를 `newDate()`로 붙여 쓰면 스크립트가 조용히 죽는다 —
  발행 전에 브라우저 콘솔 한 번은 열어볼 것.

## 출처

- [[2021-05-nanajin-tour-website]] (NANAJIN_TOUR 제작 경험)
