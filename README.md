# KOREA BTS 웹사이트 리뉴얼

`index.html` 한 파일로 동작하는 코리아비티에스 메인 페이지입니다. 빌드 과정 없이 브라우저로 열면 바로 보입니다.
(폰트만 CDN에서 불러옵니다: Pretendard, Inter, 중국어 선택 시 Noto Sans SC)

## 배포

`main` 브랜치에 변경이 올라가면 GitHub Actions(`.github/workflows/pages.yml`)가 GitHub Pages로 자동 배포합니다.

- 주소: https://managepkm-coder.github.io/koreabts-check/
- 저장소 Settings → Pages → Source 가 "GitHub Actions" 로 되어 있어야 합니다.
- 지금은 검색엔진에 나오지 않도록 `index.html` 의 `<head>` 에 `<meta name="robots" content="noindex, nofollow">` 가 들어 있습니다. 정식 오픈할 때 이 줄을 지우세요.

## 섹션

1. 고정 헤더: 스크롤하면 반투명 화이트 블러, KR/EN/CN 전환, 상담 문의 버튼
2. 히어로: 다크 배경 위 ESS 캐비닛·배터리 팩 아이소메트릭 라인업
3. 전 제품 무한 마키: 16개 모델, 마우스를 올리면 멈추고 카드를 누르면 사양 모달이 열림
4. 2단 쇼케이스: ESS & UPS / 산업용 모빌리티 (좌우 교차)
5. 핵심 기술력 4열
6. 3대 적용 분야 카드
7. 파트너십 배너: 견적 문의 모달, 전체 제품 카탈로그
8. 푸터와 사업자 정보

## 고칠 곳 (모두 `index.html` 의 `<script>` 안)

| 무엇을 | 어디서 |
|---|---|
| 문의 수신 메일, 폼 서버 | 맨 위 `CONFIG`. `endpoint` 가 비어 있으면 방문자의 메일 앱으로 작성된 문의 메일을 엽니다. 서버 URL을 넣으면 JSON으로 POST 합니다 |
| 제품 사양 | `PRODUCTS` 배열. 카드·모달·견적 폼 목록이 모두 여기서 만들어집니다 |
| 제품 사진 | 지금은 각 제품의 실제 치수(mm)로 그린 SVG입니다. 사진을 쓰려면 해당 제품에 `img: 'images/p_batt_1230.png'` 를 추가하세요 |
| 문구 (KR/EN/CN) | `I18N` 객체. HTML의 `data-i18n="키"` 와 짝을 이룹니다 |

언어는 `?lang=en` / `?lang=zh` 로 바로 열 수도 있고, 마지막에 고른 언어는 브라우저에 저장됩니다.

## 확인이 필요한 내용

- 사양 값은 현재 koreabts.com 제품 페이지의 사양표를 옮긴 것입니다. 일부 상세 페이지의 모델명이 메인과 다릅니다
  (BTS-12228 → BTS-1223, BTS-1245 → BTS-1246, BTS-24228C → BTS-LFP-24LC, BTS-2430B → BTS-LFP-24BS, BTS-36228C → BTS-3623C).
  여기서는 메인 페이지 모델명을 썼습니다.
- 개인정보 동의 문구는 초안입니다. 보유 기간 등은 내부 방침에 맞게 보완하세요.
- 푸터의 회사소개 / CEO 인사말 / 회사연혁은 하위 페이지가 생기기 전까지 기존 koreabts.com 페이지로 연결됩니다.
- 로고는 임시 워드마크입니다. 공식 로고 파일이 있으면 헤더와 푸터의 `.logo` 부분을 교체하세요.
