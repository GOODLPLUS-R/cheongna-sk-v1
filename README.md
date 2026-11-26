# 청라 SK V1 분양 홈페이지

정적 HTML 한 장짜리 사이트입니다. 빌드 과정 없이 GitHub Pages로 바로 게시할 수 있습니다.

## 구성

- `index.html`: 페이지 전체 (HTML, CSS, JS 포함)
- `assets/`: 첫 화면 사진, 층별 평면도(지하1·3·8·10층), 특화설계 이미지
- `.nojekyll`: GitHub Pages가 파일을 가공하지 않도록 하는 빈 파일

## GitHub Pages로 게시하기

1. GitHub에서 새 저장소를 만듭니다.
2. 이 폴더의 파일을 저장소 최상위에 올립니다. (`index.html`이 최상위에 있어야 합니다.)
3. 저장소의 Settings > Pages에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 선택하고 저장합니다.
4. 몇 분 뒤 `https://<계정명>.github.io/<저장소명>/` 주소로 접속됩니다.

## 정식 도메인 연결

1. Settings > Pages의 Custom domain에 도메인을 입력하면 저장소에 `CNAME` 파일이 생깁니다.
2. 도메인 업체(DNS 관리)에서 GitHub Pages 안내에 따라 A 레코드 또는 CNAME 레코드를 설정합니다.
3. 연결 후 Enforce HTTPS를 켭니다.

## 수정할 때 확인할 곳

- 분양문의 번호: `index.html`에서 `1666-4250`, `tel:16664250`을 검색해 모두 바꿉니다.
- 이미지 교체: `assets/`의 같은 이름 파일을 덮어쓰면 됩니다.
- 개인정보처리방침: `index.html` 하단 `<dialog id="privacy">` 안의 내용입니다. 개인정보 보호책임자와 분양 승인(신고) 번호는 아직 넣지 않았으니 시행사 확인 후 추가하세요.

## 유의사항

- 상담북·리플렛 이미지는 시행사·시공사의 자료입니다. 게시 전 사용 승인을 받으세요.
- 교통·개발사업 일정은 바뀔 수 있으니 게시 전에 최신 내용을 확인하세요.
