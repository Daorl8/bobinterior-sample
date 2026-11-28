# STRUCTURE · bobinterior-sample (v0.1 · 로고 짙은 초록 + 금 · 크림 · Libre Bodoni · 상업 현장 앞세움 · 모서리 2px · 배포 예정 bobinterior-sample.lgt3232.workers.dev)

```
bobinterior-sample/
├─ index.html                 단일 파일 (CSS · JS 인라인)
├─ wrangler.toml              name = bobinterior-sample
├─ .assetsignore              img/ · _old/ · 문서 · index_*.html · _deploy 배포 제외
├─ bob-logo.svg               로고 벡터(금색 · 헤더 · 푸터)
├─ bob-bodoni-v01.woff2       영문 제목 · 라벨 (Libre Bodoni 400–600 · ASCII)
├─ bob-pretendard-v01.woff2   한글 · 본문 (Pretendard 300–700 · 페이지 글자만 → 문구 바꾸면 재생성 + 이름 버전 올리기 R-43)
├─ bob-hero.webp             히어로 16:9 (PC 전체 화면 · 900 미만은 16:9 사진 위 + 글자 아래 · 영문 라벨 숨김)
├─ bob-s1 ~ s3.webp           서비스 카드 4:3
├─ bob-w1 ~ w9.webp           시공 사진 정사각 (w1~w6 상업 · w7~w9 주거)
├─ og-bob.jpg · favicon.png   og = 원본 로고 + 히어로 · 파비콘 = 「B」
├─ img/                       다올 제공 원본 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md  (로컬 정본 · 업로드 안 함, R-38)
```

## 섹션 순서
헤더 `.top.dark`(sticky · 로고 · PC 메뉴 4 · 견적 상담 / 900 미만 `.snav` · 헤더 버튼 숨김 `.top .head-cta` R-52)
→ 히어로 `.hero.dark`(사진 + 초록 그라데이션 · 라벨 · h1 · 한 줄 · 버튼 3)
→ `.trust` 믿을 점 4(면허 · 직영 · A/S · 무료 상담)
→ `#service` 3카드 → `#works`(흰) 9장 → `#projects`(초록) 가게 이름 14 → `#about` → `#contact`(초록 · 정보 · 버튼 · 지도)
→ 푸터(초록) + 900 미만 `.quick`(초록).
- 초록 영역은 모두 `.dark` → 포커스 링 금색(`.dark :focus-visible` · R-10 · R-54).

## 버튼 · 링크
- 전화 `tel:01089966681`(메인 · 인스타 원문): 헤더 · 히어로 · 문의 · 푸터 · 하단 바 / 문자 `sms:01089966681`: 히어로 · 문의 · 하단 바
- 인스타 `instagram.com/bob.interior/` · 블로그 `blog.naver.com/bobdesign_` · 네이버 지도 `map.naver.com/p/entry/place/1017594628` · 플레이스(푸터)

## 모션 (강제 재생)
- `.reveal`(setInterval · 화면 90% 선 · 바닥이면 전부) · 앵커 rAF 스크롤(R-25 · 헤더 + 10px). reduced-motion 분기 없음.

## 폰트 재생성
문구 바꾸면 빠진 글자 검사(LESSONS §26). Pretendard `fonts/Pretendard-1.3.9/public/variable/PretendardVariable.ttf` → `wght=300:700` → pyftsubset. Libre Bodoni `fonts/fonts-main/ofl/librebodoni/LibreBodoni[wght].ttf` → `wght=400:600`.
