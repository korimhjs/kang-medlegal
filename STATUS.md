# 강대훈 교수 의료소송 자문
- 상태: 정상
- 설명: 법무법인 대상 의료소송 의학 자문 홍보 사이트 (정적 페이지 + 의뢰 메일 함수)
- 주소: https://kang-medlegal.pages.dev
- 최근: 2026-12-03 의뢰 폼 → 네이버 메일 연결 확인 완료 (스팸함 아님, 받은편지함 도착)
- 그 전: 2026-12-02 Resend 연결(TO_EMAIL 네이버) · 2026-11-26 Research 논문 3편 개편

## 진행 중
- 개인 도메인 연결 준비 (다음 차례)

## 내가 할 일
- 도메인 이름 정하기 (후보 예: kang-medlegal.kr · daihunkang.kr · 강대훈자문.kr — 정해지면 알려 주기)
- 도메인 사기: Cloudflare 대시보드 → Domains → Registrations(.com 등) 또는 가비아·후이즈(.kr). 결제는 직접

## 다음 순서 (도메인 → 검색 등록)
1. 도메인 연결: Cloudflare Pages kang-medlegal → Custom domains → 도메인 추가 (Cloudflare에서 산 도메인은 자동, 가비아 등은 네임서버를 Cloudflare로 바꾸기)
2. Resend 도메인 인증: Resend → Domains → 도메인 추가 → DNS 레코드(SPF·DKIM) Cloudflare에 넣기 → FROM_EMAIL 변수 추가(예: 의뢰 <inquiry@도메인>) → 스팸 위험 더 낮아지고 받는 사람 여러 명 가능
3. 검색용 파일 준비(Claude가 함): robots.txt · sitemap.xml · 대표 주소(canonical) · 검색 설명(meta description) · 공유 미리보기(og 태그) 점검
4. 네이버 서치어드바이저: searchadvisor.naver.com → 사이트 등록 → 소유 확인(HTML 파일 또는 메타 태그, Claude가 넣음) → sitemap.xml 제출 → 웹 페이지 수집 요청
5. 구글 서치 콘솔: search.google.com/search-console → 도메인 속성(DNS TXT, Cloudflare에 넣기) → sitemap.xml 제출 → URL 검사 → 색인 요청
6. 1~2주 뒤: 네이버·구글에서 "강대훈 의료소송 자문" 등으로 검색되는지 확인
- 참고: 검색 등록은 도메인이 정해진 뒤에 해야 다시 할 일이 없음 (pages.dev 주소로 먼저 등록하면 나중에 옮겨야 함)

## 아이디어 (보류)
- 메일 속 '변호사님께 회신하기' 버튼 정리 — 지금은 네이버 메일 '답장'으로 충분해 보류
- 의뢰한 변호사에게 '접수되었습니다' 자동 확인 메일 (Resend 도메인 인증 뒤)
