# 설계 요약
빨라짐(QUICKEN) — 느린 페이지를 고칠 순서대로. 쇼핑몰·병원·학원 사이트를 직접 운영하거나 맡아 관리하는 소상공인과 웹 에이전시를 위한 웹 성능 점검 리포트 서비스의 설계. 사용자가 사이트와 중요한 페이지 주소(최대 10개)를 넣으면 매주 Google PageSpeed Insights API로 모바일·데스크톱 점수와 실제 방문자 데이터(CrUX)를 모은다. LCP·INP·CLS를 '실제 방문자 기준'과 '실험실 측정'으로 나눠 보여 주고, 지난주보다 나빠진 페이지를 먼저 올린다. AI는 진단 항목과 절감 예상치만 근거로 '먼저 고칠 3가지'를 쉬운 말로 정리하며, 사이트 코드는 건드리지 않는다. 리포트는 매주 메일과 PDF로 받는다. 사이트 수 기준 월 구독과, 한 번만 점검하는 1회성 리포트를 판다. 모바일 서비스.

## 저장소 원래 내용 (보존)
- 원래 docs/README.md: [PRJ-0345] 웹 성능(Core Web Vitals) AI 진단·개선 리포트 SaaS
- 원래 설명: 구글 PageSpeed Insights 데이터를 모아 사이트별 성능을 매주 점검하고, AI가 쉬운 말로 개선 순서를 정리한 리포트를 보내는 서비스. 근거: 코어웹바이탈 대량 점검 도구와 모니터링 서비스가 이미 여러 개 있어 수요가 있는 영역(가격·수익은 추정). 무자본 이유: PageSpeed Insights API 무료 한도와 무료 호스팅으로 시작 가능(한도는 확인 필요). 출처: https://dev.to/utlkit/free-website-performance-monitoring-pagespeed-ci-crux-github-actions-3l7h , https://apify.com/eliai/core-web-vitals-checker

## 모바일 서비스 설계 (docs 산출물, 첫 구현 기준)
- 코드가 아직 없어 app/core.js 엔진부터 새로 만든다.
- 디자인: 주요색 #4A3F1C + 강조색 #C9E4FF, Pretendard, 카드 18px, 하단 탭 5개(현황 / 페이지 / 리포트 / 요금제 / 설정).
- 자세한 내용: UI·기능정의서·API·디자인시스템 docx 4종, 모바일 프로토타입 html, 디자인 이미지 3장.
