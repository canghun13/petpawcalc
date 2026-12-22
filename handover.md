# PetPawCalc 인수인계 문서

최종 갱신: 2026-10-14 (세션 BB — 메인 페이지·푸터 개편 / 직전 BA — 신규 클러스터: 심장(호흡수 툴 + 개·고양이 심잡음) + 자궁축농증 / 직전 AZ — 구글이 색인에서 뺀 고양이 진료비 포스트 차별화 재작성 + 고양이 갑상선기능항진증 치료비 포스트 / 직전 AY — 체중표 kg 보강 + 심장사상충 치료 비용 포스트 / 직전 AX — 툴 FAQ에 남아 있던 명칭 나열 제거 + 심장사상충 검사 비용 포스트 / 직전 AW — 강아지 운동 포스트, AV 판단 검증됨 / 직전 AV — 애드센스 저가치 판정 대응 / 직전 AU — 클릭 0 페이지에 문구 점검 적용, 신규 0 / 직전 AT — 신규 클러스터: 분리불안 2개, 마지막 빈 도메인 종료 / 직전 AS — 문구 변형 2라운드, 신규 0 / 직전 AR — 신규 클러스터: 소화기 2개 / 직전 AQ — 신규 클러스터: 재발성 외이염 2개, 알레르기 클러스터 심화 / 직전 AP — 문구 변형 체계적 보강, 신규 0 / 직전 AO — 신규 클러스터: 유실동물 대응 2개 / 직전 AN — 신규 클러스터: 고양이 하부요로계 2개 / 직전 AM — Bing CTR 실험 결과 + 정확문구 보강, 신규 0 / 직전 AL — 신규 클러스터: 신생아 케어 2개 / 직전 AK — 신규 클러스터: 한랭 안전 2개 + IndexNow 신규 구축 / 직전 AJ — Bing 데이터 최초 반영, CTR 개선 + 보강, 신규 0 / 직전 AI — 신규 클러스터: 알레르기/가려움 도메인 툴 2개 / 직전 AH — 주간 작업: 신규 Cat Arthritis Screening Tool + 5개 클러스터 정확문구 보강 + 기존 FAQ 버그 3건 수정)
저장소: `canghun13/petpawcalc` (GitHub Pages, Jekyll)
운영 도메인: https://petpawcalc.com

이 문서는 새 대화에서 작업을 이어받을 때 이것만 읽으면 바로 작업 가능하도록 작성됨. 작업할 때마다 이 파일을 최신 상태로 갱신하고 push할 것.

---

## 0. 작업 방식 (중요 — 반드시 읽을 것)

- 사용자가 그날그날 **GitHub Personal Access Token**을 대화에 직접 붙여넣는다. 세션이 끝나면 토큰은 revoke됨 (일회성).
- 토큰 받으면 즉시 `git clone https://<TOKEN>@github.com/canghun13/petpawcalc.git`으로 저장소를 로컬에 받아서 작업.
- **zip 파일을 만들어서 사용자에게 전달하는 방식은 더 이상 쓰지 않는다.** 예전 세션들은 zip 방식이었지만, 지금은 git으로 직접 clone → 수정 → commit → push까지 전부 처리.
- commit/push는 **작업 완료 즉시 바로 실행**해도 됨 (매번 확인받을 필요 없음 — 사용자가 "다음부턴 바로 commit push까지 해도 된다"고 명시적으로 허용함).
- commit 메시지는 무엇을 왜 했는지 구체적으로 남길 것 (다음 세션이나 사용자가 나중에 git log만 보고도 이해할 수 있게).
- 모든 작업 완료 후 **이 handover.md 파일도 최신 상태로 갱신해서 같이 push**할 것. 이게 이제 세션 간 인수인계의 유일한 창구임 (예전처럼 새 채팅에 내용을 요약해서 넘기는 방식 아님).
- **빌드 확인은 legacy Pages Builds API(`/repos/canghun13/petpawcalc/pages/builds/latest`)가 아니라 Actions API(`/repos/canghun13/petpawcalc/actions/runs`)로 할 것.** 이 저장소는 GitHub Actions 기반으로 Pages를 배포하는데, legacy Builds API는 이 배포 방식을 제대로 추적하지 못해 최신 커밋이 아니라 예전 커밋을 계속 보여주는 경우가 있었다(세션 T 직후 실제로 겪음 — 몇 분을 기다려도 legacy API가 새 커밋을 안 잡아서 헤맸는데, Actions API로 확인하니 이미 배포가 성공해 있었음).
- 사용자는 "대시보드나 시각화 자료 만들지 말고 텍스트로만 얘기해"라고 요청한 바 있음 — GSC 데이터 분석 시 차트/HTML 아티팩트 만들지 말고 대화 내에서 텍스트로 정리.
- 사용자는 한국어로 대화하며 다혈질적인 어조를 자주 쓴다. 실수했을 때는 변명 없이 인정하고 바로 고칠 것. 안일하게 "기다리면 된다"는 식의 결론은 피하고, 데이터를 실제로 파고들어 액션 아이템을 찾아낼 것.

---

## 1. 사이트 개요

- **주제**: 반려동물(개·고양이) 전용 무료 계산기 + 정보성 블로그
- **스택**: Jekyll (GitHub Pages 빌드), `jekyll-sitemap` + `jekyll-seo-tag` 플러그인 사용 (sitemap.xml은 자동 생성, 저장소에 정적 파일로 존재하지 않음 — 신경 안 써도 됨)
- **수익 모델**: Google AdSense (심사 진행/통과 여부는 사용자가 별도로 관리, 이 문서 갱신 시점 기준 트래픽 자체가 워낙 적어 심사보다 트래픽 확보가 급선무)
- **디자인 톤**: 따뜻한 크림/오렌지 톤, `--font-display`(세리프 헤딩) + `--font-body`, 반려동물 오너 대상 친근한 톤

### 디렉토리 구조
```
_config.yml          # baseurl, permalink(/blog/:slug/), 플러그인, defaults(레이아웃 매핑 — posts/tools/checklists 경로별 지정)
_layouts/
  default.html        # 공통 뼈대, canonical 태그 포함
  post.html           # 블로그 포스트 레이아웃 — Article+FAQPage Schema, 테이블 CSS(table-wrapper), canonical 전부 여기 있음
  tool.html            # 계산기 툴 레이아웃
  checklist.html       # 체크리스트 레이아웃(세션 M 신규) — 체크박스 localStorage 저장/진행률바/프린트 공용 JS가 여기 있음(개별 체크리스트 파일엔 JS 없이 마크업만)
_includes/
  header.html, footer.html
_posts/               # 블로그 포스트 33개 (2026-MM-DD-slug.md 형식)
tools/                # 계산기 툴 22개 (개별 .html, front matter로 title/description/permalink 지정)
  index.html           # 툴 전체 목록 페이지 (검색 가능)
checklists/            # 체크리스트 3개(세션 M 신규) — tools/와 동일 패턴(front matter, permalink)
  index.html           # 체크리스트 목록 페이지
index.html             # 홈페이지 (툴 카드 전체 노출)
blog/index.html        # 블로그 목록 (Liquid로 site.posts 자동 순회, 신규 포스트 추가해도 별도 수정 불필요)
llms.txt               # LLM 크롤러용 사이트 요약 — 신규 콘텐츠 생성 시 반드시 동기화
css/style.css           # 전역 스타일시트 — table-wrapper, checklist-* 등 여러 레이아웃이 공유하는 CSS는 반드시 여기(스코프 없이) 넣을 것. _layouts/post.html처럼 특정 레이아웃 안에 스코프해서 넣으면 다른 레이아웃(tool.html 등)에서 안 먹는 버그가 남(세션 M에서 실제로 발생, 아래 참고)
CNAME                  # petpawcalc.com (정상 설정 확인됨)
```


---

## 2. 현재 콘텐츠 자산 (2026-07-15 기준)

### 블로그 포스트 33개
날짜순 전체 목록은 `_posts/` 참고. 최근 추가분:
- `puppy-kitten-vaccination-schedule`, `spay-neuter-cost-and-timing`, `dog-cat-dental-cleaning-cost` — 각 계산기의 짝 콘텐츠 (7/10)
- `pet-euthanasia-cost-and-what-to-expect` — **계산기 없이 순수 정보글로만 작성** (아래 3번 항목 참고, 의도적 선택)
- `cat-quality-of-life-assessment` — 세션 I. 사이트에서 유일하게 dog만 있고 cat이 없던 비대칭 항목을 발견해 제작. `dog-quality-of-life-assessment`와 완전히 동일한 HHHHHMM 스케일 구조지만, 고양이가 통증/질병을 숨기는 습성 때문에 그루밍 중단·점프 기피·litter box 회피 등 고양이 특화 신호로 새로 작성.
- `what-to-feed-pregnant-cat`, `how-to-reduce-vet-costs-for-cats`(세션 K), `how-to-tell-if-cat-is-pregnant`(세션 L) — dog 전용으로만 있던 포스트의 cat 짝을 채움(세션 I의 "dog/cat 페어링 빈 자리 점검" 방법론을 blog에도 적용). 이 세 페어링 빈 자리는 세션 L 기준 모두 해소됨.
- `kitten-weight-chart-by-breed-size`(세션 M, 7/17) — 사이트에서 두 번째로 노출 많고 순위도 가장 좋은(9.66위, 29노출) 최고 성과 포스트 `puppy-weight-chart-by-breed-size`의 cat 짝이 없었던 걸 발견해 신규 제작.
- `flea-tick-prevention-cost`(세션 M, 7/17) — **사이트에 전혀 없던 완전 신규 카테고리(구충제/기생충 예방 비용)**. 신규 계산기 `flea-tick-prevention-cost-calculator`의 짝 콘텐츠. 자세한 내용은 세션 M 6번 항목 참고.

### 구조 변경 (세션 M, 7/17): "Checklists" 신규 최상위 섹션
`Tools`/`Blog`에 이은 사이트의 **세 번째 콘텐츠 축**. `/checklists/` 경로, 전용 레이아웃(`_layouts/checklist.html`), nav에 탭 추가(`Tools | Checklists | Blog | About | Contact`). 인터랙티브 체크박스(localStorage로 진행상황 저장) + 인쇄/PDF 저장 기능. 자세한 배경과 콘텐츠 목록은 아래 "세션 M — 카테고리 확장" 항목 참고.

### 계산기 툴 22개 (tools/)
연령: dog-age, cat-age
체중: dog-weight, cat-weight, pet-weight(통합)
발정/임신: dog-heat-cycle, cat-heat-cycle, dog-pregnancy, cat-pregnancy
비용: annual-pet-cost, pet-insurance-cost-estimator, pet-food-calorie
건강/방문: dog-vet-visit-scheduler, cat-vet-visit-scheduler
삶의 질: dog-quality-of-life(Paw Score), cat-quality-of-life(Paw Score) — 세션 I 신규
백신: dog-vaccination-schedule-calculator, cat-vaccination-schedule-calculator
수술/케어 비용: spay-neuter-cost-calculator, dental-cleaning-cost-calculator, pet-grooming-cost-calculator
**구충/예방 비용**: flea-tick-prevention-cost-calculator — 세션 M 신규, 사이트 최초의 "구충제/기생충 예방" 카테고리

**tools/ 21개 전부 FAQ 본문 가시화 완료(세션 L 기준)** — dog/cat 페어링도 전부 완성 상태(비교/통합형 6개 제외 전부 페어 존재).

모든 신규 툴은 다음 공통 패턴을 따름:
- front matter: `layout: tool`, `title`, `description`, `permalink`
- `<script type="application/ld+json">` 2개: WebApplication Schema + FAQPage Schema
- PDF 저장 기능: `.print-area` 또는 `.result-box` + `doPrint()` JS 함수 + `@media print` CSS
- `.post-cta` div로 관련 툴/블로그 상호 링크
- `.disclaimer-box`, `.no-print`(교육 콘텐츠, 500단어 이상 권장)
- **FAQ는 스키마뿐 아니라 본문에도 `<h2>Frequently Asked Questions</h2>` + h3/p로 가시화할 것** (세션 H에서 발견된 사각지대, 세션 L 기준 기존 tool 전부 소급 적용 완료 + 신규 제작 시 처음부터 반영)

---

## 3. 지금까지의 작업 이력 (세션별 요약)

### 세션 A — PDF 다운로드 기능 (7/4)
`window.print()` + print CSS로 5개 계산기(annual-pet-cost, pet-insurance, dog/cat-vet-visit-scheduler, dog-quality-of-life)에 "Save as PDF" 버튼 추가. **여러 차례 시행착오**(빈 페이지, 페이지 중복, 마진 안 잡힘 등)를 거쳐 최종적으로 `@page`를 `@media print` 밖 최상위 룰로 두고, `body { margin: 20mm !important }`가 아니라 **프린트 다이얼로그 자체의 여백 설정("기본"으로)**이 핵심이었음. 이후 만든 모든 신규 툴은 처음부터 이 패턴 그대로 사용.

### 세션 B — SEO 근본 문제 진단 및 수정 (7/4~7/10 초반)
- **핵심 문제 발견**: `_layouts/post.html`에 **Article/FAQPage Schema가 아예 없었음** — 포스트 23개 전부 Schema 없이 배포된 상태. 레이아웃에 한 번 추가해서 전체 일괄 해결.
- **날짜 조작 신호**: 19개 포스트의 front matter `date`가 파일명 날짜와 불일치 (실제로는 5월에 쓴 글인데 6/27, 7/4로 찍혀 있었음) → Google이 이를 조작 신호로 인식해 크롤/색인을 거부했을 가능성 높음 → 전부 파일명 날짜로 통일.
- FAQ 없던 4개 포스트에 FAQ 신규 작성 + 나머지 19개는 기존 FAQ를 파싱해 `faqs:` front matter(Schema용)로 이식.
- 23개 포스트 전부 Related Articles 상호 링크 추가.
- **테이블 CSS 버그**: `border-collapse: collapse` + `border-radius` + `overflow:hidden` 조합이 3컬럼 이상 테이블에서 우측 잘림/가로 스크롤 불가 문제 발생 → `.table-wrapper` div로 JS가 자동 감싸고 `overflow-x: auto`로 해결 (`_layouts/post.html` 안에 있음).

### 세션 C — GSC 데이터 기반 보강 (7/10, 여러 라운드)
GSC Performance 데이터(쿼리별 노출/순위)를 반복적으로 받아서, 순위가 근접한(30~90위권) 쿼리들을 페이지 title/H1/FAQ에 정확히 매칭시키는 작업을 여러 라운드 진행:
- `dog-quality-of-life-calculator`: H1에 "Paw Score" 추가, 인트로에 "free" 추가 (쿼리 "paw score calculator free"가 "paw score calculator"보다 순위 좋았음)
- `how-to-tell-if-cat-is-overweight`: "is my cat fat", "kitten overweight" FAQ 추가
- `what-to-feed-pregnant-dog`: title에 "Diet" 추가 (14개 쿼리 변형 중 절반이 "diet" 포함했는데 title에 없었음)
- `how-much-should-senior-dog-eat`: "feed" 표현 FAQ 추가 (기존엔 "eat" 표현만 있었음)
- `pet-insurance-cost-estimator`, `pet-food-calorie-calculator`: "calculator" 단어, 구체적 수치 예시 FAQ 추가

**교훈**: 순위가 이미 근접한(page 1 근처) 쿼리에 대해, 페이지에 이미 있는 콘텐츠인데 **정확한 문구(exact phrase)가 안 박혀 있어서** 놓치는 경우가 반복적으로 나타남. 새 콘텐츠보다 기존 페이지의 문구 미세조정이 훨씬 빠르고 효과적.

### 세션 D — 고아 페이지(orphan page) 문제 (7/10)
신규 백신 계산기 2개를 만들 때 vet-scheduler로는 링크를 걸었지만 **반대 방향 링크가 없어서** 사이트 내부 링크망에서 고립돼 있던 걸 발견. index/tools-index/footer/llms.txt에는 있어도 콘텐츠 내부 링크가 없으면 Google이 중요도를 낮게 봄 → 이후 신규 툴 만들 때마다 **반드시 관련 허브 페이지(vet-scheduler, age-calculator, annual-cost)에서 역링크 추가**를 체크리스트에 포함.

### 세션 E — 신규 콘텐츠 확장 (7/10)
경쟁사 존재로 수요 검증 후 진행:
- 신규 툴 2개: Spay/Neuter Cost Calculator, Dental Cleaning Cost Calculator (둘 다 dog/cat 통합 단일 페이지, `pet-weight-calculator`의 species-selector 패턴 재사용)
- 짝 블로그 3개: 백신 가이드(기존 계산기의 빠진 짝), Spay/Neuter 가이드, Dental 가이드
- **Pet Euthanasia**: 검색 수요는 있었지만 감정적으로 민감한 주제라 **계산기 형태로 만들지 않기로 사용자와 논의 후 결정** — 계산기 폼 없이 담담한 톤의 순수 정보글로만 작성. 이 판단 기준은 앞으로도 유지: 죽음/상실과 직결된 주제는 "입력→버튼→숫자" UI가 부적절하다고 판단되면 계산기 대신 글로만 다룰 것.

### 세션 F — 2차 보강 (7/12)
GSC 7/12 데이터 확인 → 신규 콘텐츠 필요성 웹 검색으로 검증 → **"Dog Pregnancy Signs" 클러스터(13개 쿼리 변형)는 이미 강자들(Pets4Homes, Daily Paws, PetPace)이 있는 레드오션이라 새 글 대신 기존 `how-to-tell-if-dog-is-pregnant` 포스트 보강으로 처리** (자기잠식 방지). `dog-weight-calculator`도 adult 체중 체크 기능은 이미 있었는데 FAQ가 puppy 위주였던 걸 보강.

### 세션 G — Pet Grooming Cost Calculator 신규 (7/12, 오후)
GSC 쿼리에는 아직 안 잡히지만(=진짜 블라인드 스팟), 웹 검색으로 grooming cost calculator 경쟁사(calculatorsfordogs.com, usecalcpro.com, calculatorian.com, tooliro.com, agentcalc.com) 다수 확인 → 수요 검증됨. 기존 19개 툴 grep 검색으로 중복 없음 확인 후 신규 제작.
- `pet-grooming-cost-calculator.html`: dog/cat 통합, 사이즈(dog만)+coat type+grooming frequency 입력 → 연간 비용 추정 (전문 그루밍 + 홈케어 용품 비용 분리 표시)
- `annual-pet-cost-calculator`, `dog-vet-visit-scheduler`에서 역링크 추가 (고아 페이지 방지 원칙 계속 적용)
- 공통 파일 4종(index, tools/index, footer, llms.txt) 동기화, 오래된 "New" 배지(spay-neuter, dental) 정리하고 이번 신규분으로 이동

### 세션 H — GSC/GA 구조적 문제 발견 + Tool 페이지 FAQ 가시화 (7/14, 주간 작업)

**GA 데이터(6/16~7/13)**: 활성 사용자 72명, 신규 71명. 유입은 여전히 (direct)/pitchwall.co/Findly.tools 등 런칭 디렉토리 위주고 organic(google+bing)은 4명뿐 — 검색 유입 자체가 아직 미미한 단계.

**GSC Performance(5/13~7/14) 핵심 발견**:
1. **구조적 문제 발견 — tools/ 20개 전부 "FAQ가 schema에만 있고 본문에 안 보임"**: `_layouts/post.html`은 `faqs:` front matter를 스키마로만 렌더링하는데, 블로그 포스트는 마크다운 본문에 FAQ를 **수동으로 별도 작성**해서 가시적 텍스트가 있었던 반면(세션 B 확인), tools/ 파일들은 FAQPage 스키마만 JSON-LD에 박아넣고 본문엔 그 질문/답이 텍스트로 노출된 적이 없었음. 이번 세션 전까지 아무도 몰랐던 사각지대. Google 입장에서 스키마에만 있고 화면에 없는 FAQ는 신뢰도가 낮고(가이드라인상 FAQ 리치결과는 보이는 콘텐츠 기준), 무엇보다 "정확한 쿼리 문구가 텍스트에 박혀야 한다"는 세션 C의 핵심 교훈이 tools 20개에는 전혀 적용이 안 되고 있었던 셈.
   - 이번 세션에서 노출 상위 6개 tool에 **가시적 FAQ 섹션(`<h2>Frequently Asked Questions</h2>` + h3/p 페어)을 신규 추가**: `pet-weight-calculator`, `cat-weight-calculator`, `pet-food-calorie-calculator`, `pet-insurance-cost-estimator`, `dog-weight-calculator`, `dog-quality-of-life-calculator`. 기존 스키마 질문을 그대로 본문에 노출시킨 것이라 콘텐츠 리스크 없음(신규 주장 없음, 검증만 하면 됨).
   - **나머지 14개 tool 페이지(dog/cat-age, heat-cycle, pregnancy, vet-scheduler, vaccination, annual-cost, spay-neuter, dental, grooming 등)는 아직 미적용 — 다음 세션 우선순위**. 노출 낮은 순으로 미뤄도 되지만, 이 패턴 자체가 재현 가능한 작업이라 다음 세션에 나머지도 일괄 적용 권장.
2. **cat-weight-calculator FAQ 신규 1개 추가 — "feline bmi calculator" 쿼리(3 노출) 대응**: 웹 검색으로 확인한 결과 실제로 "FBMI(Feline Body Mass Index)" 공식이 존재함(Butterwick 2000 논문 기반, 갈비뼈 둘레/뒷다리 길이로 계산) — 처음엔 "고양이는 BMI가 없다"고 잘못 쓸 뻔했다가 검색으로 사실관계 정정함. 다만 이 쿼리는 omnicalculator.com, cats.com, embrace 펫보험, catcalculator.com 등 고권위 경쟁사가 이미 다수 장악한 데다 검색량 자체가 극히 낮아(3 노출) 전용 계산기 신설은 보류 — 기존 cat-weight-calculator에 정확한 사실 기반 FAQ만 추가해 대응.
3. **pet-insurance-cost-estimator**: "pet insurance calculator"(4 노출)·"pet insurance estimate"(4 노출) 등 정확 문구가 스키마 질문명에 없었음 → 스키마+본문 질문 문구를 "Is there a free pet insurance calculator?"로 통일.
4. **큰 표본 크기의 CTR 이상 신호 1건 발견, 원인 미확정**: `what-to-feed-pregnant-dog` 포스트가 101 노출·27위인데 클릭 0건(이 정도 노출/순위면 통계적으로 눈에 띄는 이상치). 쿼리 목록 중 "pregnant dog symptoms"(1노출, 27위)가 이 페이지 평균 순위와 정확히 일치하는데, 이 포스트는 "먹이는 법(feed)" 주제이고 "증상(symptoms)"은 별도 포스트(`how-to-tell-if-dog-is-pregnant`, 54노출·77위)가 담당 — **두 페이지 간 자기잠식(cannibalization) 가능성 의심되지만, 이번 GSC 내보내기는 페이지×쿼리 교차표가 아니라서 확정 불가**. 다음 세션에서 GSC 웹 UI로 이 두 URL을 직접 필터링해서 교차 확인 필요 — 확정되면 what-to-feed 포스트에서 증상 언급을 최소화하고 대신 how-to-tell-if 포스트로 명확히 연결하는 정리가 필요할 수 있음.
5. **신규 콘텐츠는 만들지 않기로 결정**: GSC 쿼리를 전수 분류한 결과 대부분 기존 27개 포스트+20개 tool로 이미 커버되고 있었고(위 1~3번은 보강), 나머지 미매칭 쿼리는 대부분 (a) 비영어권 쿼리, (b) "pet alliance calculator"/"fido score calculator"/"journeys home quality-of-life calculator" 같은 **경쟁사 브랜드명 검색**(대응 불가), (c) 노출 1~2회의 통계적 노이즈였음. 진짜 새로운 수요 클러스터는 발견되지 않음 — 이번 주는 순수 보강 위주.
6. **Coverage 리포트**: "발견됨-미색인" 38개, 그대로 — 세션 F 때와 동일한 숫자. 여러 세션째 변화 없어 Coverage 리포트 갱신 지연이 의심되는 세션 F 가설이 유지됨. Performance 리포트의 차트(일별 노출) 기준으로는 7/8~7/11에 노출이 23→39→61→80으로 뚜렷하게 증가 중 — 실제로는 색인/트래픽이 진행되고 있는 것으로 보임.

### 세션 I — "신규 할 만한 거 진짜 없냐"는 재확인 요청에 따른 재조사 (7/14, 같은 날 후속 세션)

세션 H에서 "신규 콘텐츠 없음"으로 결론 냈던 걸 사용자가 재검증 요청 → 다시 파고든 결과 **사이트 자체의 구조적 비대칭을 발견**:

- **모든 카테고리(연령/체중/발정/임신/백신/비용/vet-visit)는 dog·cat 페어로 존재하는데, Quality of Life(Paw Score)만 dog 전용이고 cat 버전이 없었음.** 세션 H에서는 GSC 쿼리 매칭에만 집중하느라 "사이트 자체 구조의 빈 자리"를 놓쳤던 것 — 신규 콘텐츠 판단 기준에 "GSC 쿼리 매칭"뿐 아니라 "우리 사이트 자체의 페어링 패턴 대비 빠진 게 있는지"도 포함해야 한다는 교훈.
- 웹 검색으로 확인: HHHHHMM Scale(Villalobos)은 원래 dog/cat 공용으로 개발된 스케일이고, 실제로 Omnicalculator·Catster·VCA·Ask My Cats 등에서 "cat quality of life calculator"가 이미 존재함 — 즉 수요와 선례가 명확히 있고, 경쟁 강도도 (Omnicalculator 정도를 빼면) 소규모 사이트들 위주라 아주 심한 레드오션은 아님.
- **신규 제작**: `tools/cat-quality-of-life-calculator.html` + `_posts/2026-07-14-cat-quality-of-life-assessment.md`. `dog-quality-of-life-calculator.html`/`dog-quality-of-life-assessment.md`와 완전히 동일한 구조(HHHHHMM 7개 카테고리, 스코어링 로직, PDF 저장)를 재사용하되, 힌트/본문 텍스트는 고양이 특화로 전부 새로 씀 — 특히 Hygiene 카테고리는 dog는 "청결 유지/욕창"이 핵심인데 cat은 "그루밍을 스스로 하는지 여부"가 핵심이라 완전히 다르게 작성(그루밍 중단이 고양이 쇠약의 초기 신호로 가장 유용), Mobility는 "산책"이 아니라 "점프·litter box 접근"으로, Happiness는 "숨는 행동"이 핵심 신호로.
- **역링크(고아 페이지 방지) 4곳에 추가**: `dog-quality-of-life-calculator.html`(post-cta로 cat 버전 링크), `dog-quality-of-life-assessment.md`(Related Articles), `pet-euthanasia-cost-and-what-to-expect.md`(Related Articles), `how-much-should-senior-cat-eat.md`(Related Articles, dog 버전의 senior-dog-eat 포스트가 이미 dog QoL 링크 갖고 있던 것과 대칭 맞춤).
- **공통 파일 4종 동기화 확인**: `index.html`·`tools/index.html`에 cat QoL 카드 추가 + New 배지를 이 카드로 이동(기존 dog-vaccination/cat-vaccination/pet-grooming의 오래된 New 배지 제거). `llms.txt`에 툴/블로그 항목 각 1개씩 추가. **`footer.html`은 원래 20개 툴 중 13개만 싣는 큐레이션된 목록이고 dog-quality-of-life도 애초에 없었어서, 대칭성 유지 차원에서 footer는 그대로 둠**(의도적 결정, 빠뜨린 게 아님). sitemap.xml은 `jekyll-sitemap` 플러그인이 자동 생성하는 정적 파일이 아니므로 손댈 필요 없음(세션 A 이전부터 확인된 사항).
- **세션 H 이전 작업(tool FAQ 가시화)과의 연계**: 신규 cat 계산기는 처음부터 본문에 가시적 FAQ 섹션을 포함해서 제작 — 세션 H에서 발견한 "tools/는 스키마만 있고 본문에 안 보임" 문제를 신규 제작 시점부터 반복하지 않도록 반영함.

**교훈**: "신규 콘텐츠 없음" 결론은 GSC 쿼리 매칭 관점에서만 봤을 때 맞았을 뿐, **사이트 자체 콘텐츠 구조를 페어/패턴 단위로 다시 훑어보는 별도의 체크가 필요**하다는 게 이번 세션의 핵심 교훈. 다음에 신규 콘텐츠 유무를 판단할 때는 (1) GSC 쿼리 미커버 클러스터 확인 + (2) **사이트 자체의 dog/cat 페어링 등 구조적 패턴에 빠진 게 없는지 확인**, 이 두 가지를 모두 체크할 것.

### 세션 J — Coverage "크롤링됨/발견됨-미색인" 정밀 분석 + 미색인 tool 7개 FAQ 가시화 (7/15)

사용자 요청: 새 GSC Performance/Coverage 내보내기(7/15) 확인 후, 특히 **"크롤링됨-현재 색인이 생성되지 않음"과 "발견됨-현재 색인이 생성되지 않음"** 두 카테고리를 꼼꼼히 분석. 신규 콘텐츠는 중복 체크 + 경쟁강도 웹 검색 후 판단. 대시보드/시각화 없이 텍스트로만 보고.

**1. Coverage 수치 자체는 개선 중 — "그대로 38개"였던 세션 F/H 때와 다름**
- 이번 Coverage 내보내기: 크롤링됨-미색인 6개, 발견됨-미색인 15개 (합계 21개) + 적절한 표준 태그 대체 페이지 1개(무해, 정상적인 canonical 처리) + 리디렉션 포함 3개(사용자 지시로 계속 무시).
- 세션 F(7/12)·세션 H(7/14) 때는 "발견됨-미색인 38개"로 2세션 연속 동일했는데, 이번엔 **21개로 감소** — 실제로 색인이 진행되고 있다는 명확한 신호. "기다리면 된다"가 아니라 데이터로 확인된 진전.

**2. Coverage 리포트는 URL 목록을 안 주기 때문에, Performance 페이지 목록과 대조해서 "미색인 추정 URL"을 직접 역산함**
- 방법: 사이트 전체 URL(tools 21개+tools 인덱스, 포스트 28개, 홈/about/contact/privacy/disclaimer/blog 인덱스/tools 인덱스 = 총 56개) vs Performance `페이지.csv`에 노출이 잡힌 33개 URL을 diff.
- **주의**: 포스트 URL을 파일명에서 바로 유추하면 안 됨 — 일부 포스트는 front matter `slug:`가 파일명과 다름(예: `true-cost-cat-vs-dog.md`의 실제 slug는 `true-cost-cat-vs-dog-year-by-year`). 반드시 `grep "^slug:"`로 실제 slug를 확인해서 URL을 만들 것. 이걸 놓치면 오탐이 남(이번 세션에서 실제로 한 번 오탐 냈다가 재검증해서 바로잡음).
- 결과: 23개 URL이 Performance에 노출 0 (Coverage의 21개 미색인과 거의 일치, 소폭 오차는 GSC 집계 시점 차이로 추정) — tools 7개 + blog posts 16개.

**3. 이 과정에서 진짜 버그 하나 발견 및 수정: 깨진 내부 링크**
- `_posts/2026-06-18-how-much-does-a-cat-vet-visit-cost.md`가 `/blog/true-cost-cat-vs-dog/`로 링크 걸었는데, 실제 해당 포스트의 slug는 `true-cost-cat-vs-dog-year-by-year`라서 **404 링크**였음. `/blog/true-cost-cat-vs-dog-year-by-year/`로 수정.
- 전체 저장소(_posts, tools, index, footer, llms.txt 등)에서 슬러그/파일명 불일치로 인한 깨진 링크를 파이썬으로 전수 스캔 — 이 1건 외에는 없음을 확인.

**4. 미색인 tool 7개 — 원인 분석 및 FAQ 가시화 작업**
- 미색인 tool: `annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `cat-vet-visit-scheduler`, `dog-heat-cycle-calculator`, `dog-pregnancy-calculator`, `pet-grooming-cost-calculator`, `spay-neuter-cost-calculator` — 전부 세션 H에서 발견한 "FAQ가 스키마에만 있고 본문에 안 보이는" 문제가 있었음(그리고 이 7개는 세션 H/I가 미처리로 남긴 14개 중 일부).
- **단, FAQ 비가시성이 미색인의 유일한 원인은 아님** — 같은 문제를 가진 tool 7개(`cat-age`, `cat-heat-cycle`, `cat-vaccination-schedule`, `dental-cleaning-cost`, `dog-age`, `dog-vaccination-schedule`, `dog-vet-visit-scheduler`)는 FAQ 미가시 상태에서도 이미 색인됨. 상관관계는 있지만 인과관계 단정은 보류.
- **`dog-pregnancy-calculator`/`cat-pregnancy-calculator`가 특히 우선순위 높음**: "dog pregnancy diagnosis/confirmation/check/signs" 등 관련 쿼리 노출을 합치면 20회 이상 되는데, 정작 계산기 자체는 미색인. 이미 인기 포스트(`how-to-tell-if-dog-is-pregnant`, 80노출)에서 역링크도 걸려있어 내부링크 문제는 아님 — 순수하게 페이지 자체의 콘텐츠 품질/신선도 신호 문제로 판단, FAQ 가시화로 대응.
- `annual-pet-cost-calculator`는 site: 검색으로 실제 미색인 확인, 경쟁 강도 웹서치 결과 calcuja.com/pawcalculator.com/petcalc.com/petcost-calculator.com/petcostestimator.com 등 콘텐츠량이 훨씬 많은 경쟁자가 다수 — 레드오션. 신규 페이지보다 기존 페이지 보강이 맞는 판단.
- **작업**: 위 7개 tool 전부에 기존 FAQPage 스키마 질문/답변을 그대로 본문에 `<h2>Frequently Asked Questions</h2>` + h3/p 페어로 노출 (세션 H 패턴 그대로 재사용, 신규 주장 없음). 스키마 질문 리스트와 본문 h3 리스트를 코드로 1:1 대조해서 전부 일치 확인. div 개수도 파일별로 open/close 매칭 확인.
- 이제 21개 tool 중 FAQ 가시화 완료 = 7(세션 H) + 1(세션 I, cat-quality-of-life는 신규 제작 시 처음부터 포함) + 7(세션 J) = **15개 완료, 6개 남음**(`cat-age`, `cat-heat-cycle`, `cat-vaccination-schedule`, `dental-cleaning-cost`, `dog-age`, `dog-vaccination-schedule`, `dog-vet-visit-scheduler` — 정확히는 7개, 위 문단과 동일 리스트). 이 6~7개는 이미 색인된 페이지들이라 우선순위는 낮지만, 다음 세션에서 마저 처리 권장(패턴 재현이라 빠르게 끝남).

**5. 미색인 blog 포스트 16개 — 대부분 "오래된 페이지가 아직 재크롤 안 된 것"으로 판단, 신규 보강 없이 관찰**
- 16개 전부 세션 B(7/4~7/10)의 날짜조작 수정 **이전에 작성된 포스트**(5/1~6/18 사이, `cat-quality-of-life-assessment` 7/14 제외 — 이건 너무 최근이라 미색인이 당연함). 반면 6/22 이후 작성된 포스트 7개는 전부(100%) 색인됨.
- 이 패턴은 세션 B에서 고친 "front matter 날짜가 파일명과 불일치"(조작 신호로 Google이 인식했을 가능성) 문제가, **레이아웃 차원에서 스키마를 넣어도 이미 한 번 안 좋게 평가받은 개별 URL은 Google이 알아서 재크롤하기 전까지 그대로 남는다**는 가설을 강하게 뒷받침함. Coverage 미색인 수가 38→21로 줄어든 것도 이 가설과 일치(Google이 순차적으로 재평가 중).
- 이 16개는 다음 특징 확인: 전부 관련 계산기/타 포스트로부터 정상적인 역링크 있음(고아 페이지 아님), FAQ도 포스트 레이아웃 특성상 이미 본문에 가시적으로 있음(세션 B에서 전체 적용됨) — 즉 **온페이지 요인으로 설명되는 문제가 아니라 크롤 스케줄/신뢰도 누적 문제**로 판단, 이번 세션엔 콘텐츠 수정 안 함.
- 다음 세션에서도 여전히 미색인이면(특히 `dog-age-human-years`처럼 5/1 작성 후 2.5개월째 미색인인 최고령 케이스), 그때는 GSC UI에서 "색인 생성 요청"을 사용자가 직접 눌러보는 것을 고려. 이건 에이전트가 GSC API 접근 권한이 없어 직접 할 수 없음 — 사용자에게 요청 필요.

**6. GSC 쿼리 데이터(191개 전체 확인) — 신규 콘텐츠 클러스터 없음, 세션 H/I 결론과 동일**
- 노출 3회 이상 쿼리는 전부 기존 27개 포스트+21개 tool로 커버됨. 4회 미만 쿼리는 비영어권/경쟁사 브랜드명/노이즈로 세션 H와 동일하게 분류.
- **AdSense 수익화 관점 우선순위 판단**: 신규 콘텐츠보다 (a) 미색인 페이지 색인 유도(FAQ 가시화 등 온페이지 신호 강화)와 (b) 이미 노출 있는 페이지 순위 개선이 압도적으로 ROI가 높음 — 트래픽 자체가 아직 거의 없는 단계라 신규 페이지를 늘려봐야 같은 문제(미색인)가 반복될 뿐. 이 판단은 세션 H부터 계속 유지 중.

**다음 세션 우선순위**:
1. 나머지 tool 7개(`cat-age`, `cat-heat-cycle`, `cat-vaccination-schedule`, `dental-cleaning-cost`, `dog-age`, `dog-vaccination-schedule`, `dog-vet-visit-scheduler`) FAQ 가시화 마무리 — 이미 색인된 페이지라 급하진 않지만 패턴 통일 차원에서 정리.
2. Coverage "발견됨/크롤링됨-미색인" 21개 → 다음 데이터에서 숫자가 계속 줄어드는지 확인(38→21 추세가 이어지는지). 안 줄어들면 개별 URL 재크롤 요청을 사용자에게 권유.
3. `dog-pregnancy-calculator`/`cat-pregnancy-calculator`가 다음 데이터에서 색인되는지 우선 확인(수요가 명확한 페이지라 색인만 되면 바로 노출 기대).
4. 세션 H의 미해결 이슈(`what-to-feed-pregnant-dog` vs `how-to-tell-if-dog-is-pregnant` 자기잠식 의심)는 이번에도 GSC UI 교차확인 없이는 미확정 — 여전히 열린 항목.

### 세션 K — "확장을 안 하고 있다"는 사용자 피드백에 따른 신규 콘텐츠 재추진 (7/15, 세션 J 직후 후속)

세션 J까지는 보강 위주였고, 사용자가 "주간 작업 때도 확장을 안 한 것 같다, 조금씩이라도 확장은 해야 한다"고 명확히 피드백함. 이에 따라 신규 콘텐츠 후보를 체계적으로 웹 검색하며 경쟁강도를 확인:

**레드오션으로 판단해 보류한 후보들** (전부 웹 검색으로 경쟁사 확인 후 기각):
- **Dog Exercise Calculator**: SpotOn, Sniffspot, PetMade, calculatorsfordogs.com, worldanimalfoundation, dogscalculators.com, vivaessencepet, petdrifts 등 8개 이상의 기존 사이트가 이미 장악 — 일부는 브랜드 인지도 높은 업체(SpotOn, Sniffspot). 레드오션.
- **Pet Boarding Cost Calculator**: CalcBee, AgentCalc, FurCalc, dogvetexpert, petcostestimator, Yelp, formts.com 등 다수 — 마찬가지로 레드오션.
- **Pet Food Toxicity Checker**: ToxiPets(앱), Safe Pet Treats(앱), dietpaw.com, dogscalculators.com의 "Dog Toxicity Calculator"(구체적 mg/kg 독성 임계값 제공) 등 이미 다수 존재. 게다가 이 유형(용량/독성 임계값 계산)은 **의료 안전 정보라 정확도·법적 리스크가 높아 이 사이트가 직접 만들 카테고리가 아니라고 판단** — 보류.
- **Cat Age(년→인간나이) 블로그 글**: Daily Paws, litter-robot, catcalculator.com, holistapet, miniwebtool, PetMorph 등 매우 포화된 데다, 이미 사이트에 `cat-age-calculator` 툴이 있어 블로그로 또 만들면 자기잠식 우려 — 기각.

**실제로 진행한 것 — GSC 쿼리가 아니라 "사이트 자체 dog/cat 페어링 빈 자리"를 다시 훑어서 발견한 진짜 기회**:
사이트의 기존 27개 포스트를 dog/cat 페어 단위로 재점검한 결과, dog 전용으로만 있고 cat 짝이 없는 포스트 2개를 발견 (세션 I가 Quality of Life에서 썼던 방법론을 blog 포스트에도 적용):
1. `what-to-feed-pregnant-dog`(101 노출, 사이트에서 두 번째로 노출 많은 페이지) — **cat 버전이 없었음**
2. `how-to-reduce-vet-costs-for-dogs` — **cat 버전이 없었음**

이 두 주제는 웹 검색으로 경쟁강도 확인한 결과 Hill's/VCA/Purina/Cats.com 같은 대형 사이트가 있긴 하지만, **dog 버전이 이미 같은 수준의 경쟁(Hill's/VCA/Purina 개 버전) 속에서도 101 노출을 기록하며 정상적으로 작동 중**이라 사이트의 콘텐츠 포맷(계산기 연계 + FAQ 스키마)이 이 정도 경쟁권에서는 통한다는 근거가 있음. "vet cost 절감" 주제는 오히려 개별 소규모 블로그(catsluvus.com 등) 위주라 경쟁이 상대적으로 낮음.

**신규 작성**:
- `_posts/2026-07-15-what-to-feed-pregnant-cat.md` — `what-to-feed-pregnant-dog` 구조를 그대로 따르되(주차별 급여표, FAQ 6개, 표 2개), 고양이 고유 사실을 웹 검색으로 확인 후 반영: **타우린**(개는 자체 합성 가능하지만 고양이는 불가 — 이게 "개밥을 고양이에게 주면 안 되는" 핵심 이유), **생선 날것 금지**(티아미나아제 효소가 비타민 B1 파괴), 이유기 급여 감량 프로토콜(VCA 기준 1일차 금식→2일차 25%→4~5일에 걸쳐 정상화, 고양이 특유의 유선염 방지 목적).
- `_posts/2026-07-15-how-to-reduce-vet-costs-for-cats.md` — `how-to-reduce-vet-costs-for-dogs` 구조를 따르되, 고양이 특유의 보험료(개 평균 $55~62/월 vs 고양이 $28~32/월, 나이 들수록 개보다 가파르게 오름 — 웹 검색으로 NerdWallet/Pawlicy/Cats.com 등에서 수치 확인), 고양이가 아픈 걸 잘 숨기는 습성 때문에 정기 혈액검사가 특히 중요하다는 점, 고비용 품종(Maine Coon/Ragdoll/Persian/Scottish Fold 등 유전 질환), TNR 프로그램 등 고양이 고유 내용으로 채움.
- 둘 다 세션 H/J 패턴 그대로 FAQ를 front matter(스키마용)와 본문(가시성용) 양쪽에 동일하게 작성, 1:1 매칭 코드로 검증 완료(6/6, 4/4 일치).

**역링크(고아 페이지 방지) 추가**:
- `what-to-feed-pregnant-cat` → `tools/cat-pregnancy-calculator.html`(신규 post-cta), `how-long-are-cats-pregnant.md`·`signs-of-cat-labor.md`(Related Articles), `what-to-feed-pregnant-dog.md`(Related Articles, 종간 교차링크)
- `how-to-reduce-vet-costs-for-cats` → `tools/cat-vet-visit-scheduler.html`(신규 post-cta), `how-much-does-a-cat-vet-visit-cost.md`·`how-often-vet-visits-cat.md`(Related Articles), `how-to-reduce-vet-costs-for-dogs.md`(Related Articles, 종간 교차링크)

**공통 파일 동기화**: `llms.txt`에 두 항목 추가(각각 관련 주제 근처에 배치). `index.html`/`tools/index.html`은 blog 포스트를 안 실으므로 수정 불필요(기존 패턴과 동일). `blog/index.html`은 Liquid 자동 순회라 손댈 필요 없음.

**QA**: 두 신규 파일 + 수정된 6개 파일 전체 대상으로 — div open/close 매칭(수정된 tool 2개), YAML front matter 파싱 검증(전체 28→30개 포스트 전수), slug 중복 검사(전수, 중복 없음), 전체 저장소 링크 재스캔(신규 포스트 포함, 깨진 링크 없음), FAQ front matter-본문 1:1 매칭(6/6, 4/4) 전부 통과.

**교훈**: "레드오션이라 신규 안 함"이라는 결론에 사용자가 동의하지 않을 수 있다는 걸 이번에 배움. 순수 계산기(calculator) 카테고리는 이 틈새 자체가 이미 많이 포화됐지만, **블로그 포스트(정보성 글)는 계산기보다 진입장벽이 낮고, 사이트 자체 구조의 dog/cat 페어링 빈 자리를 찾는 방법론(세션 I에서 시작)이 계산기뿐 아니라 블로그에도 그대로 적용 가능**하다는 게 이번 세션의 핵심 발견. 앞으로 "신규 콘텐츠 검토"를 할 때는 계산기 레드오션 여부만 보지 말고, **블로그 포스트 dog/cat 페어링 빈 자리도 항상 같이 훑을 것** (`grep "^slug:" _posts/*.md`로 전체 슬러그 뽑아서 dog/cat 대응 쌍이 있는지 눈으로 대조).

**다음 세션에서 확인할 것 추가**:
- 신규 작성한 `what-to-feed-pregnant-cat`, `how-to-reduce-vet-costs-for-cats`의 첫 GSC 노출 확인 (다음 zip에서 색인/노출 여부 체크)
- 블로그 dog/cat 페어링을 이번에 2건 더 채웠지만, 전수 재점검은 아직 안 함 — 다음 세션에서 `_posts/*.md` slug 전체를 다시 한 번 dog/cat 페어로 교차 대조해서 놓친 게 더 있는지 확인 권장

---

## 4. GSC 색인 현황 (7/15 기준)

- **심각한 문제**: "발견됨-미색인" 15개, "크롤링됨-미색인" 6개(합계 21개), "적절한 표준 태그가 포함된 대체 페이지" 1개(무해, 정상 canonical), "리디렉션 포함 페이지" 3개(→ **사용자 지시로 계속 무시**).
- **세션 F(7/12)·세션 H(7/14) 때 "발견됨-미색인 38개"로 2세션 연속 정체돼 있던 것이 이번엔 21개로 감소** — Coverage 리포트가 실제로 갱신되고 있고, 색인이 진행 중이라는 확실한 근거. "기다리면 된다"가 아니라 숫자로 확인됨(세션 J).
- **Coverage는 URL 목록을 안 주므로, 사이트 전체 URL(56개) vs Performance `페이지.csv`에 노출이 잡힌 URL(33개)을 diff해서 미색인 추정 23개 URL을 역산함** (tool 7개 + blog 16개). Coverage의 21개와 근접 — 방법은 세션 J 항목 참고, **주의: 포스트 URL은 파일명이 아니라 front matter `slug:`로 만들 것** (하나 불일치 사례 있었음, 세션 J에서 발견 후 수정).
- Performance 리포트 기준 일별 노출은 7/8(41) → 7/9(39) → 7/10(61) → 7/11(80)로 최근 뚜렷하게 증가 추세. 실제로 색인/트래픽이 진행되고 있다는 신호.
- 사이트 전체가 아직 authority가 낮은 신생 사이트라 대부분의 쿼리가 30~90위권. 여전히 클릭이 거의 없음(2개월 누적 실질 클릭 1~2건 수준) — **수익화(AdSense) 관점에서 지금 단계의 최우선 순위는 신규 콘텐츠가 아니라 "이미 노출은 있는 페이지의 순위/CTR 개선"** (세션 H에서 이 판단으로 tool 페이지 FAQ 가시화 작업 진행).
- **"petcalculators.xyz", 헝가리어/네덜란드어 등 비영어권 쿼리, "pet alliance calculator"/"fido score calculator" 등 경쟁사 브랜드 검색은 의도적으로 무시** — 온페이지로 해결 안 되는 authority/언어/브랜드 문제.

### 순위 근접 페이지 (다음 라운드에서 우선 재확인할 것)
- `dog-quality-of-life-assessment` (포스트): 4.33위, 노출 3개뿐 — 표본이 작아 CTR 판단 보류, 노출 늘어나면 재확인
- `how-often-vet-visits-dog-cost-by-age`: 5.8위, 노출 10개, 클릭 0 — 표본 작지만 최상위권에서 클릭 0은 계속 지켜볼 것
- `how-much-should-senior-dog-eat`: 14.1위, 노출 149개(전체 최다), **클릭 2건 — 사이트에서 유일하게 클릭이 나오는 페이지**. CTR 1.34%는 순위 대비 정상 범위, 추가 여지는 크지 않음
- `what-to-feed-pregnant-dog`: 27위, 노출 101개(두 번째로 많음), **클릭 0건 — 표본 크기 대비 이상 신호**. 원인 후보: `how-to-tell-if-dog-is-pregnant`와의 자기잠식 의심(세션 H 4번 참고, 미확정)
- `dog-age-calculator`, `cat-age-calculator`, `dog-vaccination-schedule-calculator`: 11~15위권 — 안정적, 계속 지켜볼 것
- `dog-weight-calculator`: 66.65위, 노출 31개 — 세션 F에서 adult 체중 FAQ 보강, 세션 H에서 FAQ 가시화 추가 — 다음 데이터에서 순위 변화 확인
- `cat-weight-calculator`: 49.69위, 노출 16개 — 세션 H에서 FAQ 가시화 + BMI 문항 추가, 다음 데이터에서 확인
- `pet-weight-calculator`: 34.75위, 노출 12개 — 이미 준수한 순위, 세션 H에서 FAQ 가시화 추가

---

## 5. 앞으로 작업할 때 체크리스트

### 신규 콘텐츠(툴/블로그) 만들 때
1. **기존 파일과 중복 체크 먼저** — `_posts/`, `tools/` 목록 grep해서 겹치는 주제 없는지 확인
2. 웹 검색으로 키워드 경쟁 강도 확인 — 이미 강자 있는 레드오션이면 신규 글보다 기존 페이지 보강을 우선 고려
2-1. **GSC 쿼리 매칭만으로 "신규 콘텐츠 없음"이라고 결론 내지 말 것 — 사이트 자체의 dog/cat 페어링 등 구조적 패턴에 빠진 게 없는지도 별도로 확인할 것** (세션 I에서 Quality of Life가 dog만 있고 cat이 없던 걸 뒤늦게 발견한 사례 참고). `ls tools/ | grep -i cat`, `ls tools/ | grep -i dog` 등으로 카테고리별 페어 여부를 주기적으로 점검.
3. 감정적으로 민감한 주제(안락사 등)는 계산기 형태가 적절한지 먼저 판단, 애매하면 사용자에게 먼저 물어볼 것
4. 신규 파일 만들면:
   - front matter 패턴 기존 파일 그대로 따르기 (title/description/permalink 또는 slug/category/date/read_time/faqs)
   - Schema(WebApplication+FAQPage 또는 Article+FAQPage) 반드시 포함, JSON 유효성 `python3 -c "json.loads(...)"`로 검증
   - `.post-cta`로 관련 페이지 최소 1~2개 상호 링크
   - **반드시 역방향 링크도 추가할 것** (고아 페이지 방지 — 세션 D 참고)
5. 공통 파일 4종 동기화: `index.html`, `tools/index.html`, `_includes/footer.html`, `llms.txt`
   - `blog/index.html`은 Liquid 자동 순회라 신규 포스트 추가 시 손댈 필요 없음
   - "New" 배지는 최근 것만 유지, 오래된 건 정리 (배지 남발 방지)

### 보강 작업할 때
1. GSC Performance 데이터에서 순위 30~90위권, 노출 있는 쿼리 확인
2. 해당 쿼리가 이미 존재하는 페이지와 매칭되는지 확인 (대부분 매칭됨 — 신규 콘텐츠보다 보강이 우선)
3. 페이지의 title/H1/FAQ에 **정확한 쿼리 문구가 그대로 박혀 있는지** 확인 — 없으면 추가 (세션 C의 반복된 패턴)
4. front matter `faqs:` 배열과 본문 `## Frequently Asked Questions` 섹션 **양쪽 다** 동일하게 추가할 것 (Schema용 + 가시적 텍스트용)
5. **tools/ 페이지는 FAQ가 스키마에만 있고 본문에 안 보이는 경우가 많았음(세션 H에서 발견) — 세션 K에서 전체 21개 tool 완료.** 보강 작업 시에도 여전히 이 패턴(스키마 질문 그대로 `<h2>Frequently Asked Questions</h2>` + h3/p 페어로 본문 노출)을 신규 tool 제작 시 처음부터 적용할 것 — 신규 tool은 항상 이렇게 만들어야 함(체크리스트 4번 참고).
6. FAQ에 새 사실을 추가할 때는(예: "OO 계산기 있나요?" 류) **반드시 웹 검색으로 사실관계부터 확인** — 세션 H에서 "고양이는 BMI가 없다"고 쓸 뻔했다가 검색으로 FBMI 공식이 실제 존재함을 확인하고 정정한 사례 있음. 확신에 근거해 서술하지 말고 검색으로 검증할 것.

### 검증 습관
- 파일 수정 후 `<div>` 개수 짝 맞는지 python으로 체크 (`c.count('<div')` vs `c.count('</div>')`)
- YAML front matter는 `yaml.safe_load()`로 파싱 검증
- JSON-LD Schema는 `json.loads()`로 검증
- 전부 검증 통과 후에만 commit
- **아래 최종 QA는 매 세션 종료 전 기본으로 항상 수행할 것 — 사용자가 매번 요청 안 해도 알아서 할 것:**
  - 신규/수정된 모든 파일의 링크(`/tools/...`, `/blog/...`)를 실제 존재하는 파일·slug와 전수 대조 (python으로 tools/ 파일 목록, `_posts/*.md`의 slug 목록 뽑아서 매칭)
  - 신규 페이지가 있으면: `index.html`/`tools/index.html`의 tool-card 개수가 실제 `tools/*.html` 개수와 일치하는지, New 배지가 정확히 새 항목에만 있고 오래된 건 제거됐는지 확인
  - permalink(`tools/*.html`)와 slug(`_posts/*.md`) 전체 중복 검사 (`grep -h "^permalink:" tools/*.html | sort | uniq -c`, slug도 동일)
  - dog/cat 버전을 서로 복사해서 만든 경우, diff로 로직(JS)이 의도한 부분만 바뀌었는지, 복붙하다 남은 반대쪽 종(species) 단어가 실수로 남아있지 않은지 확인
  - FAQ를 스키마+본문 양쪽에 넣은 경우 스키마 질문 리스트와 본문 h3 질문 리스트가 실제로 1:1 일치하는지 코드로 비교
  - **모든 `<script>` 블록을 인덱스 상관없이 전부 `node --check`할 것 — `scripts[0]`만 검사하지 마라.** (세션 T 직후 실제 사고: 페이지에 `<script>` 태그가 2개였는데 첫 번째 작은 프린트 함수만 검사하고 "문법 오류 없음"이라 잘못 보고했고, 실제 버그는 두 번째 메인 로직 블록에 있어서 계산기 전체가 죽었던 적이 있음.)
  - **JS 문자열에는 축약형 아포스트로피(aren't, isn't, don't 등)를 쓰지 말 것 — 항상 풀어써라("are not" 등).** 부득이하게 넣어야 한다면 그 문자열이 큰따옴표(")로 감싸져 있는지 반드시 확인(작은따옴표 문자열 안의 아포스트로피는 이스케이프가 꼬이기 쉬움 — 세션 T 직후 실제 사고: 이스케이프가 겹쳐써져서(`\\\\'`) 문자열이 중간에 끊기고 전체 스크립트 블록이 파싱 실패한 적이 있음).
  - **새로 추가하는 고정 안내/경고 박스는 `no-print` 클래스 여부를 반드시 확인할 것.** `.tool-box` 앞에 위치한, 인라인 `background` 스타일이 있는 박스인데 `no-print`가 빠지면 인쇄 시 결과 박스가 다음 페이지로 밀려나 첫 페이지가 빈 페이지가 됨(세션 T 직후 실제 사고 — `pet-travel-timeline-planner.html`의 상단 경고박스).
  - 이 QA를 하고 나서 결과를 대화에 요약해서 보여줄 것 — "다 했습니다"로 퉁치지 말고 뭘 어떻게 확인했는지 구체적으로 보고할 것

### 절대 하지 말 것
- `@page` CSS를 `@media print` 안에 중첩 (무시됨, 최상위에 둘 것)
- `position: absolute`/`fixed`를 print 영역에 사용 (빈 페이지/페이지 중복 유발 — 세션 A 참고)
- 안일하게 "기다리면 된다"고 결론 내고 데이터 안 파는 것 — 사용자가 이 부분에 대해 강하게 지적한 바 있음
- 신규 페이지 만들고 역링크 깜빡하는 것

---

## 6. 다음에 확인해야 할 것 (Open Items)

- **나머지 tool 7개 FAQ 가시화 마무리**: `cat-age`, `cat-heat-cycle`, `cat-vaccination-schedule`, `dental-cleaning-cost`, `dog-age`, `dog-vaccination-schedule`, `dog-vet-visit-scheduler`. 전부 이미 색인된 페이지라 우선순위는 낮음 — 패턴은 세션 H/J 커밋 참고, 스키마 질문 그대로 본문에 노출하면 됨(신규 리서치 불필요, 빠르게 끝남).
- **미색인 tool 7개(세션 J에서 FAQ 가시화 완료 — `annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `cat-vet-visit-scheduler`, `dog-heat-cycle-calculator`, `dog-pregnancy-calculator`, `pet-grooming-cost-calculator`, `spay-neuter-cost-calculator`)의 다음 GSC 데이터에서 색인 여부 확인** — 특히 `dog-pregnancy-calculator`/`cat-pregnancy-calculator`는 수요가 이미 검증된 페이지라 색인만 되면 바로 노출 기대. FAQ 가시화가 실제로 색인에 영향 줬는지도 이걸로 검증 가능.
- **Coverage "발견됨/크롤링됨-미색인" 21개(38→21로 감소 확인됨, 세션 J) → 다음 데이터에서도 계속 줄어드는지 확인**. 계속 줄면 자연 회복 중인 것, 정체되면 개별 URL별로 GSC UI에서 "색인 생성 요청"을 사용자가 직접 눌러보는 걸 권유(에이전트는 GSC API 권한이 없어 직접 요청 불가).
- **미색인 blog 16개는 전부 세션 B 날짜조작 수정(7/4~7/10) 이전에 작성된 포스트(5/1~6/18)** — 6/22 이후 작성 포스트는 100% 색인됨. 온페이지 요인(FAQ, 역링크, 스키마)은 이미 정상이라 판단, 크롤 스케줄/신뢰도 누적 문제로 보고 이번엔 콘텐츠 수정 안 함. 다음 데이터에서도 그대로면(특히 5/1 작성 `dog-age-human-years`처럼 2.5개월 이상 정체된 케이스) 사용자가 GSC에서 직접 색인 요청 고려.
- **신규 제작한 `cat-quality-of-life-calculator`/`cat-quality-of-life-assessment`의 첫 GSC 노출 확인** — "cat quality of life calculator", "paw score cat" 등 관련 쿼리가 잡히기 시작하는지 다음 데이터에서 확인.
- **`what-to-feed-pregnant-dog`(101 노출) vs `how-to-tell-if-dog-is-pregnant`(54 노출) 자기잠식 의심 — GSC 웹 UI에서 두 URL 필터로 실제 쿼리 교차 확인 필요** (zip 내보내기는 페이지×쿼리 교차표가 없어 계속 미확정). 겹치는 게 확인되면 what-to-feed 포스트의 증상 관련 서술을 줄이고 how-to-tell-if 포스트로 명확히 유도.
- 세션 H에서 FAQ 가시화한 6개 tool(`pet-weight`, `cat-weight`, `pet-food-calorie`, `pet-insurance-cost-estimator`, `dog-weight`, `dog-quality-of-life`)의 다음 GSC 데이터에서 순위/노출 변화 확인.
- **다음에 신규 콘텐츠 여부를 판단할 때 사이트 자체의 dog/cat 페어링 등 구조적 패턴에 빠진 게 없는지도 항상 재확인할 것** (세션 I 교훈, 체크리스트 5번 참고). 세션 J에서는 191개 쿼리 전수 확인 결과 신규 클러스터 없음 재확인.
- `pet-euthanasia-cost-and-what-to-expect` 포스트는 영어 톤 검수를 사용자가 직접 하지 못한 상태("나 영어는 잘 몰라서 톤은 모르는데") — 필요시 재검토 여지 있음.
- **깨진 링크 전수 스캔은 매 세션 QA에 포함시킬 것** (세션 J에서 `how-much-does-a-cat-vet-visit-cost.md`의 `/blog/true-cost-cat-vs-dog/` 404 링크를 발견/수정함 — 슬러그가 파일명과 다른 포스트에서 발생한 실수였음). 방법: `_posts/*.md`의 실제 `slug:` 값과 `tools/*.html` 파일명을 모아서, 전체 파일에서 `/blog/xxx/`, `/tools/xxx.html` 패턴을 정규식으로 추출해 매칭 안 되는 것 찾기.

---

### 세션 L — "할 수 있는건 다하자": tool FAQ 가시화 전체 완료 + 블로그 페어링 3번째 빈 자리 발견/제작 (7/15, 세션 K 직후 연속)

세션 K 직후 사용자가 "할 수 있는건 다하자"고 요청 → 밀려있던 작업들을 전부 정리:

**1. tools/ FAQ 가시화 — 21개 전부 완료**
세션 H(6개) + 세션 I(신규 제작 시 처음부터 반영, 1개) + 세션 J(7개)에 이어 마지막 남은 7개(`cat-age`, `cat-heat-cycle`, `cat-vaccination-schedule`, `dental-cleaning-cost`, `dog-age`, `dog-vaccination-schedule`, `dog-vet-visit-scheduler`)에 동일 패턴 적용 완료. **이제 tools/ 21개 전부 스키마 FAQ가 본문에도 가시적으로 노출됨** — 세션 H에서 발견한 사각지대가 완전히 해소됨. 스키마 질문-본문 h3 1:1 매칭, div 개수 매칭 전부 코드로 검증 통과.
- 이 과정에서 `dog-age-calculator.html`의 blog 링크(`/blog/dog-age-human-years`)에 **trailing slash가 빠져있던 걸 발견해 수정**(`/blog/dog-age-human-years/`) — 이전 링크 스캔 스크립트가 trailing slash를 필수로 요구하는 정규식이라 못 잡아냈던 사각지대. 이후 스캔 스크립트를 trailing slash 선택적으로 고쳐서 재검증.

**2. 블로그 dog/cat 페어링 재점검 → 3번째 빈 자리 발견**
세션 K에서 이미 2개(`what-to-feed-pregnant-cat`, `how-to-reduce-vet-costs-for-cats`)를 채웠는데, 전체 슬러그를 다시 한 번 훑어본 결과 **`how-to-tell-if-dog-is-pregnant`(54 노출)의 cat 짝이 없었던 것도 발견**. `how-long-are-cats-pregnant`의 FAQ에 "첫 신호가 뭔가요" 정도만 부분적으로 있었을 뿐, dog 버전처럼 전용 페이지로 깊게 다룬 콘텐츠는 없었음.
- 웹 검색으로 경쟁강도 확인: PetMD, Hill's, Purina, Blue Cross, Whisker 등 동일 수준의 경쟁자 존재 — dog 버전이 이미 이 경쟁권에서 54노출을 내고 있다는 게 진행 근거.
- **신규 작성**: `_posts/2026-07-15-how-to-tell-if-cat-is-pregnant.md`. `how-to-tell-if-dog-is-pregnant.md` 구조를 그대로 따르되, 고양이 고유 사실을 웹 검색으로 검증 후 반영:
  - **"Pinking up"**(니플이 분홍색으로 변하는 것)이 dog의 "nipple darkening"보다 더 뚜렷하고 이른(day 16-20) 신호
  - **가성임신(pseudopregnancy)이 개보다 고양이에서 훨씬 드물고 증상도 약함** — Merck Veterinary Manual, PetMD, Vet Help Direct 등 다수 소스가 "uncommon/rare in cats" 명시(단, Vetster 1곳만 반대 의견을 냈으나 소수 의견으로 판단해 다수 컨센서스 채택). 원인 메커니즘도 다르게 서술(고양이는 유도배란 동물이라 비생식적 교미로 배란만 일어나도 가성임신 가능하다는 게 개와 다른 지점).
  - 확인 시기도 dog와 다르게(고양이는 day 17-25 촉진, day 21+ 초음파, day 42+ X-ray — 개의 주차 단위와 다른 일수 단위로 정확히 구분해서 서술)
- 역링크(고아 페이지 방지): `cat-pregnancy-calculator.html`(신규 post-cta), `how-long-are-cats-pregnant.md`·`signs-of-cat-labor.md`·`what-to-feed-pregnant-cat.md`(Related Articles), `how-to-tell-if-dog-is-pregnant.md`(Related Articles, 종간 교차링크).
- `llms.txt` 동기화.

**3. QA**: 신규 포스트 1개 + 수정 파일 전체 대상 — YAML 전수 검증(31개 포스트 전부 통과), slug 중복 없음, div 매칭, FAQ front matter-본문 1:1 매칭(6/6), **전체 저장소 링크 재스캔(trailing slash 유무 관계없이 매칭하도록 스크립트 개선 후 재실행, 깨진 링크 없음 확인)**.

**세션 K+L 종합**: 이번 두 세션에서 블로그 dog/cat 페어링 빈 자리 3개(`what-to-feed-pregnant-cat`, `how-to-reduce-vet-costs-for-cats`, `how-to-tell-if-cat-is-pregnant`)를 전부 채우고, tools/ FAQ 가시화도 21개 전부 완료. 사이트의 구조적 개선 작업(세션 H~L에 걸쳐 진행된 두 축: ①FAQ 가시성, ②dog/cat 페어링)이 이번 세션으로 사실상 마무리됨.

**다음 세션에서 확인할 것**:
- 이번 세션의 신규 3개 포스트(`what-to-feed-pregnant-cat`, `how-to-reduce-vet-costs-for-cats`, `how-to-tell-if-cat-is-pregnant`)와 tool FAQ 가시화 7개의 다음 GSC 데이터에서 노출/색인 변화 확인
- 블로그/tool의 dog/cat 페어링은 이제 거의 다 채워졌다고 판단됨 — 다음 신규 콘텐츠는 아마도 완전히 새로운 카테고리(현재 사이트에 없는 주제)를 찾아야 할 가능성이 높음. 다만 계산기(calculator) 카테고리는 세션 K에서 확인했듯 레드오션이 많으니, 신규 카테고리를 검토할 땐 웹 검색으로 경쟁강도부터 반드시 확인할 것.

### 세션 M — GSC 7/17 데이터 분석 + kitten weight chart 신규 + AI검색 대응 비교분석형 콘텐츠 보강 (7/17)

사용자 요청 핵심: (1) 신규 GSC 내보내기 확인 후 신규/보강 작업 진행, (2) 신규 콘텐츠는 기존 파일과 중복 체크 + 웹 검색으로 키워드 경쟁 확인, 롱테일 키워드 전략 활용, (3) **최근 AI 검색은 도메인 권위보다 콘텐츠 자체(문제해결·비교분석 위주)가 중요하다는 트렌드를 반영**, (4) AdSense 수익화 관점에서 우선순위 판단, (5) 대시보드/시각화 없이 텍스트로만 보고.

**1. GSC 데이터 분석 (5/13~7/15 누적, Coverage/Performance 둘 다 확인)**

- **Coverage 미색인 수치가 세션 L(7/15) 대비 완전히 동일함 — 발견됨-미색인 15개 + 크롤링됨-미색인 6개 = 21개, 변화 없음.** 세션 J에서 38→21로 줄어든 이후 이번엔 정체. 세션 F·H 때 2세션 연속 정체(38개)됐던 패턴과 유사 — Coverage 리포트 자체의 집계 지연 가능성(세션 F 가설)과 실제 정체 가능성 둘 다 열어두고 다음 데이터에서 계속 지켜볼 것. Coverage 차트(일별 데이터)는 7/10일자까지만 찍혀있어 실시간성이 없는 건 여전함(색인생성됨 32, 세션 J 시점과 동일 — 이 차트 자체가 며칠 지연되는 구조로 보임).
- **Performance 일별 노출 추이**: 7/11(80) → 7/12(58) → 7/13(103, 누적 최고치) → 7/14(53) → 7/15(69). 지난 세션까지의 뚜렷한 우상향(23→39→61→80)이 7/13 피크 이후 등락하는 패턴으로 바뀜 — 아직 우려할 수준은 아니지만(103 자체가 최고 기록), 계속 우상향이라고 단정하기보다 다음 데이터에서 추세 재확인 필요.
- **클릭은 여전히 극소수**: 세션 동안 누적 클릭 4건(7/12, 7/14 각 1건 — 인과 특정 불가한 개별 클릭). 전체 사이트 클릭수가 통계적으로 유의미해지려면 아직 시간이 더 필요한 단계.
- **`how-to-tell-if-dog-is-pregnant` 노출이 54 → 110으로 2배 이상 급증** (세션 L 이전 대비) — 세션 L에서 이 포스트로 역링크(`how-to-tell-if-cat-is-pregnant` 신규 제작 시 교차링크 추가)와 내부 연결이 강화된 시점과 일치. 다만 클릭은 여전히 0건, 평균 순위 75.57위로 아직 클릭 임계선까지는 거리가 있음.
- **미해결로 계속 열려있는 이슈**: `what-to-feed-pregnant-dog`(101노출, 27위, 클릭 0)의 자기잠식 의심(세션 H부터 3세션째 미확정). 이번 세션에도 GSC UI 교차확인 없이는 확정 불가 — 열린 항목으로 유지.

**2. 신규 콘텐츠 후보 탐색 — 사이트 구조 dog/cat 페어링 재점검**

세션 K/L의 방법론(`grep "^slug:" _posts/*.md`로 전체 슬러그를 뽑아 dog/cat 페어 대조)을 이번에도 반복 적용한 결과, **`puppy-weight-chart-by-breed-size`의 cat 짝이 없다는 걸 발견**. 이 포스트는 사이트 전체에서 **두 번째로 노출이 많고(29회), 평균 순위는 사이트 전체 1위(9.66위)** — 가장 검증된 성과 패턴인데 cat 버전이 없는 구조적 빈틈이었음.

- 웹 검색으로 "kitten weight chart" 경쟁강도 확인: Kinship, WALTHAM(수의사 검증 데이터, 권위 높음), Pawlicy, PupPilot, thepetcalculator.com(경쟁사 자체 cat weight 허브 보유), 그리고 AI 생성으로 보이는 저품질 사이트(siipet.com 2건, catacats.com) 다수 확인 — puppy 버전보다 확실히 포화된 니치. 다만 dog 버전이 같은 급의 경쟁(대형 브랜드 다수) 속에서도 사이트 최고 성과를 내고 있다는 근거가 있어, 포맷 자체(계산기 연계+FAQ+비교표)가 이 경쟁권에서 통한다고 판단해 진행.
- **차별화 포인트(AI검색 대응 겸용)**: 단순 나이별 체중표만 있는 경쟁사 다수와 달리, (1) "1파운드=1개월" 같은 빠른 어림규칙, (2) 대형묘종(메인쿤/랙돌/노르웨이숲) vs 일반 잡종묘 성장 타임라인 **비교표**, (3) "왜 우리 새끼고양이가 체중이 안 느나요" **문제해결형 트러블슈팅 섹션**(정상 범위 vs 수의사 상담 필요 범위 구분)을 넣어 단순 정보 나열이 아닌 문제해결/비교분석 콘텐츠로 구성 — 이번 세션 사용자 지시(AI검색은 도메인 권위보다 콘텐츠 품질/실질 가치가 중요)를 신규 제작 시점부터 반영.
- **신규 작성**: `_posts/2026-07-17-kitten-weight-chart-by-breed-size.md`. Birth~12개월 체중표, "1파운드=1개월" 규칙, 대형묘종 비교표, 트러블슈팅 섹션, FAQ 6개(front matter + 본문 1:1 매칭 검증 완료). 기존 `how-much-should-a-cat-weigh`(성묘 체중 가이드, BCS 중심)와 내용이 겹치지 않도록 확인 — 이쪽은 생후~12개월 성장 곡선이 주제라 별도 앵글로 확인됨.
- **역링크(고아 페이지 방지)**: `puppy-weight-chart-by-breed-size.md`(Related Articles, 종간 교차링크), `how-much-should-a-cat-weigh.md`·`why-is-my-cat-always-hungry.md`(Related Articles), `cat-weight-calculator.html`·`cat-age-calculator.html`(신규 post-cta).
- `llms.txt` 동기화 완료. `index.html`/`tools/index.html`은 blog 포스트를 안 실으므로 수정 불필요(기존 패턴과 동일).

**3. AI검색 대응 — 기존 고노출 페이지에 비교분석형 콘텐츠 보강**

사용자가 이번 세션에 명시한 "AI검색은 도메인 권위보다 콘텐츠 자체(문제해결·비교분석)가 중요하다"는 방향을 신규 제작뿐 아니라 **기존 페이지 보강에도 적용**. GSC 쿼리 중 `dog pregnancy diagnosis`(8노출)·`dog pregnancy confirmation`(7노출)·`dog pregnancy check`(7노출) 등 "확인/진단" 계열 쿼리가 상당한 볼륨으로 존재하는데, `dog-pregnancy-calculator`/`cat-pregnancy-calculator` 두 툴 모두 이 정확한 앵글(진단 방법 비교)을 다루는 섹션이 없었음(이번 세션 시작 시점 두 툴 다 여전히 GSC Performance 페이지 목록에 노출 자체가 안 잡히는 상태 — 세션 J에서 발견한 미색인 7개 tool에 포함됐던 페이지들).

- **`dog-pregnancy-calculator.html`, `cat-pregnancy-calculator.html`에 "Pregnancy Confirmation and Diagnosis: Methods Compared" 비교표 섹션 신규 추가**: 촉진(palpation)/혈액검사(relaxin, dog만 해당)/초음파/X-ray 4가지(cat은 3가지, 고양이는 relaxin 혈액검사가 실무에서 잘 안 쓰임) 방법을 "가장 이른 신뢰 가능 시기 / 정확도 / 알 수 있는 정보" 축으로 비교. 신규 사실 주장이 아니라 두 페이지에 이미 흩어져 있던 정보(도입부의 "week 4 ultrasound", "week 7-8 X-ray" 등)를 명시적인 비교표로 재구성한 것이라 콘텐츠 리스크는 낮음.
- 스키마 FAQ + 본문 가시적 FAQ 양쪽에 "How can I confirm or diagnose my dog's/cat's pregnancy?" 신규 질문 추가 — `diagnosis`/`confirm` 정확 문구가 페이지 텍스트에 없었던 걸 세션 C의 핵심 교훈(정확 문구 매칭)에 따라 채움. 스키마-본문 1:1 매칭 코드로 검증 완료(dog 4/4, cat 4/4).
- **`what-to-feed-pregnant-dog`(101노출, 0클릭 이상신호)는 이번 세션엔 손대지 않기로 결정**: 313줄 분량으로 이미 트라이메스터별 상세 가이드, 주차별 급여표, 금지 음식표, 산후 급여 변화까지 매우 깊은 콘텐츠가 있어 추가 비교/문제해결 섹션을 얹어도 한계효용이 낮다고 판단. 0클릭의 원인이 콘텐츠 깊이 부족이 아니라 순위(27위, 아직 1페이지 밖) 자체 또는 자기잠식 의심(미확정, 세션 H부터 열린 이슈) 쪽에 더 가깝다고 보고, 콘텐츠 재작업보다 다음 세션에서 GSC UI 교차확인을 사용자에게 요청하는 쪽이 더 정확한 다음 스텝이라고 판단.

**4. AdSense 수익화 관점 우선순위 판단 (사용자 요청)**

- 사이트가 여전히 클릭 자체가 거의 없는 초기 단계(누적 클릭 한 자릿수)라, **신규 페이지 1개보다 이미 노출이 잡히는 페이지의 순위/클릭률 개선이 여전히 ROI가 높다**는 세션 H 이후의 판단을 유지. 이번 세션에 신규 콘텐츠(kitten weight chart)를 하나만 추가하고, 나머지 리소스는 이미 검증된 수요가 있는 두 페이지(dog/cat pregnancy calculator — 쿼리 노출 20회 이상, 색인만 되면 바로 트래픽 기대)의 콘텐츠 깊이를 높이는 데 집중한 것도 이 판단에 따른 것.
- kitten weight chart는 "완전 신규 니치 개척"이 아니라 "이미 검증된 사이트 최고 성과 포맷(puppy 버전)의 반쪽을 채우는" 저위험 확장이라 우선순위를 높게 잡음 — 세션 K/L에서 확립된 "구조적 페어링 빈자리 = 저위험 신규 콘텐츠" 원칙을 계속 적용.
- 비교/문제해결형 콘텐츠 보강은 AI 검색(예: ChatGPT/Perplexity류 답변엔진) 노출 가능성까지 고려한 선제 투자 성격 — 전통 SEO 순위 데이터로는 아직 효과 측정이 어려우므로(AI 검색 유입은 GSC에 잡히지 않음) 다음 세션에서도 GA 데이터의 referrer 쪽을 함께 볼 필요가 있음(현재 GA 데이터는 이번 세션에 별도로 받지 않아 미확인).

**5. QA**: 신규 포스트 1개 + 수정 파일 6개(dog/cat-pregnancy-calculator, cat-weight-calculator, cat-age-calculator, puppy-weight-chart-by-breed-size, how-much-should-a-cat-weigh, why-is-my-cat-always-hungry, llms.txt) 전체 대상 — YAML 전수 검증(32개 포스트 전부 통과), slug/permalink 중복 없음, div 개수 매칭(4개 tool 파일 전부 open=close), table/tr 태그 매칭, JSON-LD 스키마 유효성(전체 tools 21개 재검증, 에러 없음), FAQ front matter-본문 1:1 매칭(신규 포스트 6/6, dog-pregnancy 4/4, cat-pregnancy 4/4), 전체 저장소 링크 재스캔(브로큰 링크 0건).

**6. 사용자 추가 요청 — "GSC 데이터만 보면 기존 레퍼토리 안에서만 신규가 나온다, 카테고리 확장을 어서 해야 한다" 피드백에 따른 완전 신규 카테고리 추가**

세션 M 1차 작업(위 1~5번)까지는 GSC 쿼리 보강 + 사이트 구조 dog/cat 페어링 빈자리 채우기 위주였음. 사용자가 이 방식 자체의 한계를 지적함 — GSC 데이터는 "우리가 이미 만든 콘텐츠 근처의 검색"만 보여주므로, 이 방식만 반복하면 사이트가 다루는 주제 범위 자체는 넓어지지 않고 계속 같은 카테고리 안에서만 맴돈다는 지적. 이에 따라 **사이트에 아예 없는 새 카테고리**를 웹 검색으로 발굴해 경쟁강도를 확인하는 작업을 추가로 진행.

- **탈락시킨 후보들** (전부 웹 검색으로 경쟁강도 확인 후 기각):
  - **강아지 성견 체중/사이즈 예측 계산기(Dog Size Predictor)**: Newtum, Pearson, Pawlicy, spiritdogtraining, calcviva, fourdogpaws, omnicalculator, puppygrowthcalculator.com(전용 사이트), yourpaws 등 매우 많은 기존 계산기 확인 — 이미 사이트의 `dog-weight-calculator`가 유사 기능(현재 나이/체중으로 성견 체중 추정)을 커버하고 있기도 해서 자기잠식 우려까지 겹쳐 기각.
  - **반려동물 이름 생성기(Pet Name Generator)**: commentpicker, 4menearme, randomlists, namegeneratorfun, petdecorart, digitalkw, iluvtool, petnicki, 그리고 **직접 경쟁사인 pawcalculator.com**까지 이름 생성기를 운영 중 — 트래픽은 클 수 있으나 극도로 포화됐고, 사이트의 "수의학 기반 계산기" 포지셔닝과도 결이 달라(재미/네이밍 콘텐츠) 기각.
  - **반려동물 기대수명 계산기(Life Expectancy Calculator)**: Newtum, worldanimalfoundation, omnicalculator, pawcalculator, thepetcalculator.com, dogscalculators.com, furcalc(NIH Dog Aging Project·VetCompass·AKC 데이터 인용, DVM 감수까지 명시)까지 — 데이터 권위 경쟁이 매우 치열한 레드오션이라 기각.
  - **체중 감량/칼로리 결핍 계산기(Weight Loss Calculator)**: Association for Pet Obesity Prevention·World Pet Obesity Association(실제 수의사 단체) 및 thepetcalculator.com이 이미 深이 있는 전용 계산기 보유 — 권위 있는 경쟁자와 직접 부딪히는 영역이라 이번엔 보류(다음 후보군에 남겨둠, 아래 참고).
- **선정: 벼룩·진드기 예방 비용 계산기(Flea & Tick Prevention Cost Calculator)** — 웹 검색 결과 이 주제는 **"계산기" 형태의 경쟁자가 거의 없고 대부분 정적 비용표/블로그 글(vetreceipt.com, spectrumcare.pet, 동물병원 블로그 등)뿐**이라는 걸 확인 — 인터랙티브 계산기 포맷 자체가 비어있는 진짜 저경쟁 틈새. 동시에 반려동물 예방접종/구충 비용이라는 실질적·반복적 지출(연 1회성 아닌 매달 발생)이라 검색 의도가 뚜렷하고, 사이트가 이미 검증한 "비용 계산기" 포맷(spay-neuter, dental, grooming과 동일 패턴)과 정확히 맞아떨어져 우선 선정.
- **신규 제작**:
  - `tools/flea-tick-prevention-cost-calculator.html` — dog/cat 통합, dog는 체중 구간별 배율(0.85~1.5x) 적용, 제품 유형 4종(basic topical / oral chewable / combo+heartworm / 8개월 collar) 선택 → 연간+월평균 비용 추정. 본문에 제품 유형 비교표, **"예방 비용 vs 방치했을 때 치료 비용" 비교 섹션**(벼룩 감염 가정치료 $50-200+, 개 심장사상충 치료 $500-1,000+ 및 고양이는 승인된 치료제 자체가 없음, 진드기매개질환 검사·치료 $250-525 — 전부 웹 검색으로 확인한 수치)을 넣어 이번 세션 AI검색 방향(비교분석·문제해결)을 처음부터 반영. FAQ 3개(스키마+본문 1:1 매칭 검증).
  - `_posts/2026-07-17-flea-tick-prevention-cost.md` — 계산기 짝 콘텐츠. 제품유형별 비용표, 가격 편차 원인 분석(체중/묶음구매/브랜드vs제네릭/콤보vs단일), 예방 vs 치료 비용 비교, **"이미 감염됐다면?" 문제해결형 체크리스트**(동거 반려동물 동시치료·침구 세탁·진공청소·최소 3개월 지속 등), FAQ 6개(제네릭 안전성, 개 구충제를 고양이에 쓰면 안 되는 이유=퍼메트린 독성, 실내묘도 필요한 이유 등 롱테일 키워드 다수 포함).
  - **롱테일 키워드 전략 반영**: 본문·FAQ에 "flea and tick prevention cost per month", "Frontline/Nexgard/Seresto/Revolution Plus" 등 구체 제품명, "generic flea medication", "indoor cat flea prevention", "dog flea medication on cat"(안전 경고 겸 검색 의도 대응) 등 세부 롱테일을 의도적으로 다수 배치 — 메인 키워드("flea tick calculator") 하나가 아니라 주변 롱테일 클러스터를 넓게 점거하는 전략.
- **역링크(고아 페이지 방지) 6곳**: `annual-pet-cost-calculator.html`(신규 post-cta), `dog-cat-dental-cleaning-cost.md`·`spay-neuter-cost-and-timing.md`·`annual-cost-of-owning-a-dog.md`(Related Articles).
- **공통 파일 4종 전부 동기화**: `index.html`·`tools/index.html`에 신규 tool-card 추가(New 배지를 `cat-quality-of-life-calculator`에서 이번 신규로 이동 — 세션 L 이후 배지가 오래 남아있던 걸 정리), `_includes/footer.html`의 Tools 목록에 추가(footer는 큐레이션 목록이지만 비용 계산기 계열은 이미 다수 포함돼 있어 동일 계열로 추가), `llms.txt`에 tool+blog 항목 각 1개씩 추가.
- **QA 재실행**: 전체 포스트 33개(신규 포함) YAML 전수 통과, slug/permalink 중복 없음(tool 22개), 신규/수정 파일 div 매칭, JSON-LD 스키마 22개 tool 전수 재검증 에러 없음, flea-tick 스키마-본문 FAQ 1:1 매칭(3/3), 신규 포스트 FAQ 매칭(6/6), index.html/tools/index.html 카드 개수(22) = 실제 tool 파일 개수(22) 일치 확인, 전체 링크 재스캔 브로큰 0건.

**다음 세션 신규 카테고리 후보 파이프라인** (경쟁강도 조사는 이번 세션에 완료, 진행은 보류):
- **체중 감량/칼로리 결핍 계산기**: 권위 있는 수의사 단체(APOP, WPOA) 경쟁자가 있지만, 우리 사이트의 기존 `pet-food-calorie-calculator`(이미 색인·노출 있음)에 "감량 모드" 토글을 추가하는 확장형으로 접근하면 신규 페이지 리스크 없이 시도 가능 — 완전 신규 페이지보다 기존 계산기 확장을 권장.
- **첫해 강아지/고양이 입양 비용 계산기(초기 셋업 비용, annual-pet-cost와 다른 앵글)**: 이번 세션엔 경쟁강도 조사를 하지 못함 — 다음 세션 후보.
- 계속 레드오션인 카테고리(사이즈 예측/이름생성기/기대수명): 재검토 불필요, 계속 배제.

**다음 세션에서 확인할 것**:
- Coverage 미색인 21개가 다음 데이터에서도 정체면(2세션 연속), 개별 URL 재크롤 요청을 사용자에게 권유할 시점 — 계속 "며칠 더 보자"고 미루지 말 것.
- `dog-pregnancy-calculator`/`cat-pregnancy-calculator`가 이번 콘텐츠 보강(비교표+FAQ) 이후 색인/노출되는지 최우선 확인 — 색인만 되면 이미 검증된 수요(20회 이상 노출 쿼리 클러스터)라 바로 트래픽 전환 기대.
- 신규 `kitten-weight-chart-by-breed-size`의 첫 노출/색인 확인.
- **신규 카테고리 `flea-tick-prevention-cost-calculator`/`flea-tick-prevention-cost`(포스트)의 첫 노출/색인 확인 — 사이트 최초의 완전 신규 카테고리라 GSC에 관련 쿼리("flea tick cost", "flea prevention calculator" 등)가 새로 잡히기 시작하는지가 카테고리 확장 전략이 통하는지 확인하는 첫 신호가 될 것.**
- `what-to-feed-pregnant-dog` vs `how-to-tell-if-dog-is-pregnant` 자기잠식 의심은 4세션째 미확정 — 사용자에게 GSC UI 교차확인을 다시 한번 요청하거나, 계속 미확인이면 "확정 불가로 보류"로 공식 종결하는 것도 고려.
- GA 데이터(referrer, AI 검색엔진발 유입 여부)를 다음 세션에 받아서 organic 검색 외 유입 채널 변화도 함께 볼 것 — 이번 세션엔 GSC만 받아 GA 쪽은 미확인 상태.
- **다음 세션 신규 카테고리 후보**: pet-food-calorie-calculator에 "체중 감량 모드" 확장(APOP/WPOA 등 권위 있는 경쟁자 있지만 기존 계산기 확장이라 리스크 낮음), 첫해 입양 비용 계산기(경쟁강도 미조사, 다음 세션 후보). 사용자가 "GSC 데이터만으로는 레퍼토리 확장이 안 된다"고 명확히 피드백했으므로, **매 세션 GSC 보강과 별개로 최소 1개는 완전 신규 카테고리 후보를 웹 검색으로 발굴하는 걸 정례화할 것.**

### 세션 M (계속) — 버그 수정: tool 페이지 표 반응형 깨짐 (7/17)

사용자가 `flea-tick-prevention-cost-calculator` 페이지 모바일 스크린샷을 보내며 표가 반응형으로 안 잘리고 깨진다고 리포트.

**원인**: `.table-wrapper` 스타일(`overflow-x:auto` + `table min-width:480px` 등)이 `_layouts/post.html` 안에 `.post-body .table-wrapper`로 **블로그 포스트 레이아웃에만 스코프**돼 있었음. `tools/*.html`은 `_layouts/tool.html`(별도 레이아웃)을 쓰는데, 여기엔 이 스타일 자체가 아예 없어서 `class="table-wrapper"`를 붙여도 무용지물이었음. 세션 M 앞부분에서 `dog/cat-pregnancy-calculator`, `flea-tick-prevention-cost-calculator`에 비교표를 추가하면서 이 문제가 새로 생김(이전엔 tool 페이지에 표가 있는 파일 자체가 없어서 잠재해있던 버그가 이번에 처음 표면화됨).

**수정**: `css/style.css`(전역 스타일시트)에 스코프 없는 `.table-wrapper` 규칙을 새로 추가. 블로그 포스트는 기존 `.post-body .table-wrapper`가 더 구체적이라 그대로 우선 적용(충돌 없음), tool 페이지는 이제 전역 규칙이 적용됨.

**교훈(중요, 체크리스트 항목에도 반영)**: 여러 레이아웃(post/tool/checklist)이 공유해야 하는 CSS는 특정 레이아웃 파일 안에 스코프해서 넣지 말고 **반드시 `css/style.css`에 스코프 없이 넣을 것**. 이번 체크리스트 섹션 신규 제작 시에도 이 교훈을 바로 적용해서 `checklist-*` 관련 CSS를 전부 처음부터 `css/style.css`에 넣었음(아래 참고).

### 세션 M (계속) — "카테고리 확장" 논의 및 실행: Checklists 신규 섹션 + 반려동물 종 확장 (7/17)

**배경**: 세션 M 앞부분에서 신규 콘텐츠 후보를 웹 검색으로 탐색했으나(체중감량 계산기 등) 전부 GSC 쿼리 보강이나 기존 계산기 카테고리 안에서의 확장이었음. 사용자가 "GSC 데이터만 보면 기존 레퍼토리 안에서만 신규가 나온다", "카테고리 확장도 이제는 어서 해야 한다"고 명확히 피드백 — nav바(Tools/Blog/About/Contact) 스크린샷을 보여주며 **완전히 새로운 최상위 섹션**을 요청.

**후보 조사 (웹 검색)**:
- **품종(breed) 디렉토리/비교/선택 퀴즈 — 전부 기각**: 직접 경쟁사(calculatorsfordogs.com, thepetcalculator.com, dogscalculators.com)가 이미 품종별 200개+ 페이지와 품종 전용 계산기까지 만들어놨고, 품종 비교 도구도 breedfinder.org·dogell.com·breedlookup.com·omnipawhub.com·petzdaddy.com·mybreedmatch.com·breedtools.com에 **AKC 본사**까지 이미 다수 존재 — 이 시점에 진입하면 승산 없음. 이 조사 결과를 사용자에게 투명하게 공유하고 다른 방향 제안.
- **체크리스트 — 선정**: "새 강아지/고양이 체크리스트" 자체는 검색량이 있지만 경쟁자 거의 전부가 AAHA·Banfield·Chewy·Kinship 같은 정적 블로그 글이거나 유료 다운로드(gumroad, littlebeasttreats)이고, **"체크박스 누르고 저장/출력하는 인터랙티브 웹 도구" 자체를 만든 곳은 거의 없음**(puppygrowthcalculator.com이 거의 유일한 예). 사이트가 이미 가진 PDF 저장(print) 패턴을 그대로 재사용할 수 있고, 기존 계산기 22개와 자연스럽게 상호링크되는 구조라 선정.
- **Compare(비교 허브) — 조건부 보류**: 사용자가 "그 분야에 꼭 있어야 될 것" 관점에서 재고 요청 → 품종 성향(성격/미용/운동량) 비교는 여전히 레드오션이라 배제하되, **우리가 이미 데이터를 가진 "비용/실용" 축 비교**(품종별 연간비용, 보험 플랜, 사료 급여방식 비교 등 기존 계산기 데이터 재활용)로 스코프를 좁히면 승산 있다고 판단 — **이번 세션엔 시간 관계상 미착수, 다음 세션 우선순위로 넘김** (Checklists 하나를 제대로 만드는 데 집중, 두 개를 동시에 어설프게 만들지 않기 위한 판단 — 사용자가 "둘 다 퀄리티 떨어지면 안 된다"고 명시).
- **종 확장(사용자 요청 "폭넓게 생각")**: 개·고양이 외 반려동물(토끼 등)도 고려해보라는 요청에 따라 웹 검색으로 "new rabbit checklist" 경쟁강도 확인 — 역시 정적 블로그/유료 다운로드뿐이고 인터랙티브 도구는 없음. 우리 직접 경쟁사(calculatorsfordogs 등)는 전부 개·고양이 전용이라 토끼는 진짜 블루오션. 계산기는 종별로 새로 만들려면 검증된 수치 데이터가 많이 필요해 리스크가 크지만, **체크리스트는 상대적으로 적은 리서치로 새 종을 다룰 수 있어 "종 확장의 첫 시도"로 적합한 포맷**이라고 판단.

**인프라 구축 (신규)**:
- `_layouts/checklist.html` — tool.html과 동일한 head/meta/analytics 구조 유지, 본문이 삽입되는 지점(content 변수 출력) 뒤에 **공용 JS**(체크박스 상태를 `localStorage`에 저장/복원, 진행률바 업데이트, reset, print) 추가. 이 JS는 `.checklist-page[data-checklist-id]`와 `.checklist-check[data-check-id]`만 있으면 어떤 체크리스트 페이지에서도 동일하게 작동 — **개별 체크리스트 파일엔 JS를 전혀 안 넣어도 됨**(재사용성을 위해 의도적으로 레이아웃에 공용 로직을 둠, tool 파일들이 매번 JS를 반복 작성하던 것과 다른 패턴).
- `_config.yml`에 `path: "checklists"` → `layout: "checklist"` 기본값 scope 추가(tools와 동일 패턴).
- `css/style.css`에 `.checklist-*` 전용 CSS 블록 신규 추가(진행률바, 커스텀 체크박스 — `appearance:none` + `::after` 체크마크로 직접 그려서 프린트 시에도 정상 렌더링되게 함, 프린트 미디어쿼리에서는 진행상태와 무관하게 항상 빈 체크박스로 인쇄되도록 처리 — "출력해서 직접 손으로 체크하는" 용도에 맞춤).
- `_includes/header.html` nav에 "Checklists" 탭 추가 (Tools와 Blog 사이, 데스크톱+모바일 양쪽).
- `_includes/footer.html`에 Checklists 컬럼 추가(4컬럼 그리드로 변경, `css/style.css`의 `.footer-inner` grid-template-columns도 `2fr 1fr 1fr` → `2fr 1fr 1fr 1fr`로 수정).

**신규 콘텐츠 3개** (전부 `ItemList` + `FAQPage` 스키마, 진행률바, 프린트 버튼, 관련 tool 링크, 면책 문구 포함):
1. `checklists/new-puppy-checklist.html` — 24개 항목(공급품 9 / 첫 동물병원 방문·건강 8 / 홈 준비·첫 달 루틴 5 / 예산 2), dog-vaccination-schedule-calculator·annual-pet-cost-calculator·spay-neuter-cost-calculator·puppy-weight-chart-by-breed-size로 상호링크.
2. `checklists/new-kitten-checklist.html` — 23개 항목(공급품 9 / 첫 동물병원 방문·건강 7 / 홈 준비·첫 달 루틴 5 / 예산 2), cat-vaccination-schedule-calculator·annual-pet-cost-calculator·spay-neuter-cost-calculator·kitten-weight-chart-by-breed-size로 상호링크. 백신 스케줄(FVRCP)·FeLV/FIV 검사·백합 등 고양이 독성 식물 경고 등 고양이 고유 내용 반영.
3. `checklists/new-rabbit-checklist.html` — **사이트 최초의 개·고양이 외 콘텐츠**, 21개 항목(주거/용품 9 / 동물병원 4 / 홈 준비·안전 4 / 핸들링·루틴 3 / 예산 1). 웹 검색으로 검증한 토끼 고유 사실 반영: GI stasis(장운동 정지, 12-24시간 무배변/무식욕이면 응급), 고양이용 응고형 리터 사용 금지(섭취 시 장폐색 위험), 최소 6x10ft 운동 공간, 80°F(27°C) 이하 온도 유지 필요(더위에 매우 취약), exotic/rabbit-savvy 수의사를 미리 찾아둬야 하는 이유(일반 동물병원 다수가 토끼 진료 안 함), 8-12년 수명(예상보다 긴 장기 커밋). 이 페이지는 사이트에 토끼 전용 계산기가 없어서 tool 링크는 넣지 않고 체크리스트 허브(`/checklists/`)로만 연결.
4. `checklists/index.html` — 체크리스트 허브 페이지, `tools/index.html`과 동일한 `.tool-card` 스타일 재사용(신규 클래스 안 만들고 기존 패턴 재활용).

**역링크(고아 페이지 방지) 5곳**: `dog-vaccination-schedule-calculator.html`(신규 post-cta → new-puppy-checklist), `cat-vaccination-schedule-calculator.html`(→ new-kitten-checklist), `annual-pet-cost-calculator.html`(→ 둘 다), `spay-neuter-cost-calculator.html`(→ 체크리스트 허브). `llms.txt`에 "## Checklists" 섹션 신규 추가(Tools와 Blog 사이, "Checklists는 Tools와 달리 개·고양이 외 종도 다룬다"는 설명 포함 — LLM이 이 구조적 차이를 인지하도록).

**면책 사항**: 사용자가 "면책사항은 잘해놔야겠지, 알아서 잘하겠지 생각하고 있다"고 명시적으로 신뢰 표현 → 기존 tool 페이지와 동일한 `.disclaimer-box` 패턴을 3개 체크리스트 전부에 적용, 특히 토끼 체크리스트는 "일반 수의사가 아니라 rabbit-savvy 수의사의 안내를 대체하지 않는다"는 문구로 종 특이성까지 반영.

**QA**: YAML 전수 검증(체크리스트 4개 파일 전부 통과), `_config.yml` YAML 유효성, JSON-LD(ItemList+FAQPage) 3개 파일 전부 유효성 검증 통과, div/label/span 태그 개수 매칭(3개 체크리스트 전부 일치), Liquid 태그 균형 확인(header.html, checklist.html — 여는 태그와 닫는 태그 개수 매칭), **FAQ 스키마-본문 1:1 매칭(3/3, 3/3, 3/3 전부 일치)**, **ItemList 스키마 항목수 vs 실제 체크박스 개수 매칭(24/24, 23/23, 21/21)**, 화면에 표시되는 "0 of N done" 초기 텍스트가 실제 체크박스 개수와 일치하는지 확인, 전체 저장소 링크 재스캔(체크리스트 포함, 브로큰 링크 0건).

**다음 세션에서 확인할 것**:
- Checklists 섹션의 첫 GSC 노출/색인 여부 — 완전히 새로운 URL 네임스페이스(`/checklists/`)라 색인 속도 자체가 관찰 포인트.
- **Compare(비교) 허브를 다음 세션 우선순위로 진행** — 품종 성향 비교 아니라 비용/실용 축으로 스코프 좁혀서(품종별 연간비용, 보험 비교, 사료 급여방식 비교) 착수. 기존 계산기 데이터 재활용 가능한 것부터.
- 체크리스트 3개 다음으로 후보군: 이사(반려동물과 이사), 여행, 시니어 반려동물, 응급상자 준비 체크리스트 등 — 사용자가 "폭넓게 생각해도 된다"고 했으니 종 확장(기니피그·잉꼬 등)도 계속 후보로 열어둘 것, 다만 매번 웹 검색으로 경쟁강도 확인 먼저.
- localStorage 기반 진행률 저장은 브라우저/기기별로 분리 저장됨(동기화 안 됨) — 사용자가 여러 기기에서 확인하고 싶어할 경우 계정 시스템 없이는 한계가 있음을 인지해둘 것(별도 요청 없으면 현재 방식 유지).
- **CSS 스코프 교훈(위 버그 수정 항목 참고)을 앞으로도 계속 지킬 것** — 새 레이아웃이나 새 컴포넌트를 만들 때 여러 페이지 타입에서 재사용될 가능성이 있다면 처음부터 `css/style.css`에 스코프 없이 넣을 것, 특정 레이아웃 파일 안에 스코프해서 나중에 재사용성 문제가 반복되지 않도록.

### 세션 M (계속) — 🚨 실제 배포 장애: GitHub Pages 빌드 실패 + 원인 규명 (7/17)

**사고 개요**: Checklists 신규 섹션 커밋(80fa9e1)을 push한 직후 GitHub Pages 빌드가 **실패**하기 시작했고, 몇 시간 동안(사용자가 "push에서 뭐가 문제가 생긴거 같은데"라고 알려줄 때까지) **petpawcalc.com이 이전 버전(구버전)으로 멈춰있는 상태**였음. `git push` 자체는 매번 성공했기 때문에(로컬 git 관점에서는 아무 에러 없음) 이전까지는 이 문제를 전혀 인지하지 못하고 있었음 — **매우 중요한 사각지대**.

**원인**: `handover.md`가 **YAML front matter가 없는 순수 마크다운 파일**인데, GitHub Pages가 쓰는 Jekyll 환경에는 `jekyll-optional-front-matter` 플러그인이 항상 로드되어 있어서, front matter 없는 `.md` 파일도 자동으로 렌더링 가능한 "페이지"로 취급하고 **Liquid 템플릿 엔진으로 처리**해버림. 이번 세션에 handover.md의 QA 기록 부분에 문서화 목적으로 리터럴하게 적어둔 `{{ content }}`, `` `{% %}` ``(Liquid 태그 예시를 텍스트로 설명한 것)가 진짜 Liquid 문법으로 파싱 시도되면서, 특히 내용 없는 `{% %}`가 **Liquid 문법 오류**를 일으켜 전체 사이트 빌드가 크래시남. `README.md`/`Gemfile`/`Gemfile.lock`은 원래부터 `_config.yml`의 `exclude:` 목록에 있어서 안전했지만, **`handover.md`는 처음부터 이 목록에 빠져 있었던 게 근본 원인** — 지금까지는 단순히 handover.md 안에 우연히 `{{`나 `{%` 같은 문자열이 들어간 적이 없어서 문제가 드러나지 않았을 뿐, 잠재된 위험이었음.

**진단 과정**: `git push`가 성공해도 실제 배포(GitHub Pages 빌드)가 실패할 수 있다는 걸 이번에 처음 확인 — **앞으로는 push 후 반드시 GitHub Pages 빌드 상태까지 확인할 것** (아래 "작업 방식" 섹션에 체크리스트로 추가함). 진단은 GitHub API(`/repos/{repo}/pages/builds/latest`, `/repos/{repo}/actions/runs`)로 최근 빌드의 `conclusion`이 `failure`인지 먼저 확인 → 실패한 job의 check-run annotation에서 에러 로그 일부 확인(단, annotation 메시지는 앞부분에서 잘려서 실제 에러 지점이 안 보이는 경우가 많음, 이번에도 그랬음) → 로그 전문은 Azure Blob Storage로 리다이렉트되는데 이 도메인은 에이전트의 네트워크 화이트리스트에 없어 접근 불가 → **결국 실제 push를 통한 이진 탐색(bisection)으로 원인을 좁힘**: 의심되는 변경사항을 하나씩 되돌리며 재푸시 → GitHub Pages 빌드 결과 확인을 반복(총 3라운드: `_config.yml` scope 되돌리기 → 여전히 실패 → 체크리스트 인프라 전체 제거 → 여전히 실패 → `handover.md`를 `exclude:`에 추가 → **성공**, 이걸로 확정).

**부수적으로 확인된 사실**: 로컬 샌드박스에 `apt-get install jekyll` 등으로 **Jekyll 4.3.2를 설치해 로컬 빌드는 시도해봤지만 에러 없이 성공**해버림 — GitHub Pages는 `jekyll v3.10.0`을 정확히 고정해서 쓰는데(`github-pages` gem이 버전을 강제 고정), 로컬에는 rubygems.org 접근이 막혀 있어 동일 버전 설치가 불가능해 로컬 재현이 안 됐음. **로컬 Jekyll 빌드가 성공해도 GitHub Pages 빌드가 실패할 수 있다는 걸 인지할 것** — 완전히 신뢰할 수 있는 사전 검증 수단이 아님.

**수정**: `_config.yml`의 `exclude:` 목록에 `handover.md` 추가(README.md/Gemfile과 동일하게 사이트 빌드에서 완전히 제외). 추가로 handover.md 본문에서 리터럴 `{{ }}`/`{% %}` 표현은 전부 우회 서술로 변경(방어적 조치 — exclude 처리로 이미 근본 해결됐지만, 혹시 나중에 exclude 목록에서 실수로 빠지더라도 재발하지 않도록).

**다음 세션부터 반드시 지킬 것 (작업 방식에도 반영)**:
1. **`git push` 성공 = 배포 성공이 아니다.** push 후 반드시 GitHub Pages 빌드 상태를 확인할 것 — `curl -H "Authorization: Bearer $TOKEN" https://api.github.com/repos/canghun13/petpawcalc/pages/builds/latest`로 최신 빌드의 `status`/`error` 필드를 확인하거나, `/actions/runs?per_page=1`로 가장 최근 run의 `conclusion`이 `success`인지 확인. 매 세션 마지막 push 후 이 확인을 빠뜨리지 말 것.
2. **front matter 없는 `.md` 파일을 새로 만들 때는 반드시 `_config.yml`의 `exclude:`에 추가할 것** (또는 front matter를 넣어 명시적으로 페이지로 관리할 것). 현재 exclude 목록: `README.md`, `handover.md`, `Gemfile`, `Gemfile.lock`. **`llms.txt`는 절대 exclude에 넣지 말 것** — `.txt` 확장자라 `jekyll-optional-front-matter` 플러그인의 대상이 아니라 애초에 안전하고(이번 사고와 무관), 무엇보다 `llms.txt`는 `petpawcalc.com/llms.txt`로 **공개 서빙되어야 하는 파일**이라 exclude에 넣으면 그 자체로 기능이 깨짐(실제로 이번에 실수로 넣었다가 바로 되돌림 — `.md` 확장자 파일과 `.txt` 확장자 파일을 혼동하지 말 것).
3. **문서(handover.md 등) 안에 Liquid 문법 예시를 적을 때는 리터럴 `{{ }}`/`{% %}`를 절대 쓰지 말 것** — 코드가 아니라 설명 텍스트로 풀어 쓸 것 (예: "이중 중괄호 문법" 같은 서술로 대체). exclude 처리로 근본 해결됐지만 습관화할 것.
4. **GH Pages는 Jekyll 3.10.0에 고정**돼 있고 로컬에서 동일 버전 재현이 안 됨(rubygems.org 네트워크 차단) — 로컬 빌드 성공을 과신하지 말 것. 의심스러운 변경은 실제 push 기반 이진 탐색이 가장 확실한 검증 수단임을 기억할 것.

---

### 세션 N — GSC 7/20 데이터 분석 + 체중감량 계산기 확장(기존 자산 강화) + 신규 카테고리 후보 2건 조사 (7/20, 주간 작업)

사용자 요청 핵심: 밀린 주간 작업 진행. (1) 신규 GSC(Search Console + Analytics) 내보내기 확인 후 신규/보강 판단, (2) 신규 콘텐츠는 기존 파일 중복 체크 + 웹 검색 경쟁강도 확인 + 롱테일 키워드 전략, (3) AI검색은 도메인 권위보다 콘텐츠(문제해결·비교분석)가 중요하다는 트렌드를 신규뿐 아니라 보강에도 반영, (4) AdSense 수익화 관점 우선순위 판단, (5) 대시보드 없이 텍스트로만 보고, (6) 작업 후 handover.md 갱신 후 같이 push.

**1. GSC 데이터 분석 (Coverage + Performance, 지난 3개월 누적 / GA는 6/22~7/19)**

- **Coverage 미색인 수치가 세션 J(7/15) 이후 4개 데이터 포인트 연속 완전히 동일함 — 발견됨-미색인 15개 + 크롤링됨-미색인 6개 = 21개, 세션 J→L→M→이번 전부 21개로 변화 없음.** 세션 F·H 때 2세션 연속 정체(38개)됐던 것보다 훨씬 긴 정체 — 이번 세션부터는 "Coverage 리포트 집계 지연" 가설보다 "실제로 정체" 가능성에 무게를 두는 게 맞다고 판단. **사용자에게 개별 URL 재크롤 요청("색인 생성 요청" 버튼, GSC UI)을 적극 권유할 시점.** 에이전트는 GSC API 접근 권한이 없어 직접 요청 불가 — 아래 "미노출 URL" 목록 중 우선순위 높은 것부터 사용자가 직접 눌러보는 걸 권장.
- **Performance 페이지별 노출 대조로 "미노출 추정 URL"을 다시 역산(방법은 세션 J와 동일, trailing slash 포함 매칭)**: 사이트 전체 URL 66개 중 Performance에 노출이 잡힌 건 35개, 나머지 31개가 미노출 추정. 이 중 체크리스트 3개+인덱스, `flea-tick-prevention-cost`(post+tool), `kitten-weight-chart-by-breed-size`는 전부 세션 M(7/17)에 만든 지 3일밖에 안 된 페이지라 미노출이 당연함 — 제외하고 보면:
  - **세션 J에서 FAQ 가시화까지 마쳤던 미색인 tool 7개 중 5개가 이번에도 여전히 노출 0**: `annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `cat-vet-visit-scheduler`, `dog-heat-cycle-calculator`, `dog-pregnancy-calculator`, `pet-grooming-cost-calculator`, `spay-neuter-cost-calculator` — 이 중 온페이지 요인(FAQ 가시성)은 이미 다 고쳤는데도 세션 J(7/15)부터 지금까지 5일 이상 그대로. 특히 `dog-pregnancy-calculator`/`cat-pregnancy-calculator`는 세션 M에서 "진단방법 비교표"까지 추가했는데도 미노출 — **온페이지 콘텐츠 보강만으로는 안 되는 구간에 들어선 것으로 보이고, 위 Coverage 정체와 함께 재크롤 요청이 필요한 핵심 근거.**
  - `cat-quality-of-life-calculator`(tool)도 미노출 — 짝 포스트 `cat-quality-of-life-assessment`는 노출 2건 있음(비대칭).
  - blog 쪽 미노출은 대부분 세션 B 날짜조작 수정(7/10) 이전 작성 포스트라는 기존 가설과 일치하는 오래된 포스트들(`dog-age-human-years` 등) — 이 패턴은 세션 H/J 이후 변화 없음.
- **Performance 쿼리 데이터의 새로운 신호 — "maine coon weight predictor"**: 세션 M에서 만든 `kitten-weight-chart-by-breed-size`(작성 3일 차) 관련 쿼리가 **벌써 17위·클릭 1건**으로 잡힘. 신생 페이지치고 이례적으로 빠른 반응이고, 정확 문구("weight predictor")가 페이지 본문에 없었던 걸 발견해 이번 세션에 보강함(아래 3번 참고) — 저경쟁 롱테일 하나가 실제로 통하기 시작한 첫 사례라 다음 세션에서 순위 변화를 꼭 확인할 것.
- **`what-to-feed-pregnant-dog`(101노출대) 자기잠식 의심은 이번에도 미확정 — 세션 H부터 5세션째 열린 이슈.** GSC 웹 UI 페이지×쿼리 교차확인 없이는 계속 확정 불가. 사용자가 직접 GSC UI에서 두 URL을 필터링해 확인해주지 않는 한 이 항목은 계속 "보류"로 열어둘 수밖에 없음 — 다음에도 사용자가 대신 스크린샷 등으로 알려주지 않으면 "확정 불가로 공식 종결" 처리 권장(세션 M 마지막 항목에서 이미 이 옵션이 언급됐었음).

**2. 신규 카테고리 후보 조사 (세션 M이 남긴 파이프라인 2건 웹 검색으로 마무리)**

- **첫해 입양 비용 계산기 (annual-pet-cost-calculator와 다른 앵글) — 레드오션 확정, 기각**: 웹 검색 결과 CalcBee의 "Kitten First Year Cost Calculator" 전용 페이지, petcost-calculator.com(300+ 품종별 첫해/평생 비용 리포트), breedtools.com("Cost of Owning a Dog Calculator" — first year vs ongoing 브레이크다운 포함), calcuja.com(세션 I에서 이미 확인된 경쟁사, dog/cat/rabbit 첫해 비용까지 다룸) 등이 이미 이 앵글을 깊게 다루고 있음. 게다가 사이트에 이미 `annual-pet-cost-calculator`가 있어 첫해 비용 전용 신규 페이지는 자기잠식 위험도 있음 — 기각.
- **체중감량/칼로리 결핍 계산기 — 세션 M 평가(권위 있는 경쟁자 있음)보다 더 포화된 것으로 재확인**: World Pet Obesity Association과 Association for Pet Obesity Prevention 둘 다 RER/MER 기반 체중감량 계산기·단계별(step-based) 감량 플랜 도구를 무료로 제공 중이고, Pet Nutrition Alliance도 수의사 전용 버전을 운영. 상업 경쟁사도 petcalorie.com(290+ 품종 DB, DVM 감수 명시)까지 가세 — **완전 신규 페이지로는 승산이 낮다는 세션 M의 판단이 재확인됨.**
- **판단**: 신규 페이지 대신 세션 M이 제안했던 대로 **기존에 이미 노출·색인이 있는 `pet-food-calorie-calculator`를 체중감량 모드로 확장**하는 저위험 접근으로 진행(아래 3번). 새 URL을 만들지 않으니 위에서 확인한 "미노출 문제"에 페이지 하나를 더 얹는 리스크도 없음.

**3. 실제 진행한 작업**

- **`tools/pet-food-calorie-calculator.html` 체중감량 모드 신규 추가**(신규 페이지 아님, 기존 지표 있는 페이지 확장):
  - "Goal" 선택(현재 체중 유지 / 체중 감량)을 추가, 감량 선택 시 목표/이상 체중 입력 필드가 나타나고 생애주기·활동량·중성화 필드는 숨겨짐(감량 계산은 목표체중 기반 RER 방식이라 해당 입력이 불필요 — 경쟁사인 WPOA/APOP가 실제로 쓰는 "목표체중 RER × 1.0" 방식을 그대로 채용, 웹 검색으로 확인한 공식).
  - 결과에 안전한 감량 속도(개 월 3~5%, 고양이 월 1~2% — 복수 수의사 단체 소스로 확인) 기준 예상 소요 기간을 함께 표시.
  - **AI검색 대응 콘텐츠 신규 추가(사용자 이번 세션 지시 반영)**: "Two Ways Vets Calculate Weight-Loss Calories" **비교표**(목표체중 RER 방식 vs 퍼센트 감량 방식, 각각 어떤 케이스에 맞는지), "Why Isn't My Pet Losing Weight?" **문제해결형 체크리스트**(간식 과다·타인 급여·오래된 체중값·정체기·갑상선저하증 등 원인별로 정리).
  - FAQ 4개 신규(스키마+본문 1:1): "Is there a dog or cat weight loss calculator?", "How fast should my dog/cat lose weight safely?"(고양이는 hepatic lipidosis 위험 명시 — 웹 검색으로 확인한 사실), "Why isn't my pet losing weight even though I'm feeding less?".
  - 헤더 문구·meta description에도 "weight-loss" 문구 반영(정확 문구 노출, 세션 C 교훈 적용).
- **`dog-weight-calculator.html`/`cat-weight-calculator.html`에 "ideal weight calculator" 정확 문구 FAQ 각 1개 추가**: "ideal dog weight calculator"(8노출)·"ideal cat weight calculator"(1노출)·"dog ideal weight calculator"(2노출) 등 근접 변형 쿼리 합계 11노출에 대응, 정확 문구가 본문에 없었던 걸 보강(세션 C 패턴 재적용).
- **`kitten-weight-chart-by-breed-size` 포스트에 "maine coon weight predictor" 정확 문구 FAQ 1개 추가**: 신생 페이지인데도 벌써 17위·클릭 1건 나온 쿼리라 우선순위 높게 판단, front matter `faqs:`와 본문 양쪽에 동일 질문("Is there a Maine Coon weight predictor?") 추가.
  - **⚠️ 이 작업 중 실수 발생 및 즉시 수정**: str_replace로 FAQ 항목을 추가하면서 front matter를 닫는 `---` 구분자를 실수로 함께 지워버림(front matter가 안 닫혀서 YAML 파싱 자체가 깨지는 상태였음). **commit 전 QA 단계에서 발견해 바로 복구** — 실서비스에 반영된 적은 없음. **교훈: front matter 배열(`faqs:` 등) 끝부분에 str_replace로 새 항목을 추가할 때는 old_str/new_str에 뒤따르는 `---` 구분자까지 반드시 포함시킬 것 — 배열 마지막 항목 바로 뒤에 무엇이 오는지(닫는 `---`인지 다음 필드인지) 매번 확인 후 편집.** 세션 M의 Liquid 문법 배포 장애와는 다른 유형이지만, "handover.md 등 문서 편집 시 안전장치"뿐 아니라 "콘텐츠 파일의 YAML 편집 시에도 종결자 보존을 매번 명시적으로 확인할 것"을 체크리스트에 추가함(아래 5번 참고).

**4. AdSense 수익화 관점 우선순위 판단**

- 클릭 자체가 여전히 극소수인 단계라(사이트 전체 누적 클릭 한 자릿수 수준 유지), 이번 세션도 **"신규 페이지보다 이미 노출/색인 있는 자산 강화"** 원칙을 유지 — 실제로 신규 URL은 0개 추가(체중감량 모드는 기존 페이지 확장), 대신 이미 지표가 있는 3개 페이지(calorie calculator, dog/cat-weight-calculator, kitten-weight-chart)를 보강.
- **Coverage 21개 정체가 4세션 연속 이어지는 것과, FAQ 가시화까지 마친 tool 5개가 여전히 미노출인 것은 온페이지 작업만으로는 더 이상 해결이 안 되는 구간에 들어섰다는 신호** — 다음 세션 최우선 순위는 콘텐츠 보강이 아니라 **사용자가 GSC UI에서 개별 URL 재크롤을 직접 요청하는 것**. 온페이지 보강은 계속하되, 이 부분은 콘텐츠로 해결할 수 있는 한계에 도달했다고 명확히 보고.
- "maine coon weight predictor"처럼 신생 페이지의 롱테일 쿼리가 3일 만에 클릭까지 나온 사례는 **롱테일 전략이 실제로 작동하고 있다는 첫 정량적 근거** — 이런 신호가 나오면 해당 정확 문구를 즉시 본문에 반영해 강화하는 게(이번 세션에 한 것처럼) 신규 페이지 제작보다 훨씬 빠르고 리스크 낮은 ROI라는 걸 다음 세션에도 원칙으로 유지.

**5. QA**

- 전체 `_posts/*.md`(33개) + `tools/*.html`·`checklists/*.html`(27개) front matter YAML 파싱 전수 통과.
- 수정 파일 3개(`pet-food-calorie-calculator`, `dog-weight-calculator`, `cat-weight-calculator`) JSON-LD FAQPage 스키마-본문 h3 1:1 매칭 코드로 확인(9/9, 5/5, 5/5), div 개수 매칭(15/15, 15/15, 18/18), table/tr/thead/tbody 태그 매칭(신규 비교표).
- `kitten-weight-chart-by-breed-size` front matter 종결자 사고 발견 즉시 복구 후 재검증(YAML 파싱 성공, FAQ 스키마-본문 7/7 매칭 확인).
- 전체 저장소(post+tool+checklist+index+header+footer+llms.txt) 링크 재스캔(trailing slash 무관 매칭) — 깨진 링크 0건.
- slug/permalink 전체 중복 검사(포스트 33개, tool/checklist 25개) — 중복 없음.
- `index.html`/`tools/index.html`의 tool-card 개수(22) = 실제 `tools/*.html` 파일 개수(22) 일치 확인 — 이번 세션은 신규 URL을 만들지 않았으므로 공통 파일(index/footer/llms.txt) 동기화 작업 자체가 불필요했음(고아 페이지 리스크 없음).

**다음 세션에서 확인할 것**:
- **Coverage 21개가 5번째 데이터에서도 그대로면, "관찰"이 아니라 사용자에게 개별 URL 재크롤 요청을 명확히 권유할 것** — 특히 `dog-pregnancy-calculator`/`cat-pregnancy-calculator`/`annual-pet-cost-calculator`/`cat-vet-visit-scheduler`/`dog-heat-cycle-calculator`/`pet-grooming-cost-calculator`/`spay-neuter-cost-calculator`/`cat-quality-of-life-calculator` 8개 tool 우선순위.
- 이번 세션 보강한 3개 페이지(calorie calculator 체중감량모드, dog/cat-weight-calculator ideal weight FAQ, kitten-weight-chart maine coon predictor FAQ)의 다음 GSC 데이터에서 노출/순위 변화 확인.
- "maine coon weight predictor" 순위가 17위에서 더 개선되는지, 그리고 이 신호가 "신생 페이지의 저경쟁 롱테일이 조기에 반응한다"는 가설을 뒷받침하는 재현 사례로 이어지는지 계속 관찰.
- `what-to-feed-pregnant-dog` 자기잠식 의심(5세션째 미확정) — 사용자가 GSC UI 크로스 체크를 해줄 수 없다면 다음 세션에 "확정 불가로 보류 종결" 처리를 제안할 것.
- GA 데이터(6/22~7/19)는 이번에 받았지만 신규/보강 판단에 직접 쓸 만한 신호는 없었음(활성 사용자 61명, 유입은 여전히 (direct)/pitchwall.co/Findly.tools 등 런칭 디렉토리 위주, organic은 bing 3명·google 2명 수준) — AI 검색엔진(ChatGPT/Perplexity 등)발 유입은 이번 GA 리포트의 소스/매체 목록에서 식별되지 않음(있었다면 referral로 잡혔을 것). 다음 세션에도 계속 확인 필요.
- **문서/콘텐츠 파일 편집 시 종결자 보존 확인을 QA 체크리스트에 정식 추가**: front matter의 배열형 필드(`faqs:` 등) 끝에 새 항목을 str_replace로 추가할 때, old_str/new_str 양쪽에 뒤따르는 `---` 구분자(또는 다음 필드)까지 포함해서 편집 전후 구조가 그대로 보존되는지 diff로 확인할 것 — 이번 세션에 실제로 한 번 놓쳤다가 QA 단계에서 발견(3번 항목 참고).

### 세션 N (계속) — 사용자 리포트 버그 수정: cat-weight-calculator 품종별 체중표 모바일 반응형 깨짐 (7/20)

세션 N 작업물 배포 직후 사용자가 396px 모바일 뷰 스크린샷으로 `cat-weight-calculator.html`의 "Typical Healthy Weight Ranges by Breed" 표가 반응형으로 안 잡힌다고 리포트.

**원인**: 이 표는 세션 M에서 만들어 전역 적용한 `.table-wrapper` 클래스(`css/style.css`)를 쓰지 않고, 그보다 오래된 인라인 스타일(`padding: 10px 14px` 고정)로 만들어져 있었음 — **세션 M의 table-wrapper 전역 적용 작업(session M 항목 참고)이 `class="table-wrapper"`를 쓰는 표들만 대상으로 했기 때문에, 인라인 스타일로 따로 만들어진 이 레거시 표는 그 작업에서 완전히 누락됐던 것**. `.table-wrapper` 클래스에는 `@media (max-width: 600px)`에서 padding/font-size를 축소하는 규칙이 있는데 이 표엔 그게 없어서, 3컬럼(Breed/Female/Male) + 긴 텍스트("Domestic Shorthair / Mixed")가 좁은 화면에서 제대로 줄어들지 않고 깨짐.

**수정**: 인라인 스타일을 전부 제거하고 공용 `.table-wrapper` 패턴(다른 페이지들과 동일)으로 교체.

**부수 발견 (다음 세션 확인 필요)**: 전체 저장소를 `<table` 태그 기준으로 재스캔한 결과 같은 인라인 스타일 패턴(class="table-wrapper" 미사용)의 표가 `annual-pet-cost-calculator.html`, `pet-insurance-cost-estimator.html`에도 있음 — 단 이 둘은 JS로 동적 생성되는 **2컬럼(라벨+금액) result-box 내부 표**라 컬럼 수·텍스트 길이가 훨씬 짧고 현재까지 신고된 증상도 없음. `.table-wrapper` 클래스는 `min-width: 480px`를 강제하는데, 이 두 표가 들어가는 `result-box`는 `.tool-box`(`padding: 32px`) 안에 있어 모바일에서 480px보다 훨씬 좁은 게 거의 확실 — 그대로 적용하면 지금은 없는 불필요한 가로 스크롤바가 새로 생길 위험이 있어 이번엔 보류. **다음 세션에서 이 두 페이지도 실제 모바일 스크린샷으로 확인 후, 필요하면 `.table-wrapper`를 그대로 쓰지 말고 이 2컬럼 result 표 전용의 더 가벼운 반응형 규칙(예: 좁은 화면에서 padding만 줄이는 별도 클래스)을 만들 것.**

**교훈(체크리스트에 반영)**: `.table-wrapper` 같은 공용 CSS 클래스를 "전체 적용 완료"로 표시할 때는 **`class="table-wrapper"` 문자열로 검색하지 말고 `<table` 태그 자체로 전수 검색**해야 함 — 클래스를 안 쓰고 인라인 스타일로 따로 만들어진 표는 클래스명 검색으로는 잡히지 않음(이번에 실제로 이렇게 놓친 사례). 앞으로 "표 관련 작업 완료" QA 항목에는 `class="table-wrapper"` 검색이 아니라 `<table` 태그 전수 검색 + 각각이 table-wrapper로 감싸져 있는지 확인하는 스크립트를 표준으로 쓸 것.

**QA**: div(18/18), table/tr/thead/tbody/th/td 태그 매칭, JSON-LD 2개 유효성, FAQ 스키마-본문 1:1 매칭(5/5) 유지 확인, front matter YAML 파싱 통과. 커밋 → push → GitHub Pages 빌드 `built` 확인(에러 없음, 커밋 해시 일치).

---

### 세션 O — ⚠️ 경쟁 지형 대전환 확인 + 신규 클러스터 "훈련(Training)" 추가 (7/22)

사용자 요청: 오늘은 신규 콘텐츠 우선(클러스터가 먼저, 그래야 롱테일이 더 나온다는 논리) + 공격적으로, 단 경쟁사보다 더 디테일하게 만들어서 이기는 전략. 대시보드 없이 텍스트 분석만.

**⚠️ 가장 중요한 발견 — pet-calculator 니치의 경쟁 지형이 최근 몇 주 사이 완전히 바뀜.** 앞으로 모든 신규 키워드 조사에서 이 경쟁사 목록을 최우선으로 체크할 것:

- **furcalc.com** — 개/고양이/수족관/가금류/파충류/축산까지 **167개 이상**의 계산기를 보유한 대형 경쟁사. "DVM 검수", AAFCO/NRC/AKC/Merck 수의학매뉴얼 출처 인용까지 갖춤. 우리 사이트의 거의 모든 카테고리(체중/나이/칼로리/임신/예방접종)와 겹치고, 우리가 없는 것도 다수(초콜릿 독성, 물 섭취량, 크레이트 사이즈, 배변훈련, 산책거리/속도, 기대수명, 리터/구충제 용량)까지 보유. 단, **콘텐츠가 전반적으로 얕음** — 공식 하나 + 반복되는 "Why this next" 크로스프로모 박스 위주의 정형화된 패턴(AI 대량생성 느낌). 우리가 "디테일로 이긴다"는 전략의 핵심 타겟.
- **calcbee.com** — 다마리반려동물 비용, 펫디파짓vs펫렌트 계산기 등 보유 (기존에도 알려진 경쟁사, 범위 계속 확장 중)
- **calculatorsfordogs.com** — 응급실비용, 크레이트사이즈(IATA 항공규격까지), 월핑박스사이즈 계산기 등 개 전문 계산기 사이트
- **vetcostcalc.com** — 주(state)별·30개 이상 시술별 수의사 비용 추정, 도시별 비교까지 갖춘 정교한 전문 사이트, 임베드 위젯까지 제공
- **kittycalcs.com, superpawculators.com** — 고양이 특화 계산기(리터, 그로스, 임신 등)
- **dogsizeguide.com, mylittleandlarge.com, puppygrowthcalculator.com, thepetbench.com, petcratesdirect.com** — 크레이트 사이즈만 8곳 이상이 경쟁 중인 완전 레드오션

**오늘 기각한 후보 (전부 위 경쟁사가 이미 보유)**: 강아지 배변훈련 계산기(furcalc, 단독 — 그래도 얕아서 채택함, 아래 참고), 크레이트 사이즈 계산기(8곳+), 2번째 반려동물/다마리가구 비용 계산기(calcbee + AKC/Trupanion/Rover 가이드까지), 고양이 리터/급수량 계산기(furcalc+kittycalcs+superpawculators 3중), 응급실 비용 계산기(calculatorsfordogs+vetcostcalc), 펫디파짓/펫렌트 계산기(calcbee+rentlatefee.com), 월핑박스 사이즈 계산기(calculatorsfordogs, 게다가 브리더 한정 수요라 우선순위 낮음), 반려동물 상실/그리프 지원 콘텐츠(계산기 경쟁자는 없지만 RSPCA·대학 수의대 등 대형 기관 콘텐츠가 이미 장악, 계산기 포맷과도 안 맞고 애드센스 수익화도 약함 — 사이트 정체성과 안 맞아 보류).

**신규 클러스터로 채택: 훈련(Training) — 개/고양이 페어링**
- 근거: 강아지 쪽은 furcalc 단 1곳만 있고 그마저 "나이+1시간" 공식 하나만 제공하는 얕은 버전(품종크기별 차이, 주/야간 차이 없음) — 디테일로 이길 여지가 명확함. 고양이 쪽(리터훈련 타임라인, 리터박스 "부피/비용" 계산기가 아니라 "행동/훈련 타임라인" 앵글)은 **계산기 경쟁자 0곳** — PetMD/Chewy/Purina/Hill's 등 가이드 글만 있고 인터랙티브 툴은 없음.
- 기존 예방접종 스케줄 계산기(사회화 시기=접종 시기)와 자연스럽게 교차링크되는 것도 채택 이유.

**신규 파일 (2개, dog/cat 페어링 원칙 유지)**:
1. `tools/puppy-potty-training-calculator.html` — 나이(주/개월 선택) + 예상 성견 크기(toy/medium/large) + 훈련방식(crate/pad/mixed) 입력 → 주간/야간 방광보유시간 분리 계산, 하루 배변브레이크 횟수, 트리거별(기상/식후/낮잠후/놀이후) 체크리스트, 품종크기별 하우스트레이닝 완료 예상시기(토이종 9-12개월 vs 대형 6-8개월) 테이블. **AI검색 대응 콘텐츠**: 크레이트훈련 vs 패드훈련 비교표, "6개월인데 왜 아직도 실수하나" 원인별 문제해결 섹션(스케줄 미조정/환경변화/감독공백/사후처벌/의학적원인/품종기대치 오해). FAQ 6개.
2. `tools/kitten-litter-training-timeline.html` — 주령 입력(+가구 내 고양이 수) → 단계별(3주 미만/3-4주/5-8주/9-16주/4-6개월/6개월+) 기대행동·박스크기·리터종류 안내, n+1 박스개수 규칙 자동계산. **비교분석**: 클럼핑vs논클럼핑(10주 미만 삼킴위험 명시), 커버드vs오픈박스 비교표. **문제해결**: "리터박스를 안 써요" 원인을 설정/영역다툼/환경변화/의학적 4갈래로 분류. FAQ 6개.

**교차링크(양방향 처리)**: 신규 2개 → 기존 예방접종계산기/체중계산기/체크리스트로 링크 추가. 역방향으로 `dog/cat-vaccination-schedule-calculator.html`, `checklists/new-puppy-checklist.html`, `checklists/new-kitten-checklist.html`에도 신규 훈련 툴 링크를 추가해 넣음 — 새 페이지가 고아 페이지가 되지 않도록 기존 강한 페이지에서 들어오는 링크를 처음부터 확보.

**사이트 공통 파일 동기화**: `index.html`, `tools/index.html`(검색용 data-title/desc/tags 속성 포함), `_includes/footer.html`, `llms.txt` 전부 갱신. "New" 뱃지를 `flea-tick-prevention-cost-calculator`에서 신규 2개로 이동(사이트는 최신 항목에만 New 뱃지를 붙이는 관행).

**QA**: 전체 `_posts`+`tools`+`checklists`(62개) front matter YAML 전수 통과, JSON-LD 오류 0건, 신규 2개 FAQ 스키마-본문 1:1 매칭(6/6, 6/6), tool-card 개수 index.html/tools/index.html 모두 24개로 실제 파일과 일치, 전체 링크 재스캔 0건 깨짐, permalink 중복 없음. **JS 계산 로직은 node로 직접 실행해서 FAQ에 명시한 수치(2개월=3시간, 4개월=5시간 등)와 실제 계산 결과가 일치하는지까지 검증함** — 이번 세션에 새로 도입한 검증 방식, 앞으로 계산기형 신규 툴을 만들 때 표준 QA 단계로 포함시킬 것.

**부수 발견**: `dog-cat-dental-cleaning-cost` 블로그 포스트에 이미 "무마취 스케일링을 주요 수의학 단체가 반대하는 이유"가 언급돼 있음을 확인 — 지난 세션 중반에 "무마취 vs 마취 덴탈클리닝 비교"를 신규 롱테일 후보로 검토했었는데, 이미 부분적으로 다뤄지고 있어 완전 신규는 아님. 다음에 이 앵글을 확장하려면 기존 포스트 내용부터 먼저 확인할 것.

**다음 세션에서 확인할 것**:
- 오늘 만든 훈련 클러스터 2개의 GSC 노출/색인 여부 확인(신규라 최소 1-2주는 필요).
- **사용자가 오늘 "기존 자산 롱테일도 다 할거다"라고 했는데 시간상 신규 클러스터까지만 진행함 — 다음 세션(또는 이어지는 대화)에서 기존 자산 롱테일 파고들기를 이어서 할 것.**
- 훈련 클러스터에 동반 블로그 포스트(예: "Puppy Potty Training Timeline: How Long It Really Takes")를 페어링할지 검토 — 지금은 tool 페이지 자체에 비교/문제해결 콘텐츠를 충분히 넣어서 급하지 않지만, 다른 클러스터들처럼 tool+post 페어링이 사이트 관행이라 트래픽 보고 판단.
- furcalc.com 등 위 경쟁사 목록은 앞으로 매 키워드 조사 세션마다 반복 체크할 것 — 확장 속도가 빨라서(관찰된 페이지들이 대부분 "Updated 2026-05-16" 근처로 최근 갱신됨) 몇 주 전엔 비어있던 자리가 금방 채워질 수 있음.

---

### 세션 O (계속) — 강아지 동반 블로그(Potty Training Regression) 추가, 고양이는 보류 (7/22)

사용자가 "강아지 쪽은 할 수 있는 거 다 진행, 고양이는 강아지 끝나고 다시 보자"고 요청. 강아지 배변훈련 계산기의 롱테일 블로그 후보를 추가로 4개 조사:

1. **Potty Training Regression** (4-6개월/7-9개월 재발) — **채택**. 경쟁자가 SpiritDog·Sniffspot·Woofz·Zigzag·AlphaPaws 같은 소규모 훈련서비스 블로그뿐이고 AKC/Chewy/WebMD급 대형 브랜드나 pet-calculator 경쟁사는 이 앵글을 다루지 않음.
2. **품종별 하우스트레이닝 기간** ("how long by breed size") — 기각. SpiritDog, Vety, Rover, Chewy, Sniffspot, USServiceAnimals 등이 이미 두껍게 커버 + **우리 계산기 툴 자체 콘텐츠와도 내용이 겹쳐서** 블로그로 따로 만들 실익이 낮음.
3. **흥분성/복종성 배뇨** (excited/submissive urination) — 기각. AKC, Chewy, WebMD, Preventive Vet, Four Paws, Pupford 등 대형 브랜드가 이미 장악. 애초에 하우스트레이닝 실패가 아니라 별개의 감정적 반응이라 우리 계산기 툴과의 연결성도 약함.
4. **야간 배변훈련** ("sleep through the night") — 기각. Rover, Chewy, Beco, Bulldogology, Suburban K9, PiddlePatch 등이 이미 두껍게 커버.

**신규 파일**: `_posts/2026-07-22-puppy-potty-training-regression.md` — 4-6개월/7-9개월 두 재발구간을 표로 구조화, 행동적 원인 vs 의학적 원인(UTI 등) 구분표, 6단계 리셋플랜, FAQ 6개. `puppy-potty-training-calculator.html`에서 이 포스트로, 포스트에서 계산기로 양방향 링크.

**⚠️ 기술적 이슈 발견 (중요, 앞으로 블로그 포스트에 표 넣을 때마다 적용할 것)**: 처음에 표를 `<div class="table-wrapper">` + 마크다운 테이블 조합으로 넣었다가, QA 단계에서 **이 사이트의 kramdown 설정에 `markdown="1"` 속성이 없어서 raw HTML div 안의 마크다운 테이블이 처리 안 될 위험**을 발견함(`_config.yml`에 별도 kramdown 옵션 없음 = 기본값 사용, 기본값은 raw HTML 블록 내부를 마크다운으로 처리하지 않음). 기존 블로그 포스트(`flea-tick-prevention-cost.md`)를 확인해보니 전부 `table-wrapper` div 없이 **순수 마크다운 테이블만** 쓰고 있었음 — 이번 포스트도 동일하게 순수 마크다운 테이블로 바꿔서 회피함. **앞으로 블로그 포스트(`_posts/`)에 표를 넣을 때는 절대 `<div class="table-wrapper">`로 감싸지 말 것 — tool 페이지(`tools/`, HTML 파일)에서만 이 패턴을 쓸 것.** 만약 블로그에서도 반응형 표 스타일이 필요하다고 판단되면, 먼저 로컬에서 `markdown="1"` 속성 추가 후 실제 빌드로 검증하거나, 순수 HTML `<table>` 태그로 직접 작성하는 방식을 검토할 것 — 마크다운 문법을 raw div 안에 그대로 넣는 방식은 검증 없이 쓰지 말 것.

**QA**: 전체 63개 파일 YAML 통과, JSON-LD 오류 0, slug 중복 없음(34개), front matter-본문 FAQ 1:1 매칭(6/6), 링크 재스캔 0건. 커밋 → push → GitHub Pages 빌드 `built` 확인.

**다음(고양이)**: 사용자가 "강아지 끝나면 고양이 다시 보자"고 했음 — 이전에 조사한 3개 각도(리터박스 안써요/리터를 먹어요/나이든고양이 리터훈련)는 전부 Hepper/Best Friends/IAMS/Hill's/PetMD/Rover/Cats.com/Lemonade급 대형 브랜드가 장악한 상태라 재검토 필요. 고양이 전용으로 더 좁은 각도(예: 다마리 가정에서의 영역다툼형 리터박스 회피, 이사/이사 후 재훈련 등)를 다음에 조사할 것.

---

### 세션 O (계속) — ⚠️ 전략 전환: "완벽한 무경쟁"보다 "페이지 수" 우선 (7/22)

**배경**: 세션 O 후반부에 기존 클러스터 강화용 신규 키워드를 GSC → 영어 웹서치 → 한국어(네이버) 검색 → 포럼(레딧류)까지 방식을 바꿔가며 총 15개 이상 조사했으나(고양이 리터훈련 관련 5개 + 치석관리비교/토끼나이계산기/간식10%룰/성견입양체크리스트/강아지목욕주기/저체중강아지/생식비율계산기/펫보딩비용 등) 전부 대형 브랜드나 furcalc 같은 전용 계산기 사이트가 이미 장악한 상태였음. 에이전트가 "완벽하게 무경쟁인 키워드만" 고집하며 계속 기각하자, **사용자가 명확히 방향을 수정**: "우리 2달 넘어가는데 페이지 수 너무 적어 승부 자체가 안 된다. 이대로 가면 도메인 폐쇄로 갈 수밖에 없다 — 경쟁이 있어도 롱테일로, 또는 우리 강점에 붙여서 진행해라."

**교훈(중요, 앞으로 계속 적용할 것)**: 신규 콘텐츠 판단 기준을 "경쟁자가 0곳" 에서 **"경쟁자가 있어도 우리만의 차별화 각도(주로 비용 계산)를 붙일 수 있으면 진행"** 으로 낮춤. 페이지 수 자체가 사이트의 존속과 직결된 문제라는 걸 이번에 명확히 인지함. 다음 세션들에서도 이 기준을 유지할 것 — 경쟁자 존재 자체를 기각 사유로 쓰지 말고, "우리가 뭘 다르게 할 수 있나"를 먼저 물을 것.

**신규 파일 4개 (이 새 기준으로 진행)**:
1. `tools/raw-feeding-calculator.html` — 생식(BARF/PMR) 계산기는 furcalc 포함 7곳 경쟁자가 있었지만, **전부 비율 계산만 하고 비용은 안 다룸** — 월간/연간 비용 추정을 붙여 차별화(그로서리/정육점벌크/프리미엄브랜드 3단계 비용 비교표 포함). 개/고양이 페어링, 80/10/10(PMR) vs 70/10/10+10%veg(BARF, 개 전용) 비교, FDA/AVMA 식중독균 경고, 전환 스케줄 포함.
2. `tools/pet-boarding-cost-calculator.html` — 경쟁자 다수(TrustedHousesitters, Yelp, CareCredit, HomeGuide, furcalc, AgentCalc 등) 있었지만, 우리 COST 클러스터 확장이자 예방접종계산기와의 자연스러운 교차링크(보딩 시설 대부분 접종증명 요구) 때문에 진행. 켄넬/펫호텔/럭셔리리조트/인홈시터 4개 옵션 + 공휴일 프리미엄(+22%) + 부가서비스 반영.
3. `_posts/2026-07-22-how-to-tell-if-dog-is-underweight.md`, `_posts/2026-07-22-how-to-tell-if-cat-is-underweight.md` — 기존 "과체중 판별" 포스트(개/고양이 둘 다 있음)의 반대편을 채워 **체중 클러스터를 완성**. 외부 경쟁(DogTime/AKC/Hill's/WebMD 등)은 있지만 우리 사이트 내부적으로는 완전히 새로운 콘텐츠(자기잠식 없음, 오히려 클러스터 완결성 강화). 사이트하운드 등 자연적으로 마른 견종 구분, 원인별 표, 안전한 체중증량 플랜. 고양이는 갑상선기능항진증/신부전 등 의학적 원인과 지방간(hepatic lipidosis) 위험을 강조.

**교차링크**: 신규 4개 전부 기존 강한 페이지(pet-food-calorie-calculator, annual-pet-cost-calculator, dog/cat-weight-calculator, 예방접종계산기)와 양방향 연결.

**사이트 공통 파일**: index.html/tools/index.html(검색용 data속성 포함)/footer.html/llms.txt 전부 동기화. New뱃지를 신규 2개(raw-feeding, pet-boarding)로 이동.

**QA**: 전체 67개 파일 front matter YAML 전수 통과, JSON-LD 오류 0, FAQ 스키마-본문 1:1 매칭(신규 4개 전부), slug/permalink 중복 없음(36/29개), tool-card 개수 일치(26=26=26), 전체 링크 재스캔 0건 깨짐. 계산기 2개는 JS 로직을 node로 직접 실행해 FAQ 명시 수치와 대조 검증(생식: 45lb 성견 PMR $3.5/lb → 월 $118, FAQ의 "$60-$150/month" 범위 안에 정확히 들어옴 확인).

**배포 이슈 발견 및 해결**: 이번 커밋(4개 신규 파일, 12개 파일 변경) push 후 GitHub Pages `/pages/builds/latest` API가 **약 4분 이상 이전 커밋 해시를 계속 반환**하며 새 빌드를 안 잡는 것처럼 보였음(웹훅 지연으로 추정 — 원격 저장소 자체는 `git ls-remote`로 정상 push 확인됨). **`git commit --allow-empty` + push로 빈 커밋을 만들어 재트리거하니 즉시(45초 내) 새 커밋 기준으로 정상 빌드됨.** 다음 세션에서 push 후 builds API가 몇 분째 이전 커밋에 머물러 있으면, 에러 상태가 아닌 이상 걱정하지 말고 이 방법(빈 커밋 재트리거)을 먼저 시도할 것 — 원격에 실제로 반영이 안 된 건 아니었음.

**다음 세션에서 반드시 확인할 것**:
- 이번 세션에 만든 6개 신규 페이지(훈련 계산기 2개+동반블로그, 생식계산기, 보딩계산기, 저체중 포스트 2개) 전부 GSC에 잡히는지 다음 데이터에서 확인.
- **페이지 수 확장은 이번 세션에 시작했을 뿐 — 다음 세션에도 "경쟁자 있어도 우리 강점(비용) 붙여서 진행" 기준으로 계속 신규 페이지를 늘려나갈 것.** 고양이 쪽 롱테일도 이 새 기준으로 다시 봐야 함(이전엔 무경쟁 기준으로 전부 기각했었음).
- 사이트 총 페이지 수 추이를 다음 세션 시작할 때 카운트해서 handover에 기록하는 걸 습관화할 것 (오늘 기준: tools 26 + posts 36 + checklists 3 = 65페이지, index 포함).

---

### 세션 O (계속) — 롱테일 재검증 후 타이터 검사 계산기 추가 (7/22)

사용자가 방금 만든 raw-feeding/pet-boarding 계산기에 대해 "경쟁 높은데 너무 막 진행한 거 아니냐, 롱테일로 경쟁도를 최대한 줄여야 한다"고 지적. 자체 평가 결과 인정: pet-boarding-cost-calculator는 롱테일화 없이 넓은 헤드키워드("pet boarding cost calculator")를 그대로 만든 것에 가까웠음. raw-feeding-calculator는 비용 추정을 붙여 어느 정도 차별화했지만 타이틀/타겟은 여전히 넓은 편.

**교훈 보강**: "경쟁자 있어도 우리 강점 붙이면 진행"이라는 세션 O 전반부의 기준은 유지하되, **가능하면 먼저 롱테일로 좁혀서 경쟁도 자체를 낮추는 시도를 먼저 하고, 그래도 넓은 헤드키워드로 갈 수밖에 없다면 그때 우리 강점(비용)으로 차별화하는 게 순서**라는 걸 명확히 함. "페이지 수 늘리기"가 "아무거나 만들기"는 아니라는 사용자의 명확한 정정.

**추가 조사 (총 8개, 전부 좁혀서 바로 검색)**: 강아지 ACL/CCL(TPLO) 수술비용(9곳+, 기각), 반려동물 화장 비용(계산기 4곳, 기각), 강아지 인지기능장애 체크리스트(Dr. Buzby's가 이미 CADES/DISHA 정식 체크리스트 보유 + 진단형 콘텐츠라 정책상 리스크, 기각), 강아지산책서비스비용(8곳, 기각), 마이크로칩비용(7곳 + vetcostcalc.com 검색결과에 AI콘텐츠생성 프롬프트가 그대로 노출됨 — 경쟁사가 AI 대량생산 중이라는 물증, 기각), 관절보조제 용량계산기(경쟁있음+용량가이드는 정책상 안 만드는 게 맞음, 기각).

**유일하게 뚫린 것 — 신규 파일**: `tools/titer-test-vs-revaccination-calculator.html`
- 근거: "titer test cost" 관련 아티클(Dogs Naturally, Kinship, AdoptAPet, AVMA, Texans for Vaccine Choice 등)은 많지만 **비교 계산기는 0곳** — 순수 신규 포맷 갭.
- 종/비교연수/타이터검사주기/마리수 입력 → 표준 재접종 비용 vs 타이터검사 비용(양성유지시/부스터 1회 필요시) 비교.
- **중요 설계 결정**: 광견병(rabies)은 계산 대상에서 명시적으로 제외 — 미국 대부분 주에서 타이터 결과와 무관하게 법적 의무이기 때문에, 이를 포함하면 "타이터로 광견병 접종을 건너뛸 수 있다"는 위험한 오해를 줄 수 있어 FAQ로 명확히 경고함.
- WSAVA/AAHA/AAFP/AVMA 입장 비교표로 수의학계 의견이 갈린다는 걸 균형있게 전달 — "타이터가 항상 저렴하다"고 단정하지 않음. 실제로 계산 결과 자체가 이를 뒷받침(같은 주기로 비교하면 검사비($60)가 접종비($30)보다 비싸서 재접종이 더 저렴하게 나오는 경우가 많음 — node로 실행 검증 완료, 콘텐츠 메시지와 계산 결과가 일치).
- 기존 `dog/cat-vaccination-schedule-calculator`와 양방향 링크.

**QA**: 전체 68개 파일 YAML 통과, JSON-LD 오류 0, FAQ 매칭(5/5), permalink 중복없음(30개), tool-card 개수 일치(27=27=27), 링크 재스캔 0건. 커밋 → push → GitHub Pages 빌드 즉시(40초 내) 정상 확인(이번엔 웹훅 지연 없었음).

**다음 세션에서 확인할 것**:
- 오늘 만든 7개 신규 페이지(훈련계산기2+동반블로그, 생식계산기, 보딩계산기, 저체중포스트2, 타이터계산기) 전부 GSC 노출 확인.
- 신규 콘텐츠 판단 순서를 다음처럼 정리해서 유지할 것: **① 먼저 롱테일로 최대한 좁혀서 경쟁도 자체를 낮출 방법부터 찾기 → ② 그래도 넓은 헤드키워드로 갈 수밖에 없으면 우리 강점(비용계산)으로 차별화 → ③ 그마저 안 되면 그때 기각.** 오늘 세션 초반(펫보딩)엔 ②를 ①보다 먼저 써서 사용자에게 지적받았음.
- 오늘 기준 사이트 전체 페이지 수: tools 27 + posts 36 + checklists 3 = 66페이지.

**추가 수정**: 타이터 계산기를 툴만 만들고 동반 블로그를 안 붙인 걸 사용자가 바로 지적("클러스터 추가인데 툴만 한 거야?"). `_posts/2026-07-22-titer-testing-for-dogs-and-cats.md` 추가로 페어링 완성 — 툴 페이지는 비용비교, 블로그는 작동원리/결과해석(양성·음성·경계)/non-responder 개(항체가 아예 안 생기는 유전적 패턴, 계속 재접종해도 매번 음성 나오는 문제)/광견병 등 비적용 대상 등 완전히 다른 각도로 내용을 채워 중복 없이 깊이를 더함. QA(69개 파일 YAML, JSON-LD 0오류, slug 중복없음 37개, 링크 0건) 통과 후 커밋·push·빌드 확인. **교훈: 신규 클러스터/신규 콘텐츠 만들 때는 툴만 만들고 끝내지 말고 항상 동반 블로그 페어링까지 세트로 완료했는지 스스로 체크리스트로 확인할 것.**

**최종 정정**: 위 "추가 수정"에서 붙인 동반 블로그를 재검증 결과 철회함. "결정 프레임워크"로 포맷을 바꿔 재작성했지만, 다시 확인해보니 이 시나리오 구성 자체가 AAHA/WSAVA 공식 "타이터검사 적용 상황" 리스트(입양견 이력불명/번식견/시니어/백신반응이력)를 재구성한 것에 가까웠고, 이 공식 리스트는 KSVDL, AdoptAPet, Kinship, PetMD, AVMA, Paws & Claws 등 최소 8곳에서 이미 재인용되고 있음을 확인. 계산기(실제 비교수치를 뽑아주는 유일한 툴)라는 차별점은 여전히 유효하지만, 별도 블로그로 동일 시나리오를 재설명하는 건 부가가치가 낮다고 최종 판단해 `_posts/2026-07-22-titer-testing-for-dogs-and-cats.md` 삭제, 계산기 페이지의 블로그 링크·llms.txt 항목 제거. 계산기는 자체 FAQ 5개 + WSAVA/AAHA/AAFP/AVMA 비교표로 단독 유지(오늘 만든 raw-feeding-calculator, pet-boarding-cost-calculator와 동일하게 동반 블로그 없이 단독).

**최종 교훈**: "계산기가 무경쟁이니 동반 블로그도 무경쟁일 것"이라는 가정은 틀렸다 — **툴(계산기/인터랙티브 기능)의 경쟁도와 그 주제에 대한 편집 콘텐츠(설명글)의 경쟁도는 완전히 별개로 확인해야 한다.** 같은 주제라도 포맷이 다르면(계산기 vs 설명글) 경쟁 구도가 딴판일 수 있음 — 이번처럼 계산기는 비어있어도 그 주제의 "설명 콘텐츠"는 이미 대형 수의학 매체·협회가 공식 문서로 꽉 채워놓은 경우가 있음. **모든 신규 클러스터가 반드시 "계산기+블로그" 페어링이어야 하는 건 아니다** — 툴 자체 페이지 콘텐츠(FAQ+비교표)로 충분한 깊이가 나오면 블로그 없이 단독으로 두는 것도 정상적인 선택지. 다음부터는 동반 블로그를 만들지 여부를 "관행이니까 무조건"이 아니라, 그 블로그 각도의 경쟁도를 별도로 확인한 후 결정할 것.

**오늘(세션 O) 최종 페이지 수**: tools 27 + posts 36 + checklists 3 = 66페이지. 신규 순증: 훈련계산기2(강아지 배변훈련, 고양이 리터훈련) + 동반블로그1(퇴행) + 저체중포스트2(개/고양이) + 생식계산기1 + 펫보딩계산기1 + 타이터계산기1 = 총 8개 신규 페이지 확정 게시(타이터 동반블로그는 철회로 최종 미게시).

---

### 세션 P — GSC/GA 7/27 데이터 분석 + 고양이 리터훈련 퇴행 포스트 + 신규 카테고리 "펫 비상 대비 키트 체크리스트" (7/27, 주간 작업)

사용자 요청 핵심: 밀린 주간 작업. 첨부된 Coverage/Performance(GSC) zip + Analytics(GA) CSV 확인 후 신규/보강 판단. 신규 콘텐츠는 기존 파일 중복 체크 + 웹 검색 경쟁강도 확인 + 롱테일 전략. 신규·보강 둘 다 AI검색 대응(문제해결·비교분석 콘텐츠) 반영. AdSense 수익화 관점 우선순위. 대시보드 없이 텍스트 분석만. 작업 후 handover.md 갱신 후 push. 화면 깨짐 확인이 꼭 필요한 페이지만 링크로 제공.

**1. GSC 데이터 분석 (Coverage + Performance, 지난 3개월 누적 / GA는 6/29~7/26)**

- **Coverage 미색인 수치가 세션 J(7/15)부터 지금까지 사실상 계속 21개(발견됨-미색인 15 + 크롤링됨-미색인 6)로 정체** — 세션 J→L→M→N→이번까지 사실상 5개 데이터 포인트 연속 21개. 세션 N에서 이미 "정체로 판단, 재크롤 요청 권유 시점"이라고 결론 냈던 것이 이번에도 그대로 유지됨. **사용자에게 GSC UI에서 개별 URL "색인 생성 요청"을 직접 눌러볼 것을 다시 한번 명확히 권한다** — 에이전트는 GSC API 접근 권한이 없어 대신 요청 불가.
- **하지만 완전히 정체된 것만은 아님 — `dog-pregnancy-calculator`가 드디어 색인되어 처음으로 노출 데이터에 등장 (63노출, 평균순위 54.71).** 세션 J(7/15)부터 5세션 이상 미색인 상태였던 페이지가 세션 M에서 추가한 "임신 진단방법 비교표"+FAQ 보강 이후 결국 색인된 것으로 보임 — 온페이지 보강이 시간차를 두고 효과를 낸 사례로 볼 수 있어, "재크롤 요청 필요"와 "보강이 결국 통했다"는 두 신호가 동시에 존재하는 상황.
- **비대칭 발견 — `cat-pregnancy-calculator`는 dog 버전과 완전히 동일한 보강(비교표+FAQ)을 세션 M에서 동시에 받았는데도 여전히 노출 0.** 두 페이지가 받은 온페이지 처리가 동일한데 결과가 갈렸다는 건 순수 크롤/색인 우선순위 문제일 가능성이 높음 — 다음 세션에서 재크롤 요청 시 `cat-pregnancy-calculator`를 최우선으로 삼을 것.
- **Performance 페이지별 노출 대조로 미노출 URL 재역산(방법은 세션 J/N과 동일)**: 사이트 전체 74개 URL 중 41개가 노출 있음(35→41로 증가), 미노출 32개. 이 중 상당수는 세션 O(7/22)에 만든 지 5일밖에 안 된 신규 페이지라 당연히 미노출(훈련계산기2, 생식계산기, 펫보딩계산기, 타이터계산기, 저체중포스트2, 퇴행포스트, 체크리스트2개) — 제외하고 보면:
  - 세션 J 때부터 미색인이던 tool 7개 중 `annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `cat-vet-visit-scheduler`, `pet-grooming-cost-calculator`, `spay-neuter-cost-calculator`, `cat-quality-of-life-calculator` 6개는 여전히 노출 0(12일 이상 정체). `dog-heat-cycle-calculator`는 이번에 노출 8건으로 확인되어 이미 회복됨.
  - blog 쪽 미노출은 여전히 세션 B 날짜조작 수정(7/10) 이전 작성 포스트 위주(`dog-age-human-years`, `how-long-are-cats-pregnant`, `signs-of-cat-labor` 등)로 기존 가설과 일치. `how-to-reduce-vet-costs-for-cats`(7/15 작성, 12일차)도 아직 미노출 — 살짝 오래 걸리는 편이라 다음 세션에서 계속 관찰.
- **정확 문구 점검**: GSC 쿼리 397개 전수 확인 결과, "paw score calculator"(22노출), "cat dental cleaning cost"(25노출+"cat teeth cleaning cost" 12노출), "dog heat cycle calculator"(8노출), "how to tell if your kitten is overweight"(8노출) 등은 이미 페이지 본문에 정확 문구가 존재함을 확인(추가 조치 불필요) — 다만 **"how big will my cat get calculator"(5노출, 94.8위)는 사이트 어디에도 없던 문구**라 `kitten-weight-chart-by-breed-size` 포스트에 신규 FAQ로 추가함(front matter+본문 양쪽, 세션 C 패턴).
- 쿼리 테이블 자체의 클릭 합계(1건, "maine coon weight predictor")가 페이지 테이블의 클릭 합계(4건)보다 적음 — GSC가 저노출 쿼리를 개인정보 보호 목적으로 일부 익명화/생략하는 것으로 추정, 특이사항 아님.
- **GA(6/29~7/26)**: 활성 사용자 74명. 유입은 여전히 (direct) 59명 압도적, pitchwall.co/Findly.tools 등 런칭 디렉토리 위주, organic은 bing 3·google 2·yahoo 1. AI 검색엔진(ChatGPT/Perplexity 등)발 유입은 이번에도 소스/매체 목록에서 식별 안 됨 — 계속 관찰 필요.

**2. 신규 콘텐츠 후보 검토 (웹 검색으로 경쟁강도 확인)**

- **기각**: `how-much-to-feed-a-cat`(dog의 `how-much-to-feed-a-dog`과 페어링 빈자리이긴 하나, PetMD·APOP·thepetcalculator.com 등 강력한 기존 계산기/권위 콘텐츠 다수 + 이미 사이트에 `pet-food-calorie-calculator`가 동일 니즈를 계산기로 커버 중이라 중복 리스크, 게다가 dog 버전 자체도 현재 미노출 상태라 "검증된 포맷" 근거가 약함), `why-is-my-dog-always-hungry`(cat의 `why-is-my-cat-always-hungry` 페어링 빈자리, 그러나 JustFoodforDogs·GreatPetCare·IAMS·DogFoodAdvisor·Waggle 등 대형 브랜드가 이미 두껍게 장악), 고양이 리터박스 회피 일반 주제(`cat not using litter box` — Cats.com·Chewy·Petco·Litter-Robot·alleycat.org 등 대형 브랜드 다수, 세션 O에서 이미 기각된 것과 동일 결론 재확인), 강아지/고양이 물 섭취량 계산기(worldanimalfoundation·omnicalculator·ratedcalculator·Nom Nom·ctrlcalculator 등 9곳 이상의 기존 계산기 확인, furcalc 외에도 훨씬 포화됨).
- **채택 1 — 신규 포스트 `kitten-litter-training-regression`**: 세션 O의 `kitten-litter-training-timeline` 계산기(신규 카테고리)의 동반 블로그가 없었던 빈자리를 채움. 강아지 쪽은 이미 `puppy-potty-training-regression`으로 계산기+블로그 페어링이 완성돼 있었는데 고양이 쪽만 없었음(세션 O가 "고양이는 나중에" 라고 명시적으로 미룬 항목). 웹 검색으로 좁혀서 확인(일반 "리터박스 회피"가 아니라 "이미 훈련됐던 고양이가 갑자기 회귀"라는 좁은 앵글) — Cats.com 관련 글 1건, Kitten Lady·Integricare·tinyinherbox.com 등 소규모 블로그/전문가 사이트 위주로 대형 브랜드 독점이 아님을 확인 후 진행.
  - 개와 다른 점을 정확히 반영(웹 검색으로 사실 확인): 고양이는 배변훈련이 학습이 아니라 본능이라 회귀 시 "훈련 실패"가 아니라 "환경 변화 신호"로 프레이밍을 다르게 함. 중성화 수술 후 절개부위 보호 목적으로 신문지 조각/비클럼핑 리터로 임시 교체를 권장하는 관행(여러 동물병원 소스로 확인) 반영. 의학적 원인은 개의 UTI 프레임이 아니라 **고양이 특발성 방광염(FIC, Feline Idiopathic Cystitis)**이 실제로는 UTI보다 훨씬 흔한 원인이라는 걸 MSPCA·BluePearl·International Cat Care·Hill's 등 복수 수의학 소스로 확인해 정확히 반영 — 수컷 고양이의 요도폐쇄 응급 경고도 포함.
  - `kitten-litter-training-timeline.html` ↔ 신규 포스트 양방향 링크, `puppy-potty-training-regression.md`에도 종간 교차링크 추가(dog↔cat 페어링 관행 유지).
- **채택 2 — 신규 체크리스트 `checklists/pet-emergency-kit-checklist.html`**: 세션 M이 남긴 다음 체크리스트 후보 파이프라인("이사/여행/시니어/응급상자 준비") 중 하나를 웹 검색으로 검증 후 진행. Red Cross·ASPCA·CDC·Best Friends·Ready.gov·Pawlicy 등 정적 체크리스트/PDF는 매우 많지만 **체크박스 누르고 진행률 저장하는 인터랙티브 웹 도구는 검색 결과에 전혀 없음** — 세션 M의 New Puppy/Kitten/Rabbit Checklist와 정확히 동일한 패턴의 빈 니치. 개·고양이 공용(종 구분 없이 하나의 체크리스트, 필요한 항목만 종별 표기 — new-rabbit-checklist처럼 단독 페이지가 아니라 auto-pet-cost-calculator처럼 통합형)으로 제작. 문서/ID·식량+물+투약·용품/컴포트·계획+연습 4개 섹션, 20개 항목, FAQ 6개(공식 재난 대비 기관 가이드라인을 종합해 근거 확보 — 3~7일 분 권장량, 반려동물 동반 불가 대피소가 많다는 점, 안전 스티커, 중성화 수술과 무관하게 항상 정확 사실 위주로 서술).
  - 역링크(고아 페이지 방지): `annual-pet-cost-calculator.html`(신규 post-cta), `checklists/new-puppy-checklist.html`, `checklists/new-kitten-checklist.html`(각각 post-cta 추가) — 3곳에서 신규 체크리스트로 연결.
  - 공통 파일 동기화: `checklists/index.html`(카드 추가, New 배지를 신규 항목으로 이동), `_includes/footer.html`(Checklists 컬럼에 링크 추가), `llms.txt`(Checklists 섹션에 항목 추가).

**3. AI검색 대응(문제해결·비교분석) 반영**

- 신규 포스트(`kitten-litter-training-regression`)에 행동적/환경적 원인 vs 의학적 원인 **비교표**, 흔한 유발요인 6가지 **비교표**(원인/실제상황/해결법), 단계별 **리셋플랜**을 처음부터 포함 — 세션 M부터 이어지는 방향을 신규 제작 시점부터 반영.
- 기존 페이지 보강은 정확 문구 FAQ 1건 추가(`kitten-weight-chart-by-breed-size`의 "how big will my cat get?") 외에는 이번 세션엔 진행하지 않음 — GSC 쿼리 전수 확인 결과 대부분 이미 정확 문구가 커버돼 있었고, 신규 콘텐츠 제작에 리소스를 집중하는 게 이번 세션의 우선순위 판단이었음(아래 4번 참고).

**4. AdSense 수익화 관점 우선순위 판단**

- Coverage 정체(21개, 5데이터포인트 연속)와 `dog-pregnancy-calculator`가 결국 색인된 사례가 공존하는 상황 — 온페이지 보강은 계속 유효하지만, **지금 가장 확실한 다음 액션은 콘텐츠가 아니라 사용자가 GSC UI에서 개별 URL(특히 `cat-pregnancy-calculator`)에 색인 생성을 요청하는 것**이라고 명확히 판단.
- 신규 콘텐츠 2건(포스트 1 + 체크리스트 1)은 둘 다 "이미 검증된 사이트 자체 포맷(페어링 완성/체크리스트 인터랙티브 도구)의 빈자리를 채우는" 저위험 확장이라 우선순위를 높게 잡음 — 완전히 새로운 카테고리 개척보다 리스크가 낮음.
- 트래픽/클릭이 여전히 극소수인 단계라 화려한 신규 시도보다 "사이트가 이미 증명한 패턴의 빈자리 채우기"를 이번 세션의 핵심 원칙으로 유지.

**5. QA**
- 전체 `_posts`(37개)+`tools`+`checklists`(31개) front matter YAML 전수 통과.
- 신규 체크리스트 JSON-LD(ItemList 20개 항목=실제 체크박스 20개, FAQPage 6개=본문 h3 6개) 1:1 매칭 코드로 확인, div(13/13)·label(20/20) 개수 매칭.
- 신규 포스트 FAQ front matter-본문 1:1 매칭(6/6), 마크다운 테이블에 `table-wrapper` div를 쓰지 않음(세션 O의 kramdown 교훈 준수 확인).
- `kitten-weight-chart-by-breed-size` FAQ 추가 후 YAML 재검증(8개 FAQ 정상 파싱, front matter 종결자 `---` 보존 확인 — 세션 N의 실수 재발 방지 체크리스트 항목 적용).
- 전체 저장소 링크 재스캔(신규 파일 포함) — 브로큰 링크 0건(정규식 오탐 1건은 `llms.txt`의 일반 문장 내 `/checklists/.`로 확인, 실제 문제 아님).
- slug 중복 없음(37개), permalink 중복 없음(31개).
- `index.html`/`tools/index.html` tool-card 27개 = 실제 tool 파일 27개 일치(이번 세션 신규 tool 없음). `checklists/index.html` 카드 4개 = 실제 checklist 파일 4개 일치.

**오늘(세션 P) 최종 페이지 수**: tools 27 + posts 37 + checklists 4 = 68페이지. 신규 순증 2개(고양이 리터훈련 퇴행 포스트, 펫 비상 대비 키트 체크리스트).

**다음 세션에서 확인할 것**:
- **Coverage 21개 정체가 6번째 데이터에서도 유지되면 재크롤 요청을 더 강하게 재권유할 것 — 특히 `cat-pregnancy-calculator`(dog 버전과 동일 보강인데 결과가 갈린 비대칭 사례) 최우선.**
- 신규 2개 페이지(`kitten-litter-training-regression`, `pet-emergency-kit-checklist`)의 첫 GSC 노출/색인 확인.
- `kitten-weight-chart-by-breed-size`에 추가한 "how big will my cat get" FAQ가 다음 데이터에서 관련 쿼리 노출/순위에 변화를 주는지 확인.
- `dog-pregnancy-calculator`가 색인된 것처럼, 세션 J 때부터 미노출이던 나머지 tool 6개(`annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `cat-vet-visit-scheduler`, `pet-grooming-cost-calculator`, `spay-neuter-cost-calculator`, `cat-quality-of-life-calculator`)도 시간차를 두고 자연 회복되는지 계속 관찰(재크롤 요청과 별개로).
- GA 데이터에서 AI 검색엔진(ChatGPT/Perplexity 등)발 유입이 referral로 잡히는지 계속 확인 — 이번에도 식별 안 됨.
- `what-to-feed-pregnant-dog` 자기잠식 의심은 이번 세션엔 다루지 않음 — 여전히 열린 항목(세션 H부터 6세션째 미확정), 사용자가 GSC UI 교차확인을 해줄 수 없다면 다음엔 공식 종결 처리 고려.

---

### 세션 Q — 신규 클러스터 발굴(별도 대화에서 기획) 후 실행: 회복 캘린더 + 보험 대기기간 트래커 (7/27, 세션 P 직후)

**배경**: 사용자가 세션 P 직후 별도 채팅에서 "기획만 담당하고 코드/커밋/푸시는 하지 마라"는 조건으로 신규 클러스터 후보를 대량 발굴하도록 요청. 그 채팅에서 12개 신규 아이디어(S급 4개, A급 4개, B급 4개)를 웹 검색 경쟁조사 완료 후 실행 프롬프트 형태로 정리해 전달함. 이번 세션은 그 중 **배치 1(S급 2개)**을 사용자가 그대로 복사해 지시한 것을 실행.

**1. 신규 도구 2개 제작**

- **`tools/spay-neuter-recovery-timeline.html`**: 수술 날짜+종+성별+나이대 입력 → 실제 날짜가 박힌 회복 캘린더(절개부위 확인 기간/콘 제거 예상일/활동제한 해제 예상일, 고양이 수컷은 리터 교체 기간 별도). 4개 프로필(개 중성화/개 스페이/고양이 중성화/고양이 스페이)로 구분, 스페이가 중성화보다 더 긴 회복기간(활동제한 14-21일 vs 10-14일)을 반영 — Concordia Pet Care 등 복수 소스로 확인. 고양이 중성화는 절개부위가 봉합사 없이 노출돼 있어 리터 더스트 자극 위험 때문에 신문지/비클럼핑 리터를 5-14일 권장(SNAP, Toby Project, LifeLine Animal Project 등 다수 동물병원/구조단체 출처로 확인, 출처마다 4일~14일로 편차가 있어 범위로 제시).
  - **필수 콘텐츠**: "정상 vs 즉시 병원 연락" 비교표, "콘을 일찍 벗기면 안 되는 이유"(7일차에 겉만 아물어도 재개방 위험) 문제해결 섹션, 콘 vs 리커버리슈트 비교표.
  - **안전**: 투약/용량 정보는 전혀 다루지 않음 — 일정과 관찰 포인트만.
  - 오늘 날짜(현재 진행 단계)를 하이라이트하는 타임라인 카드 UI를 `dog-pregnancy-calculator`의 주차별 타임라인 패턴에서 재사용.
- **`tools/pet-insurance-waiting-period-tracker.html`**: 보험 효력 시작일+사고/질병/정형외과 대기기간(드롭다운 선택) 입력 → 각 보장 시작 실제 날짜 산출. 특정 보험사 추천/순위 없이 업계 일반 범위(사고 0-15일, 질병 14-30일, 정형외과 6-12개월 또는 30일 또는 질병과 통합)만 중립적으로 제시.
  - **필수 콘텐츠**: 대기기간 유형별 비교표, "대기기간 중 증상이 나타나면 기존질환으로 영구 제외될 수 있다"는 핵심 함정을 문제해결 섹션으로 명확히 서술, 보험사 갈아타면 대기기간이 리셋된다는 점 별도 섹션으로 명시.
- **node로 두 계산기의 날짜 산출 로직을 직접 실행해 검증**: `spay-neuter-recovery-timeline`은 4개 프로필 전부(개 중성화/스페이, 고양이 중성화/스페이) 콘 제거일·활동제한 해제일·리터교체 종료일이 FAQ/본문에 쓴 일수(10-14일, 14-21일, 5-14일 등)와 정확히 일치하는 실제 날짜로 계산됨을 확인. `pet-insurance-waiting-period-tracker`는 3개 시나리오(사고0/질병14/정형외과=질병과동일, 사고15/질병30/정형외과180일, 사고2/질병21/정형외과365일)로 날짜 산출 검증, 웰니스는 항상 효력일과 동일(즉시 보장) 확인.

**2. 역링크(양방향, 고아 페이지 방지)**

- `spay-neuter-recovery-timeline` ↔ `spay-neuter-cost-calculator`(양방향), ↔ `spay-neuter-cost-and-timing` 블로그 포스트(Related Articles에 추가), `new-puppy-checklist`/`new-kitten-checklist`에서 신규 링크 추가.
- `pet-insurance-waiting-period-tracker` ↔ `pet-insurance-cost-estimator`(양방향, 기존 대기기간 언급 문단 바로 아래에 삽입), ↔ `annual-pet-cost-calculator`(양방향).
- `annual-pet-cost-calculator`에는 두 신규 도구 모두 링크 추가(비용 계산기 허브 성격이라 신규 확장 시 항상 여기부터 연결하는 관행 유지).

**3. 공통 파일 4종 동기화**: `index.html`(카드 2개 추가), `tools/index.html`(검색용 data-title/desc/tags 속성 포함 카드 2개 추가), `_includes/footer.html`(Tools 컬럼에 2개 추가, 큐레이션 목록이지만 spay-neuter/insurance 계열은 이미 있어 동일 계열로 추가), `llms.txt`(Tools 섹션에 2개 항목 추가). New 배지를 `titer-test-vs-revaccination-calculator`에서 신규 2개로 이동.

**4. QA**
- 전체 `_posts`(37개)+`tools`+`checklists`(35개, index 2개 포함) front matter YAML 전수 통과.
- JSON-LD 스키마(WebApplication+FAQPage) 신규 2개 파일 유효성 검증 통과, FAQ 스키마-본문 h3 1:1 매칭(5/5, 5/5).
- div 개수 매칭: 신규 2개(23/23, 19/19) + 역링크 추가로 수정된 기존 5개 파일(spay-neuter-cost-calculator, pet-insurance-cost-estimator, annual-pet-cost-calculator, new-puppy-checklist, new-kitten-checklist) 전부 짝 맞음.
- table/tr/thead/tbody 태그 매칭(신규 2개 전부).
- **JS 계산 로직을 node로 직접 실행해 검증**(세션 O에서 도입한 표준 QA 단계) — 4개 회복 프로필 + 3개 보험 시나리오 전부 본문에 명시한 수치와 실제 계산된 날짜가 정확히 일치함을 확인. `node --check`로 두 파일의 임베디드 JS 문법 오류 없음도 별도 확인.
- 전체 저장소 링크 재스캔(신규 파일 포함) — 브로큰 링크 0건.
- slug 중복 없음(37개), permalink 중복 없음(33개, index 제외).
- `index.html`/`tools/index.html` tool-card 개수(29) = 실제 tool 파일 개수(29) 일치. `checklists/index.html` 카드 개수(4) = 실제 checklist 파일 개수(4) 일치.

**오늘(세션 Q) 최종 페이지 수**: tools 29 + posts 37 + checklists 4 = 70페이지. 신규 순증 2개(`spay-neuter-recovery-timeline`, `pet-insurance-waiting-period-tracker`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **별도 채팅에서 발굴한 12개 후보 중 배치 1(S급 2개, 오늘 완료)을 제외한 나머지 — 배치 2(품종별 중성화 시기 비교 도구, 강아지 사회화 창 트래커), 배치 3(기니피그 체크리스트, 고양이 합사 타임라인), 배치 4(해외 이동 타임라인, 구충 스케줄) — 를 다음 세션들에서 순서대로 진행할 것.** 배치 2·4는 건강/규제 정보라 추론 강도를 높게 유지하고 표현 수위(연구 인용 vs 권고 단정 구분, 국가별 단정 금지)에 특히 주의할 것 — 실행 프롬프트에 이미 구체적으로 명시돼 있음.
- Coverage 21개 미색인 정체는 이번 세션엔 다루지 않음(별도 채팅에서 이미 세션 P가 분석) — 여전히 `cat-pregnancy-calculator` 등 개별 URL 재크롤 요청이 사용자 액션으로 남아있는 상태.

---

### 세션 R — 배치 2 실행: 품종별 중성화 시기 비교 도구 + 강아지 사회화 체크리스트 (7/27, 세션 Q 직후)

**배경**: 별도 채팅에서 발굴한 12개 후보 중 배치 2(건강/규제 정보, 추론 강도 높게 유지 지시)를 사용자가 그대로 지시. 표현 수위(연구 인용 vs 권고 단정 구분)를 특히 신경써서 진행.

**1. 사전 리서치 (웹서치로 원문/AKC 요약 검증)**

- UC Davis Hart et al. 연구 계열 전체를 웹서치로 재확인: 2020년 35개 품종 연구(Frontiers in Veterinary Science), 별도의 믹스견 5개 체급 연구, 2024년 5개 대형견종 추가 연구(German Shorthaired/Wirehaired Pointer, Mastiff, Newfoundland, Rhodesian Ridgeback, Siberian Husky). 각 품종별 정확한 수치(예: Golden Retriever 암컷 — 어느 나이에 중성화해도 암 위험 2-4배 증가/Labrador 수컷 관절질환 22% vs 8%, 암컷 33% vs 10%/German Shepherd 수컷 33% vs 2%, 암컷 29% vs 9%+요실금 7% vs 0%/Boston Terrier 수컷만 암 위험 증가, 암컷은 표준 6개월 중성화도 위험 증가 없음/Shih Tzu는 반대로 암컷만 암 위험/Great Dane·Irish Wolfhound는 어느 나이든 관절질환 위험 증가 없음/Doberman 수컷은 관절질환 유의차 없음, 암 발생 경향(비유의)/Shetland Sheepdog 암컷은 오히려 24개월 이후로 늦추면 요실금 위험 증가라는 반대 방향 소견)를 원문·2차 요약 교차 확인 후 반영.
- AVSAB(American Veterinary Society of Animal Behavior)의 강아지 사회화 공식 입장문 확인: "완전 백신 접종 전에 사회화를 시작하는 것이 표준진료여야 한다"는 명시적 입장, 7-8주부터 시작 가능(1차 접종 7일 경과 + 첫 구충 전제), 3세 미만 개의 사망원인 1위가 감염병이 아니라 행동문제라는 근거, 단 개공원/펫샵 등 고위험 장소는 피하고 통제된 환경 위주로 진행해야 한다는 안전조건까지 정확히 확인.

**2. 신규 도구 A — `tools/neuter-timing-by-breed-size.html`**

- 입력: 체급(믹스견/미등재품종용 5단계: 소형<10kg/중형10-19kg/표준20-29kg/대형30-39kg/초대형40kg+) 또는 개별 연구된 품종 16개(Golden Retriever, Labrador Retriever, German Shepherd Dog, Doberman Pinscher, Boston Terrier, Shih Tzu, Great Dane, Irish Wolfhound, Maltese, Chihuahua, Shetland Sheepdog, German Shorthaired/Wirehaired Pointer, Mastiff, Newfoundland, Rhodesian Ridgeback, Siberian Husky) — 총 21개 그룹 × 성별.
- **프레이밍 원칙을 코드/문구 양쪽에 강제 적용**: 모든 결과 문구를 "the study found/reported"로 시작(우리 권고 아님), 결과창 하단에 고정 경고박스("이건 연구 요약이지 PetPawCalc의 권고가 아니다, 수의사와 최종 결정할 것") 항상 노출 — JS 조건부 표시가 아니라 결과 렌더링 시 항상 포함되도록 구현.
- **선택적 인용 금지 원칙 반영**: 소형견 대부분 무위험 + Great Dane·Irish Wolfhound(초대형인데도 무위험, 예외) + Boston Terrier·Shih Tzu(소형인데 성별 특이적 암 위험, 반대 예외) + Golden Retriever 암컷(모든 연령에서 위험 지속, 가장 강한 반례) + Shetland Sheepdog 암컷(늦게 중성화가 오히려 위험 증가, 방향이 반대인 소견) 등 상반되는 방향의 소견을 전부 포함해 균형 확보.
- **개체군 관리 근거 존중**: "전통적 6개월 권고 vs 연구 기반 관점" 비교표 뒤에 별도 문단으로 "두 관점 다 틀린 게 아니다 — 보호소/구조단체는 재입양 후 재방문을 보장할 수 없어 조기중성화가 여전히 합리적 근거를 가진다"는 문장을 명시적으로 포함(과잉번식 방지 근거를 깎아내리지 말라는 지시 반영).
- 비교표 2개: 체급별×성별 위험 프로파일(믹스견 연구 기준), 전통적 6개월 권고 vs 연구 기반 관점.
- FAQ 6개, 스키마+본문 1:1.
- QA: 21개 드롭다운 옵션 = NEUTER_DATA 객체 키 21개 100% 일치(양방향 diff 0건), 각 항목 label/male/female 필드 전부 존재(node로 검증), JSON-LD·div·table·tr·optgroup·select 태그 전부 짝 맞음.

**3. 신규 체크리스트 B — `checklists/puppy-socialization-checklist.html`**

- 항목 26개, 7개 카테고리(사람 유형4/소리4/표면·바닥4/이동수단3/핸들링4/다른 동물3/환경4), 각 항목에 "왜 필요한지" 한 줄 설명 포함.
- **추가 기능(생년월일 → 16주 창 카운트다운)을 개별 파일 JS가 아니라 `_layouts/checklist.html`(공용 레이아웃)에 범용 기능으로 추가**: `#checklist-age-input`(date, `data-window-days` 속성) + `#checklist-countdown-result` 요소가 있으면 자동으로 작동하는 제네릭 로직으로 구현 — 특정 체크리스트에 종속되지 않아 향후 다른 나이-구간 체크리스트에도 재사용 가능. 기존 체크리스트(new-puppy/new-kitten/new-rabbit/pet-emergency-kit)는 해당 요소가 없어 이 코드 블록이 조건부로 스킵됨 → 기존 페이지 영향 없음 확인.
- `css/style.css`에 `.checklist-countdown`/`.checklist-countdown-active`/`.checklist-countdown-closed` 스타일 추가.
- **핵심 차별화 섹션 "Do I Need to Wait Until Vaccines Are Complete?"**: AVSAB 입장을 정확히 인용(7-8주부터 가능, 1차 접종 7일 경과+구충 전제) + 안전조건(개공원/펫샵 등 고위험 장소 회피, 통제된 환경 우선)을 같은 문단 안에 반드시 함께 명시 — 위험 완화 조건 없이 "빨리 시작하라"는 메시지만 단독으로 나가지 않도록 프레이밍.
- FAQ 6개(백신 전 사회화 가능 여부/critical window 정의/16주 지나면 늦었는지/안전한 장소/스트레스 신호 구분법/퍼피클래스 백신요건).
- QA: ItemList 26개 = 실제 체크박스 26개 일치, FAQ 스키마-본문 6/6 매칭, div(21/21)·label(27/27, DOB input용 label 1개 포함해 정상) 균형, 카운트다운 날짜 로직 node로 검증(생후 56일 시점 16주 창 잔여일수 56일로 정확히 계산됨 등 3개 시나리오 확인).

**4. 역링크(양방향, 지시사항 그대로 이행)**

- `dog-vaccination-schedule-calculator` ↔ `puppy-socialization-checklist` (양방향).
- `new-puppy-checklist` → 체크리스트 B, `puppy-potty-training-calculator` → 체크리스트 B.
- `spay-neuter-cost-calculator` ↔ `neuter-timing-by-breed-size` (양방향), `spay-neuter-cost-and-timing` 블로그 포스트 Related Articles에도 추가.

**5. 공통 파일 동기화**: `index.html`(도구A 카드 추가, New배지 이동), `tools/index.html`(검색용 data속성 포함 카드 추가), `checklists/index.html`(체크리스트B 카드 추가, New배지 이동), `_includes/footer.html`(양쪽 컬럼에 항목 추가), `llms.txt`(Tools/Checklists 섹션 각각 항목 추가).

**6. QA(전수)**
- 전체 `_posts`(37개)+`tools`+`checklists`(74개 파일) front matter YAML 전수 통과.
- JSON-LD 오류 0건, FAQ 스키마-본문 1:1 매칭(6/6 도구A, 6/6 체크리스트B).
- slug 중복 없음(37개), permalink 중복 없음(35개, index 제외).
- 전체 링크 재스캔 — 브로큰 링크 0건.
- tool-card 개수: `index.html`/`tools/index.html` 30개 = 실제 tool 파일 30개 일치. `checklists/index.html` 카드 5개 = 실제 checklist 파일 5개 일치.
- div 균형: 역링크 추가로 수정한 기존 파일(dog-vaccination-schedule-calculator, new-puppy-checklist, puppy-potty-training-calculator, spay-neuter-cost-calculator, index.html, tools/index.html, checklists/index.html) 전부 짝 맞음. `_layouts/checklist.html`에서 div 개수 불일치가 감지됐으나 확인 결과 JS 주석 안의 예시 텍스트("Each checklist page provides: <div ...")가 정규식에 걸린 오탐임을 확인(실제 HTML 태그 아님, 실제 문제 없음).
- 신규 도구A 21개 드롭다운 옵션 = NEUTER_DATA 객체 21개 키 완전 일치(diff 0), 각 항목 label/male/female 필드 결측 0건.
- `node --check`로 신규 2개 파일 + 레이아웃 수정분의 임베디드 JS 문법 오류 없음 확인. 카운트다운 날짜 계산 로직 node 시뮬레이션으로 정확성 검증.

**오늘(세션 R) 최종 페이지 수**: tools 30 + posts 37 + checklists 5 = 72페이지. 신규 순증 2개(`neuter-timing-by-breed-size`, `puppy-socialization-checklist`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **배치 3(기니피그 체크리스트, 고양이 합사 타임라인), 배치 4(해외 이동 타임라인, 구충 스케줄 — ⚠️ 둘 다 건강/규제 정보라 추론 강도 높게 유지할 것)를 다음 세션들에서 순서대로 진행할 것.**
- `_layouts/checklist.html`에 추가한 범용 카운트다운 기능은 이번 체크리스트 하나에만 쓰였음 — 다음에 나이-구간 기반 체크리스트(예: 배치3의 고양이 합사 타임라인은 체크리스트가 아니라 도구라 해당 없음)를 만들 때 동일 패턴(`data-window-days` 속성)으로 재사용 가능하다는 걸 기억할 것.
- 도구A(`neuter-timing-by-breed-size`)는 건강 정보 민감도가 높은 페이지라, 실제 배포 후 혹시 사용자나 방문자로부터 "권고처럼 읽힌다"는 피드백이 오면 프레이밍 문구를 추가로 완화할 준비할 것.

---

### 세션 S — 배치 3 실행: 기니피그 체크리스트 + 고양이 합사 타임라인 도구 (7/27, 세션 R 직후)

**배경**: 별도 채팅에서 발굴한 12개 후보 중 배치 3("기존 패턴 복제라 빠르게 끝난다"는 사용자 설명대로 진행)을 그대로 지시받음. `new-rabbit-checklist.html`을 구조 템플릿으로 삼고, 기니피그 고유 사실은 전부 웹서치로 검증 후 반영.

**1. 사전 리서치 (웹서치로 사실 확인)**

- 기니피그 케이지 최소 면적: Humane Society 기준 1마리 7.5 sq ft, 2마리 이상은 10.5 sq ft 이상 권장(대부분의 펫샵 케이지는 4-6 sq ft로 훨씬 미달) — 사용자 브리핑 수치와 정확히 일치 확인.
- 비타민C: 인간과 마찬가지로 L-굴로노락톤 산화효소가 없어 자체 합성 불가, 하루 10-30mg 필요, 신선 채소(특히 파프리카)가 물에 타는 첨가제보다 훨씬 신뢰도 높음(빛에 몇 시간 내 분해) — PetMD, Merck Veterinary Manual, guinealynx.info 등 복수 소스로 교차 확인.
- 사회적 동물 단독사육 비권장 + 스위스는 실제로 법적 의무(2008년 동물보호법, Animal Protection Ordinance)로 명문화돼 있음을 다수 소스(FSVO 공식 확인 포함)로 검증.
- 알팔파는 생후 6개월 미만/임신·수유 중만, 이후 성체는 티모시/오차드 그라스로 전환(칼슘 과다로 인한 방광/신장결석 위험) — 다수 수의학 소스 일치.
- 삼나무(cedar)·소나무(pine) 베딩 금지(페놀 화합물로 호흡기+간 문제), 와이어 바닥 금지(bumblefoot 발쪽 염증) — PetMD, Kaytee, wheekcare.org 등으로 확인.
- 수명 5-7년(우수한 관리 시 8년+) — 확인.

**2. 신규 체크리스트 A — `checklists/new-guinea-pig-checklist.html`**

- 사이트 세 번째 비(非)개·고양이 콘텐츠(토끼에 이은 두 번째 확장). `new-rabbit-checklist.html`을 구조 템플릿으로 그대로 복제(스키마 2종, 진행률바, 프린트, disclaimer, 본문 FAQ 패턴).
- 항목 20개, 6개 섹션(Housing & Supplies 7 / Companionship 2 / Vet Care 3 / Home Prep & Safety 3 / Handling & Routine 3 / Budget & Planning 2).
- **토끼 체크리스트에 없던 차별화 각도(사용자 지시 반영)**: Companionship 섹션을 별도로 신설해 "단독 사육 비권장 + 스위스 법적 의무" 항목을 명시적으로 넣음 — 토끼는 이 각도가 없었던 지점.
- 전용 계산기가 없으므로 tool 링크 대신 `/checklists/` 허브만 안내(사용자 지시대로 도구 링크 생략).
- FAQ 6개, 스키마+본문 1:1.
- QA: ItemList 20개 = 실제 체크박스 20개 일치, FAQ 6/6 매칭, div(15/15)·label(20/20) 균형.

**3. 신규 도구 B — `tools/cat-introduction-timeline.html`**

- 입력: 합사 시작일(월/일/년) / 새 고양이 유형(새끼·성묘) / 기존 고양이 나이대(새끼·성체·시니어) / 기존 고양이 마릿수(1/2/3+).
- 출력: 6단계 타임라인(격리방 → 냄새교환 → 문 사이 급여 → 영역교환(site swapping) → 시각접촉 → 감독하 대면), 각 단계마다 "다음 단계로 넘어가도 되는 신호"/"한 단계 되돌려야 하는 신호"를 고정 텍스트로 표시.
- **핵심 원칙 반영(사용자 지시)**: 날짜는 고정값이 아니라 시작일 기준 day-range(예: 격리방 day0-7)로 계산해 "빠르면 O월 O일 ~ 늦으면 O월 O일"로 표시, 결과창 하단에 "이건 전형적 범위이지 고정 일정이 아니다 — 고양이 속도에 맞춰라, 서두르는 게 합사 실패의 가장 흔한 원인이다" 경고문을 항상 고정 노출.
- 새끼고양이 합사(더 빠른 편, day 0-21)와 성묘 합사(더 느린 편, day 0-42, 완전한 우정은 6-12개월 걸릴 수 있음)를 별도 PACE 데이터셋으로 분리해 정확히 다른 범위 적용 — 웹서치로 "새끼고양이가 대체로 덜 위협적으로 인식돼 더 빠르게 진행되지만 기존 고양이가 시니어면 오히려 더 오래 걸릴 수 있다"는 소견 확인 후 반영.
- 비교표 2개: 새끼고양이 합사 vs 성묘 합사(속도/주요 리스크/도움되는 것/우정까지 걸리는 시간), 순조로운 신호 vs 경고 신호.
- **문제해결 섹션**: 하악질·하울링·리터박스 회피가 나타났을 때 "마지막으로 평온했던 단계로 되돌아가라"는 원칙 설명 + 이번 세션 이전에 만든 `kitten-litter-training-regression` 포스트로 연결(사용자 지시대로).
- n+1 리터박스 규칙은 `kitten-litter-training-timeline`과 중복이라 간단히 언급 후 링크로 넘김(사용자 지시대로).
- FAQ 6개, 스키마+본문 1:1.
- QA: node로 PACE 데이터 객체의 날짜 계산 로직 검증(새끼고양이/성묘 두 시나리오 각 6단계, 시작일 2026-07-31 기준 계산 결과가 코드에 명시한 day-range와 정확히 일치함을 확인), `node --check`로 JS 문법 오류 없음 확인.

**4. 역링크(양방향, 지시사항 그대로 이행)**

- `kitten-litter-training-timeline` ↔ `cat-introduction-timeline` (양방향).
- `kitten-litter-training-regression` 포스트 ↔ `cat-introduction-timeline` (양방향, Related Articles에 추가).
- `new-kitten-checklist` → `cat-introduction-timeline`.
- `/checklists/` 허브(`checklists/index.html`) → `new-guinea-pig-checklist` 카드 추가.

**5. 공통 파일 동기화**: 체크리스트는 `checklists/index.html`(카드 추가, New배지 이동) + `_includes/footer.html`(Checklists 컬럼) + `llms.txt`(Checklists 섹션). 도구는 `index.html`(카드 추가, New배지 이동) + `tools/index.html`(검색용 data속성 포함 카드 추가) + `_includes/footer.html`(Tools 컬럼) + `llms.txt`(Tools 섹션).

**6. QA(전수)**
- 전체 `_posts`(37개)+`tools`+`checklists`(76개 파일) front matter YAML 전수 통과.
- JSON-LD 오류 0건, FAQ 스키마-본문 1:1 매칭(체크리스트A 6/6, 도구B 6/6).
- slug 중복 없음(37개), permalink 중복 없음(37개, index 제외).
- 전체 링크 재스캔 — 브로큰 링크 0건.
- tool-card 개수: `index.html`/`tools/index.html` 31개 = 실제 tool 파일 31개 일치. `checklists/index.html` 카드 6개 = 실제 checklist 파일 6개 일치.
- div 균형: 역링크 추가로 수정한 기존 파일(kitten-litter-training-timeline, new-kitten-checklist, checklists/index.html, index.html, tools/index.html) 전부 짝 맞음.

**오늘(세션 S) 최종 페이지 수**: tools 31 + posts 37 + checklists 6 = 74페이지. 신규 순증 2개(`new-guinea-pig-checklist`, `cat-introduction-timeline`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **배치 4(해외 이동 타임라인, 구충 스케줄)만 남았음 — ⚠️ 둘 다 건강/규제 정보라 추론 강도 높게 유지할 것. 특히 해외 이동 타임라인은 국가별 요건을 단정하지 말고 "등급(tier)" 추상화로만 다뤄야 한다는 지시가 있었음.**
- 구충 스케줄 계산기는 사용자 지시에 따라 "기존 백신 계산기와 너무 겹친다고 판단되면 새 URL 대신 기존 계산기 확장"도 선택지로 열려 있음 — 진행 시 이 판단부터 먼저 내리고 근거를 보고할 것.
- 이번 세션으로 별도 채팅에서 발굴한 12개 후보(S급4+A급4+B급4) 중 배치1·2·3(총 8개, S급4+A급4)이 전부 완료됨. 배치4(B급 중 2개)만 남음.

---

### 세션 T — 배치 4 실행(최종): 펫 해외이동 타임라인 플래너 + 구충 스케줄(기존 계산기 확장 판단) (7/27, 세션 S 직후)

**배경**: 별도 채팅에서 발굴한 12개 후보 중 마지막 배치 4. 도구 A(해외이동)는 정확도 리스크가 크다고 사용자가 명시적으로 경고해 추론 강도를 높게 유지하며 진행. 도구 B(구충 스케줄)는 "기존 백신 계산기와 겹치면 새 URL 대신 확장" 판단권을 위임받음.

**1. 신규 도구 A — `tools/pet-travel-timeline-planner.html`**

- 사전 리서치(웹서치, 정확도 리스크 높은 페이지라 USDA APHIS·CDC 공식 페이지 포함 다수 소스 교차검증):
  - **마이크로칩 → 광견병 접종 순서**: USDA APHIS·CDC 공식 페이지(프랑스/독일/스페인/일본 등 개별 국가 안내 다수)에서 "광견병 백신은 반드시 마이크로칩 삽입 이후에 접종해야 유효"라는 문구를 반복 확인. 순서가 바뀌면 재접종 필요.
  - **항체검사(FAVN) 대기기간**: 채혈은 접종 후 최소 30일 경과 필요, 검사기관 처리기간 통상 2-6주(성수기 6-8주), 결과 통과 후 추가 대기기간이 목적지에 따라 30일(하와이)~90일(EU 다수)~180일(호주·뉴질랜드·일본)까지 편차가 큼을 6개 이상 소스로 확인.
  - **건강증명서 유효기간**: EU向은 USDA 배서로부터 도착까지 10일 이내라는 규정을 USDA 공식 독일/스페인 페이지에서 직접 확인.
  - **USDA 인증 수의사 요건**: 인증받지 않은 수의사는 서류 작성 자체가 불가하며 VEHCS 시스템을 통해 제출해야 한다는 점을 APHIS 공식 페이지로 확인.
- **국가별 단정 금지 원칙을 철저히 준수**: 입력은 특정 국가가 아니라 "등급(tier) 1/2/3"(항체검사 불필요/항체검사+중간대기/항체검사+최장대기)로만 추상화. FAQ에서도 "왜 국가명을 명시하지 않는가"를 별도 문항으로 만들어 이유(요건이 자주 바뀜)를 설명.
- **출발일 기준 역산 마일스톤**: 건강증명서(출발 10일 전) → [등급2/3만] 결과 후 대기 시작일 → 채혈일(대기+검사기간 역산) → 광견병 접종일(채혈 30일 전) → 마이크로칩(접종과 동일 시점, 반드시 그 이전). 대표 수치는 등급1(백신 후 30일), 등급2(대기 90일+검사 30일), 등급3(대기 180일+검사 30일)로 설정 — 전부 "일반적으로 이 정도"라는 문구와 함께, 정확한 수치는 목적지마다 다르다는 점을 반복 명시.
- **고정 경고문 2곳 배치(사용자 지시 그대로)**: 페이지 상단(입력 폼 위)과 결과 영역 하단 양쪽에 "실제 요건은 목적지 정부와 USDA APHIS 공식 페이지에서 반드시 확인하세요. 이 도구는 일정 계획 보조용입니다." 고정 노출 — JS 코드로도 확인.
- 마일스톤 중 오늘 날짜보다 과거인 항목은 빨간색으로 강조하고 "이미 지난 날짜 — 즉시 수의사에게 연락하세요" 경고 표시.
- 역링크(양방향): `titer-test-vs-revaccination-calculator` ↔ 신규 도구(항체검사가 두 도구의 공통 접점).
- FAQ 6개, 스키마+본문 1:1 — 최초 작성 시 스키마와 본문의 따옴표 스타일 불일치(작은따옴표 vs 큰따옴표)로 5/6 매칭 실패가 발견되어 즉시 수정, 재검증 후 6/6 통과.
- **내부 일관성 재검증**: 결과 텍스트에 "최장 등급은 출발 3-6개월 전부터 준비"라고 썼다가, 실제 도구의 계산 로직(node로 직접 실행 검증)이 등급3 기준 약 8개월 전 마일스톤을 산출한다는 걸 발견 — 본문·FAQ 문구를 "6-9개월"로 수정해 도구의 실제 계산 결과와 서술이 어긋나지 않도록 정합성 확보. (이 점검이 이번 세션에서 가장 중요했던 정확도 검증 단계.)

**2. 도구 B 판단 — 구충 스케줄은 신규 URL 대신 기존 백신 계산기 확장으로 결정**

- **판단 근거(사용자에게 보고)**: (1) 입력값이 완전히 동일함 — 백신 계산기가 이미 "나이(년/월/주)" 입력을 받고 있어 별도 나이 입력 UI를 다시 만드는 게 중복. (2) 현재 사이트의 최우선 리스크가 "미색인 URL 증가"라고 handover에 여러 세션째 명시돼 있음 — 새 URL을 늘리기보다 이미 트래픽이 있는 페이지를 보강하는 쪽이 낫다고 판단. (3) 신규 오너가 백신 일정과 구충 일정을 동시에 궁금해하는 경우가 많아, 같은 페이지에서 같이 보여주는 게 사용자 경험상으로도 자연스러움.
- **실행**: `dog-vaccination-schedule-calculator.html`, `cat-vaccination-schedule-calculator.html` 양쪽에 각각 "🪱 Deworming Schedule" 미니 계산기 섹션을 추가. 기존 나이 입력(`pup-age-*`/`kit-age-*`)을 그대로 재사용하는 별도 버튼("Get My Dog's/Cat's Deworming Schedule →")으로 구현 — 새 입력 필드 없음.
- 사전 리서치(웹서치, CAPC 공식 페이지 capcvet.org 직접 확인): "2주령부터 시작, 2주 간격으로 반복하다가 생후 2개월부터 매월, 생후 6개월부터 분기별"이 CAPC 공식 일반 가이드라인. 새끼고양이는 태반을 통한 감염이 없어(강아지는 임신 중 태반감염 가능) 통상 1주 늦은 3주령부터 시작한다는 점을 복수 2차 소스(UW-Madison 수의대, petcare-ai)로 확인 후 반영 — 사용자 브리핑과 정확히 일치.
- **필수 콘텐츠 전부 반영**: "왜 한 번으로 안 끝나는가"(성충만 죽고 조직 내 유충은 다음 세대로 재성숙) 문제해결 섹션, 회충의 인수공통 위험(아동 특히 취약) 별도 섹션, 분변검사 병행 권장(연 2회 이상, CAPC) 섹션.
- **절대 금지 원칙 준수**: 약물 용량·mg/kg·제품별 투여량은 전혀 다루지 않음 — JS 로직도 "단계(phase)"와 "간격"만 계산하고 결과 텍스트에도 명시적으로 "이 계산기는 일정과 간격만 다루며, 정확한 제품·용량은 수의사가 결정한다"는 문구를 FAQ에 고정 포함.
- 역링크(양방향): `flea-tick-prevention-cost-calculator` ↔ 두 백신 계산기(사용자 지시대로 — 구충·벼룩진드기가 종종 같은 예방 스케줄로 묶여 다뤄지므로).
- FAQ 각 페이지에 5개씩 추가(스키마+본문 1:1), front matter description을 구충 기능 반영해 갱신, llms.txt의 두 항목도 구충 기능 설명 추가.
- QA: 두 페이지 모두 JSON-LD FAQ 8/8 매칭(기존 3개+신규 5개), div 균형, `node --check`로 JS 문법 확인, **구충 단계 경계값(강아지 2주/8주/26주, 고양이 3주/9주/26주)을 node로 직접 여러 나이값 대입해 시뮬레이션 검증** — CAPC 수치와 정확히 일치 확인.

**3. 공통 파일 동기화**
- 도구A(신규 URL): `index.html`(카드 추가, New배지 이동) + `tools/index.html`(검색용 data속성 포함) + `_includes/footer.html`(Tools 컬럼) + `llms.txt`(Tools 섹션 신규 항목).
- 도구B(기존 확장, 신규 URL 아님): `llms.txt`의 기존 dog/cat 백신 계산기 항목에 구충 기능 설명 추가. index.html/tools/index.html의 카드 `<p>` 설명문은 그대로 둠(핵심 기능인 백신 위주 설명 유지, 과도한 변경 지양).

**4. QA(전수)**
- 전체 `_posts`(37개)+`tools`+`checklists`(77개 파일) front matter YAML 전수 통과.
- JSON-LD 오류 0건. FAQ 스키마-본문 1:1: 신규 도구A 6/6(따옴표 불일치 1건 발견 후 즉시 수정), dog-vaccination-schedule-calculator 8/8, cat-vaccination-schedule-calculator 8/8.
- slug 중복 없음(37개), permalink 중복 없음(38개, index 제외 — 신규 URL 1개만 추가).
- 전체 링크 재스캔 — 브로큰 링크 0건.
- tool-card 개수: `index.html`/`tools/index.html` 32개 = 실제 tool 파일 32개 일치.
- div 균형: 역링크·확장으로 수정한 모든 기존 파일(titer-test-vs-revaccination-calculator, flea-tick-prevention-cost-calculator, dog/cat-vaccination-schedule-calculator, index.html, tools/index.html, footer.html) 전부 짝 맞음.
- **정확도 리스크가 높은 도구A는 계산 로직을 node로 3개 등급 전부 실행해 마일스톤 날짜 체인이 내부적으로 일관됨을 확인**(예: 등급2/3에서 "대기 시작일" 마일스톤 = 채혈일+검사기간과 정확히 같은 날짜로 산출됨을 확인) — 계산 로직과 서술 텍스트("6-9개월") 간의 불일치를 발견해 즉시 수정한 것이 이번 세션 QA의 핵심 성과.

**오늘(세션 T) 최종 페이지 수**: tools 32 + posts 37 + checklists 6 = 75페이지. 신규 순증 1개(`pet-travel-timeline-planner`) — 구충 스케줄은 신규 URL이 아니라 기존 2개 페이지 보강이므로 페이지 수에 포함 안 됨.

**별도 채팅에서 발굴한 12개 후보(S급4+A급4+B급4) 중 배치1~4 전부 완료.** 최종 집계: 신규 URL 11개(spay-neuter-recovery-timeline, pet-insurance-waiting-period-tracker, neuter-timing-by-breed-size, puppy-socialization-checklist, new-guinea-pig-checklist, cat-introduction-timeline, pet-travel-timeline-planner = 7개 신규 페이지) + 기존 페이지 보강 다수(구충 스케줄은 신규 URL 없이 흡수).

**다음 세션에서 확인할 것**:
- 오늘 만든 `pet-travel-timeline-planner`의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- 구충 스케줄을 추가한 두 백신 계산기(`dog-vaccination-schedule-calculator`, `cat-vaccination-schedule-calculator`)의 노출 변화 확인 — 콘텐츠 보강이 기존 트래픽에 긍정적 영향을 주는지 관찰(세션 M 이후 반복 확인해온 "보강 효과 시차" 패턴과 비교).
- 12개 후보 전부 소진됐으므로, 다음 GSC/GA 데이터 확인 시점에는 다시 신규 클러스터 발굴부터 시작해야 함(이번처럼 별도 기획 전용 대화에서 웹서치 기반 후보 리스트를 새로 뽑는 방식 반복 권장).
- Coverage 21개 미색인 이슈는 여러 세션째 미해결 — 사용자가 GSC UI에서 개별 URL 재크롤 요청(특히 `cat-pregnancy-calculator`)을 해줬는지 다음 GSC 데이터에서 확인.

---

### 버그 수정 (세션 T 직후, 세션 U 이전 — 별도 커밋, handover 기록 누락분 소급 반영)

세션 T 직후 사용자가 화면 캡처로 버그 2건을 신고해 별도 커밋(`7aef55e`)으로 수정함. 이번 세션 U 진행 전에 기록을 남겨둔다.

1. **`cat-vaccination-schedule-calculator.html` 스크립트 전체 파손**: 구충 스케줄 텍스트의 `aren't` 축약형을 이스케이프하다가 백슬래시가 4개로 겹쳐써져서(`aren\\\\'t`) 문자열이 중간에 끊기고 JS 파싱 자체가 깨짐(`Uncaught SyntaxError: Unexpected identifier 't'`). 스크립트 블록 전체가 실패해 백신·구충 버튼 둘 다 죽음.
   - **QA 프로세스 자체의 결함 발견**: 기존 QA 스크립트가 `scripts[0]`(작은 프린트 함수)만 `node --check`했고, 실제 버그가 있던 두 번째(메인) `<script>` 블록은 검사하지 않아 "문법 오류 없음"으로 잘못 보고했었음. → **이후 모든 세션의 QA는 페이지의 모든 `<script>` 블록을 인덱스 상관없이 전부 검사**하도록 교정(이번 세션 U부터 실제 반영, 79개 파일 49개 스크립트 블록 전수 검사 완료).
   - 수정: 축약형 자체를 없애고 "are not infected"로 재작성.
2. **`pet-travel-timeline-planner.html` 프린트 첫 페이지 빈 페이지**: 페이지 상단 고정 경고박스에 `no-print` 클래스가 빠져 인쇄 시 결과 박스가 통째로 2페이지로 밀려남. 수정: `no-print` 클래스 추가.

두 버그 모두 node로 재현 확인 후 수정, 사이트 전체 재스캔으로 동일 패턴 다른 곳에 없음을 확인. 이 교훈이 이번 세션 U의 QA 체크리스트에 정식으로 편입됨(아래 참고).

---

### 세션 U — 배치 1 실행: 강아지 합사 타임라인 + 신생아 준비 타임라인 (8/1, 별도 기획 대화의 12개 신규 후보 중 배치 1)

**배경**: 별도 채팅에서 GSC/GA 분석과 무관하게 신규 클러스터를 대량 발굴하는 기획 전용 세션을 진행, 웹서치로 경쟁조사까지 마친 12개 후보(S급4+A급4+B급4)를 배치로 정리해 전달받음. 이번 세션은 배치 1(S급 2개)을 그대로 실행.

**⚠️ 사용자가 지난 버그 2건을 명시적으로 QA 체크리스트에 추가해서 지시** — 아래 QA 섹션에 전부 반영.

**1. 신규 도구 A — `tools/dog-introduction-timeline.html`**

- 기존 `cat-introduction-timeline.html`을 구조 템플릿으로 삼되 내용은 완전히 새로 작성(복붙 아님 — 개와 고양이 합사 프로토콜이 실제로 다름을 웹서치로 확인 후 반영).
- 웹서치로 확인한 핵심 사실: 중립 지역 필수(집·마당에서 첫 대면은 "가장 흔한 실패 원인"), 평행 산책은 20~40ft에서 시작해 서로 무시하는 상태가 될 때까지 좁히기, 각도 접근 후 짧은 냄새 맡기(정면 대면은 대치 신호로 읽힘), 귀가 시 기존 개가 먼저 입장, 자원 보호 징후 시 2~4주 구조적 분리, 싸움 발생 시 24시간 이상 완전 분리 후 더 먼 거리에서 평행 산책부터 재시작, 공격 이력이 있으면 전문 트레이너 개입 필수.
- 입력: 합사 시작일 / 새 개 유형(강아지·성견) / 기존 개 나이대 / 기존 개 마릿수. 출력: 6단계 타임라인(중립지역 첫 대면 → 평행 산책 → 각도 접근·짧은 냄새 → 함께 귀가 → 실내 감독 상호작용 → 감독 없는 시간 점진 확대), 각 단계 "다음 단계로 넘어가도 되는 신호"/"되돌려야 하는 신호" 고정 텍스트.
- 강아지 프로필(더 빠름, day 0-21)과 성견 프로필(더 느림, day 0-45, 자원보호 이력 시 2-4주 별도 언급)을 별도 데이터셋으로 분리 — node로 날짜 계산 체인 검증 완료.
- 비교표 2개(강아지 합사 vs 성견 합사 / 순조로운 신호 vs 경고 신호), 문제해결 섹션(자원 보호·싸움 발생·공격 이력) 전부 반영. FAQ 6개, 스키마+본문 1:1.

**2. 신규 도구 B — `tools/new-baby-pet-prep-timeline.html`**

- 입력: 출산 예정일 / 종(개·고양이) / 현재 문제행동 유무. 출력: 예정일 기준 역산 마일스톤(120일 전 행동교육 기초 → 90일 전 소리 둔감화 시작 → 60일 전 도구연습·자원접근성 점검·루틴 전환 → 30일 전 안고다니기 리허설·핸들링 숙달 → 예정일 냄새 노출(병원에서 아기담요 먼저 보내기) → +2일 귀가 첫 대면).
- 종별로 완전히 다른 내용 반영(사용자 지시대로 "같게 쓰지 마라"): 개는 유모차 연습·베이비게이트·인형 안고다니기, 고양이는 소리 노출 대신 **자원 접근성 감사**(리터박스·급식·수직공간이 육아용품에 막히지 않는지)와 스스로 다가오게 두는 방식으로 완전히 다르게 작성.
- 고정 경고(결과 영역): "아무리 순한 반려동물이라도 아기와 단둘이 두지 마세요", 얼굴 핥기 금지 명시.
- 문제해결 섹션: 아기 소리에 떨거나 숨거나 배변 실수를 하면 전문가(수의행동전문가/인증 트레이너) 개입 신호라는 점 명확히 서술.
- 비교표 1개(개 준비 vs 고양이 준비). FAQ 6개, 스키마+본문 1:1.
- **의도적으로 링크 안 건 것(사용자 지시)**: 도구 B ↔ dog/cat-vaccination-schedule-calculator는 연결 안 함(관련성 약함 판단). annual-pet-cost-calculator에도 안 걸고 대신 /checklists/ 허브로 연결.

**3. 역링크(양방향, 지시사항 그대로 이행)**
- `cat-introduction-timeline` ↔ `dog-introduction-timeline`(자매 도구).
- `new-puppy-checklist` → 도구A, `puppy-socialization-checklist` → 도구A.
- `puppy-socialization-checklist` → 도구B(사람·아이 노출 항목과 직접 연결이라는 지시 반영).

**4. 공통 파일 동기화**: `index.html`(카드 2개 추가, New배지 이동) + `tools/index.html`(검색용 data 속성 포함) + `_includes/footer.html`(Tools 컬럼) + `llms.txt`(Tools 섹션 2개 항목).

**5. QA(전수, 지난 버그 2건 교훈 전부 반영)**
- **(버그1 교훈) 모든 `<script>` 블록을 인덱스 상관없이 전수 검사**: 전체 사이트 79개 파일에서 스크립트 블록 49개 전부 `node --check` 통과(0건 오류) — 신규 파일 2개뿐 아니라 사이트 전체 재검증.
- **(버그2 교훈) JS 문자열 아포스트로피 축약형 전면 금지**: 신규 2개 파일 작성 시 처음부터 축약형(aren't, isn't, don't 등)을 JS 문자열에 전혀 쓰지 않았고, `desc`/`forward`/`back` 필드가 전부 큰따옴표(") JS 문자열이라 그 안의 아포스트로피(dog's, dogs' 등)는 이스케이프가 필요 없는 안전한 상태임을 직접 확인. 예외적으로 이중 따옴표를 문자열 안에 넣어야 했던 한 곳("something small")은 정상적으로 이스케이프됐음을 grep+node로 재확인.
- **(버그3 교훈) 새 안내박스 no-print 여부 전수 스캔**: `.tool-box` 앞에 나오는 인라인 background 스타일 박스 중 `no-print` 클래스가 빠진 곳이 있는지 정규식으로 전체 tools 폴더 재스캔 — 0건.
- YAML 79개 파일 통과, JSON-LD 0오류, FAQ 스키마-본문 1:1(도구A 6/6, 도구B 6/6), div 균형(신규 2개 + 역링크 수정한 기존 4개 파일 전부), 링크 재스캔 0건 깨짐, tool-card 개수 일치(34=34=34).
- **날짜 계산 로직 node 검증**: 도구A(강아지·성견 두 프로필 각 6단계), 도구B(개·고양이 두 종 각 6개 마일스톤, offsetDays 음수 처리 포함)를 node로 직접 실행해 시간 순서와 날짜 산출이 서술 텍스트와 일치함을 확인.
- **빌드 확인은 Actions API 사용**(사용자가 지난 세션의 실제 경험을 근거로 명시적으로 지시 — legacy Pages Builds API가 최신 커밋을 못 잡는 저장소임).

**오늘(세션 U) 최종 페이지 수**: tools 34 + posts 37 + checklists 6 = 77페이지. 신규 순증 2개(`dog-introduction-timeline`, `new-baby-pet-prep-timeline`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **별도 채팅에서 발굴한 배치 2(시니어 케어 체크리스트, 강아지 유치 타임라인 — 둘 다 추론 강도 High 필수), 배치 3(펫보험 청구 환급액 계산기, 반려동물 동반 이사 체크리스트), 배치 4(치아 홈케어/두 번째 반려동물 비용/크레이트 훈련/햄스터 체크리스트 — 이 배치는 만들기 전에 "만들지 말지"부터 판단해야 함)를 순서대로 진행할 것.**
- 이번에 세운 새 QA 표준(모든 스크립트 블록 전수 검사, 아포스트로피 축약형 금지, no-print 스캔)을 다음 세션들에도 계속 유지할 것 — handover.md의 "작업 방식" 섹션에 정식 반영을 고려.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 V — 배치 2 실행: 시니어 반려동물 케어 체크리스트 + 강아지 유치 타임라인 (8/1, 세션 U 직후)

**배경**: 별도 채팅에서 발굴한 12개 후보 중 배치 2. 사용자가 "시니어는 건강·정서 민감 영역이라 표현 수위 판단이 계속 필요하다"며 추론 강도를 명시적으로 높게 유지하라고 지시.

**1. 신규 체크리스트 A — `checklists/senior-pet-care-checklist.html`**

- **프레이밍 원칙을 문구 전체에 엄격 적용**: "노화는 질병이 아니라 정상적인 생애 전환기"라는 톤을 헤더·디스클레이머·FAQ 전체에 일관 반영, 겁주는 표현 배제. 진단·투약·용량은 전혀 다루지 않고 "관찰 후 수의사에게 물어볼 것" 수준으로만 서술. **안락사·임종 콘텐츠는 명시적으로 배제**(기존 QoL 계산기+euthanasia 포스트 영역으로 남겨둠) — 작성 후 "euthaniz/dosage/mg per kg" 등 금지어 전수 스캔으로 0건 확인.
- 웹서치로 확인한 사실: 체급별 시니어 진입 연령(소형 10-12세/중형 8-10/대형 6-8/초대형 5-6, 고양이 대략 10-12 — 사용자 브리핑과 일치), 시니어 검진 연 2회(VCA·AAHA 등 다수 소스), 시니어 혈액검사 패널 구성(CBC·화학패널·요검사·T4 갑상선검사, ± 혈압측정) — **항목명만 나열, 수치 해석·정상범위는 전혀 다루지 않음**, 관절염·치과질환이 "그냥 노화"로 가장 흔히 오인/과소진단되는 2대 질환이라는 점 복수 소스로 확인.
- **인지기능장애(DISHA)는 의도적으로 "관찰 항목" 수준으로만 축소**: DISHA 5개 범주(방향감각상실·상호작용변화·수면주기변화·배변실수·활동량변화)를 웹서치로 정확히 확인했지만, 사용자 지시("진단 도구로 만들지 마라")에 따라 **자가 채점 체크리스트나 프레임워크로 구조화하지 않고**, 체크리스트 항목 1개("새로운 혼란·방향감각상실·배변실수 기록해서 수의사에게 공유")와 FAQ 답변 1개로만 가볍게 다룸 — 진단 도구처럼 보이지 않도록 의도적으로 얕게 처리.
- 개·고양이 공용 통합형(기존 `pet-emergency-kit-checklist.html` 패턴). 항목 19개, 6개 섹션(Understanding Your Senior Pet 2 / Vet Care & Screening 4 / Home & Mobility 5 / Nutrition 2 / Mental & Behavioral Wellness 3 / Comfort & Daily Life 3). FAQ 6개, 스키마+본문 1:1.

**2. 신규 도구 B — `tools/puppy-teething-timeline.html`**

- 입력: 강아지 나이(개월/주). 출력: 현재 유치 단계 + 다음 단계. 웹서치로 확인한 7단계 경계값을 코드에 정확히 반영(2주 유치 맹출 시작/6-8주 유치 28개 완성/12-16주 탈락 시작/16-26주 영구치 맹출/26-30주 영구 어금니/30주+ 완성) — node로 여러 주령값 대입해 경계값 전부 검증.
- **잔존유치 섹션**: 4개월(16주)부터 확인 시작 권고, 중성화 수술(통상 5-7개월)과 시기가 겹쳐 같은 마취 중에 발치하는 경우가 많다는 실용적 조언을 웹서치로 정확히 확인 후 반영 — spay-neuter-cost-calculator/spay-neuter-recovery-timeline/neuter-timing-by-breed-size 3개 도구로 연결.
- 씹기 폭증 시기(3-6개월)가 배변훈련 퇴행 시기와 겹친다는 점 → `puppy-potty-training-regression` 포스트로 연결.
- 안전한 씹을거리 vs 피할 것 비교표 — 특정 제품명 없이 "엄지손톱으로 눌렀을 때 살짝 눌리는 정도" 같은 일반 기준으로만 서술(사용자 지시 반영).
- FAQ 5개, 스키마+본문 1:1.

**3. 역링크(양방향, 지시사항 그대로 이행)**
- 체크리스트A ↔ `dog-quality-of-life-calculator`, ↔ `cat-quality-of-life-calculator`(기존 post-cta 카드 패턴에 맞춰 추가).
- 체크리스트A ↔ `dog-vet-visit-scheduler`, `cat-vet-visit-scheduler`(연 2회 검진 접점).
- 체크리스트A ↔ 시니어 급여 포스트 2개(`how-much-should-senior-dog-eat`, `how-much-should-senior-cat-eat` — slug 직접 확인 후 정확한 링크로 연결).
- 도구B ↔ `dog-vaccination-schedule-calculator`, ↔ `puppy-potty-training-calculator`, ↔ `dental-cleaning-cost-calculator`, → `new-puppy-checklist`.

**4. 공통 파일 동기화 — QA 과정에서 누락 발견 후 수정**
- 처음 QA에서 tool-card 개수 불일치(34=34 vs 실제 35개)를 발견 — `index.html`/`tools/index.html`에 `puppy-teething-timeline` 카드 추가를 빠뜨렸던 것을 확인 후 즉시 수정. `checklists/index.html`도 동일하게 `senior-pet-care-checklist` 카드 누락을 발견해 수정. **이 실수는 "공통파일 동기화를 QA 이전에 끝냈다고 착각하고 QA를 돌린 것"이 원인 — 다음 세션은 공통파일 동기화 직후 반드시 카드 개수부터 재확인할 것.**
- `_includes/footer.html`(Tools/Checklists 컬럼 각각), `llms.txt`(Tools/Checklists 섹션 각각) 정상 반영.

**5. QA(전수, 지난 세션 표준 3가지 전부 적용 + 이번 세션에서 Rule B 정밀도 개선)**
- **Rule A(모든 스크립트 블록 전수 검사)**: 81개 파일 50개 스크립트 블록 전부 `node --check` 통과, 0건 오류.
- **Rule B(아포스트로피 축약형 스캔) — 이번 세션에서 탐지 로직을 라인 단위로 정밀화**: 1차 스캔은 정규식이 여러 줄에 걸쳐 과도하게 매칭돼 오탐이 많았음(세션 U에서 이미 지적된 문제가 재발) → 라인 단위 스캔으로 교정. 교정 후에도 기존 파일(`dog/cat-quality-of-life-calculator`, `dog/cat-vaccination-schedule-calculator`, `dog/cat-vet-visit-scheduler`, `dog/cat-age-calculator`) 여러 곳에서 `it\'s`, `dog\'s` 같은 **단일 백슬래시로 정상 이스케이프된 기존 패턴**이 걸렸으나, Rule A가 이미 해당 스크립트 블록 전부를 오류 없이 통과시켰다는 사실로 안전함을 재확인 — 이번 세션에 새로 만든 파일 2개는 이 패턴이 전혀 없음(전부 큰따옴표 문자열 사용).
- **Rule C(no-print 스캔)**: 0건.
- YAML 81개 파일 통과, JSON-LD 0오류, FAQ 스키마-본문 1:1(체크리스트A 6/6, 도구B 5/5), slug 중복 없음(37개), permalink 중복 없음(42개), 링크 재스캔 0건 깨짐.
- **최종 tool-card/checklist-card 개수 일치 재확인**: `index.html`/`tools/index.html` 35=35=35, `checklists/index.html` 7=7.
- div 균형: 신규 2개 + 역링크 수정한 기존 9개 파일 전부 짝 맞음.
- 유치 단계 경계값 node 시뮬레이션 검증(0/1/2/3/5/7/8/10/12~52주 대입, 전부 사용자 브리핑 수치와 일치).

**오늘(세션 V) 최종 페이지 수**: tools 35 + posts 37 + checklists 7 = 79페이지. 신규 순증 2개(`senior-pet-care-checklist`, `puppy-teething-timeline`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **별도 채팅에서 발굴한 배치 3(펫보험 청구 환급액 계산기, 반려동물 동반 이사 체크리스트), 배치 4(치아 홈케어/두 번째 반려동물 비용/크레이트 훈련/햄스터 체크리스트 — "만들지 말지"부터 판단 필요)를 순서대로 진행할 것.**
- **공통파일 동기화 직후 tool-card/checklist-card 개수를 바로 재확인하는 습관을 들일 것** — 이번 세션에 실제로 누락이 있었고 QA에서 잡아냈지만, 애초에 순서를 "동기화 → 개수확인"으로 명확히 분리했으면 두 번 작업할 필요가 없었음.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 W — 배치 3 실행: 펫보험 청구 계산기 + 반려동물 동반 이사 체크리스트 (8/1, 세션 V 직후)

**배경**: 별도 채팅에서 발굴한 12개 후보 중 배치 3. 세션 V의 교훈(공통파일 동기화 직후 즉시 개수 재확인)을 이번 세션부터 실제 적용.

**⚠️ 중요 — 사용자 브리핑과 실제 조사 결과가 반대였던 부분을 발견하고 정정함**: 사용자 지시문은 "건별공제는 만성질환처럼 매년 재발하는 경우에 훨씬 불리하다"고 서술했으나, 웹서치(Spot·Trupanion·PetMD·Money.com·TailSmart 등 다수 소스)로 확인한 업계 표준 정의는 **정반대**였음 — 건별(per-incident/per-condition) 공제는 **해당 조건에 대해 평생 딱 한 번만** 내는 구조라 만성질환에는 오히려 **유리**하고, 연간(annual) 공제가 매 갱신마다 다시 내야 해서 동일 만성질환이 여러 해 재발할 경우 **더 불리**함. (반대로 건별공제는 서로 무관한 여러 질환이 새로 생길 때마다 공제를 새로 내야 해서 그 경우엔 연간공제가 유리 — 이 부분은 사용자 브리핑과 결과적으로 같은 결론.) **핵심 wedge(연간 vs 건별 나란히 비교)는 브리핑 그대로 구현했지만, "어느 쪽이 만성질환에 유리한가"의 방향은 정확한 업계 정의에 맞춰 수정해서 반영함.** 계산 로직도 이 정정된 이해를 바탕으로 구현하고 node로 5년치 시나리오를 직접 계산해 방향성이 실제로 그렇게 나오는지 검증함(연간공제 5년합계 OOP $3500 vs 건별공제 5년합계 OOP $1700 — 건별이 더 저렴하게 산출됨, 계산 로직과 서술 텍스트 일치 확인).

**1. 신규 도구 A — `tools/pet-insurance-claim-calculator.html`**

- 입력: 청구금액/공제액(100~1000 드롭다운)/공제유형(연간·건별)/올해(또는 해당 조건) 이미 충족한 공제액/환급률(70·80·90%)/올해 남은 연간한도. 출력: 예상 환급액/본인부담액/남은 공제액/남은 연간한도.
- **차별화 섹션**: 동일 조건이 5년간 매년 재발한다고 가정했을 때 연간공제 vs 건별공제 5년 누적 본인부담액을 표로 나란히 비교하는 별도 계산 버튼 — node로 여러 시나리오(정상 청구/공제액 미만 청구/공제 일부 충족 상태)를 검증 후 반영.
- 특정 보험사 추천·순위 전혀 없음, 업계 일반 범위만 중립적으로 서술. "어느 상황에 어느 구조가 유리한가" 비교표(만성질환 단일=건별 유리/여러 무관 질환=연간 유리/예측 불가=연간이 더 안전한 기본값)로 균형 잡힌 결론 제시.
- FAQ 5개, 스키마+본문 1:1.

**2. 신규 체크리스트 B — `checklists/moving-with-pets-checklist.html`**

- 날짜순 5단계(이사 4주 전/2주 전/1주 전/이사 당일/도착 후 첫 주), 총 24개 항목.
- 웹서치로 확인한 실무 사실 전부 반영: 마이크로칩 주소 변경이 "가장 흔히 잊는 항목"이라는 점(AAHA·복수 이사업체 블로그로 확인), 이사 당일 안전한 방 격리+"열지 마세요" 표지판(탈출 방지, 이사 중 실종의 가장 흔한 원인), 도착 후 한 방부터 점진적 개방, 고양이는 기존 리터박스·리터 브랜드 유지(리터 회귀 트리거), 고양이 실외 노출은 최소 2-3주 대기, 지역별 반려동물 등록·목줄·품종 규제 사전 확인.
- 고양이 리터 회귀 항목 → 기존 `kitten-litter-training-regression` 포스트로 연결(slug 직접 확인 후 정확한 링크).
- 항목 24개, FAQ 6개, 스키마+본문 1:1.

**3. 역링크(양방향, 지시사항 그대로 이행)**
- `pet-emergency-kit-checklist` ↔ `moving-with-pets-checklist`(둘 다 "비상/이동" 성격).
- `annual-pet-cost-calculator` → 도구A(단방향, 지시대로).
- `/checklists/` 허브 → 체크리스트B(카드 추가로 자연스럽게 연결).
- **추가로 3자 양방향 완성**: 도구A ↔ `pet-insurance-cost-estimator` ↔ `pet-insurance-waiting-period-tracker` 보험 클러스터 3개 도구 전부 서로 연결(지시사항의 "3자 양방향 연결" 요구 정확히 이행).

**4. 공통 파일 동기화 — 이번엔 즉시 개수 검증 적용**
- `index.html`/`tools/index.html`/`checklists/index.html` 카드 추가 직후 각각 바로 `grep -c`로 실제 파일 개수와 대조(36=36, 8=8) — 세션 V에서 지적된 "동기화 후 QA까지 가서야 발견" 패턴을 이번엔 재발시키지 않음.
- `_includes/footer.html`(Tools/Checklists 컬럼), `llms.txt`(Tools/Checklists 섹션) 정상 반영.

**5. QA(전수, 3가지 표준 규칙 전부 적용)**
- Rule A(모든 스크립트 블록 전수 검사): 83개 파일 51개 스크립트 블록 전부 `node --check` 통과, 0건 오류.
- Rule C(no-print 스캔): 0건.
- YAML 83개 파일 통과, JSON-LD 0오류, FAQ 스키마-본문 1:1(도구A 5/5, 체크리스트B 6/6), slug 중복 없음(37개), permalink 중복 없음(44개), 링크 재스캔 0건 깨짐.
- 최종 tool-card/checklist-card 개수 일치: 36=36=36, 8=8.
- div 균형: 신규 2개 + 역링크 수정한 기존 6개 파일 전부 짝 맞음.
- **보험 계산 로직 node 검증**: 정상청구/청구액이공제미만/공제일부충족 3개 시나리오 + 5년 만성질환 비교(연간 vs 건별) 전부 수동 계산과 대조해 정확성 확인.

**오늘(세션 W) 최종 페이지 수**: tools 36 + posts 37 + checklists 8 = 81페이지. 신규 순증 2개(`pet-insurance-claim-calculator`, `moving-with-pets-checklist`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **별도 채팅에서 발굴한 배치 4(치아 홈케어/두 번째 반려동물 비용/크레이트 훈련/햄스터 체크리스트)만 남음 — 이 배치는 "만들기 전에 만들지 말지부터 판단"하라는 지시가 있었으니 웹서치 경쟁조사 결과에 따라 실제로 안 만드는 항목이 나올 수 있음.**
- 이번 세션으로 별도 채팅에서 발굴한 12개 후보(S급4+A급4+B급4) 중 11개 완료, 배치4(4개 후보 중 실제 제작 여부 미정)만 남음.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 X — 배치 4(최종): 4개 후보 전부 "만들지 말지" 판단 → 4개 전부 신규 URL 미생성 (8/1, 세션 W 직후)

**배경**: 별도 채팅에서 발굴한 12개 후보 중 마지막 배치 4. 이번 배치는 사용자가 "만들지 말지부터 네가 판단하라"고 명시적으로 위임 — 4개 후보 전부 웹서치 경쟁조사 먼저 진행 후 판단.

**결과 요약: 4개 후보 전부 신규 URL을 만들지 않기로 판단.** 1개(치아 홈케어)는 기존 페이지에 소규모 콘텐츠로 흡수, 3개(두 번째 반려동물/크레이트 훈련/햄스터)는 완전 기각.

**후보 1) 개·고양이 치아 홈케어 스케줄 — 기존 페이지에 소규모 흡수**

- 웹서치 결과: 칫솔질 빈도(매일 이상적, 주3회도 유의미)·VOHC 인증 개념·마취없는 스케일링 반대 근거(AVDC "malpractice" 수준 표현, AAHA 2019 가이드라인도 명시적 반대) 전부 정적 콘텐츠(dvm360·AKC·AVMA·VCA 등)로는 매우 두껍게 존재하지만 인터랙티브 도구는 없음.
- **그러나 기존 `dental-cleaning-cost-calculator.html`을 직접 확인한 결과, 마취없는 스케일링 반대 내용은 이미 전용 FAQ+본문 단락으로 충실히 다루고 있었음** — 조사 포인트 중 "마취 없는 스케일링의 한계"는 사실상 이미 커버된 상태였고, 실제 빈 곳은 **칫솔질 빈도 구체 수치 + VOHC 인증마크 설명** 정도로 생각보다 좁았음.
- 판단: 신규 URL은 정당화하기엔 콘텐츠 볼륨이 부족(개인화 계산 로직이 필요 없는 순수 정적 정보라 계산기 형태와도 안 맞음) → **기존 `dental-cleaning-cost-calculator.html`에 "Home Care Between Cleanings" 섹션 + FAQ 2개 추가로 흡수**. 신규 URL 생성 안 함, 공통파일 동기화·역링크·New배지 작업 불필요(기존 페이지 보강일 뿐).
- FAQ 3개→5개로 증가, 스키마+본문 1:1 재검증(5/5).

**후보 2) 두 번째 반려동물 추가 비용 계산기 — 완전 기각(재확인)**

- **먼저 handover.md 기각 목록 확인 결과, 이 후보는 이미 과거 세션에서 "2번째 반려동물/다마리가구 비용 계산기(calcbee + AKC/Trupanion/Rover 가이드까지)"로 기각된 이력이 있었음** — 사용자에게 이 사실을 먼저 보고.
- 오늘 "증분 비용(marginal/incremental cost)" 이라는 새 각도로 재조사했으나, **CalcBee의 "Multi-Pet Household Cost Calculator"가 이미 정확히 이 각도("일부 비용은 마리수에 비례 증가, 일부는 공유되어 한계비용 체감")를 그대로 구현한 상태**임을 확인 — 제안된 차별화 앵글 자체가 이미 선점됨. AKC의 "Can I Afford a Second Dog?"도 동일 주제를 깊게 다룸.
- 판단: 자기잠식 위험(기존 `annual-pet-cost-calculator`) + 차별화 앵글 자체가 이미 경쟁사에 의해 선점됨 + 재조사해도 이전 기각 사유가 그대로 유효 → **완전 기각, 신규 URL도 흡수도 하지 않음**. 흡수(기존 계산기에 옵션 추가)도 고려했으나, 추가해도 CalcBee가 이미 하는 것과 차별점이 없어 실익이 낮다고 판단.

**후보 3) 크레이트 훈련 타임라인 — 완전 기각**

- **사용자가 미리 경고한 대로, 기존 `puppy-potty-training-calculator.html`을 확인한 결과 이미 "Crate Training vs. Pad Training" 전용 비교표 + FAQ + 계산기 입력값(훈련방식 crate/pad 선택 시 결과가 달라지는 조건부 로직)까지 갖추고 있어 상당히 겹침**을 확인.
- 외부 경쟁조사도 매우 포화(AKC 2개 페이지, Purina 2개 페이지, PAWS/Humane Society, equilibriumcanine, naturalfarmpet, puppysimply 등 7곳 이상)됐고, 전부 정적 "단계별 가이드"라 우리가 붙일 수 있는 비용 차별화 앵글도 없음(크레이트 훈련은 비용이 드는 항목이 아님).
- 판단: 자사 콘텐츠와의 중복 + 외부 레드오션 + 차별화 앵글 부재 3중으로 **완전 기각**. 기존 페이지에 이미 충분히 다뤄지고 있어 흡수할 것도 없음.

**후보 4) 새 햄스터 체크리스트 — 완전 기각 (사용자 가설과 반대 결과)**

- 사용자는 "페럿보다 햄스터가 더 열려있을 가능성이 높다"고 가정했으나, **실제 조사 결과는 정반대**였음: 페럿의 ferret-world.com에 대응하는 **햄스터 전문 사이트가 최소 2곳**(smallpetexpert.com, yourpethamster.com) 확인됨 — 둘 다 DVM 감수·매우 깊은 콘텐츠(케이지 최소면적 100×50cm, 시리안 단독사육 필수, 삼나무/소나무 베딩 금지, 굴파기용 깊은 베딩, 습식꼬리병 등 브리핑에서 요구한 모든 종 고유 항목 이미 다룸).
- **결정적으로, `yourpethamster.com`은 이미 우리가 만들려던 것과 정확히 같은 유형의 인터랙티브 도구를 보유 중** — "Build My Hamster Habitat"(드래그앤드롭 사육장 플래너), "Start Hamster Care Quiz"(7문항 개인화 서식 플랜 생성기). 토끼·기니피그 체크리스트가 성공했던 핵심 근거("정적 콘텐츠 경쟁자만 있고 인터랙티브 도구는 0곳")가 햄스터에는 적용되지 않음 — 오히려 이미 인터랙티브 경쟁자가 존재.
- 판단: 종 확장 패턴의 핵심 전제(무경쟁 인터랙티브 니치)가 깨졌으므로 **완전 기각**. 다음에 종 확장을 다시 시도한다면 햄스터·페럿 둘 다 제외하고 다른 소동물(예: 친칠라, 저빌 등)부터 조사할 것.

**공통 파일 동기화**: 신규 URL이 전혀 없으므로 `index.html`/`tools/index.html`/`checklists/index.html`/`footer.html`의 카드 추가나 New배지 이동 없음. `llms.txt`의 기존 `dental-cleaning-cost-calculator` 항목만 Home Care 섹션 추가를 반영해 갱신.

**QA(전수, 3가지 표준 규칙 적용)**
- Rule A(모든 스크립트 블록 전수 검사): 83개 파일 51개 스크립트 블록 전부 `node --check` 통과, 0건 오류(신규 URL 없어 스크립트 블록 총수는 세션 W와 동일).
- Rule C(no-print 스캔): 해당 없음(신규 박스 추가 없이 순수 텍스트 콘텐츠만 추가).
- YAML 83개 파일 통과, JSON-LD 0오류, FAQ 스키마-본문 1:1(dental-cleaning-cost-calculator 5/5), 링크 재스캔 0건 깨짐.
- tool-card/checklist-card 개수: 36=36=36, 8=8 — 신규 URL이 없으므로 세션 W와 동일하게 유지됨(변화 없음이 곧 정답).

**오늘(세션 X) 최종 페이지 수**: tools 36 + posts 37 + checklists 8 = 81페이지 — **신규 URL 0개, 기존 페이지 1곳만 콘텐츠 보강.**

**별도 채팅에서 발굴한 12개 후보(S급4+A급4+B급4) 전부 소진 완료.** 최종 결과: 신규 URL 11개 생성(배치1~3), 기존 페이지 보강 흡수 2건(구충 스케줄-세션T, 치아홈케어-세션X), 완전 기각 확정 3건(두번째반려동물 재기각, 크레이트훈련, 햄스터).

**다음 세션에서 확인할 것**:
- 지금까지 만든 신규 URL 11개(spay-neuter-recovery-timeline부터 moving-with-pets-checklist까지) 전체의 GSC 노출/색인 여부를 한번에 종합 점검할 시점 — 개별 세션마다 산발적으로 확인해왔는데, 이제 12개 후보가 전부 소진됐으니 전체 배치 성과를 한 번에 리뷰하는 게 좋음.
- **12개 후보가 모두 소진됐으므로, 다음에 신규 콘텐츠가 필요하면 다시 처음부터 신규 클러스터 발굴(웹서치 기반 후보 리스트업)부터 시작해야 함.**
- **기각 후보 갱신**: 이번 세션에 "두 번째 반려동물 비용 계산기"(재기각, CalcBee가 정확히 같은 앵글 선점 확인), "크레이트 훈련 타임라인"(자사 콘텐츠 중복+레드오션), "햄스터 체크리스트"(전문 경쟁사 2곳+인터랙티브 경쟁자 존재)가 기각 목록에 새로 추가됨 — 다음 세션은 이 3개를 재조사하지 말 것.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 Y — 신규 배치 1: 강아지 차멀미/불안 둔감화 플래너 + 고양이 캐리어 훈련 플래너 (8/1, 세션 X 직후)

**배경**: 12개 후보 소진 후 별도 기획 전용 대화에서 새로 발굴한 신규 클러스터 후보군 중 배치 1(S급, 개·고양이 대칭 페어) 실행.

**1. 신규 도구 A — `tools/dog-car-anxiety-desensitization-planner.html`**

- **핵심 차별화(사용자 지시대로 최상단 배치)**: 진짜 멀미(전정기관, 차가 움직인 뒤 증상 시작) vs 불안 주도(차가 움직이기 전부터 증상)를 구분하는 판별 비교표를 계산기보다 먼저 배치. 웹서치로 확인: 강아지는 내이가 미성숙해 멀미가 흔하고 성장하며 나아지는 경우 많음, 성견의 약 15%가 진짜 멀미, 진짜 멀미는 둔감화만으로 완전히 해결 안 되고 수의사 상담 필요(VETgirl·VCA·Today's Veterinary Nurse 등 복수 소스로 확인).
- 입력: 시작일/나이대(강아지·성견·시니어)/증상유형(불안·멀미·혼합)/심각도(경미·중간·심함). 출력: 6단계 타임라인(정차한 차 → 시동만 → 30초 주행 → 블록 한바퀴 → 5분 즐거운 목적지 → 점진 연장), 심각도별 배율(0.6/1.0/1.7)을 날짜 범위에 적용 — node로 3개 심각도 전부 날짜 계산 검증 완료.
- 필수 콘텐츠 전부 반영: 진짜멀미 vs 불안 비교표, 순조로운신호 vs 경고신호 비교표, 실무팁(진행방향 착석/부드러운 운전/식사 3-4시간 전/환기), "차=병원" 학습 문제해결 섹션.
- ⚠️ 약물(Cerenia/maropitant, trazodone)은 이름만 "수의사와 상의할 옵션"으로 언급, 용량·투여법 전혀 안 씀 — 결과 영역 고정 경고에도 재차 명시.
- FAQ 6개, 스키마+본문 1:1.

**2. 신규 도구 B — `tools/cat-carrier-training-planner.html`**

- 입력: 병원 예약일/현재 캐리어 반응(무반응·경계·공황)/캐리어 유형(탑로딩·프론트로딩). 출력: **예약일 기준 역산 2주 카운트다운**(기존 `pet-travel-timeline-planner`의 `subtractDays` 역산 패턴 재사용) — 7단계(캐리어를 가구화 → 캐리어 안/근처 급식 → 자발적 진입 보상 → 문 잠깐 닫기 → 들어올려 몇걸음 → 시동없이 차에 → 짧은 연습주행), 반응 강도별 배율(0.4/1.0/1.8) 적용 — node로 3개 반응강도 전부 역산 날짜 검증 완료.
- 필수 콘텐츠(웹서치로 확인): **탑로딩/분리형 캐리어가 스트레스를 크게 줄이는 이유**(끌어내지 않고 들어올릴 수 있음, 분리형은 하단에 앉은 채 진료 가능), **Feliway는 사용 15~30분 전에 분사**해야 알코올 베이스가 증발함(구체적 수치라 좋은 차별점), Fear Free 인증병원 개념, 보호자 불안 전이.
- 문제해결 섹션(사용자 지시대로): 예약이 급해 둔감화 시간이 없을 때 차선책(페로몬 즉시 분사, 익숙한 담요, 병원에 미리 전화해 항불안제 상담) — **훈련 대체가 아니라는 점 명시**.
- 비교표: 개 차 둔감화 vs 고양이 캐리어 훈련(주요 트리거/신체적 요인/전형적 기간 차이).
- ⚠️ 가바펜틴 등은 이름만 "수의사와 상의" 수준, 용량·타이밍 전혀 안 씀.
- FAQ 6개, 스키마+본문 1:1.

**3. 역링크(양방향, 지시사항 그대로 이행)**
- 도구A ↔ 도구B(자매 도구).
- 도구A ↔ `pet-travel-timeline-planner`, ↔ `moving-with-pets-checklist`.
- 도구B ↔ `cat-vet-visit-scheduler`, ↔ `cat-introduction-timeline`, → `new-kitten-checklist`(단방향, 지시대로).
- `dog-vet-visit-scheduler` → 도구A(단방향, 지시대로).
- 전부 실제 파일에서 양쪽 링크 존재 확인 완료.

**4. 공통 파일 동기화 — 세션V의 교훈 적용(동기화 직후 즉시 카드 개수 확인)**
- `index.html` 카드 추가 직후 바로 `grep -c` 대조(38=38), `tools/index.html`도 즉시 대조(38=38) — 세션V처럼 QA 단계까지 가서야 발견하는 실수 재발 안 함.
- `_includes/footer.html`(Tools 컬럼 2개 추가), `llms.txt`(Tools 섹션 2개 항목 추가) 정상 반영. New 배지를 두 신규 도구로 이동.

**5. QA(전수, 3가지 표준 규칙 적용)**
- Rule A(모든 스크립트 블록 전수 검사): 85개 파일 53개 스크립트 블록 전부 `node --check` 통과, 0건 오류.
- Rule C(no-print 스캔): 0건 — 도구A의 판별 비교표 섹션(`.tool-box` 앞에 위치)이 `no-print` 클래스를 갖고 있는지 특히 확인(과거 세션 T 직후 사고 패턴과 동일 구조라 재확인 필요했음) — 정상.
- YAML 85개 파일 통과, JSON-LD 0오류, FAQ 스키마-본문 1:1(도구A 6/6, 도구B 6/6), slug 중복 없음(37개), permalink 중복 없음(46개), 링크 재스캔 0건 깨짐.
- 최종 tool-card/checklist-card 개수 일치: 38=38=38, 8=8.
- div 균형: 신규 2개 + 역링크 수정한 기존 6개 파일 전부 짝 맞음.
- **날짜 계산 로직 node 검증**: 도구A(심각도 3단계 × 6단계, 배율 적용 후 날짜 단조증가 확인), 도구B(반응강도 3단계 × 7단계 역산, 예약일 기준 날짜 단조증가 확인) 전부 통과.

**오늘(세션 Y) 최종 페이지 수**: tools 38 + posts 37 + checklists 8 = 83페이지. 신규 순증 2개(`dog-car-anxiety-desensitization-planner`, `cat-carrier-training-planner`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **별도 기획 대화에서 이어지는 배치 2(강아지 더위 안전 계산기 — 경쟁자 있음, 차별화 3개 조건부 / 수술 후 회복 체크리스트), 배치 3(시니어 이동성/다묘가정 자원배치/투약스케줄/크레이트 IATA 흡수 — 전부 "만들지 말지"부터 판단 필요)를 순서대로 진행할 것.**
- **신규 URL 11개(배치1~3, 세션Q~W) 전체의 GSC 색인 상태를 아직 종합 점검하지 못함** — 다음에 GSC 데이터가 첨부되면 최우선으로 확인할 것.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 Z — 신규 배치 2: 강아지 더위 안전 계산기 + 수술 후 회복 체크리스트 (8/1, 세션 Y 직후)

**배경**: 신규 클러스터 배치 2. 도구 A는 경쟁자가 명확히 존재하는 상태에서 진행(사용자가 "차별화 3개를 못 살리면 중단해도 된다"고 미리 조건부 허용) → 3개 차별화 전부 구현 가능해 진행 확정. 체크리스트 B는 High 추론 강도 지시(수술 회복 정보).

**1. 신규 도구 A — `tools/dog-heat-safety-calculator.html`**

- ⚠️ **경쟁자 존재를 사전에 인지하고 진행**: calculatorsfordogs에 이미 heatstroke-risk-calculator 있음 확인. 아래 3개 차별화를 전부 구현했기에 진행.
- **차별화1 — 150룰 명시적 계산**: 기온(°F)+습도(%) 값을 결과에 그대로 노출(Justine Lee DVM 인용 방식으로 다수 소스에 확인됨).
- **차별화2 — 포장도로 7초 테스트를 별도 고정 섹션으로**: 계산과 무관하게 항상 노출, 노면이 공기보다 40-60°F 높을 수 있다는 구체 수치 포함.
- **차별화3 — 개체 위험요인 가중치**: 단두종(+30)/시니어(+15)/과체중(+15)/심장호흡기질환(+20)/격렬한활동(+15)을 기본 열지수에 가산하는 방식으로 구현 — 대부분 경쟁자는 품종만 보는 것과 차별화. node로 4개 시나리오(일반 vs 고위험 프로필 × 더운날 vs 선선한날) 검증: 동일 85°F/70%습도 조건에서 일반견은 "Danger"(160), 고위험견은 "Extreme Danger"(250)로 갈리는 것 확인 — 차별화가 실제로 등급을 바꾸는 것을 검증 완료.
- 안전등급 4단계(Safe/Caution/Danger/Extreme Danger) + 권장 최대 산책시간 + 대체활동 제안.
- 필수 콘텐츠 전부 반영(웹서치 확인): 열사병 조기신호(멈추지 않는 헐떡임/밝은 붉은 잇몸/끈적한 침/혀 스푼모양/보행거부), **응급대응은 처치 수준까지만**(그늘 이동/상온물 적용/즉시 병원, 체온 수치 목표 등 의학적 처치는 전혀 안 씀), 차 안 방치 위험(70°F에서 20분 내 100°F 초과), 쿨링베스트가 습한 날엔 역효과라는 점.
- FAQ 6개, 스키마+본문 1:1.

**2. 신규 체크리스트 B — `checklists/post-surgery-recovery-checklist.html`**

- ⚠️ **최상단 고정 경고**: "수의사의 퇴원 지시가 항상 이 체크리스트보다 우선합니다" — no-print 클래스 정상 적용 확인(과거 사고 패턴 재확인).
- 기존 `spay-neuter-recovery-timeline`(10-14일 스케일)과 명확히 다른 스케일(정형외과 8-12주)로 포지셔닝 — 자기잠식 방지, 상호 링크에서도 "다른 수술 유형" 명시.
- **핵심 문제해결 섹션**: "느낌이 나아졌다고 제한을 일찍 풀면 안 된다" — 개가 3-6주차에 정상처럼 행동하기 시작해도 뼈는 아직 안 붙었을 수 있다는 점을 별도 항목+FAQ로 강조(가장 흔한 재손상 원인, 웹서치로 다수 수의학 소스 확인).
- 구성: 수술 전 준비(8) → 첫 48시간(5) → 활동제한 기간(6) → 정상 복귀(3) = 총 22개 항목.
- 웹서치로 확인한 사실 전부 반영: 8-12주 엄격 제한, 활동 감소로 인한 사료 감량 필요(1/3~1/2), 다른 반려동물과 완전 분리, 미끄럼방지·계단차단, 절개부위 관찰포인트, 8/12주 재검 X선.
- ⚠️ 투약·용량 전혀 안 씀 — 작성 후 금지어(mg/kg, dosage of 등) 스캔 0건 확인.
- **작업 중 JSON-LD 스키마 오타 발견 및 수정**: FAQPage 블록의 `"@context"` 값이 `"schema.org"`로 잘못 입력돼 있던 것을 QA 검증 단계에서 발견, `"https://schema.org"`로 즉시 수정 후 재검증 통과 — 이번 세션 QA가 실제로 버그를 잡아낸 사례.
- 항목 22개, FAQ 6개, ItemList/FAQPage 스키마 개수 = 실제 개수 일치.

**3. 역링크(양방향, 지시사항 그대로 이행)**
- 체크리스트B ↔ `spay-neuter-recovery-timeline`(서로 "다른 수술 유형" 안내), ↔ `senior-pet-care-checklist`, → `dog-quality-of-life-calculator`(단방향, 지시대로).
- 도구A ↔ `dog-vet-visit-scheduler`, → `senior-pet-care-checklist`(단방향, 지시대로 — 시니어 더위 취약).
- 전부 실제 파일에서 링크 존재 확인 완료.

**4. 공통 파일 동기화 — 매 단계 즉시 카드 개수 검증(세션V~Y 패턴 유지)**
- `index.html` 카드 추가 직후 `grep -c` 대조(39=39), `tools/index.html` 즉시 대조(39=39), `checklists/index.html` 즉시 대조(9=9) — 전부 실수 없이 1회에 통과.
- `_includes/footer.html`(Tools/Checklists 컬럼 각 1개 추가), `llms.txt`(Tools/Checklists 섹션 각 1개 항목 추가) 정상 반영. New 배지 이동.

**5. QA(전수, 3가지 표준 규칙 적용)**
- Rule A(모든 스크립트 블록 전수 검사): 87개 파일 54개 스크립트 블록 전부 `node --check` 통과, 0건 오류.
- Rule C(no-print 스캔): 도구·체크리스트 양쪽 모두 0건 — 특히 체크리스트B의 상단 고정 경고박스(`.checklist-progress-wrap` 앞에 위치, 과거 사고와 동일 구조)를 별도 스캔 로직으로 재확인.
- YAML 87개 파일 통과, JSON-LD 0오류(스키마 오타 수정 후), FAQ 스키마-본문 1:1(도구A 6/6, 체크리스트B 6/6), slug 중복 없음(37개), permalink 중복 없음(48개), 링크 재스캔 0건 깨짐.
- 최종 tool-card/checklist-card 개수 일치: 39=39=39, 9=9.
- div 균형: 신규 2개 + 역링크 수정한 기존 3개 파일 전부 짝 맞음.
- 금지어 스캔(체크리스트B에 투약/용량 언급 없는지): 0건.
- **열지수 계산 로직 node 검증**: 4개 시나리오(일반/고위험 프로필 × 더운날/선선한날) 전부 등급 분류가 의도대로 작동함을 확인.

**오늘(세션 Z) 최종 페이지 수**: tools 39 + posts 37 + checklists 9 = 85페이지. 신규 순증 2개(`dog-heat-safety-calculator`, `post-surgery-recovery-checklist`).

**다음 세션에서 확인할 것**:
- 오늘 만든 신규 2개의 GSC 노출/색인 여부 확인(최소 1-2주 필요).
- **별도 기획 대화의 배치 3(시니어 이동성 홈감사/다묘가정 자원배치/투약스케줄트래커/크레이트 IATA 흡수 — 전부 "만들지 말지"부터 판단 필요, 크레이트 사이즈 계산기 자체는 이미 재확인된 레드오션이라 재조사 금지)를 진행할 것.**
- **신규 URL 13개(배치1~3 + 신규배치1~2)의 GSC 종합 점검이 계속 밀려있음** — 다음에 GSC 데이터가 첨부되면 최우선으로 확인할 것.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 AA — 신규 배치 3(최종): 4개 후보 전부 "만들지 말지" 판단 → 신규 URL 0개, 기존 페이지 2곳 소규모 흡수 (8/2, 세션 Z 직후)

**배경**: 별도 기획 대화의 신규 클러스터 배치 3(최종). 4개 후보 전부 웹서치 경쟁조사 먼저 진행 후 "만든다/안 만든다/흡수" 판단.

**결과 요약: 4개 후보 전부 신규 URL 미생성.** 2개(시니어 이동성/IATA 크레이트)는 기존 페이지에 소규모 흡수, 2개(다묘 자원배치/투약 트래커)는 완전 기각.

**후보 1) 시니어 반려동물 이동성 홈 감사 — 기존 체크리스트에 소규모 흡수**

- `senior-pet-care-checklist.html`을 직접 확인한 결과 "Home & Mobility" 섹션에 이미 항목 5개(미끄럼방지매트/램프/정형외과베드/저상리터박스/단층접근) + 전용 FAQ까지 있어 자기잠식 위험이 매우 컸음.
- **빠진 부분 하나 발견**: 고양이의 수직공간(캣타워·창가·선반) 접근성이 언급 안 돼 있었음. 웹서치로 확인(Cornell Feline Health Center 인용 소스 포함 다수): 시니어 고양이가 관절염 등으로 높은 곳에 못 올라가면 완전히 포기하게 되고 이게 위축·활동량 감소로 이어질 수 있다는 점, 급격한 점프 대신 완만한 램프/계단으로 기존 즐겨찾던 자리에 접근하게 해주는 게 핵심이라는 점.
- 판단: 신규 URL은 과도한 중복 → **기존 체크리스트에 항목 1개만 추가**("Cats: add ramps or low steps to favorite elevated spots"). ItemList 스키마 19→20개로 갱신, position 재정렬, 체크박스 실제 개수와 1:1 재검증(20=20).

**후보 2) 다묘/다견 가정 자원 배치 계산기 — 완전 기각**

- **확인 결과 가장 복잡한 부분(리터박스 n+1 계산)이 이미 `kitten-litter-training-timeline.html`에 실시간 JS 계산기로 구현돼 있었음**("Boxes needed (n+1 rule, N cats)" 필드 확인). 급식대/급수대는 "1마리당 1개+여유분" 수준이라 별도 계산 로직 없이도 텍스트로 충분.
- 판단: 핵심 계산 기능이 이미 존재하고 나머지는 계산기 형태가 필요 없을 만큼 단순 → **완전 기각**(흡수도 불필요, 이미 있음).

**후보 3) 반려동물 투약 스케줄 트래커 — 완전 기각**

- 웹서치 결과 Notepet, VetMed, MediTracker, Pet Pill Reminder, TailCare, PetDesk, Pet Care Reminder 등 **7개 이상의 전용 모바일 앱**이 이미 존재 — 전부 푸시 알림/다중 반려동물 관리/복용 이력 로그가 핵심 기능.
- **결정적 판단 근거**: 이 제품군의 핵심 가치(정시 알림, 복용 이력 추적)는 계정·알림 시스템이 있는 앱만 구현 가능하고, 우리 사이트(로그인 없는 정적 웹 계산기)는 애초에 이 가치를 제공할 수 있는 포맷이 아님. 콘텐츠 경쟁이 아니라 **제품 포맷 자체가 안 맞는 경우**.
- 판단: **완전 기각**. 흡수할 기존 페이지도 마땅치 않음(성격이 다름).

**후보 4) IATA 크레이트 규격 → `pet-travel-timeline-planner.html`에 텍스트 흡수**

- 공식 IATA CR1 공식(A+½B 길이, C×2 너비, D+베딩 여유 높이) 웹서치로 재확인, 소재·환기·누수방지 요건도 확인.
- **독립 계산기로는 절대 안 됨을 재확인**: miniwebtool, FurCalc, thepetporters.com 등 6곳 이상의 전용 인터랙티브 계산기가 이미 존재 — 기존 handover.md의 크레이트 사이즈 계산기 기각 판단과 정확히 일치.
- 판단: 사용자 지시대로 **신규 계산기 없이 순수 텍스트 정보 섹션으로만 흡수**("Don't Forget the Crate Itself" 섹션 + 공식 3줄 + 소재/환기 요건). 기존 해외이동 플래너에 크레이트 언급이 전혀 없었던 빈 자리를 채움. FAQ 1개 추가(6→7개)로 스키마-본문 매칭 유지.

**공통 파일 동기화**: 신규 URL이 전혀 없으므로 `index.html`/`tools/index.html`/`checklists/index.html`/`footer.html`의 카드 추가나 New배지 이동 없음. `llms.txt`의 기존 `senior-pet-care-checklist`(19→20개 항목 반영), `pet-travel-timeline-planner`(크레이트 섹션 추가 반영) 2개 항목만 갱신.

**QA(전수, 3가지 표준 규칙 적용)**
- Rule A(모든 스크립트 블록 전수 검사): 87개 파일 54개 스크립트 블록 전부 `node --check` 통과, 0건 오류(신규 URL 없어 세션 Z와 스크립트 블록 총수 동일).
- YAML 87개 파일 통과, JSON-LD 0오류, FAQ 스키마-본문 1:1(pet-travel-timeline-planner 7/7, senior-pet-care-checklist 6/6 유지), 링크 재스캔 0건 깨짐.
- tool-card/checklist-card 개수: 39=39=39, 9=9 — 신규 URL이 없으므로 세션 Z와 동일하게 유지됨(변화 없음이 곧 정답, 즉시 확인 완료).
- `senior-pet-care-checklist.html`: ItemList 20개 = 실제 체크박스 20개, position 1-20 연속 확인, div/label 균형.
- `pet-travel-timeline-planner.html`: div/ul/li 전부 균형, JS 문법 재검증(콘텐츠만 수정했지만 근처 코드 안전 재확인).

**오늘(세션 AA) 최종 페이지 수**: tools 39 + posts 37 + checklists 9 = 85페이지 — **신규 URL 0개, 기존 페이지 2곳만 콘텐츠 보강.**

**별도 기획 대화의 신규 클러스터 배치 1~3(6개 후보) 전부 소진 완료.** 최종 결과: 신규 URL 4개 생성(배치1~2: 강아지차멀미/고양이캐리어/더위안전/수술후회복), 기존 페이지 보강 흡수 2건(시니어이동성-세션AA, IATA크레이트-세션AA), 완전 기각 확정 2건(다묘자원배치, 투약트래커).

**다음 세션에서 확인할 것**:
- **신규 URL 15개(1차 12개 배치 + 2차 신규배치 4개)의 GSC 종합 점검이 계속 밀려있음 — 다음에 GSC 데이터가 첨부되면 최우선으로 확인할 것.** 개별 세션마다 산발적으로 확인하기보다 전체 배치 성과를 한 번에 리뷰하는 게 이제 특히 중요한 시점.
- **신규 클러스터 후보가 전부 소진됐으므로, 다음에 신규 콘텐츠가 필요하면 다시 처음부터 웹서치 기반 후보 발굴부터 시작해야 함.**
- **기각 후보 갱신**: "다묘/다견 가정 자원 배치 계산기"(기존 kitten-litter-training-timeline에 핵심 기능 이미 존재), "반려동물 투약 스케줄 트래커"(제품 포맷 자체가 정적 웹사이트와 안 맞음, 전용 앱 7곳+)가 기각 목록에 새로 추가됨 — 다음 세션은 이 2개를 재조사하지 말 것.
- Coverage 21개 미색인 이슈는 이번 세션에도 다루지 않음 — 계속 열린 상태.

---

### 세션 AB — GSC/GA 8/7 데이터 분석 (분석 전용 세션, 코드 작업 없음) + 🔴 수익화 정책 전환 기록 (8/7, 주간 작업)

**이 세션은 Opus가 분석만 하고, 실제 콘텐츠 작업은 Sonnet이 별도 프롬프트로 수행하도록 사용자가 지시함.** 따라서 이 항목은 "무엇을 했다"가 아니라 **"다음 작업자가 무엇을 어떤 근거로 해야 하는가"**를 남기는 기록임.

---

#### 🔴 0. 수익화 정책 전환 (사용자 명시 지시, 앞으로 모든 세션에 계속 적용할 것)

**우리는 더 이상 Google AdSense에 의존하지 않는다.** 사용자가 이번 세션에 명확히 지시한 내용을 그대로 옮김:

- **AdSense는 여러 수익화 수단 중 하나일 뿐이다.** 제휴(affiliate) 광고든 다른 광고 네트워크든, 수익이 되는 것이면 전부 검토·도입 대상이다.
- **AdSense 게재 신청이 탈락했을 경우, 재심사를 넣을지 말지는 Opus가 판단한다.** 자동으로 재신청하는 게 정답이 아니며, 그 시점의 트래픽·콘텐츠 상태를 보고 "지금 재심사가 통과 가능성이 있는가 / 그 시간에 다른 걸 하는 게 나은가"를 판단해 사용자에게 권고할 것. 다른 제휴사·광고사에 탈락한 경우도 동일하게 판단할 것.
- **AdSense보다 다른 제휴/광고가 이득이라고 판단되면, 그 방향을 사용자에게 적극적으로 추천할 것.** 사용자는 "AdSense 승인"을 목표로 삼고 있지 않다. 목표는 수익 그 자체다.
- 즉, 앞으로 "AdSense 수익화 관점에서 우선순위 판단"이라고 쓰여 있던 기존 세션들의 표현은 **"수익화(수단 무관) 관점에서 우선순위 판단"**으로 읽을 것.

**현재 수익화 상태(8/7 기준 실측)**:
- `_layouts/`(default/tool/checklist/post) 4개 전부에 AdSense 검증 스크립트(`ca-pub-5592663499707350`)만 삽입돼 있고, **실제 광고 유닛은 하나도 없음.** 즉 현재 사이트 수익은 사실상 $0.
- 제휴 링크도 0건(전체 저장소 스캔 결과 Amazon/Chewy/Impact/ShareASale 등 제휴 코드 전무). 본문에 언급된 Chewy Pharmacy·1-800-PetMeds 등은 전부 비제휴 일반 언급.
- 즉 **수익화는 아직 "시작조차 안 한 상태"**라는 게 정확한 진단.

**Opus의 수익화 방향 판단 (근거는 아래 1번 데이터 참고)**:
1. **디스플레이 광고(AdSense 포함)는 지금 단계에서 의미 있는 수익원이 될 수 없다.** 3개월 누적 클릭 9건, GA 월간 활성 사용자 100명 수준. 이 트래픽에 디스플레이 광고를 붙여도 월 수익은 사실상 0원. AdSense 승인 여부에 리소스를 쓰는 것 자체가 지금은 우선순위가 낮다.
2. **이 사이트에 맞는 1순위 수익 모델은 펫보험 제휴(affiliate)다.** 근거: (a) 펫 니치에서 EPC가 가장 높은 카테고리이며 CPL(리드당 과금) 구조가 많아 구매 전환까지 안 가도 수익이 발생함 — 웹서치 확인 결과 Lemonade 약 $25/리드, The Swiftest(비교 플랫폼) 약 $125/전환, Embrace 약 $5/리드 수준으로 편차가 크므로 **반드시 여러 프로그램을 비교해서 고를 것**(Embrace처럼 낮은 곳도 있음). (b) 우리 사이트는 이미 보험 전용 도구를 **3개** 갖고 있음(`pet-insurance-cost-estimator`, `pet-insurance-waiting-period-tracker`, `pet-insurance-claim-calculator`) — 계산기 결과 화면은 검색 의도가 가장 상업적인 지점이라 제휴 CTA를 붙이기에 최적. (c) 경쟁사들도 이미 이 패턴을 쓰고 있음(예: 조사 중 확인된 ourpetgroomer.com은 안락사 비용 글 안에 보험 견적 제휴 CTA를 삽입 중).
3. **2순위는 비용 계산기 클러스터에 붙는 커머스 제휴** — `flea-tick-prevention-cost-calculator`(Chewy/PetMeds/Amazon), `pet-boarding-cost-calculator`(Rover/TrustedHousesitters), `raw-feeding-calculator`, `new-puppy/kitten-checklist`(Chewy·Amazon 스타터 리스트). 단가는 보험보다 낮지만 우리 콘텐츠와 자연스럽게 붙음.
4. **디스플레이 광고를 굳이 지금 넣는다면 AdSense보다 Ezoic 계열이 합리적** — 웹서치 확인: Ezoic은 트래픽 최소 요건이 사실상 없음(권장 월 1,000방문), Journey by Mediavine은 월 10,000세션, Monumetric 월 10,000PV, Mediavine 본판 50,000세션, Raptive 100,000PV. **다만 Mediavine/Raptive/Monumetric(체험 후)은 독점(exclusivity) 계약이라 나중에 갈아탈 때 제약이 생김** — 지금 서두를 이유가 전혀 없고, 트래픽이 월 10,000세션대에 올라온 뒤 비교하는 게 맞음.
5. **결론적으로 사용자에게 권고할 것**: ① AdSense 재심사에 매달리지 말 것(승인돼도 지금 트래픽에선 수익 무의미), ② 대신 **펫보험 제휴 프로그램 2~3곳에 지금 신청**할 것(Impact/ShareASale/CJ 경유가 많음, 승인에 시간이 걸리므로 트래픽이 오기 전에 미리 신청해두는 게 맞음), ③ Amazon Associates도 병행 신청(180일 내 매출 발생 요건이 있으니 트래픽 상승 시점에 맞춰 신청 타이밍 조율), ④ 디스플레이 광고 네트워크 비교는 월 10,000세션 도달 후로 미룰 것.

**제휴 도입 시 기술적 준비사항(다음 작업 세션이 실행할 것)**:
- `/affiliate-disclosure.html` 신규 페이지 필요(FTC 요건). 기존 `disclaimer.html`/`privacy-policy.html`과 동일 패턴으로 제작하고 footer에 링크.
- 제휴 링크는 반드시 `rel="sponsored nofollow" target="_blank"` 적용.
- **재사용 가능한 CTA include를 만들 것**(`_includes/affiliate-cta.html` 등) — 계산기 페이지마다 하드코딩하면 프로그램 교체 시 30개 파일을 다 고쳐야 함.
- **프로그램 승인 전에 placeholder 링크를 라이브로 올리지 말 것** — 깨진 링크/빈 CTA는 그 자체로 품질 신호를 깎음. 인프라만 만들어두고 링크는 승인 후 채울 것.
- 제휴 CTA는 `no-print` 클래스를 붙일 것(PDF 저장 기능이 사이트 핵심 UX라 인쇄물에 광고가 들어가면 안 됨).

---

#### 1. GSC 데이터 분석 (3개월 누적, ~8/4까지) — 🎉 5세션째 정체가 드디어 깨짐

**(1) 색인 정체가 해소됨 — 세션 J(7/15)~AA(8/2) 내내 21개로 못 박혀 있던 미색인 수치가 처음으로 움직임**
- 발견됨-미색인 **15 → 9**, 크롤링됨-미색인 **6 → 8**, 합계 **21 → 17**.
- 두 항목 모두 유효성 검사 상태가 "시작됨"으로 바뀜(이전엔 "시작되지 않음") — Google이 실제로 재평가 중이라는 신호.
- Coverage 차트의 **색인 생성됨이 32 → 58로 급증**(7/11자 데이터 기준), 색인 안 됨은 25 → 22.
- **결론: 여러 세션 동안 권고해온 "사용자가 GSC UI에서 개별 URL 재크롤 요청"은 이제 급하지 않다.** 자연 회복이 확인됨. 다음 데이터에서 17개가 더 줄어드는지만 관찰하면 됨.

**(2) 노출 추이가 명확한 변곡점을 지남 — 이게 이번 데이터의 가장 중요한 발견**
- 최근 14일 노출 **1,864** vs 직전 14일 **911** → **2.05배**.
- 일별 노출: 7/16(49) → 7/24(70) → 7/31(197) → 8/1(205) → 8/4(146). 7월 중순 50~80/일에서 8월 초 145~205/일로 올라섬.
- **평균 게재 순위가 66.9위(7/11) → 24.4위(8/4)로 급격히 개선.** 이건 개별 페이지 몇 개가 아니라 사이트 전체 권위가 올라가고 있다는 신호.
- 3개월 누적: 노출 3,180 / 클릭 9 / 평균 43.75위. 클릭은 여전히 적지만 세션 P 때(누적 4건)보다는 증가.
- **해석: 세션 O~AA에 걸쳐 만든 신규 페이지 15개 + 색인 진행이 동시에 효과를 내기 시작한 것으로 보임. "페이지 수를 늘려야 한다"는 사용자의 세션 O 판단이 데이터로 검증된 셈.**

**(3) 페이지 커버리지: 사이트 93개 URL 중 66개가 노출 있음(세션 P 때 74개 중 41개 → 크게 개선). 노출 0인 27개는:**
- 세션 Y~AA(8/1~8/2) 신규 4개는 만든 지 5일이라 당연(`dog-car-anxiety-desensitization-planner`, `dog-heat-safety-calculator`, `post-surgery-recovery-checklist`, `new-baby-pet-prep-timeline`, `dog-introduction-timeline`).
- **장기 정체 tool 5개는 여전히 노출 0**: `annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `pet-grooming-cost-calculator`, `spay-neuter-cost-calculator`, `flea-tick-prevention-cost-calculator`, `raw-feeding-calculator`, `titer-test-vs-revaccination-calculator`. **특히 `cat-pregnancy-calculator`는 dog 버전이 이번에 171노출로 살아난 것과 대비되는 비대칭이 계속 유지 중** — dog 버전과 동일한 보강을 받았는데도 결과가 갈림. 다음 데이터에서도 0이면 이 URL 하나만 사용자에게 재크롤 요청 권유.
- 체크리스트 5개(`new-puppy`, `new-kitten`, `post-surgery-recovery`, `puppy-socialization`, `senior-pet-care`)가 전부 노출 0 — **`/checklists/` 네임스페이스 전체가 색인이 느린 패턴이 있는지 다음 데이터에서 확인할 것.** 반면 `pet-emergency-kit-checklist`, `new-rabbit-checklist`, `new-guinea-pig-checklist`, `moving-with-pets-checklist`는 노출이 잡힘(즉 네임스페이스 문제는 아니고 개별 URL 문제일 가능성이 높음).
- 오래된 blog 미노출 11개는 기존 가설(세션 B 날짜조작 수정 이전 작성분)과 계속 일치.

**(4) 신규 이슈 1건: Coverage에 "찾을 수 없음(404)" 1개가 처음 등장**
- 저장소 전체 내부 링크 스캔 결과 깨진 링크 0건 — 즉 사이트 내부에서 링크를 거는 404는 없음.
- **세션 O에서 삭제한 `/blog/titer-testing-for-dogs-and-cats/`가 원인으로 거의 확실**(Google이 예전에 크롤한 URL을 기억하고 재방문한 것). **조치 불필요** — 의도적으로 삭제한 페이지이고, 404를 반환하는 게 정상적인 처리임. 다음 세션에서 이 항목을 보고 불필요하게 파지 말 것.

---

#### 2. 🔑 최우선 보강 대상 — "정확 문구 미매칭" 클러스터 (세션 C 패턴, 이번이 역대 최대 규모)

GSC 쿼리 633개 전수를 저장소 전체 텍스트(_posts + tools + checklists + index + llms.txt)와 **정확 문구(exact contiguous phrase) 기준으로 자동 대조**한 결과, **노출 3회 이상인데 사이트 어디에도 그 문구가 없는 쿼리가 90개** 나옴. 비영어권/경쟁사 브랜드명을 빼고 실제 대응 가능한 것만 클러스터로 묶으면 아래와 같음. **순서는 수익화 ROI 기준으로 정렬했으며, 위에서부터 처리할 것.**

**클러스터 A — 저체중(underweight): 사이트 전체에서 1페이지에 가장 가까움. 최우선.**
- 관련 쿼리 합계 약 105노출, 순위 **25~42위**(사이트 평균 43.75위보다 훨씬 좋음).
- 대상 페이지: `_posts/2026-07-22-how-to-tell-if-cat-is-underweight.md`(80노출·34.1위), `_posts/2026-07-22-how-to-tell-if-dog-is-underweight.md`(75노출·40.5위).
- **없는 정확 문구(cat)**: "is my cat underweight"(23노출·27.9위), "how to know if my cat is underweight"(6·40.2), "how to tell if cat is underweight"(5·41.6), "how do i know if my cat is underweight"(4·34.5), "how to tell if a cat is underweight"(3·25.7).
- **없는 정확 문구(dog)**: "is my dog underweight"(16·35.5), "dog underweight"(3·38.3), "underweight dogs"(3·40.0).
- 참고: "underweight dog"(29노출)·"underweight cat"(11노출)은 이미 매칭됨 — 즉 **의문형("is my ~") 표현만 통째로 빠져 있는 상태**. FAQ 질문을 의문형 그대로 추가하는 게 정확히 맞는 처방.

**클러스터 B — 개 임신/출산예정일 계산기: 페이지가 이번에 새로 색인됐고(171노출·49.5위) 미매칭 쿼리가 가장 많음.**
- 대상: `tools/dog-pregnancy-calculator.html`. 페이지에 "gestation"·"due date"라는 낱말은 있으나 **쿼리 문구 그대로(계산기 단어 포함)는 하나도 없음**.
- 없는 정확 문구(합계 약 90노출): "dog due date calculator"(7), "dog gestation calculator"(6), "dog pregnancy estimator"(6), "dog calendar for pregnancy"(6), "calculator dog pregnancy"(5), "canine gestation period calculator"(4), "canine gestation calculator"(4), "dog gestation period calculator"(4), "dog due date estimator"(4), "gestation of a dog calculator"(4), "dog breeding calculator"(4), "puppy due date calculator"(3), "doggie due date calculator"(3), "canine pregnancy calculator"(3), "dog ovulation calculator"(3).
- **또한 "dog pregnancy diagnosis"(8)·"dog pregnancy confirmation"(7)·"dog pregnancy check"(7)도 여전히 미매칭** — 세션 M에서 이 쿼리들을 노리고 FAQ를 추가했지만 실제 작성된 문구가 "How can I confirm or diagnose my dog's pregnancy?"였음. **교훈: 쿼리 대응 FAQ를 쓸 때 의미만 맞추지 말고 쿼리 문자열 그 자체를 문장 안에 그대로 박아 넣을 것.** (예: "...is often called a dog pregnancy diagnosis or dog pregnancy confirmation.")
- `cat-pregnancy-calculator`에도 동일 패턴(canine→feline)으로 미리 적용해둘 것(현재 미색인이지만 색인되면 바로 대응됨).

**클러스터 C — 고양이 성묘 크기 예측: 검색 의도와 우리 페이지 배치가 어긋나 있음(구조적 문제).**
- "how big will my cat get calculator"(10노출·86위), "cat size calculator"(3·71.7), "cat bmi calculator"(5·72.6), "cat calculator"(23·74.2), "maine coon weight predictor"(1노출·17위 — **사이트 9클릭 중 1건이 나온 유일한 쿼리**).
- **`tools/cat-weight-calculator.html`에 이미 "Estimate my kitten's adult size" 모드가 실제로 구현돼 있는데, title/description/H1 어디에도 "how big will my cat get"·"size calculator"·"predictor" 문구가 없음.** 그래서 계산기 의도 쿼리인데 계산기(39.4위)가 아니라 블로그 차트 글(`kitten-weight-chart-by-breed-size`, 14.4위)이 대신 잡히고 있음.
- 처방: **cat-weight-calculator의 title/description/H1 서브카피/FAQ에 위 문구들을 반영**해 계산기 쪽으로 의도를 돌릴 것. 블로그 글은 그대로 두되 계산기로 가는 링크 문구를 위 표현으로 바꿀 것.

**클러스터 D — 안락사 비용: 사이트 2번째 고노출 페이지인데 순위가 최악(250노출·82.6위·0클릭).**
- 미매칭 쿼리: "cat euthanasia cost"(22·72.8), "cost of euthanizing a cat"(18·88), "how much does it cost to put a dog to sleep"(12·93.2), "how much does it cost to put a cat down"(6·89.8), "vet euthanasia cost"(4), "euthanasia cost dog"(3). ("euthanasia cost" 21노출은 매칭됨)
- 대상 `_posts/2026-07-10-pet-euthanasia-cost-and-what-to-expect.md`는 **본문 88줄로 매우 얇고, 종(개/고양이) 구분 비용표가 아예 없음.** 반면 쿼리는 명확히 개/고양이가 갈림.
- 웹서치로 확인한 경쟁 지형: MetLife Pet, Pawlicy Advisor, CodaPet, funeral.com 등 대형/전문 사이트가 장악. 다만 이들도 **비용 구간을 표로 명확히 제시하는 게 공통 포맷**이고 우리 페이지엔 그게 없음.
- 처방: **신규 페이지로 쪼개지 말고 기존 글 보강**(안락사는 세션 E에서 "계산기 만들지 않는다"고 결정한 민감 주제 — 이 원칙은 계속 유지). 종별·장소별(동물병원/왕진/보호소) 비용 비교표 + 화장 비용 별도 표 + 위 정확 문구를 담담한 톤으로 추가. **톤은 절대 상업적으로 바꾸지 말 것** — 이 페이지에는 제휴 CTA도 넣지 않는 게 맞다고 판단함(사용자가 다르게 판단하면 그때 재논의).

**클러스터 E — 나머지 정확 문구 단건 보강(각 1~2줄 FAQ면 끝남)**
- "pet calorie calculator"(17·78.5) → `tools/pet-food-calorie-calculator.html` (※ "pet nutrition alliance ~"류는 경쟁사 브랜드명이므로 무시)
- "pregnant cat diet"(17·50.8), "best food for pregnant cat"(3), "cat food for pregnant cats"(3), "what should pregnant cats eat"(3) → `_posts/2026-07-15-what-to-feed-pregnant-cat.md`
- "dog adult weight calculator"(16·56), "dog weight calculator by age"(8), "weight calculator for dogs"(6), "calculator dog weight"(6), "weight calculator dog"(5), "calculate dog weight"(4) → `tools/dog-weight-calculator.html`
- "pet insurance estimate"(15·83.1), "dog insurance estimate"(10·83.2), "pet insurance cost calculator"(5), "pet insurance cost estimate"(3), "puppy insurance cost calculator"(3) → `tools/pet-insurance-cost-estimator.html` **(보험 클러스터 = 제휴 수익 1순위 페이지라 우선순위를 높게 볼 것)**
- "how long does pet insurance take to kick in"(5·69.2) → `tools/pet-insurance-waiting-period-tracker.html` **(동일, 제휴 연결 페이지)**
- "how to tell if your kitten is overweight"(8·46.9), "how to tell if my cat is overweight"(5), "how to tell if your cat is fat"(5), "how to know if your cat is fat"(4), "how can you tell if your cat is overweight"(4) → `_posts/...how-to-tell-if-cat-is-overweight.md`
- "quality of life calculator dog"(6), "senior dog quality of life calculator"(4), "dog quality of life scale calculator"(3), "what is a paw score"(3·48.3) → `tools/dog-quality-of-life-calculator.html` (※ "quality of life calculator" 30노출·"paw score calculator" 37노출은 이미 매칭됨 — 순위(91.7/37.0)가 문제)
- "how much is flea and tick prevention for dogs"(5·**27.8위**), "how much is flea prevention for dogs"(5·31.0) → `_posts/2026-07-17-flea-tick-prevention-cost.md` **(212노출·11.0위로 사이트 최고 순위 페이지 — 여기서 클릭이 나와야 함)**
- "potty training regression puppy"(9·58.6) → `_posts/2026-07-22-puppy-potty-training-regression.md` (어순만 뒤집힌 변형)
- "litter training kittens problems"(5·31.6) → `_posts/...kitten-litter-training-regression.md`
- "how long does it take for cats to get used to each other"(4·66) + "how long does it take cats to get used to each other"(3·63) → `tools/cat-introduction-timeline.html` (세션 S 신규인데 벌써 노출 잡힘)
- "dog heat cycle calendar"(4·58) → `tools/dog-heat-cycle-calculator.html`
- "cat dental work cost"(3), "dog dental cleaning cost"(4) → `_posts/2026-07-10-dog-cat-dental-cleaning-cost.md`
- "pet age calculator"(4·51.5) → `tools/index.html` 또는 dog/cat-age-calculator
- "how to tell if a dog is pregnant"(5·66.2), "signs your dog is pregnant"(3), "dog pregnancy symptoms"(3), "canine pregnancy symptoms"(3) → `_posts/...how-to-tell-if-dog-is-pregnant.md`
- **무시할 것**: 헝가리어/노르웨이어/터키어/러시아어 쿼리, "pet alliance ~"·"pet nutrition alliance ~"(경쟁사 브랜드), "p e t calculator"(오타성 노이즈).

---

#### 3. CTR 문제 진단 — 지금 단계에선 "title 손보기"가 답이 아님

노출 상위 4개 페이지: `kitten-weight-chart`(348노출·14.4위·CTR 0.29%), `pet-euthanasia-cost`(250·82.6·0%), `flea-tick-prevention-cost`(212·11.0·0.47%), `puppy-weight-chart`(179·11.6·1.12%).
- 11~14위는 대부분 **검색 2페이지 상단**이라 CTR이 원래 1% 안팎으로 낮음. 즉 CTR이 낮은 근본 원인은 title 카피가 아니라 **순위 자체가 아직 1페이지가 아니기 때문**.
- 따라서 이번 라운드는 title/description 재작성에 시간을 쓰지 말고, **위 2번의 정확 문구 매칭(= 순위를 10위 안으로 밀어올리는 작업)에 리소스를 집중하는 게 맞다.** title 최적화는 이 페이지들이 top 10에 진입한 뒤에 하는 게 순서.
- 유일한 예외가 클러스터 C(cat-weight-calculator) — 이건 CTR 문제가 아니라 **검색 의도와 페이지 배치가 어긋난 구조 문제**라 title/description 수정이 정확한 처방임.

---

#### 4. 신규 콘텐츠 판단 — 이번 주는 신규 URL 0개를 권고함

- 사이트는 이미 93 URL(tools 39 + posts 37 + checklists 9 + 정적/인덱스). 그중 **27개가 아직 노출 0**. 여기에 새 URL을 더하면 같은 문제(미색인·무노출)를 반복할 뿐임.
- 반면 위 2번 정확 문구 클러스터는 **이미 노출이 잡혀 있는 페이지의 순위를 올리는 작업**이라 ROI가 압도적으로 높음(특히 클러스터 A는 25~42위로 1페이지 코앞).
- 웹서치로 확인한 경쟁 지형에도 새로 뚫린 자리는 안 보임(안락사 비용은 MetLife/Pawlicy/CodaPet 등이 장악, 나머지 미매칭 쿼리는 전부 기존 페이지로 커버 가능).
- **단, 세션 O의 "페이지 수가 곧 생존"이라는 사용자 판단은 여전히 유효함.** 이번 주만 신규를 쉬는 것이지 확장을 중단하자는 뜻이 아님. 이번 데이터가 보여준 노출 2배 성장은 세션 O~AA의 페이지 확장이 만든 결과이므로, **다음 주에는 다시 신규 클러스터 발굴(별도 기획 대화 방식)을 재개할 것.**

---

#### 5. 다음 세션에서 확인할 것

- 이번에 지시한 정확 문구 보강(클러스터 A~E) 이후 해당 쿼리들의 순위 변화 — **특히 클러스터 A(저체중, 25~42위)가 실제로 1페이지에 진입하는지가 "정확 문구 매칭" 방법론의 최대 검증 사례가 될 것.**
- 미색인 17개가 더 줄어드는지(21→17 추세 지속 여부). `cat-pregnancy-calculator`가 다음에도 노출 0이면 그 URL만 재크롤 요청 권유.
- 체크리스트 5개(`new-puppy`/`new-kitten`/`post-surgery-recovery`/`puppy-socialization`/`senior-pet-care`) 노출 여부 — 같은 네임스페이스의 다른 체크리스트는 노출이 잡히므로 개별 URL 문제로 추정.
- 노출 추세가 2배 성장을 이어가는지(최근 14일 1,864). 이어지면 월 10,000세션 도달 시점을 역산해 디스플레이 광고 네트워크 비교 시점을 잡을 것.
- 제휴 인프라(`_includes/affiliate-cta.html` + `/affiliate-disclosure.html`)는 **트래픽 게이트를 넘긴 뒤에 착수**. 사용자에게 신청 상태를 묻지 말 것 — 아래 '제휴 판단 기준' 참조.
- GA(7/10~8/6): 활성 사용자 100명, 여전히 (direct) 76명이 압도적이고 organic은 bing 7·google 6·yahoo 2 수준. **`pitchwall.co` referral 세션 10건이 처음 잡힘.** AI 검색엔진(ChatGPT/Perplexity)발 유입은 이번에도 식별 안 됨(`copilot.com` 1건이 유일한 근접 사례) — 계속 관찰.


---

### 세션 AC — 세션 AB 클러스터 A~E 정확 문구 보강 실행 (8/7, Sonnet 작업)

세션 AB(Opus 분석 전용 세션)이 남긴 "최우선 보강 대상" 클러스터 A→B→C→E를 순서대로 실행. 신규 URL 없음, 전부 기존 페이지 보강. **한 세션 안에 완료(세 번의 대화 턴에 걸쳐 이어짐 — 첫 턴에서 일부 미완료 상태로 QA 없이 보고했다가, 사용자가 "계속"이라고 두 번 요청해 이어서 마무리함).**

**클러스터 A — 저체중(underweight) 포스트 2개**
- `_posts/2026-07-22-how-to-tell-if-cat-is-underweight.md`: FAQ 2개 추가(front matter + 본문), "is my cat underweight", "how to know if my cat is underweight", "how to tell if cat is underweight", "how do i know if my cat is underweight", "how to tell if a cat is underweight" 5개 문구 전부 삽입.
- `_posts/2026-07-22-how-to-tell-if-dog-is-underweight.md`: FAQ 1개 추가, "is my dog underweight", "dog underweight", "underweight dogs" 3개 문구 전부 삽입.

**클러스터 B — 개/고양이 임신 계산기**
- `tools/dog-pregnancy-calculator.html`: 기존 진단/확인 FAQ 답변을 재작성해 "dog pregnancy diagnosis"·"dog pregnancy confirmation"·"dog pregnancy check" 3개 문구 삽입 + 신규 FAQ 2개 추가해 "calculator" 계열 명칭 변형 15개(due date calculator, gestation calculator, pregnancy estimator, calendar for pregnancy, breeding calculator, ovulation calculator 등) 전부 커버. 총 18개 쿼리 문구 전수 확인.
- `tools/cat-pregnancy-calculator.html`: 같은 패턴을 canine→feline, dog→cat으로 미리 적용(현재 미색인이지만 색인되면 바로 대응). 고양이가 유도배란 동물(induced ovulator)이라는 기존 사이트에 이미 있던 사실(세션 L)을 재사용해 정확성 확보, 새 주장 없음.

**클러스터 C — cat-weight-calculator 검색의도 재정렬**
- title/description/H1 서브카피를 "How Big Will My Cat Get?", "Cat Size Calculator" 방향으로 재작성. 기존 FBMI FAQ에 "cat BMI calculator" 문구 추가, 신규 FAQ로 정확 문구 "how big will my cat get calculator" 삽입.
- `_posts/2026-07-17-kitten-weight-chart-by-breed-size.md`의 계산기 링크(CTA) 문구도 이 의도에 맞춰 수정("Try Our Cat Weight Calculator" → "Wondering How Big Will My Cat Get?" / "Use the Cat Size Calculator →"). 블로그 본문 자체는 손대지 않음(핸드오버 지시 그대로).
- 작업 중 이 파일의 **기존(이번 세션 이전부터 있던) JSON-LD/본문 순서 불일치**를 발견해 함께 수정(부수적 버그 픽스).

**클러스터 E — 나머지 11개 파일 단건/소수 문구 보강**
1. `tools/pet-food-calorie-calculator.html` — "pet calorie calculator"
2. `_posts/2026-07-15-what-to-feed-pregnant-cat.md` — "pregnant cat diet", "best food for pregnant cat", "cat food for pregnant cats", "what should pregnant cats eat" (4개)
3. `tools/dog-weight-calculator.html` — "dog adult weight calculator", "dog weight calculator by age", "weight calculator for dogs", "calculator dog weight", "weight calculator dog", "calculate dog weight" (6개)
4. `tools/pet-insurance-cost-estimator.html` — "pet insurance estimate", "dog insurance estimate", "pet insurance cost calculator", "pet insurance cost estimate", "puppy insurance cost calculator" (5개, **제휴 수익 1순위 페이지**)
5. `tools/pet-insurance-waiting-period-tracker.html` — "how long does pet insurance take to kick in" (**제휴 연결 페이지**)
6. `_posts/2026-07-04-how-to-tell-if-cat-is-overweight.md` — "how to tell if your kitten is overweight", "how to tell if my cat is overweight", "how to tell if your cat is fat", "how to know if your cat is fat", "how can you tell if your cat is overweight" (5개)
7. `tools/dog-quality-of-life-calculator.html` — "quality of life calculator dog", "senior dog quality of life calculator", "dog quality of life scale calculator", "what is a paw score" (4개)
8. `_posts/2026-07-17-flea-tick-prevention-cost.md` — "how much is flea and tick prevention for dogs", "how much is flea prevention for dogs" (2개, **사이트 최고 순위 페이지, 11.0위**)
9. `_posts/2026-07-22-puppy-potty-training-regression.md` — "potty training regression puppy" (어순 변형)
10. `_posts/2026-07-27-kitten-litter-training-regression.md` — "litter training kittens problems"
11. `tools/cat-introduction-timeline.html` — "how long does it take for cats to get used to each other" / "how long does it take cats to get used to each other" (2개 어순 변형)
12. `tools/dog-heat-cycle-calculator.html` — "dog heat cycle calendar"
13. `_posts/2026-07-10-dog-cat-dental-cleaning-cost.md` — "cat dental work cost", "dog dental cleaning cost" (2개)
14. `tools/dog-age-calculator.html` — "pet age calculator" (신규 FAQ로 cat-age-calculator 상호링크도 함께 추가)
15. `_posts/2026-05-26-how-to-tell-if-dog-is-pregnant.md` — "how to tell if a dog is pregnant", "signs your dog is pregnant", "dog pregnancy symptoms", "canine pregnancy symptoms" (4개)

세션 AB가 나열한 클러스터 E 항목 중 llms.txt 관련(별도 항목 없음)을 제외하고 전부 처리 완료. 새 사실 주장은 하지 않음 — 전부 기존 페이지에 이미 있는 내용을 쿼리 문자열 그대로 재서술하는 방식(세션 C 패턴 재적용). 페어링 페이지(cat-pregnancy-calculator)에 대한 선제 적용을 제외하면 신규 계산 로직 변경 없음.

**QA(전수, 이번 세션 수정 파일 20개 대상)**:
- 블로그 포스트 10개: YAML 파싱 전부 통과, front matter `faqs:` 배열과 본문 `## Frequently Asked Questions` 섹션 1:1 매칭(질문 텍스트와 순서까지) 전부 확인.
- tool 페이지 11개: JSON-LD FAQPage 유효성 전부 통과. **1차 검증에서 `dog-weight-calculator.html`과 `pet-food-calorie-calculator.html` 2곳에서 JSON-LD 질문 순서와 본문 h3 순서가 어긋난 걸 발견**(질문 집합 자체는 동일, 순서만 다름) — 신규 FAQ를 JSON-LD엔 끝에 추가하고 본문엔 중간에 삽입하면서 발생. 두 파일 모두 JSON-LD 순서를 본문 순서에 맞춰 재정렬해 1:1(순서 포함) 매칭으로 수정 완료.
- div 개수 전부 open=close 확인(11개 tool 파일).
- **모든 `<script>` 블록(JSON-LD 제외, 인라인 계산 로직) node --check 통과** — 20개 파일 중 스크립트 블록이 있는 tool 파일 기준 총 13개 블록 전수 검사, 오류 0건. (`/dev/stdin` 방식이 이 샌드박스에서 안 먹혀서 임시 파일 방식으로 전환해 검사함 — 다음 세션도 이 방식 사용 권장.)
- no-print 스캔: 이번 세션은 신규 경고박스/고정 배너를 전혀 추가하지 않음(텍스트 콘텐츠와 JSON-LD만 추가) — 배경색 있는 div 패턴 검색 결과 전부 이번 세션 이전부터 있던 기존 요소(타임라인 카드, 진행률 바)로 확인, 해당 없음.
- 전체 저장소 링크 재스캔(신규 포함 20개 파일) — 브로큰 링크 0건.
- slug 중복 검사(37개, 중복 없음), permalink 중복 검사(48개, 중복 없음).
- 전체 `_posts`+`tools`+`checklists` YAML 전수 재검증 — 오류 0건.

**교훈(체크리스트 반영 권장)**: JSON-LD FAQ 끝에 신규 질문을 추가할 때, 본문에는 주제상 더 자연스러운 위치(예: 관련 기존 질문 바로 뒤)에 삽입하는 경우 순서가 어긋나기 쉽다. **신규 FAQ를 추가할 때는 JSON-LD와 본문 양쪽에 정확히 같은 삽입 위치(보통 마지막)를 쓸 것** — 순서를 다르게 하고 싶으면 두 곳 다 동일하게 재정렬할 것.

**다음 세션에서 확인할 것**:
- 이번에 보강한 클러스터 A~E의 쿼리들이 다음 GSC 데이터에서 순위 변화를 보이는지 확인 — 특히 클러스터 A(저체중, 원래 25~42위)가 1페이지 진입하는지가 "정확 문구 매칭" 방법론의 최대 검증 사례가 됨.
- 클러스터 B의 `cat-pregnancy-calculator` 선제 보강이 색인 이후 실제 노출로 이어지는지 확인.
- 세션 AB가 제시한 수익화 정책 전환(AdSense 비의존, 제휴 우선) 관련 액션 아이템은 이번 세션에서 다루지 않음. 제휴 착수 시점은 트래픽 지표로 판단한다 — 아래 '제휴 판단 기준' 참조.
- 이번 세션은 코드/커밋까지 전부 완료(세션 AB는 분석만 하고 커밋 없이 종료했었음) — push 후 GitHub Pages 빌드 상태 Actions API로 확인 필수(아래 커밋 직후 확인 예정).

---

### 세션 AD — 세션 AB 클러스터 D 실행: 안락사 비용 포스트 보강 (8/7, Sonnet 작업)

`_posts/2026-07-10-pet-euthanasia-cost-and-what-to-expect.md`(250노출·82.6위·0클릭, 사이트 2번째 고노출 페이지) 보강. 세션 AB가 명시한 5가지 주의사항(계산기 폼 금지·신규 페이지 분리 금지·상업적 톤 금지·제휴 CTA 금지·비용 수치 복수 소스 교차검증) 전부 준수.

**웹서치로 교차검증한 비용 데이터** (Petworks, Webvet, PetMD, CareCredit, CodaPet, funeral.com, thevetdesk, ourpetgroomer, memorials.com, petcremation.org, animalaftercare.com, petcremationplace.com 등 10곳 이상 교차 확인):

- **개, 병원(clinic)**: $50–$300, 평균 $125–$150 근처로 수렴(CareCredit $126, PetMD $120–130, 다수 소스 $100–$300 범위 일치)
- **개, 왕진(in-home)**: $250–$750, 평균 $400–$450 근처(CareCredit $410, PetMD ~$450, Petworks $250–450)
- **고양이, 병원**: $50–$300, 평균은 개보다 낮은 편($75–$150 — funeral.com 국가평균 $76, 체구가 작아 약물량·시술시간이 적기 때문)
- **고양이, 왕진**: $250–$600, 평균 $350–$450(ourpetgroomer, funeral.com)
- **보호소/비영리 클리닉**: $35–$100, 일부 무료/슬라이딩스케일(CodaPet, ourpetgroomer)
- **화장(개/고양이 공용 아닌 무게별 분리)**: 공동화장(ashes 미반환) $50–$150(체구 무관 거의 균일), 개별/사설화장(ashes 반환)은 체구별로 고양이 $75–$250, 소형견 $100–$200, 중형견 $150–$300, 대형/초대형견 $250–$500+(memorials.com, petcremation.org, animalaftercare.com, petcremationplace.com 등 다수 교차 확인, 지역별 20~40% 편차 있음도 명시)

**구조 변경**:
- 기존 "What It Typically Costs" 섹션의 단일 두루뭉술 서술($50–$150)을 **종별×장소별 비교표**(개/고양이 × 병원/왕진/보호소)로 교체.
- **신규 섹션 "Cremation and Aftercare Costs"** 추가 — 공동화장 vs 사설화장 개념 설명 + **종별·체중별 화장비용 비교표**(고양이/소형견/중형견/대형견 × 공동/사설).
- "Where It Can Happen" 섹션에 보호소/비영리 클리닉 옵션 한 문장 추가(비용표와 정합성 맞춤).
- 나머지 섹션(프로세스 설명, 입회 여부, 사전 질문 체크리스트, "혼자 결정할 필요 없다" 마무리 문단)은 원문 그대로 유지 — 톤이 이미 담담했고 손댈 이유 없음.

**클러스터 D 정확 문구 6개 전부 반영** (신규 FAQ 3개 + 기존 FAQ 2개 재작성):
- "cat euthanasia cost", "cost of euthanizing a cat" → 신규 FAQ "How much does cat euthanasia cost?"
- "how much does it cost to put a dog to sleep", "how much does it cost to put a cat down" → 신규 FAQ
- "vet euthanasia cost", "euthanasia cost dog" → 신규 FAQ
- 기존 FAQ 2개("How much does it cost to euthanize a pet?", "Is in-home euthanasia more expensive than at a clinic?")는 새 비교표 수치와 일치하도록 재작성(기존 $50–$150 단일 수치가 새 $50–$300 범위와 충돌하는 걸 방지 — 내부 일관성 확보).

**계산기 미추가 원칙 재확인**: 본문 어디에도 입력 폼/버튼 없음. "You Don't Have to Figure This Out Alone" 문단의 "no calculator or article can make for you" 문구도 그대로 유지 — 오히려 이 원칙을 스스로 재확인하는 문장이라 삭제하지 않음.

**제휴 CTA 미추가 확인**: 본문 전체에 `affiliate`/`sponsored` 마커 없음, 특정 보험사·크레마토리 업체명 언급 없음(중립적 "many humane societies and nonprofit clinics" 같은 일반 표현만 사용). 기존에 있던 "Does pet insurance cover euthanasia?" FAQ는 순수 정보성 문항이라 그대로 유지(제휴 링크 아님).

**QA**: YAML 파싱 통과(FAQ 5→8개), front matter `faqs:`—본문 FAQ 1:1 매칭(8/8), 마크다운 테이블 2개는 세션 O의 kramdown 교훈대로 `table-wrapper` div 없이 순수 마크다운으로 작성(그렙으로 확인, 0건), 전체 저장소 링크 재스캔 0건 깨짐, slug 중복 없음(37개), div 개수 0=0(이 포스트는 원래 CTA div가 없는 순수 텍스트 글이라 정상). read_time 8→10(신규 테이블 2개 포함해 분량 약 2배 증가, 사이트 관행 워드/분 비율로 역산해 설정).

**다음 세션에서 확인할 것**:
- 이 포스트의 다음 GSC 데이터에서 82.6위였던 평균 순위가 개선되는지, 특히 "cat euthanasia cost"(22노출·72.8위)·"cost of euthanizing a cat"(18노출·88위) 같은 근접 쿼리들의 순위 변화 확인 — 클릭 0건이 이어지고 있는 페이지라 CTR 개선 여부도 함께 볼 것.
- 클러스터 D는 이걸로 완료. 세션 AB가 제시한 클러스터 A~E 전부 처리 완료(A~C+E는 세션 AC, D는 이번 세션).

---

### 세션 AE — 신규 클러스터 "이동성/관절염(Mobility/Arthritis)" 개시: Dog Arthritis Screening Tool (8/8, Opus 기획 + Sonnet 실행)

**배경**: 별도 대화에서 Opus가 신규 키워드 발굴을 진행 — GSC/기존 자산 안에서만 보지 말고 구글/네이버/레딧 등에서 문서수는 적지만 관심(조회수)이 있는 영역을 폭넓게 훑어서 신규 클러스터 후보를 다수 도출. 그중 우선순위 1순위로 지목된 "개 이동성/관절염 스크리닝" 클러스터를 Sonnet이 이번 세션에서 실제 제작·배포까지 완료.

**신규 파일**: `tools/dog-mobility-arthritis-screening.html` — 사이트 최초의 "관절/이동성" 카테고리.

**핵심 근거(웹서치로 원논문 직접 조회, 확인 안 된 주장 없음)**:
- Wright 외(2022, *Journal of Small Animal Practice*, doi 10.1111/jsap.13500) — 보호자 작성 개 골관절염 스크리닝 체크리스트 검증 연구. PMC 원문에서 **9개 원문항 전체를 직접 확인**(Table 1): ① 운동 후 절뚝거림/뻣뻣함, ② 통증 징후로 보이는지, ③ 계단·점프 기피, ④ 눕거나 앉은 자세에서 일어나기 어려움, ⑤ 행동 변화, ⑥ 산책 중 쉽게 지치거나 처짐, ⑦ 과거 부상 이력, ⑧ 과거 진통제 투여 이력, ⑨ 최근 1년 체중 증가.
- 500마리 표본, 38%(188마리)에서 수의사가 관절염 확진. 원 9문항 전체("1개라도 yes") 기준 민감도 약 99%·특이도 약 37%(과탐지). **문항별 성능표(Table 4)를 직접 확인해 ⑦⑧⑨(과거력/이력 계열, 판별력 가장 약함)를 제외한 ①~⑥ 6문항만 남긴 게 실제 최종 버전이며, 이 6문항 조합이 민감도 약 88%·특이도 약 71%로 개선됨을 확인** — 이 정확한 6문항을 그대로 툴의 질문으로 채택.
- 체중관리 연계 근거: 2022 AAHA Pain Management Guidelines에서 체중관리·운동이 **tier-1(1차) 권고**임을 확인. 과체중 개의 고관절·팔꿈치 골관절염에서 **6~18% 체중감량만으로 증상 개선**이 관찰된 연구 인용(dvm360 요약 기사 경유, 원 레퍼런스 번호 명시).

**설계 판단**:
- 사용자 지시대로 0~3점 척도가 아니라 **원논문 그대로 Yes/No**로 구현(더 충실한 재현, 조작된 척도 아님).
- 결과는 "yes 개수" 기반 3단계(0개=적신호 없음/1~2개=상담 권장/3개+=복수 신호)로 분류하되, **"1개라도 yes"에 대한 실제 논문 수치(민감도 88%·특이도 71%)를 결과 문구에 그대로 인용**해 과장 없이 전달. 3개 이상일 때 "신호가 겹치면 더 강한 근거"라는 상식적 서술만 추가하고 새 통계는 지어내지 않음.
- `dog-quality-of-life-calculator.html`과 역할 분리를 본문에 전용 섹션("This Tool vs. the Dog Quality of Life Calculator")으로 명시: 이 툴 = 조기 발견용(아직 진단 없는 개), QoL 계산기 = 이미 진단받았거나 말기/시니어 케어 중인 개의 추적용. 자기잠식 방지 목적, 양방향 링크도 추가.
- 체중관리 섹션에서 `dog-weight-calculator`·`pet-food-calorie-calculator`로 연결(AAHA tier-1 근거 명시).
- "급성 vs 만성" 구분 섹션 추가 — 갑자기 발생한 통증·완전히 체중을 안 싣는 경우는 이 스크리닝 대상이 아니라 즉시 내원 사유임을 명시(응급 상황과 혼동 방지).
- **금지사항 전부 준수**: 약물명(carprofen 등 원논문에 언급된 약물명도 의도적으로 제외)·용량·보조제 브랜드 전무. 제휴 CTA 없음(프로그램 미승인 상태 유지). 계산기 폼 형태이긴 하나 세션 E의 "계산기 금지" 원칙은 안락사처럼 죽음/상실 직결 주제에 한정되므로 이 툴엔 해당 없음(스크리닝 툴은 QoL 계산기와 동일 선례로 이미 계산기 형태가 확립된 카테고리).

**공통 파일 동기화 4종**:
- `tools/index.html`/`index.html`: 카드 추가(검색용 data-title/desc/tags 포함). **기존에 흩어져 있던 stale "New" 배지 3~4곳을 정리**하고 신규 카드로 이동(`dog-introduction-timeline`, `dog-car-anxiety-desensitization-planner`, `dog-heat-safety-calculator` — 세션 Y/Z 이후 정리가 안 돼 있었음, 두 파일 간 배지 개수도 서로 달랐던 상태를 이번에 통일).
- `_includes/footer.html`: Tools 컬럼에 링크 추가.
- `llms.txt`: Tools 섹션에 상세 설명 항목 추가(연구 근거·역할분리·금지사항까지 명시).
- 역링크(고아 페이지 방지): `dog-weight-calculator.html`, `pet-food-calorie-calculator.html`, `dog-quality-of-life-calculator.html` 3곳에서 신규 툴로 들어오는 post-cta 링크 추가.

**부수 발견 및 수정 — `index.html` 사전 존재 버그**: 이번 카드 삽입 지점 근처에서 `<a>` 태그 짝이 안 맞는 상태(50 open vs 51 close)를 발견 — `dog-heat-safety-calculator` 카드 뒤에 **어디에도 안 붙은 고아 `<span class="tool-card-link">Calculate now →</span></a>` 조각**이 남아있었음(이전 세션에서 카드를 지우다 일부만 남긴 것으로 추정, `git show HEAD`로 확인한 결과 이번 세션 이전부터 있던 버그). 카드 교체 작업 중 함께 제거해 51/51로 정정. 실제 렌더링에는 브라우저가 관대하게 처리해 치명적이지 않았을 가능성이 높지만(빈 텍스트 조각이 하단에 남는 정도), HTML 유효성 문제라 이번에 바로잡음.

**QA(전수)**:
- 수정/신규 파일 8개 전부: div 개수 짝 확인(신규 파일 64/64 포함 전부 일치), `<a>` 태그 짝 확인(위 버그 수정 후 index.html 51/51 포함 전부 일치).
- YAML front matter 4개 tool 파일 전부 파싱 통과.
- JSON-LD 유효성 + FAQ 스키마-본문 h3 **순서까지 1:1** 확인(수정 3개 기존 파일 포함 전부: QoL 4/4, weight-calc 6/6, calorie-calc 10/10, 신규 6/6).
- **모든 `<script>` 블록(JSON-LD 제외) node --check** — 6개 파일 총 7개 블록 전수 통과, 임시파일 방식 사용(`/dev/stdin` 방식은 이 샌드박스에서 안 먹힘, 세션 AB 교훈 재확인).
- JS 문자열 아포스트로피 축약형 라인 단위 스캔(신규 파일) — 0건, 큰따옴표 문자열 전면 사용.
- no-print 스캔 — `.tool-box` 앞 고정 경고박스를 신규 파일에 애초에 안 넣어서 해당 없음.
- **JS 스코어링 로직을 Node로 직접 실행해 6가지 케이스(0/1/2/3/6개 yes) 시뮬레이션** — 결과 문구·색상·플래그 전부 의도대로 동작 확인(0개=녹색/1~2개=주황/3개+=빨강, Q2·Q4·Q1,3,6·Q5 플래그 조건 전부 검증).
- 전체 저장소 링크 재스캔(포스트+tool+checklist+index+footer+llms.txt) — 브로큰 링크 0건.
- slug 중복 검사(37개 포스트, 중복 없음), permalink 중복 검사(**49개 tool/checklist**, 중복 없음).
- tool-card 개수 정밀 재확인: 이전에 `class="tool-card` 부분매칭으로 122라는 오탐이 나왔다가(tool-card-icon/link/badge까지 다 잡힘), 정확한 앵커 패턴으로 재검증해 index.html/tools/index.html 양쪽 다 **40=40=실제 파일 40개** 일치 확인. New 배지 정확히 1개씩만 존재 확인.
- 약물명·브랜드명·제휴 마커 전수 스캔 — 0건.

**오늘(세션 AE) 최종 페이지 수**: tools 41 + posts 37 + checklists 9 = 87페이지. 신규 순증 1개(`dog-mobility-arthritis-screening`).

**다음 세션에서 확인할 것**:
- 신규 툴의 GSC 노출/색인 여부 확인(최소 1~2주 필요).
- Opus 기획 세션이 함께 제시한 나머지 후보들(고양이 관절염 스크리닝, 심장사상충 예방비 계산기, 킷튼 소셜라이제이션 체크리스트, 고양이 사료 전환 플래너, 페어링 공백 7곳 등) 순서대로 진행 검토 — 이번 세션은 그중 1순위 하나만 처리.
- 이 툴의 FAQ 문구("signs of arthritis in dogs" 등)가 다음 GSC 데이터에서 실제로 잡히는지 확인 — 신생 페이지라 최소 대기 필요.
- `dog-quality-of-life-calculator`와의 자기잠식 여부(역할 분리 문구가 실제로 효과가 있는지, 두 페이지가 겹치는 쿼리에서 서로 잡아먹지 않는지)를 다음 GSC 데이터에서 확인.

---

### 세션 AF — 페어링 공백 보강: Kitten Socialization Checklist (8/8, Opus 기획 세션 후속 2번째 항목)

세션 AE(Dog Arthritis Screening Tool)에 이은 Opus 기획 목록의 두 번째 항목 실행. `checklists/puppy-socialization-checklist.html`은 있는데 고양이 버전이 없던 페어링 공백을 메움.

**신규 파일**: `checklists/kitten-socialization-checklist.html` — 24개 항목(사람 5 / 핸들링 4 / 표면 3 / 소리 4 / 캐리어 3 / 발톱관리 도구 2 / 다른 동물 3).

**핵심 설계 판단 — "강아지 내용 복붙 금지" 지시를 실제로 다르게 만든 부분**:
사용자가 지정한 프레이밍을 그대로 실행: **대부분의 킷튼은 1차 사회화 창(2~7주)이 이미 끝난 뒤인 8~12주에 입양된다는 사실**을 도구의 핵심으로 삼음. puppy 버전은 "아직 남은 창의 카운트다운"이 프레이밍이지만, kitten 버전은 **"이미 끝난 1차 창은 어쩔 수 없고, 2차 창(9주~14-16주)을 어떻게 최대한 활용할 것인가"**가 프레이밍 — 이게 강아지 버전을 그대로 복붙해서는 절대 안 나오는 구조적 차이.

**사실관계 검증(웹서치로 원 출처 직접 확인, 확인 안 된 것은 안 씀)**:
- **Karsh & Turner(1988)**: *The Domestic Cat: The Biology of its Behaviour* (Cambridge University Press) 안의 챕터로 실재 확인 — Cambridge Animal Welfare 저널 인용목록, gwern.net 호스팅 학술 PDF들("Karsh and Turner, 1988"), Waltham/SHINE(고양이 복지재단) 공식 자료 각주에서 전부 일관되게 인용됨. 1차 민감기 2~7주라는 수치도 Waltham 자료가 직접 확인해줌("primary sensitive period occurs between two and seven weeks of age, with a gradual decline in sensitivity over the following weeks").
- **Casey & Bradshaw(2008)**: *Applied Animal Behaviour Science* 114(1-2), 196-205, DOI 10.1016/j.applanim.2008.01.003 — **원문 PDF를 직접 열어서 확인**(gwern.net 호스팅본). 보호소 킷튼 대상 추가 사회화 개입 연구, 방법론에 "최소 4명의 다른 사람(성인 남성 1명·10세 미만 아동 1명 포함) 접촉"이라는 조건이 실제로 명시돼 있음을 원문에서 확인. 이 논문은 이후 학계에서도 계속 인용되는 실재 연구(2024년 Applied Animal Behaviour Science 논문에서도 참고문헌으로 재확인).
- **1차 창만 있고 "2차 창"이 동일한 학술적 엄밀성으로 검증된 별개 구간이라는 근거는 약함** — Waltham 출처는 "점진적 감소"로 서술(두 개의 뚜렷이 분리된 창이 아니라 연속적 감소). 이 점을 정직하게 반영해서, 본문에서 1차 창은 "학계에서 확고히 검증된" 톤으로, 2차 창(9~16주)은 "실무적으로 통용되는 확장 개념"으로 톤을 구분해서 서술 — 과장 없음.
- **입양 시기(8~12주가 흔함)**: TheCatSite 포럼·Chewy 공식 가이드·PetHealthMD 등 복수 소스 교차확인, "최소 8주, 실무적으로는 10~12주가 흔함"으로 일관 — 사용자가 지시한 "7~8주"보다 실제로는 살짝 더 늦은 경향(8~12주)이지만, 어느 쪽이든 1차 창(2~7주)이 입양 시점엔 이미 끝나있다는 핵심 논지는 그대로 성립하므로 이 실측 수치로 조정해서 사용.

**공용 인프라를 건드린 부분 — 백워드 호환 확인 필수**:
`_layouts/checklist.html`의 카운트다운 위젯이 "critical socialization window"라는 문구를 **하드코딩**하고 있었음(puppy 체크리스트 전용으로 작성돼 있었던 것). 고양이 버전은 "2차 창"이라는 다른 라벨이 필요해서, 이 위젯에 **선택적 `data-window-label` 속성**을 추가해 범용화(속성 없으면 기존 문구 "critical socialization window"로 그대로 기본값 처리 — puppy 체크리스트는 아무것도 안 바꿔도 됨).
- **Node로 직접 시뮬레이션해서 puppy 체크리스트가 이전과 100% 동일한 텍스트를 렌더링하는지 확인**(속성 미지정 시): "112 days left in the critical socialization window..." — 기존과 바이트 단위로 동일. kitten 체크리스트는 `data-window-label="secondary socialization window"`로 "112 days left in the secondary socialization window..." 정상 출력 확인. 마감 후 텍스트도 양쪽 다 정상 확인.
- kitten의 `data-window-days`는 112(16주)로 설정 — 2차 창 상한(14~16주 중 더 관대한 쪽)에 맞춤. 카운트다운은 항상 2차 창 기준으로만 표시(1차 창은 입양 시점엔 이미 끝나있는 게 보통이라 카운트다운 대상으로 실효성이 없음 — 본문 설명 섹션에서만 1차 창을 별도로 다룸).

**항목 구성(사용자 지시 그대로 반영)**:
사람 노출(남성·여성·아동·고령자·모자/후드 착용자로 연령·성별·외형 다양화), 신체 부위별 핸들링(발·귀·입, 추가로 배/옆구리 방향 들기 항목), 다양한 바닥재(마루·카펫·바스락거리는/미끄러운 질감), 소리 둔감화(청소기·초인종·천둥·가전 알림음), 캐리어 적응(들어가기·문 닫고 대기·목적지가 병원이 아닌 짧은 드라이브), 발톱깎기 도구 노출(도구 노출·클리핑 동작 연습), 다른 동물 노출(고양이·개·장벽 너머 관찰).

**FAQ 5개 정확 문구 전부 반영** + 백신 관련 FAQ 1개 추가(강아지 버전과의 차별점 명시 — 고양이는 이 체크리스트 항목 대부분이 실내·통제된 환경이라 강아지처럼 백신 완료를 기다릴 이유가 없다는 점을 명확히 함): "kitten socialization window", "how to socialize a kitten", "kitten socialization checklist", "is it too late to socialize my kitten", "shy kitten won't come out" — 전부 본문에 그대로 삽입 확인.

**금지사항 준수**: 브랜드명 없음(Feliway 등 특정 제품명 대신 "synthetic feline pheromone diffuser"로 일반화 표기 — 사이트 내 다른 곳엔 Feliway가 태그로 쓰인 전례가 있지만 이번엔 보수적으로 일반명사 사용). 제휴 마커 없음.

**공통 파일 동기화**: `checklists/index.html`(카드를 puppy-socialization 바로 다음에 배치해 페어링을 시각적으로도 드러냄, 기존 post-surgery-recovery-checklist에 남아있던 stale New 배지를 신규 카드로 이동), `llms.txt`(Checklists 섹션, puppy 항목 바로 다음에 추가, 1차/2차 창 프레이밍과 방법론을 상세 기술). **index.html(홈페이지)에는 Checklists 섹션 자체가 없어서(Tools만 노출) 카드 추가 대상에서 제외** — 세션 M 당시 설계 그대로.

**역링크(고아 페이지 방지) 4곳**: `new-kitten-checklist.html`, `cat-carrier-training-planner.html`, `cat-introduction-timeline.html`, `kitten-litter-training-timeline.html` — 지시받은 4개 링크 전부 역방향으로도 연결.

**QA(전수)**: 수정/신규 파일 8개 전부 div/`<a>`/`<label>`/`<span>` 태그 균형 확인. YAML front matter 파싱 통과. JSON-LD 2개(ItemList+FAQPage) 유효성 + FAQ 스키마-본문 h3 순서 1:1(6/6) + **ItemList 항목수 vs 실제 체크박스 개수 일치(24/24)** + 초기 "0 of 24 done" 텍스트 일치 확인. 이 파일은 자체 `<script>` 태그가 JSON-LD 2개뿐이라(인터랙션은 전부 공용 레이아웃 JS가 처리) 아포스트로피 축약형 검사 대상 자체가 없음 — 이 구조 덕분에 세션 T급 이스케이프 사고 리스크가 원천 차단됨. `_layouts/checklist.html` 수정분은 script 블록 2개 전수 node --check 통과, Liquid 태그 균형 확인(9/9, 2/2), **puppy 체크리스트 백워드 호환을 Node 시뮬레이션으로 직접 검증**(속성 미지정 시 기존과 동일 텍스트 출력). 전체 저장소 링크 재스캔 0건. permalink 중복 검사 50개(41 tools + 9 기존 checklists + 신규 1) 전부 유니크. checklists/index.html 카드 개수 정밀 재확인 10=10(실제 파일 개수와 일치), New 배지 정확히 1개. 브랜드/제휴 마커 스캔 0건.

**오늘(세션 AE+AF) 누적 페이지 수**: tools 41 + posts 37 + checklists 10 = 88페이지. 이번 세션 신규 순증 1개.

**다음 세션에서 확인할 것**:
- 신규 체크리스트 GSC 노출/색인 여부(최소 1~2주 필요).
- Opus 기획 세션 후보 잔여 항목(고양이 관절염 스크리닝, 심장사상충 예방비 계산기, 고양이 사료 전환 플래너, 페어링 공백 나머지 6곳) 순서대로 진행 검토.
- `_layouts/checklist.html`의 `data-window-label` 범용화가 향후 다른 종(토끼·기니피그 등) 사회화 체크리스트를 만들 때도 그대로 재사용 가능 — 다음에 유사 체크리스트 만들 때 이 패턴부터 확인할 것(새로 만들 필요 없음).

---

### 세션 AG — Opus 기획 세션 후속 3번째 항목: Heartworm Prevention Cost Calculator (8/8)

세션 AE(Dog Arthritis Screening Tool)·AF(Kitten Socialization Checklist)에 이은 Opus 기획 목록의 세 번째 항목. `tools/flea-tick-prevention-cost-calculator.html`을 구조 템플릿으로 삼되, 벼룩·진드기와는 다른 심장사상충 고유 로직을 새로 설계.

**신규 파일**: `tools/heartworm-prevention-cost-calculator.html`.

**차별화 핵심(경쟁사 vetcostguide·PawCost·PetMD 전부 "비용 설명 글"만 있고 계산기가 없음)**: [예방 비용 vs 감염 시 치료 비용]을 한 화면에서 비교하는 계산기로 진입. 결과창에 예방 총비용(연 1회 항원검사 포함)과 치료 예상비용을 나란히 카드로 배치하고, "치료가 예방의 대략 N배"라는 배율 문구를 자동 계산해서 보여줌 — 단순 뺄셈 대신 배율로 표현한 이유는 두 범위(range) 간 뺄셈이 오해를 부를 수 있어서(범위-범위 차감보다 중앙값 기반 배율이 더 정직한 표현이라고 판단).

**비용 수치 — 사용자가 준 기준선을 그대로 안 믿고 전부 재검증**:
- 월간 예방비 $5~$18: PetMD가 정확히 이 범위로 확인("$6 and $18 per month"), Vety $5-15, PawCost $5-15 — 기준선 그대로 채택.
- 연간 예방비 $75~$215: PetMD의 월 $6-18 × 12 = $72-216으로 역산 일치, Vetster(40lb 기준 $70-200)와도 정합 — 기준선 그대로 채택.
- 연간 항원검사 $35~$75: Bestie Paws(PetMD 2025년 4월 비용 breakdown 인용) 정확히 일치 — 기준선 그대로 채택.
- **주사형 1회 $45~$75 — 사용자 기준선을 재검증 결과 실제보다 낮게 잡혀있어 직접 수정**. DeHart Vet·Protect Your Pet(텍사스)·PopUpPetVax 등 **실제 동물병원 가격표 3곳**을 직접 확인한 결과 ProHeart 6(6개월)는 소형견 $50-65부터 대형견 $85-123, ProHeart 12(12개월)는 소형견 $60-95부터 대형견 $155-246로 훨씬 넓고 높은 범위. 이걸 근거로 미디엄견 기준 6개월형 연간 $115-160(2회 접종), 12개월형 연간 $90-160(1회 접종)으로 자체 산정해서 사용 — 사용자 기준선을 맹신하지 않고 실측 데이터로 교체한 사례.
- 치료 총액 $400~$2,000+: PawCost 기사 자체가 헤드라인($400-1,000+)과 본문($800-2,000+)이 내부 불일치하는 걸 확인해서 이 소스는 낮은 신뢰도로 취급. 대신 Bestie Paws가 인용한 PetMD 2025년 4월 항목별 breakdown(항원검사+미세사상충검사+흉부X레이+에코카디오그램 옵션+독시사이클린+멜라소민 3회 주사 시리즈, 총 $600-3,000+)과 VetCostGuide($1,000-3,000)를 종합해 **$400-$2,000+를 기본 표시 범위로, "복잡한 경우 $3,000 초과 가능"을 별도 문구로 명시** — 사용자 기준선과 최종적으로 일치했지만 검증 과정을 거쳐 확정.

**심장사상충 고유 로직(단순 템플릿 복제가 아님을 보장하는 부분)**:
1. **제품 유형 5종**(월간 경구/월간 국소/6개월 주사형/12개월 주사형/벼룩·진드기 통합) — flea-tick 계산기는 4종(국소/경구/콤보/목걸이)이라 겹치지 않는 별도 체계.
2. **주사형 선택 시 "온라인약국" 구매처 옵션을 JS로 자동 비활성화** — ProHeart는 반드시 병원에서 주사로 맞아야 하므로 온라인 구매가 원천적으로 불가능하다는 사실을 UI 로직에 실제로 반영(flea-tick엔 이런 구분 자체가 없음). 만약 이 상태에서 강제로 online이 남아있어도 계산 함수 내부에서 vet 가격으로 자동 폴백하는 방어 코드까지 넣음.
3. **연중 투약 vs 계절 투약 토글** — 계절 투약 선택 시 비용은 실제로 낮게 계산되지만(7개월 기준 환산), **결과창에 "이건 절약 팁이 아니라 미국심장사상충학회(AHS) 권고에 반하는 선택"이라는 경고 박스를 자동 표시** — 안전 문제를 "선택 가능한 옵션"처럼 보이게 하지 않기 위한 설계. 이 토글은 주사형 제품에는 애초에 안 보이게 처리(1회 주사는 "계절만" 개념 자체가 성립 안 함).
4. **치료비용도 체중 배율을 적용** — 큰 개가 치료비도 더 든다는 사실을 반영(멜라소민 용량이 체중 비례), Node 시뮬레이션 결과 대형견/콤보 케이스에서 치료비 $600-$3,000로 계산돼 본문의 "복잡한 경우 $3,000 초과" 문구와 정확히 맞아떨어짐을 확인.

**안전 사항 3가지 전부 반영**: ① 예방약 투여 전 검사 필수(감염견에게 투여 시 미세사상충 급사로 인한 심각한 반응 위험 — VetCostGuide에서 직접 확인한 표현을 재서술), ② 예방 중에도 연 1회 검사 권장(어떤 예방약도 100% 아님, "greater than 99% effective" 근거 확인), ③ 고양이는 FDA 승인 치료제가 없어 예방이 유일한 방어 — 전용 섹션("What About Cats?")으로 별도 서술. 계산기 자체는 지시받은 입력 스펙("개 체중")대로 개 전용으로 유지하고, 고양이는 계산기 모드가 아니라 교육 섹션으로만 다룸(스코프 명확화).

**금지사항 준수**: select 옵션에 제품명이 있지만 전부 "유형 설명용" 중립 나열(e.g. Heartgard Plus, Interceptor Plus / e.g. Revolution, Advantage Multi / ProHeart 6·12는 사실상 유형명과 제품명이 같아서 그대로 사용 / 콤보는 flea-tick 계산기와 동일하게 Simparica Trio, Revolution Plus 예시 유지 — 순위·추천 표현 전혀 없음). 제휴 링크 없음(llms.txt 신규 항목에 "No brand rankings or affiliate links"라고 명시적으로 남겨서 다음 세션이 참고하게 함). "어디서 사면 저렴한가" 섹션은 지시대로 중립 서술로만 작성(구체 소매업체명 없음 — 소스 리서치 과정에서 Chewy·PetCareRx·1-800-PetMeds가 실제로 언급됐지만 의도적으로 "major online pharmacies" 등 일반 표현으로 대체, 나중에 제휴 도입 시 이 섹션에 CTA 삽입 자리로 활용 가능하도록 설계).

**flea-tick 자산과의 역할 분리**: 본문에 "벌레·진드기 = 외부기생충(모기와 무관) / 심장사상충 = 모기 매개 내부기생충"이라는 구분을 명시적으로 서술. flea-tick 포스트·계산기 양쪽에서 이 신규 계산기로 역링크 추가, 반대로 이 신규 계산기에서도 flea-tick 계산기·포스트로 링크 — 양방향 연결 완성.

**공통 파일 동기화**: `tools/index.html`/`index.html`(카드 추가, 세션 AE가 남긴 dog-mobility-arthritis-screening의 stale New 배지를 이번에 정리하고 신규 카드로 이동), `_includes/footer.html`(링크 추가), `llms.txt`(Tools 섹션, 로직 요약까지 상세 기술). 역링크 3곳(flea-tick 포스트, flea-tick 계산기, annual-pet-cost-calculator) 전부 추가.

**QA(전수)**: YAML 3개 tool 파일 파싱 통과, JSON-LD FAQPage 6개 문항 — 본문 h3와 순서까지 1:1(1차 검증에서 "vs." vs "vs" 표기 차이로 "heartworm prevention vs treatment cost" 정확 문구 매칭이 실패한 걸 발견해 FAQ 제목·답변·h3·p 4곳을 일괄 수정, 재검증 통과). div/`<a>` 태그 균형 6개 파일 전부 확인. script 블록 7개 전수 node --check 통과. JS 문자열 아포스트로피 축약형 라인 단위 스캔 0건. **JS 계산 로직을 Node로 직접 6개 시나리오 시뮬레이션**(중형견 기본/소형견 저비용클리닉/대형견 콤보 온라인/계절투약 경고 트리거/주사형+온라인 선택시 자동 vet 폴백/대형견 6개월 주사형 저비용클리닉) — 전부 수학적으로 정확, 특히 대형견+콤보 케이스가 치료비 "$600-$3,000"로 계산돼 본문 문구와 정확히 일치하는 걸 확인. toggleHwProduct() 함수도 별도 시뮬레이션해서 에러 없이 동작 확인. 전체 저장소 링크 재스캔 0건 깨짐. permalink 중복 검사 51개 전부 유니크. tool-card 개수 정밀 재확인 41=41=41, New 배지 정확히 1개씩. 브랜드/제휴 마커 스캔 — 1건 매치됐으나 확인 결과 llms.txt 자체가 "No brand rankings or affiliate links"라고 명시한 문장 안의 단어라 오탐(실제 위반 아님, 위 스캔 결과에 기록해둠).

**오늘(세션 AE+AF+AG) 누적 페이지 수**: tools 42 + posts 37 + checklists 10 = 89페이지.

**다음 세션에서 확인할 것**:
- 신규 계산기 GSC 노출/색인 여부(최소 1~2주 필요).
- Opus 기획 세션 잔여 후보(고양이 관절염 스크리닝, 고양이 사료 전환 플래너, 페어링 공백 나머지 6곳) 순서대로 진행 검토.
- 이 계산기의 ProHeart 6/12 실측 가격 데이터(DeHart·Protect Your Pet·PopUpPetVax)가 3곳 다 미국 특정 지역 클리닉 표라 전국 대표성엔 한계 있음 — 더 많은 클리닉 데이터가 확보되면 재검증 권장.


---

### 세션 AH — GSC/GA 8/12 주간 작업: 색인 정체 완전 해소 확인 + 고양이 관절염 스크리닝 신규 + 5개 클러스터 정확문구 보강 (8/12)

사용자 요청: 밀린 일요일 주간 작업. GSC(+GA) 확인 후 신규/보강 정리, 색인은 첨부 자료로만 판단, 신규는 중복 체크 + 웹검색 경쟁조사 + 경쟁 회피 장치 + 롱테일 전략, **공격적 확장 전략 유지**(진짜 할 게 없으면 안 하는 게 맞지만 전략 자체는 바꾸지 말 것), 수익화 관점 우선순위, 대시보드/시각화 금지 텍스트 보고만.

---

#### 1. 🎉 색인 정체가 완전히 깨졌다 — 여러 세션째 열려있던 이슈 종결

- **발견됨-미색인 15 → 4개**, 크롤링됨-미색인 6 → 8개, **합계 21 → 12개**. Coverage 차트 기준 7/1(15) → 7/11(9) → 7/25(4)로 계단식 감소가 실제로 찍혀 있음.
- 세션 J(7/15)부터 세션 AA(8/2)까지 5개 데이터 포인트 연속 21개로 못 박혀 있던 것이 세션 AB에서 17로 움직였고, 이번에 12까지 내려옴. **"사용자가 GSC UI에서 개별 URL 재크롤 요청" 권고는 이제 불필요 — 이 항목은 종결 처리한다.**
- **남은 발견됨-미색인 4개**: `annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `spay-neuter-cost-calculator`, `titer-test-vs-revaccination-calculator`. 이 중 **`cat-pregnancy-calculator`만 예외적으로 사용자에게 수동 색인 요청을 권했다** — dog 버전이 246노출·46.73위로 완전히 살아난 것과 대비되는 비대칭이 세션 P부터 계속 유지 중이고, 온페이지 처리(세션 M 비교표, 세션 AC 정확문구, 이번 세션 명칭변형 FAQ)는 dog와 동일하게 다 해줬는데도 결과가 안 갈리기 때문.
- **크롤링됨-미색인 8개에 `https://petpawcalc.com/handover/`가 들어있음(최종 크롤 7/12)**. 세션 M에서 `_config.yml` exclude 처리한 뒤라 현재는 404를 반환할 것이고 이게 정상 동작임. **다음 세션에서 이 항목 보고 불필요하게 파지 말 것.**
- `what-to-feed-pregnant-dog`가 크롤링됨-미색인 목록에 있으나(최종 크롤 5/19) Performance에는 101노출이 잡힘 — Coverage 리포트의 집계 지연으로 판단, 모순 아님.

#### 2. Performance 지표

- 누적(3개월): **노출 3,885 / 클릭 12 / 평균 43.75위**. 세션 AB(3,180 / 9)에서 계속 증가.
- 일별 평균 순위: 8/4(24.4) → 8/6(21) → 8/7(21) → 8/9(25.3). 세션 AB의 "66.9→24.4 급개선" 이후 20위대에서 안정화.
- 기기: 모바일 1,534노출·9클릭·CTR 0.59%·21.06위 / 데스크톱 2,323노출·3클릭·CTR 0.13%·53.32위. **모바일이 노출은 적은데 순위·CTR은 압도적으로 좋다** — 다음 세션에서 모바일 우선 관점으로 볼 여지 있음(신규 관찰 항목).
- 클릭 나온 페이지: kitten-weight-chart(509노출·2클릭·12.93위), flea-tick-prevention-cost(312·2·10.61), puppy-weight-chart(208·2·11.32), how-much-should-senior-dog-eat(153·2·14.31), cat-weight-calculator(194·1·36.27), pet-weight-calculator(40·1·2.5%), kitten-litter-training-regression(31·1·**CTR 3.23%**), dog-heat-safety-calculator(3·1·33%).
- **세션 AC의 클러스터 C(cat-weight-calculator 검색의도 재정렬)가 실제로 먹혔다**: 세션 AB 때 39.4위였던 게 36.27위·194노출·클릭 1건으로 개선.
- GA(7/15~8/11): 활성 103명, 신규 108명. 유입은 여전히 (direct) 70명 압도, organic은 bing 7·google 7·duckduckgo 4·yahoo 4. 세션 소스에 `pitchwall.co` referral 11건. **AI 검색엔진발 유입은 `copilot.com` 2건이 유일** — 여전히 유의미한 채널 아님, 계속 관찰.

#### 3. 정확 문구 자동 대조 — 세션 AC 효과가 데이터로 확인됨

GSC 쿼리 633개 전수를 저장소 전체 텍스트(_posts + tools + checklists + index + llms.txt)와 정확 문구 기준으로 자동 대조하는 스크립트를 돌렸다(세션 AB 방법 재사용).

- **노출 3회 이상 미매칭이 세션 AB의 90개 → 28개로 감소.** 그중 실제 대응 가능한 건 10개 남짓이고 나머지는 경쟁사 브랜드명(`pet alliance calculator`, `fido score calculator`, `pet nutrition alliance ~`)·비영어권·오타 노이즈(`p e t calculator`). **세션 AC/AD의 클러스터 A~E 작업이 실제로 효과가 있었다는 정량적 근거.**
- 이번 세션은 남은 28개 + **노출 1~2회지만 순위가 좋은(8~40위) 롱테일 갭**까지 훑었다. 노출 1~2회를 무시하지 않은 게 이번 세션의 핵심 판단 — 개별로는 작아도 같은 페이지를 향한 20~30개가 뭉치면 큰 클러스터이고, 이미 17~19위면 1페이지가 코앞이라 ROI가 가장 높다.

#### 4. 신규 (URL 1개) — `tools/cat-mobility-arthritis-screening.html`

**세션 AE에서 만든 `dog-mobility-arthritis-screening`의 페어링 공백.** Opus 기획 세션이 잔여 후보로 남겨뒀던 "고양이 관절염 스크리닝" 항목이기도 함.

- **근거 도구**: Feline Musculoskeletal Pain Screening Checklist (Enomoto M, Lascelles BDX, Gruen ME, 2020, *Journal of Feline Medicine and Surgery* 22(12):1137-1147, DOI 10.1177/1098612X20907424). NC State 통증연구 프로그램이 300마리 이상 데이터로 긴 설문(FMPI)을 6문항까지 축약해 검증한 도구. **6개 문항 원문을 4개 독립 소스에서 교차 확인**(NC State 공식 발표, Royal Canin Academy, VetTimes, BVA In Practice).
- **⚠️ 개 버전과 극성이 반대다.** 고양이 체크리스트는 "정상적으로 하는가?"를 묻기 때문에 **"No"가 플래그**다(개 버전은 "문제가 있는가?"라 "Yes"가 플래그). CSS 클래스도 `selected-yes/selected-no`가 아니라 `selected-ok/selected-flag`로 새로 정의했다 — 다음에 이 파일을 만질 때 개 버전과 혼동하지 말 것.
- **점수 규칙**: 원논문이 제안한 대로 "하나라도 No면 추가 평가"를 그대로 채택. 0개=녹색, 1개=주황(단일 No도 양성 스크린임을 명시), 2개 이상=빨강. **논문이 6문항 버전의 민감도/특이도 수치를 개별로 공표하지 않고 "축약해도 정확도가 유의하게 떨어지지 않았다"고만 서술했으므로, 개 버전처럼 88%/71% 같은 구체 수치를 쓰지 않고 그 서술 그대로 옮겼다** — 없는 숫자를 지어내지 않은 사례.
- **경쟁 조사**: Zoetis가 자사약(Solensia) 리드젠용 arthritis quiz + PDF 스크리닝 툴 보유, 개별 동물병원 자체 문진표(Best Friends Veterinary Center 등, 로컬), tfaforms 호스팅 클리닉 폼, NC State 보도자료. **중립적·무브랜드·무료 인터랙티브 도구는 없음** — furcalc/calculatorsfordogs 등 계산기 경쟁사도 전부 개 중심이라 이 자리는 비어 있었다.
- **차별화 장치(경쟁 회피)**: ① 개↔고양이 스크리닝이 왜 다른지 비교표(고양이 관절염은 양측성이 흔해 절뚝임이 안 나타남; 방사선상 변화가 있는 고양이 중 절뚝인 비율이 여러 연구에서 17% 미만), ② 체크리스트에 없는 신호 별도 섹션(그루밍 중단으로 인한 허리·꼬리 밑 엉킴, 리터박스 사고, 높은 자리 포기, 핸들링 거부), ③ `cat-quality-of-life-calculator`와의 역할 분리 전용 섹션(이 툴=미진단 고양이의 조기 발견 / QoL=이미 진단된 고양이의 추적), ④ 체중과 관절 부하 연결(cat-weight-calculator, pet-food-calorie-calculator 감량 모드로 연결, 단 고양이는 급격한 감량 시 지방간 위험 명시).
- **롱테일 문구 의도적 배치**: "signs of arthritis in cats", "how to tell if my cat has arthritis", "why is my cat not jumping up anymore", "cat stopped jumping on the bed", "cat arthritis test at home", "how common is arthritis in cats", "do cats limp when they have arthritis".
- **안전**: 약물명·용량·보조제 브랜드 전무. disclaimer와 결과 플래그 양쪽에 **"사람용·개용 진통제는 고양이에게 독성"** 경고 명시. 급성 징후(갑작스러운 파행, 뒷다리 끌기, 기립 불능)는 이 스크리닝 대상이 아니라 당일 진료 사유임을 별도 섹션으로 분리(뒷다리 급성 마비=동맥혈전 응급 가능성 언급).
- **역링크 4곳**: `dog-mobility-arthritis-screening`(자매 툴), `cat-quality-of-life-calculator`, `cat-weight-calculator`, `senior-pet-care-checklist`. 공통 파일 4종(index.html, tools/index.html, footer.html, llms.txt) 전부 동기화, New 배지를 heartworm 계산기에서 이동.

**기각 후보 — 새끼고양이 나이 추정 도구(무게/치아/눈으로 나이 역산)**: GSC에 `age of kittens by weight`(78위), `kitten weight calculator`(64위), `kitten size calculator`(70위) 등 수요 신호가 있어 조사했으나, **`kittenage.com`(전용 도메인, 인터랙티브 추정기 + 나이 차트 보유)과 `communikitty.com/tools/kitten-age`(인터랙티브 추정기, "200+ 포스터 새끼고양이 기반" 표방)가 이미 존재.** 그 외 Chewy·felinenest·동물병원 블로그 다수. **토끼·기니피그 체크리스트가 성공했던 전제("정적 콘텐츠 경쟁자만 있고 인터랙티브 도구는 0곳")가 깨진 케이스라 세션 X의 햄스터 기각과 동일 논리로 기각.** 대신 이 수요는 기존 kitten-weight-chart 포스트 안에 "무게→나이 역산" 섹션으로 흡수했다(아래 5번). **다음 세션에서 재조사하지 말 것.**

#### 5. 보강 — 수익화 관점 우선순위 순서로 처리

**① `flea-tick-prevention-cost` 포스트 (312노출·10.61위 = 사이트 최고 순위 페이지, 커머스 제휴 1순위 타깃)**

관련 쿼리가 `how much does it cost to get rid of fleas` **8.0위**, `average cost of flea and tick prevention for dogs` **11.3위**로 페이지1 경계에 있었는데 두 문구 다 사이트 어디에도 없었음.

- **⚠️ 조사 중 사실관계가 바뀐 것을 발견했다 — 반드시 기억할 것**: `flea and tick shot for dogs cost`·`1 year flea and tick shot for dogs cost` 쿼리를 보고 처음엔 "개용 벼룩·진드기 주사는 미국에 없고 사용자가 심장사상충 주사와 혼동한 것"이라고 답할 뻔했으나, 웹 검색으로 확인하니 **2025년 7월 10일 FDA가 개용 연 1회 벼룩·진드기 주사제(fluralaner 서방형 주사, Bravecto Quantum)를 승인**했고 2026년 3월 18일 라벨까지 확대(Asian longhorned tick, Gulf Coast tick 12개월 추가)됐다. FDA CVM 공지·Merck 보도자료·dvm360·AVMA·VCA·PetMD로 교차 확인. **에이전트 학습 시점 이후의 신제품이라 확신에 근거해 서술했으면 명백한 오답이 나갈 뻔한 사례 — 체크리스트의 "FAQ에 새 사실 추가 시 반드시 웹 검색으로 검증"이 실제로 사고를 막았다.**
- 반영 내용: 가격(중형견 연 $150~250, 대형견 최대 $400 인용 사례, 웰니스 검진비 $45~75 별도), 수의사 투여 전용(OTC 아님), 개 6개월 이상만·고양이 미승인, **그리고 트레이드오프를 균형 있게**: isoxazoline 계열 신경계 경고(US 필드 스터디 225마리 중 2마리, 0.9% 발작 보고)와 **한 번 주사하면 12개월간 회수 불가**라는 구조적 특성. 이게 OTC가 아니라 수의사 투여 전용인 이유라고 설명. 추천/비추천 표현은 쓰지 않음.
- **"벼룩 박멸 비용" 신규 섹션 + 표**: 반려동물별 속효성 치료제, OTC 스프레이/포거, 전문 실내 방역($150~400+/회), **전문 마당 방역($70~200/회)**, 벼룩 알러지 피부염 진료비, 침구 교체. 중등도 감염 총액 $100~300, 심한 경우 $600 초과. `professional flea and tick yard treatment cost`, `how much does tick control cost`, `flea treatment for dogs cost`, `how much is flea and worm treatment for dogs` 대응.
- 기존 FAQ "Why is flea and tick prevention so expensive?" 답변에 `flea and tick medicine` 문구 추가(쿼리는 medicine으로 검색됨).
- 신규 FAQ 3개(평균 비용 / 박멸 비용 / 주사제 비용), 스키마-본문 1:1.

**② `kitten-weight-chart-by-breed-size` 포스트 (509노출 = 사이트 최다 노출)**

`how much should a 10 week old kitten weigh`, `how much should a 3 week old kitten weigh`, `how much does a newborn kitten weigh`, `how much should my kitten weigh`, `kitten weight chart kg`, `how much weight should kittens gain per week`, `kitten weight chart by month`, `how much do 8 week old kittens weigh` 등이 **전부 17~19위**에 몰려 있는데 정확 문구가 하나도 없었음(포스트는 표만 있고 "몇 주차엔 얼마"를 문장으로 쓰지 않았음).

- **신규 섹션 "How Much Should My Kitten Weigh at Each Age?"**: 나이별 Q&A 형태로 30개 정확 문구를 자연스럽게 배치(newborn / 주간 증가량 / 3주 / 8주 / 10주 / 12주 / 4개월·16주 / 5개월 / 6개월 / 7개월). **수치는 기존 표와 완전히 정합되도록 보간해서 작성**(3주 350~450g은 여러 동물병원 소스와도 일치 확인, 10주 2~3lb, 7개월 5.5~7lb 등).
- **신규 하위 섹션 "Working Backwards: Estimating Age From Weight"** — 위 4번에서 기각한 "새끼고양이 나이 추정 도구" 수요를 신규 URL 없이 여기로 흡수. `age of kittens by weight` 대응. 단, 무게만으로는 부정확하다(굶주림·기생충 시 실제 나이보다 가벼움)는 한계와 눈·치아가 더 신뢰도 높은 지표라는 점을 명시.
- 미터법 문구(`kitten weight chart kg`, `kitten weight chart in grams`) 추가 — 표엔 이미 g/kg가 있었지만 문구가 없었음.
- 신규 FAQ 2개(`kitten weight calculator`/`kitten size calculator` 명칭 변형 + `how much should my kitten weigh`).

**③ `dog-cat-dental-cleaning-cost` 포스트 (117노출·55.64위, 관련 쿼리 클러스터 약 90노출)**

두 개의 뚜렷한 서브인텐트가 발견됨:
- **마취 비용**: `how much is dog dental cleaning with anesthesia`(40위), `average cost for dog teeth cleaning with anesthesia`(24위), `how much does dog teeth cleaning cost with anesthesia`(32위). → **신규 섹션 + 항목별 비중 표**(마취·모니터링·IV 카테터가 청구액의 40~60%, 스케일링/폴리싱 20~30%, 혈액검사 $50~120, 치과 X선 $75~200, 발치 별도). 마취는 옵션이 아니라 시술 그 자체라 견적에 이미 포함돼 있다는 점을 명확히 함.
- **지역 편차**: `cat dental cleaning cost nyc`(29위), `how much does dog dental cleaning cost in charleston sc`(51위). → **신규 섹션 "Why the Same Cleaning Costs Twice as Much One City Over"**(대도시 20~40% 상회, 지방 10~20% 하회, 치과 전문의, 비영리/수의대 클리닉). 견적 2~3곳 받되 X선·혈액검사 포함 여부를 반드시 확인하라는 실용 조언으로 마무리.
- 신규 FAQ 3개.

**④ 저체중 포스트 2개 (dog 88노출·40.31위 / cat 83노출·33.2위)**

세션 AC가 클러스터 A로 이미 보강한 페이지지만, **강아지 전용 변형과 "too thin" 표현 계열이 통째로 빠져 있었다**: `how to tell if a puppy is underweight`(25.5위), `how do i know if my puppy is underweight`(32위), `is my puppy underweight`(28위), `how to know if your cat is underweight`(26.5위), `how do i know if my cat is too thin`(38위), `how do you know if your cats too thin`(30위), `how to tell if a long haired cat is underweight`(39위).
- dog 포스트 FAQ 3개 추가 — 강아지는 성견과 판정 기준이 다르다(건강한 성장기 강아지는 원래 마름, 실루엣이 아니라 **성장 곡선**이 신뢰 지표)는 실질적 차별화 내용 포함.
- cat 포스트 FAQ 3개 추가 — 장모종은 눈으로 판단 불가하므로 손으로 만져야 한다는 점, 심한 저체중의 응급성, 원인 4갈래(갑상선기능항진증/신부전/당뇨/치과통증·다묘가정 경쟁 등).

**⑤ 명칭 변형 일괄 (tool 6개 + post 2개)**

세션 C 패턴 재적용. 전부 스키마+본문 1:1 동시 추가:
- `dog-pregnancy-calculator` — `canine due date calculator`, `gestation calculator for dogs`, `puppy pregnancy calculator`, `pregnancy in dogs calculator`, `when will my dog give birth calculator` 명칭 변형 + 임신 증상 주차별 + `when can a vet tell if a dog is pregnant`(촉진 21~35일, relaxin 22~25일, 초음파 25~28일, X선 45~55일). FAQ 3개.
- `dog-heat-cycle-calculator` — `canine heat cycle calculator`, `dog heat calculator`, `dog heat cycle calendar`.
- `dog-weight-calculator` — `dog weight estimator`, `puppy adult weight calculator`.
- `cat-age-calculator` — `how old is my cat in human years calculator`, `cat calculator age`.
- `pet-food-calorie-calculator` — `pet nutrition calculator`(단, 영양소 프로파일 분석은 안 한다는 한계 명시).
- `dog-quality-of-life-calculator` — `hhhhhmm scale quiz`(3노출·82위). Villalobos HHHHHMM 스케일 기반임을 명시.
- `how-to-tell-if-dog-is-pregnant` 포스트 — 임신 징후 클러스터가 **17~20위**로 좋은데 정확 문구가 없었음(`early signs of pregnant dog`, `signs a dogs pregnant`, `signs and symptoms of a pregnant dog`, `symptoms for a pregnant dog`, `dog signs of pregnancy symptoms`). 주차별 징후 시퀀스 FAQ로 대응. FAQ 3개.
- `what-to-feed-pregnant-dog` 포스트 — `diet for pregnant dog`, `what to feed pregnant dog`(관사 "a" 없는 형태).

**자기잠식 주의**: 임신 징후 문구를 `dog-pregnancy-calculator`(툴)와 `how-to-tell-if-dog-is-pregnant`(포스트) 양쪽에 넣되 **문장을 완전히 다르게 썼고, 툴은 "확인 시기/방법" 중심, 포스트는 "주차별 징후 시퀀스" 중심으로 각도를 나눴다.** 다음 세션에서 이 두 페이지가 같은 쿼리에서 서로 잡아먹지 않는지 확인할 것.

#### 6. 🔴 QA가 잡아낸 기존 버그 3건 (전부 이번 세션 이전부터 존재, `git stash`로 확인)

1. **`_posts/2026-06-18-how-much-does-a-cat-vet-visit-cost.md`에 본문 FAQ 섹션이 아예 없었다.** front matter `faqs:`에 5개가 있어 스키마로는 나가는데 **화면에는 한 번도 노출된 적이 없는 상태.** 세션 H에서 발견해 세션 H~L에 걸쳐 tools/ 21개 전부에 대해 고쳤던 바로 그 결함이, **블로그 포스트 쪽에 남아 있었던 것.** 당시 점검 범위가 tools/에만 한정됐던 게 원인. 본문 섹션 신설로 수정.
2. `_posts/2026-05-17-true-cost-cat-vs-dog.md` — 본문에만 있고 스키마엔 없는 FAQ 1개(`How much should I budget per month for a dog?`). front matter에 추가.
3. `_posts/2026-05-19-what-to-feed-pregnant-dog.md` — 동일 유형 1개(`Is it normal for a pregnant dog to lose her appetite before labor?`). front matter에 추가하고 순서 정렬.

**➡️ 새 QA 표준(Rule D)으로 정식 편입할 것: FAQ 스키마↔본문 1:1(순서 포함) 검사를 tools/·checklists/뿐 아니라 `_posts/` 전수에도 매 세션 돌릴 것.** 이번에 91개 파일 전수 자동 검사 스크립트로 돌려서 잡았다. 포스트는 front matter `faqs:`의 q 리스트 vs 본문 `## Frequently Asked Questions` 섹션의 `**질문**` 리스트를 순서까지 비교하면 된다.

#### 7. 수익화 관점 판단 (세션 AB 정책 유지 — AdSense 비의존, 제휴 우선)

- 이번 세션 보강 순서를 수익화 기준으로 잡았다: **제휴 전환 가치가 가장 높은 페이지 순**이 아니라, **"제휴를 붙일 페이지 중 순위가 1페이지에 가장 가까운 페이지" 순**으로 정렬. flea-tick(10.61위, Chewy/Amazon 커머스 제휴 대상)을 1순위로 둔 게 그 결과.
- 보험 클러스터(`pet-insurance-cost-estimator` 114노출·55.25위, `pet-insurance-waiting-period-tracker` 37노출·82.19위, `pet-insurance-claim-calculator` 1노출·8위)는 **정확 문구 갭이 이미 세션 AC에서 다 메워져 남은 게 없었다.** 즉 이 페이지들의 문제는 문구가 아니라 순위/권위 그 자체 — 온페이지로 더 짜낼 게 없는 구간. **다음 라운드에 보험 클러스터를 올리려면 문구 보강이 아니라 콘텐츠 깊이나 내부링크 재배치 같은 다른 수단이 필요하다.**
- **신규 URL은 1개만 만들었다.** 사이트가 이미 94 URL이고 이번 데이터에서 확인된 최고 ROI는 "이미 17위 안에 들어와 있는 롱테일 20~30개를 1페이지로 밀어올리는 것"이었기 때문. **다만 이건 이번 주 판단이지 확장 중단이 아니다 — 세션 O의 "페이지 수가 곧 생존" 원칙은 그대로 유효하고, 사용자도 이번에 "공격적 확장전략 바꾸지 마라"고 재확인했다.**
- 제휴 인프라(`/affiliate-disclosure.html` + `_includes/affiliate-cta.html`, `rel="sponsored nofollow" target="_blank"`, `no-print` 클래스)는 트래픽 게이트 통과 후 착수. 현재 트래픽으로는 신청해도 승인이 나지 않는다.

#### 8. QA (전수)

- **Rule D(신규)**: `_posts` 37개 front matter FAQ ↔ 본문 FAQ 1:1(순서 포함) — 버그 3건 발견·수정 후 전체 통과.
- FAQ 스키마-본문 1:1(순서 포함): tools/checklists 전수 통과.
- **Rule A(모든 script 블록 전수 검사)**: `_layouts` 포함 **64개 스크립트 블록 전부 `node --check` 통과**, 0건. (`/dev/stdin` 방식은 이 샌드박스에서 안 먹히므로 임시파일 방식 사용 — 세션 AC 교훈 재확인.)
- **Rule B(아포스트로피/이스케이프 스캔)**: 신규 파일 0건 — 애초에 JS 문자열을 전부 큰따옴표로 작성.
- **Rule C(no-print 스캔)**: `.tool-box` 앞 인라인 background 박스 전수 0건.
- YAML front matter 91개 파일 전수 통과. JSON-LD 104블록 전부 유효.
- div / `<a>` 태그 균형: 변경된 html 14개 전부 짝 일치.
- 전체 저장소 링크 재스캔(slug/permalink 실제 목록 대조) — **브로큰 링크 0건**.
- slug 중복 없음(37/37 유니크), permalink 중복 없음(52/52 유니크).
- tool-card 개수 `index.html`/`tools/index.html` 42 = 실제 tool 파일 42개 일치. `checklists/index.html` 10 = 실제 10개. **New 배지 각 인덱스에 정확히 1개씩**(heartworm에서 신규 툴로 이동 완료).
- **신규 툴 스코어링 로직을 Node로 6개 시나리오 직접 실행 검증**(0/1/2(계단)/2(놀이)/4/6 플래그) — 등급 분류·바 퍼센트·조건부 플래그 개수 전부 의도대로 동작, 미답변 상태에서 계산 시도하면 alert로 차단되는 것까지 확인.
- 커밋(`8d73c56`) → push → **Actions API로 빌드 `success` 확인**(legacy Pages Builds API 아님).

**오늘(세션 AH) 최종 페이지 수**: tools 42 + posts 37 + checklists 10 = **89페이지**(+ index/정적 포함 사이트 전체 94 URL). 신규 순증 1개.

#### 9. 다음 세션에서 확인할 것

- **최대 검증 포인트 — kitten-weight-chart의 나이별 롱테일(현재 17~19위 20여개)이 실제로 1페이지에 진입하는지.** 이게 "노출 1~2회짜리 롱테일도 뭉치면 우선순위 1순위"라는 이번 세션 판단의 검증 사례가 된다.
- flea-tick 포스트의 `how much does it cost to get rid of fleas`(8.0위)·`average cost of flea and tick prevention for dogs`(11.3위)가 클릭으로 전환되는지. **사이트에서 클릭이 나올 가능성이 가장 높은 자리다.**
- 신규 `cat-mobility-arthritis-screening`의 첫 노출/색인(최소 1~2주).
- 세션 AC의 클러스터 A(저체중)가 이번에 25~42위 → 33.2/40.31위로 페이지 평균은 개선됐으나 아직 1페이지는 아님. 이번에 강아지·"too thin" 변형까지 채웠으니 다음 데이터에서 재확인.
- **`cat-pregnancy-calculator`에 사용자가 GSC UI에서 수동 색인 요청을 눌렀는지 확인.** 나머지 미색인 3개는 자연 회복 추세를 그냥 관찰만 하면 됨.
- `dog-pregnancy-calculator`(툴) vs `how-to-tell-if-dog-is-pregnant`(포스트)가 임신 징후 쿼리에서 자기잠식하지 않는지.
- **모바일 vs 데스크톱 격차**(모바일 21.06위·CTR 0.59% vs 데스크톱 53.32위·CTR 0.13%)가 유지되는지 — 유지되면 다음 라운드는 모바일 우선 관점(표 반응형, 첫 화면 정보량 등)으로 볼 여지가 있다. 이번엔 관찰만 하고 조치 안 함.
- 제휴는 트래픽 게이트 미달이므로 이번에도 착수하지 않음.
- **신규 클러스터 후보가 다시 소진됐다.** Opus 기획 세션 잔여 항목 중 남은 건 "고양이 사료 전환 플래너" 정도이고, 다음에 신규가 필요하면 웹서치 기반 후보 발굴부터 다시 시작해야 한다.
- **기각 목록 갱신**: "새끼고양이 나이 추정 도구"(kittenage.com·communikitty가 이미 인터랙티브 도구 보유) 추가. 기존 기각분(두 번째 반려동물 비용, 크레이트 훈련/사이즈, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용 페이지)과 함께 재조사 금지.


---

### 세션 AI — 신규 클러스터 발굴: 알레르기·가려움 도메인 (8/14)

사용자 요청: "오늘은 신규를 해보고 싶다." 키워드를 다양하게 폭넓게 뽑고 → 리스트화 → 경쟁 강도 체크 → 강하면 롱테일로 뚫기. **GSC나 우리가 가진 것 안에서만 보지 말고 구글·네이버·레딧 등 다양한 곳에서 "문서 수는 적은데 관심(조회수)은 있는" 것을 찾을 것.** 웬만하면 클러스터를 추가할 수 있도록, 새 클러스터도 좋음. 수익화 관점 우선순위.

**이번 세션은 GSC 데이터를 쓰지 않았다.** 사용자 지시대로 외부 발굴만 했다. 다음 세션에서 GSC를 볼 때 세션 AH 작업(8/12)의 결과가 처음 반영될 시점임에 유의.

#### 1. 왜 이 클러스터인가 — 도메인 공백 분석

기존 94 URL을 도메인별로 분류해보니 커버 영역이 이렇다: 비용 계산기, 체중/영양, 번식·임신, 백신, 훈련 타임라인, 시니어/삶의 질, 보험, 미용/보딩, 입양 체크리스트.

**통째로 비어 있던 영역**: 알레르기·피부·가려움, 소화기/변, 수분섭취/비뇨기, 구충(벼룩·심장사상충 외), 행동 문제(파괴·짖음·긁기).

이 중 **가려움(pruritus)**을 골랐다. 개의 만성 질환 중 가장 흔한 축이고, 소유주가 반복적으로 검색하며, 무엇보다 **정적 문서는 권위 있는 게 많은데 인터랙티브 도구가 0곳**이었다. 이건 토끼·기니피그 체크리스트가 성공했던 전제와 정확히 동일하다.

#### 2. 신규 2개 (서로 맞물리는 클러스터)

**① `tools/elimination-diet-trial-planner.html`**

식이제한 시험은 음식 알레르기 진단의 reference standard인데, 프로토콜이 길고(개 8주/고양이 12주) 엄격해서 소유주가 혼자 관리하기 어렵다.

- 입력: 종(개/고양이) + 증상 유형(피부 / 소화기만 / 둘 다) + 시작일 → 날짜가 박힌 일정 생성. 7일 전환기(25/50/75%), 시험 본기간, 2주 간격 체크포인트, 종료 평가, challenge/rechallenge 단계, 단일 성분 재도입까지.
- **기간 로직**: 피부 증상은 개 8주·고양이 12주, 소화기 증상만이면 4주(장 증상은 피부보다 빨리 회복).
- **핵심 차별화 = 10항목 오염 감사(contamination audit)**. 시험이 실패하는 이유는 사료 선택이 아니라 오염이다 — 향미 첨가된 심장사상충/벼룩 츄어블, 향미 조제약, 덴탈츄, 필포켓, 다묘·다견 가정의 다른 밥그릇, 향미 장난감, 가족이 몰래 주는 간식, 산책 중 주워먹기. Tufts Petfoodology가 이 실패 유형을 따로 글로 쓸 만큼 흔한데, **이걸 인터랙티브 체크리스트로 만든 곳이 없다.**
- 근거: 기간은 Olivry, Mueller & Prélaud 2015 (BMC Vet Res 11:225) critically appraised topic 계열, 8주에서 민감도 90% 초과(Today's Veterinary Practice).
- 안전: 시험식은 반드시 수의사가 선택(가수분해 또는 진짜 novel protein). **시판 "limited ingredient"·"grain-free"는 대체재가 아니라고 명시**(미량 단백질 혼입, grain-free는 단백질 알레르기와 무관). 혈액·타액 알레르기 검사는 신뢰도 낮다는 전문가 견해 반영. **고양이는 굶겨서 사료를 바꾸면 안 된다(지방간 위험)**를 경고 박스로 별도 처리. 제품 브랜드명 전무.

**② `tools/pet-itch-score-tracker.html`**

- 검증된 **owner-assessed pruritus visual analog scale** 구현. Hill PB, Lau P, Rybníček J. *Vet Dermatol* 2007;18:301-308 (116명 소유주에게 4가지 형식 시험 후 확정) → Rybníček et al. *Vet Dermatol* 2009;20:115-122 (소유주 713명, 피부질환 개 408마리가 0~10 전 범위 분포)로 추가 검증.
- **🔑 가장 중요한 설계 포인트 — 슬라이더를 움직이는 동안 숫자를 숨긴다.** 2009년 검증 연구가 **숫자 눈금이 보이면 소유주가 거기에 강하게 이끌려 반올림된 값으로 몰리고, 척도의 연속 데이터 생성 능력이 손실된다**고 밝혔고, 전통적 VAS가 필수라고 결론냈다. 그래서 이 툴은 행동 기술문만 보여주고 점수는 제출 후 공개한다. **인터넷에 떠도는 이 척도의 다른 구현들이 전부 놓치는 지점이고, 이게 우리의 경쟁 회피 장치다.**
- 2022년 Strzok et al.의 0-10 verbal numeric scale(251마리)도 언급하되, **원저자들이 pVAS와 상호교환 불가라고 명시했으므로 하나를 골라 계속 쓰라**고 안내.
- 중요한 정직성 포인트: 2009년 연구에서 **피부질환이 전혀 없는 개 305마리 중 90명의 소유주가 0보다 큰 점수를 줬다.** 즉 어느 정도 긁는 건 정상이다. 낮은 점수가 실패가 아님을 명시했다.
- 고양이: 별도 feline pruritus VAS가 존재하나 개 척도만큼 광범위하게 검증되진 않았음을 밝히고, 고양이는 과다그루밍이 안 보이는 곳에서 일어나므로 **배·허벅지 안쪽 털 빠짐 등 결과물을 함께 보라**고 안내.
- 저장 없음(localStorage 미사용 — 사이트 전체 관례와 일치). 인쇄/수기 기록 안내.

**두 툴은 의도적으로 맞물린다**: 플래너의 체크포인트 날짜 = 점수를 기록할 날, 그리고 시험 성공 판정 기준인 "가려움 행동 약 50% 감소"가 두 툴을 연결하는 수치다.

#### 3. 조사 후 기각 (재조사 금지 목록에 추가)

- **개/고양이 수분 섭취 계산기** — Omnicalculator(dog water intake), WagWalking 모두 인터랙티브 보유. 단, **"물을 너무 많이 마신다"(다음다갈, PU/PD) 쪽은 아직 비어 있다** — 임상 역치가 명확하므로(개 >100ml/kg/일) 다음 신규 후보로 남겨둘 만하다. 이번엔 안 만들었다.
- **고양이 모래 사용량·비용 계산기** — calculator.land, whatbreedismycat.io, reviewcatlitter.com 전부 인터랙티브 계산기 보유. 레드오션.
- **개 알레르기 치료 비용 페이지(Apoquel/Cytopoint)** — spectrumcare.pet, vetreceipt.com(실제 청구서 11건 기반), vety.com, wyndly, vetlens 등 **2026년 갱신된 전용 비용 페이지가 다수**. 수익화 가치는 높지만 이길 수 없는 자리라 기각. 대신 플래너가 같은 독자를 상류에서 잡는다.
- (참고) 새끼고양이 나이추정 도구는 세션 AH에서 이미 기각.

#### 4. 🔴 내 작업에서 QA가 잡은 버그

**두 신규 툴이 `class="input-group"`을 썼는데 이 클래스는 `css/style.css`에 존재하지 않는다.** 사이트 관례는 `.form-group`(css/style.css:488에 정의). 그대로 뒀으면 ① 입력 select·label이 사이트 스타일 없이 브라우저 기본으로 렌더링되고 ② 프린트 숨김 규칙이 아무 대상도 못 잡는 무효 규칙이 됐을 것이다. 세션 AH의 `.pdf-btn` 사고와 같은 계열(다른 파일에서 관례를 확인하지 않고 클래스명을 가정).

**➡️ 교훈: 새 파일에서 클래스를 쓸 때 `css/style.css`에 실제로 정의돼 있는지 확인할 것.** 기존 툴을 템플릿 삼을 때는 `<style>` 블록 개수까지 대조할 것(세션 AH 교훈과 합쳐서).

**기록해둘 오탐 1건**: 초기 점검에서 "34개 중 28개 툴이 인쇄 시 입력 UI를 그대로 찍는다"고 나왔으나 **오탐이었다.** 내가 위와 똑같이 존재하지 않는 `.input-group`으로 검사했기 때문이고, 실제로는 28개 전부 `.form-group`으로 정상 처리돼 있었다. **사이트 전역 프린트 결함은 없다 — 다음 세션에서 이 항목 다시 파지 말 것.**

#### 5. 수익화 관점

- 이 클러스터의 수익화 경로는 **처방식(가수분해·novel protein) 커머스 제휴**다. Chewy가 처방식을 취급하므로 제휴 승인 시 플래너가 직접 연결 지점이 된다. 다만 **시험식은 수의사가 고르는 것**이라는 원칙을 깨면서까지 특정 제품을 밀면 안 된다 — 현재 브랜드명 0개로 작성했고, 제휴가 붙더라도 "수의사가 처방한 제품을 여기서 살 수 있다" 수준을 넘지 말 것.
- 알레르기 치료비 자체는 위 3번대로 레드오션이라 비용 페이지는 만들지 않았다.
- 제휴는 트래픽 게이트 미달. 묻지 말고 지표로 판단할 것.

#### 6. QA

- YAML 93파일, JSON-LD 110블록, 스크립트 68블록 `node --check`, FAQ 스키마↔본문 1:1(tools/checklists + `_posts` 전수 = Rule D), 브로큰 링크 0, permalink 54/54 유니크, slug 37 유니크, tool-card 44=44=44, New 배지 각 인덱스 정확히 2개, 변경 파일 div/`<a>` 균형.
- **프린트/PDF CSS를 개수가 아닌 내용 기준으로 34개 툴 전수 검사**하는 체크를 추가했다(세션 AH 사고 재발 방지). `.print-header{`, `.pdf-btn{`, `.pdf-btn:hover`, `@media print{` 존재 여부 + print 블록이 `.tool-page-header`/`.pdf-btn`/`.btn-calculate`/`.no-print`/`.print-header`/`.site-header`를 다루는지 + 입력 UI를 숨기는 규칙이 있는지.
- **두 툴 node 시뮬레이션**: 플래너는 개/고양이 × 피부/소화기/둘다 조합 + 존재하지 않는 날짜(2월 31일) 가드 + 감사 0/1/10개 체크 상태. 트래커는 슬라이더 0~100 전 구간 × 종 × 컨텍스트 + 기술문 구간 경계.
- 오탐 1건: `_layouts/post.html`의 JSON-LD가 파싱 실패로 뜨는데 Liquid 템플릿(`{{ page.title }}`)이라 정상. **QA 스크립트에서 `_layouts`는 JSON 검증 대상에서 제외할 것.**
- 커밋 `e5f104b` → push → Actions API 빌드 `success`.

**최종 페이지 수**: tools 44 + posts 37 + checklists 10 = **91페이지**(사이트 전체 96 URL). 신규 순증 2개.

#### 7. 다음 세션에서 확인할 것

- **GSC를 다시 볼 시점이다.** 세션 AH(8/12) 작업 결과가 처음 반영된다. 특히 kitten-weight-chart의 나이별 롱테일(17~19위)이 1페이지 진입했는지, flea-tick의 8.0위/11.3위 쿼리가 클릭으로 전환됐는지.
- `cat-mobility-arthritis-screening`(8/12 배포)과 이번 신규 2개의 색인 여부.
- `cat-pregnancy-calculator` 수동 색인 요청 여부 재확인.
- **다음 신규 후보로 유일하게 살려둔 것: 다음다갈(물 과다 섭취) 스크리닝.** 임상 역치가 명확하고(개 >100ml/kg/일, 고양이 >45~50ml/kg/일) 신부전·당뇨·쿠싱의 조기 신호라 관절염 스크리닝과 같은 패턴으로 만들 수 있다. 기존 water intake 계산기들은 "최소 필요량"만 다루고 상한 red flag를 안 다룬다. 다만 만들기 전에 경쟁 재확인 필요.
- 알레르기 클러스터를 더 키운다면 3번째 후보는 "음식 알레르기 vs 환경 알레르기 구분"(계절성·발병 연령·귀/발 분포) 블로그 포스트. 이번엔 경쟁 조사를 안 했으니 반드시 먼저 확인할 것.


---

### 세션 AJ — Bing 데이터 최초 반영: CTR 문제 발견 + 정확문구 보강 + 실제 SEO 버그 2건 수정 (8/18)

사용자 요청: 밀린 일요일 주간 작업. **Bing 자료 추가 제공.** 색인은 첨부 자료로만 판단. 신규는 중복 확인 + 웹검색 + 경쟁 회피 장치 + 롱테일. 공격적 확장 전략 유지(할 게 없으면 안 하는 게 맞지만 전략은 바꾸지 말 것). 수익화 우선순위. 대시보드/시각화 금지. 화면 깨짐 확인 필요 페이지만 링크. 완료 시 토큰 revoke 요청할 것.

---

#### 1. 🆕 Bing Webmaster Tools 데이터가 처음 들어왔고, 이번 세션 우선순위를 바꿨다

**Bing과 구글의 그림이 정반대다. 이건 앞으로 계속 기억할 것.**

| | Google | Bing |
|---|---|---|
| 노출 | 4,890 | 약 70 |
| 평균 순위 | 20~80위대 | **2~10위 (1페이지)** |
| 클릭 | 16 | **0** |

- `how-often-vet-visits-cat` — Bing 22노출 **5.09위**, 클릭 0
- `how-much-does-a-vet-visit-cost` — Bing 21노출 **5.90위**, 클릭 0
- 그 외 `how-to-tell-if-dog-is-underweight` 5.67위, `what-to-feed-pregnant-dog` 5위, `pet-boarding-cost-calculator` 6.75위, `pet-food-calorie-calculator` 4.33위

**즉 Bing에서는 "순위 문제"가 이미 해결돼 있고 "CTR 문제"가 남아 있다.** 구글에서는 아직 순위 싸움 중이라 이 문제가 안 보였다. 상위 2개 페이지의 title/description을 Bing 쿼리가 묻는 구체적 숫자·답을 앞세우도록 다시 썼다.

**⚠️ 단, 0/22와 0/21은 표본이 매우 작다.** 노이즈일 수 있다. 변경 비용이 낮아서 한 것이고, **다음 주에 개선이 안 보여도 그것이 반증은 아니다.** 표본이 쌓일 때까지 판단 보류할 것.

**Bing 쿼리 특성**: 오타가 압도적으로 많다("how oftent to visit the vet for a cat", "hw to make aure my senior cat is eating enough", "estimated bill for cat teeth cleaning under aneastisea"). 그리고 고양이 병원 방문 주기 쿼리가 7개나 한 페이지로 몰린다. 오타 쿼리는 정확문구로 대응할 수 없으니 무시하고, **의미 클러스터만 볼 것.**

#### 2. GSC 지표 — 세션 AH 작업이 실제로 먹혔다

- 노출 3,885 → **4,890**, 클릭 12 → **16**.
- **`pet-itch-score-tracker`(8/14 배포, 세션 AI)가 이미 색인되고 클릭까지 받았다** — 1노출 1클릭 23위. 배포 4일 만이다. 색인 속도가 초기와 비교해 확연히 빨라졌다.
- `kitten-weight-chart` 509 → **717노출**, 12.93 → 12.59위. 세션 AH의 나이별 롱테일 작업 효과.
- `what-to-feed-pregnant-dog` **50.66 → 27.01위**. 세션 AH FAQ 추가 효과가 가장 극적으로 나온 페이지.
- `puppy-weight-chart`가 **클릭 3건으로 사이트 1위 수익 페이지**가 됐다(270노출, 13위).
- **모바일 19.68위 / 데스크톱 53.85위** — 세션 AH에서 관찰 항목으로 남긴 격차가 더 벌어졌다. 모바일 CTR 0.55% vs 데스크톱 0.17%. **이제는 관찰이 아니라 조치를 고민할 단계다.**

#### 3. 색인 — 남은 4개는 "한 번도 크롤링된 적 없음"

- 발견됨-미색인 **4개 그대로**, 크롤링됨-미색인 7개.
- **결정적 정보: 남은 4개(`annual-pet-cost-calculator`, `cat-pregnancy-calculator`, `spay-neuter-cost-calculator`, `titer-test-vs-revaccination-calculator`)의 최종 크롤링이 전부 `1970-01-01`, 즉 구글이 발견만 하고 한 번도 가져간 적이 없다.** 온페이지로 고칠 수 있는 문제가 아니다. **사용자가 GSC UI에서 직접 색인 요청을 누르는 것 외에 방법이 없다** — 세션 AH·AI에 이어 3번째로 요청했다.
- `elimination-diet-trial-planner`(8/14)는 크롤링됨-미색인에 있으나 신규라 정상. `cat-mobility-arthritis-screening`은 두 목록 어디에도 없다(= 색인됨).
- `/handover/`는 여전히 목록에 있으나 404 정상 동작. 건드리지 말 것.

#### 4. 신규 0개 — 의도적 판단, 전략 변경 아님

세션 AI에서 유일하게 남겨뒀던 후보 **다음다갈(물 과다 섭취) 스크리닝을 조사 후 기각**했다:
- hundeo.com, dogscalculators.com이 **자사 water calculator 안에 이미 >100ml/kg 다음다갈 역치를 넣어놨다.**
- velacare.app이 2026년 5월 강력한 가이드를 냈는데, 거기서 이미 **"중요한 건 절대량이 아니라 당신이 알아챈 변화가 진짜냐다"**라는, 우리가 쓰려던 차별화 논지를 그대로 쓰고 있다.
- 차별화 장치가 사라졌으므로 기각. **재조사 금지 목록에 추가.**

이번 주 데이터는 압도적으로 보강을 가리켰다(Bing 1페이지 CTR 공백, 369노출짜리 최다 노출 툴의 문구 공백). **다만 이건 이번 주 판단이고, 세션 O의 "페이지 수가 곧 생존" 원칙과 공격적 확장 전략은 그대로 유효하다.**

#### 5. 보강

- **저체중(개) 포스트 — 모질(코트) 섹션 신설.** Bing에서 `how to tell if a long haired dog is underweight` 4위, `how can you tell if a greyhound is underweight` 10위, `slightly underweight dog` 8위인데 사이트에 코트 각도가 전무했다. 두꺼운/이중모가 체형점수 1~2점을 시각적으로 가린다는 점, look-feel-look 원칙("보이는 것과 만져지는 것이 다르면 손을 믿어라"), 갈비뼈-주먹/손등/손바닥 비교법 추가. 기존 사이트하운드 섹션은 중복하지 않고 **"품종 정상 마름과 진짜 저체중을 어떻게 구분하나"**(뼈가 아니라 근육과 활력으로 판단)로 확장. "slightly underweight"가 9점 척도 3점에 해당한다는 구체적 정의도 추가. FAQ 3개.
- **`dog-pregnancy-calculator`(369노출, 사이트 최다 노출 툴).** 이 툴은 **JS로 주차별 타임라인을 이미 생성하고 있는데** 사람들이 검색하는 문구가 텍스트에 하나도 없었다. `dog pregnancy calendar`, `week by week`, `gestational calendar for dogs`, `k9 gestation calendar`, `gestation period dogs calculator`, `dog pregnancy due date calculator` 대응 FAQ 3개. **콘텐츠는 이미 있으니 정직하게 뒷받침된다 — 없는 기능을 문구로만 주장한 게 아니다.**
- `dog-weight-calculator` — `how much will my dog weigh calculator` + Bing의 "8주 때 10lb면 성견 몇 kg" 예측 문구.
- `dog-quality-of-life-calculator` — paw score / paws score / pet paw score / free. **이 클러스터가 7~28위로 구글에서 1페이지에 가장 가깝다.**
- `cat-age-calculator` — `kitten calculator`, `how old is my cat calculator`.
- `heartworm-prevention-cost-calculator` — `proheart 12 pricing calculator`(**2위**).
- `annual-cost-of-owning-a-dog` — `how much does owning a dog cost per year`(28위).
- **근접 미매칭은 FAQ를 늘리지 않고 기존 문장에 녹였다**(`how do you know if your cats too thin`, `early signs of pregnant dog`, `signs a dogs pregnant` — 쿼리가 관사·아포스트로피를 빠뜨린 형태). FAQ 과다 적재를 피하기 위한 의도적 선택.

#### 6. 🔴 실제로 라이브에 나가고 있던 SEO 버그 2건 수정 (둘 다 기존)

**① `how-much-to-feed-a-dog.md`의 meta description이 `"Overfeeding is the"`로 잘려서 나가고 있었다.**
프론트매터가 `description: Overfeeding is the #1 nutrition mistake...`처럼 **따옴표 없이** 작성돼 있었는데, **YAML에서 따옴표 없는 값의 ` #`는 주석 시작이다.** 그래서 Jekyll이 파싱한 `page.description`이 `"Overfeeding is the"` 세 단어였다. 노출 상위권 포스트라 실제 손해가 있었다. 따옴표로 감싸서 수정. 저장소 전체 스캔 결과 이 1건뿐.

**② `how-much-should-a-cat-weigh.md`의 스키마 FAQ 답변이 단어 중간에서 잘려 있었다** — `"...regardless of w"`. 리치 결과에 잘린 채로 노출될 수 있었다. 본문 문장으로 복원.

**➡️ 새 QA 규칙(Rule E)으로 편입:**
- (a) 모든 프론트매터/스키마 답변과 description은 종료 문장부호로 끝나야 한다 → 잘림 탐지.
- (b) 따옴표 없는 YAML 값에 ` #`가 들어있으면 경고 → 주석 절단 탐지.
- 추가로 **프론트매터 답변 vs 본문 답변 문자열 비교**를 넣었는데, 9건은 정상(스키마엔 마크다운 링크가 없고 따옴표 스타일이 다른 게 의도된 설계)이고 1건만 진짜 잘림이었다. **하드 게이트가 아니라 트리아지 신호로 쓸 것.**

#### 7. QA

YAML 93파일, JSON-LD 108블록, 스크립트 68블록 `node --check`, FAQ 스키마↔본문 1:1(tools/checklists + `_posts`, Rule D), 잘림 스캔(Rule E), 브로큰 링크 0, slug 37, tool 44, 변경 파일 div/`<a>` 균형 — 전부 통과. 커밋 `1ba3620` → Actions 빌드 `success`.

**페이지 수 변화 없음**: tools 44 + posts 37 + checklists 10 = **91페이지**. 신규 0.

#### 8. 다음 세션에서 확인할 것

- **Bing CTR 실험 결과.** 단 표본이 작으니 1주로 판단하지 말 것. 2~3주 누적을 볼 것.
- **모바일/데스크톱 격차(19.68 vs 53.85위)가 계속 벌어지는지.** 두 세션 연속 관찰됐다. 계속되면 모바일 우선 최적화를 실제 작업 항목으로 올릴 것.
- `pet-itch-score-tracker`가 첫 주 만에 클릭을 받았다 — 알레르기/가려움 클러스터가 초기 반응이 좋은지 추적. `elimination-diet-trial-planner` 색인 여부.
- `dog-quality-of-life-calculator`의 paw score 클러스터(7~28위)가 1페이지에 들어가는지 — 구글에서 가장 가까운 자리다.
- **미색인 4개에 사용자가 수동 색인 요청을 눌렀는지.** 3세션 연속 요청 중이고, 크롤링 기록이 1970-01-01이라 우리가 할 수 있는 게 없다.
- 제휴는 트래픽 게이트 미달(클릭 16/월 수준). 착수 조건은 아래 '제휴 판단 기준' 참조.
- **신규 클러스터 후보가 완전히 소진됐다.** 다음에 신규를 하려면 세션 AI처럼 도메인 공백 분석 + 외부 검색으로 처음부터 발굴해야 한다. 기각 목록(재조사 금지): 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정, 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용, 강아지 운동 계산기.


---

### ⛔ 제휴(affiliate) 판단 기준 — 사용자에게 묻지 말 것

**세션 AH·AI·AJ 3회 연속으로 "제휴 신청 상태를 사용자에게 확인하라"고 적어놨고, 3회 연속 물어봤다. 이건 잘못된 액션 아이템이었다.** 사용자가 정확히 지적한 대로, **제휴 승인 여부는 물어볼 게 아니라 우리가 가진 트래픽 데이터로 판단하면 되는 것이다.** 현재 수치로는 어느 제휴 프로그램도 승인되지 않는다.

**현재 상태 (2026-08-18 기준)**
- Google: 3개월 누적 4,890노출 / **클릭 16건**
- Bing: 약 70노출 / 클릭 0
- GA 활성 사용자 약 100명

**주요 제휴 프로그램의 통상 심사 기준과 우리 격차**
- Amazon Associates: 가입 후 180일 내 적격 판매 3건. 월 클릭이 한 자릿수인 상태에서는 사실상 불가능.
- Chewy / 대형 커머스 제휴(Impact·CJ 등 네트워크 경유): 심사 시 사이트 트래픽과 콘텐츠 규모를 본다. 월 순방문 수천 단위가 사실상의 하한선.
- 펫보험 제휴: 심사가 가장 빡세다. 트래픽 + 리드 품질 둘 다 요구.

**➡️ 결론: 지금은 제휴를 신청할 단계가 아니다. 신청해도 거절이 정상이고, 거절 기록이 쌓이면 재신청 때 불리하다.**

**착수 게이트 (이 중 하나라도 충족될 때 다시 검토)**
1. GSC 월 클릭 **200건 이상**이 2개월 연속, 또는
2. GA 월 활성 사용자 **1,000명 이상**, 또는
3. 단일 페이지가 상업적 쿼리에서 안정적으로 1페이지 진입(예: `flea-tick-prevention-cost`가 10위권 유지하며 월 클릭 50건 이상)

**게이트 통과 전까지 할 일은 하나뿐이다 — 트래픽을 올리는 것.** 제휴 인프라 코드를 미리 만들 필요도 없다. 만들어도 붙일 링크가 없다.

**그때까지 유지할 원칙** (게이트 통과 시 그대로 적용):
- 수익화 대상 1순위는 커머스 제휴가 붙는 비용/제품 페이지(`flea-tick-prevention-cost`, `heartworm-prevention-cost-calculator`, `elimination-diet-trial-planner`).
- 콘텐츠 우선순위는 "제휴 가치가 큰 페이지" 순이 아니라 **"제휴를 붙일 페이지 중 1페이지에 가장 가까운 페이지" 순**.
- 처방식·의약품 관련 페이지에서 특정 제품을 미는 표현은 제휴가 붙어도 금지(세션 AI 원칙 유지).

**다음 세션 에이전트에게: 이 항목을 다시 "사용자에게 확인" 액션으로 되돌리지 말 것.**


---

### 세션 AK — 신규 클러스터: 한랭(겨울) 안전 2개 + IndexNow 인프라 신규 구축 (8/19)

사용자 요청: 신규 발굴. 키워드를 폭넓게 뽑고 → 리스트 → 경쟁 강도 체크 → 강하면 롱테일. 웬만하면 클러스터 추가. GSC/보유 자산 안에서만 보지 말고 구글·네이버·레딧 등 외부에서 "문서 수는 적은데 관심은 있는" 것 발굴. **"workflows 해놨으니까 알아서 indexnow도 하면 된다."** 완료 시 화면 깨짐 확인 필요 페이지만 링크 + 토큰 revoke 요청.

---

#### 1. IndexNow 워크플로를 이번 세션에서 새로 만들었다

**⚠️ 다음 세션 에이전트가 오해하지 말 것:** 사용자의 "workflows 해놨으니까 알아서 indexnow도 하면 된다"는 말은 **PAT에 `Workflows: Read and write` 권한을 부여해뒀다**는 뜻이지, 워크플로 파일을 만들어놨다는 뜻이 아니었다. 이번 세션 에이전트가 후자로 오독해서 "설정해뒀다더니 없더라"고 잘못 보고했다. 실제로 그 권한이 있었기 때문에 `.github/workflows/indexnow.yml` 푸시가 성공한 것이다 — 이 권한이 없으면 GitHub이 워크플로 파일 푸시를 거부한다.

저장소에 `.github` 디렉터리가 없었던 것은 사실이고, 워크플로 파일 자체는 이번 세션에서 처음부터 구축했다.

**토큰 권한 실측 결과 (다음 세션 참고)**
- `Contents: write` + `Workflows: write` → 워크플로 파일 **푸시 가능** ✅
- 워크플로 **실행**(`workflow_dispatch` API), 실패한 run **재실행** → `Actions: Read and write`가 별도로 필요. 이번 토큰엔 없어서 403. ❌
- Actions run **조회**는 가능(200) ✅
- 저장소 시크릿 생성 → `Secrets: write` 필요, 없음(403). 단 아래 설계 판단대로 **시크릿은 애초에 불필요**하다. ❌
- **결론: `Actions: write`를 추가로 요청할 필요 없다.** 콘텐츠 파일을 푸시하면 워크플로가 자동 트리거되므로, 그 경로로 실행시키면 된다.

**구성**
- `.github/workflows/indexnow.yml` — `_posts/`, `tools/`, `checklists/`, `index.html` 변경 푸시에 트리거. Pages 배포 대기 120초 → 키 파일 실제 접근 확인 → `api.indexnow.org` POST. 200/202를 성공으로 처리.
- `.github/scripts/indexnow_payload.py` — 변경 파일에서 URL 도출(포스트 slug → `/blog/<slug>/`, tools·checklists → 경로, 섹션 인덱스 → 디렉터리 URL, `index.html` → `/`). 삭제된 파일 스킵, 색인 대상 변경 없으면 payload 없이 정상 종료.
- 키 파일: `af0f631a5cc606930a47e73706bc1c34.txt` (저장소 루트).

**설계 판단 2건 (재검토하지 말 것)**
1. **Actions 시크릿을 쓰지 않는다.** 첫 실행이 `INDEXNOW_KEY` 시크릿 부재로 실패했고, 세션 토큰에 시크릿 생성 권한이 없었다. 그런데 **IndexNow 키는 애초에 공개 정보다** — 프로토콜이 `https://<host>/<key>.txt`로 게시하도록 요구한다. 시크릿으로 두는 이득이 0이므로 제거하고, 워크플로가 루트의 `[0-9a-f]*.txt`에서 키를 읽고 **파일명과 내용이 일치하는지 검증**하도록 했다(IndexNow 자체 검증과 동일 조건). 수동 설정 단계가 사라졌다. `llms.txt`가 글롭에 안 걸리는 것도 로컬 확인 완료.
2. **수동 실행(workflow_dispatch)은 전체 재제출.** 테스트 중 발견한 설계 결함: 수동 실행도 푸시와 같은 "직전 커밋 diff" 로직을 타서, 비-콘텐츠 커밋 직후 수동 버튼을 누르면 제출할 게 없다고 조용히 no-op 된다 — 하필 사람이 수동 버튼을 찾는 바로 그 상황이다. 이제 수동 실행은 `--all`로 전체 96개 URL을 재제출한다.

**✅ IndexNow 엔드투엔드 검증 완료 — 2회 연속 성공**

| run | 커밋 | 결과 | 제출 URL |
|---|---|---|---|
| 1차 | `9b45059` | ❌ 실패 | `INDEXNOW_KEY` 시크릿 부재 (→ 시크릿 의존 제거로 해결) |
| 2차 | `edccbd6` | ✅ 성공 | 한랭 계산기 1개 |
| 3차 | `023bf5f` | ✅ 성공 | 겨울 체크리스트 1개 |

전 단계 통과: Collect changed files → Wait for Pages → Resolve IndexNow key → Build payload → **Verify key file is live** → Submit to IndexNow. 특히 "Verify key file is live" 통과는 **`https://petpawcalc.com/af0f631a5cc606930a47e73706bc1c34.txt`가 실제로 서빙되고 있다**는 직접 증거다(샌드박스는 이 도메인에 접근할 수 없어 워크플로 안에서 확인하도록 설계했다).

**신규 2개 페이지 모두 IndexNow 제출 완료.** 다만 각 run은 해당 커밋의 diff만 제출하므로, 두 페이지가 서로 다른 run에서 제출됐다.

- Actions 로그 본문 다운로드는 이 토큰 권한으로 403이지만, **단계별 conclusion 조회는 가능**하므로 다음 세션도 그 방식으로 확인하면 된다.
- 수동 전체 재제출이 필요하면 Actions 탭 → "IndexNow submit" → Run workflow (96개 전량).
- **IndexNow는 Bing·Yandex·Seznam·Naver에만 닿는다. 구글은 참여하지 않는다.** 세션 AJ에서 Bing 순위가 이미 2~10위로 확인됐으니 우리가 실제로 자리를 가진 엔진을 겨냥한다는 점에서 방향은 맞다. **구글 색인 개선을 기대하지 말 것.**

#### 2. 신규 클러스터 (2 URL) — 계절·환경 안전

도메인 공백 분석 결과 `dog-heat-safety-calculator`는 있는데 **한랭 대응이 통째로 없었다**(이 툴은 세션 Z 배포 후 3노출 1클릭, CTR 33%로 반응이 좋았던 페이지다).

**① `tools/dog-cold-weather-safety-calculator.html`**
- 근거: **Tufts Animal Care and Condition (TACC) scales의 weather safety scale** (Patronek GJ, Tufts Center for Animals and Public Policy, 1997).
- 무보호 기준 임계 온도: 초소형·박모 ~45°F, 소형 40°F, 중형 37°F, 대형 34°F, 북방 이중모 10°F.
- **차별화 지점**: 경쟁자는 전부 정적 온도 차트를 게시한다. 그런데 TACC에는 **정량화된 수정계수**가 함께 있고 **아무도 이걸 구현하지 않는다.** 이 툴이 구현한다 — 건조·방풍·침구 갖춘 쉘터 −1단계, 6개월 미만 또는 시니어 +1, 질환 또는 매우 마른 체형 +1, 마른눈 +1, **비·진눈깨비·젖은 털 +2단계**. 입력도 실제 기온이 아니라 체감온도(풍속냉각)를 요구한다.
- **정직성 표기**: TACC는 수의사·동물관리관·학대 조사관용 **방치 스크리닝 도구**이지 보호자용 산책 플래너가 아니다. 페이지에 이 사실을 명시했다. 소비자용 출처인 척하지 않았다.
- 5단계 위험 등급 + 안전 외출 시간 추정. 저체온증·동상 징후(**떨림이 멈추는 것이 오히려 위험 신호**), 비-온도 겨울 위험(부동액, 제빙염, 발가락 얼음덩이, 차 후드 속 고양이, 얼어붙은 물그릇, 살얼음)까지 포함.

**② `checklists/winter-pet-safety-checklist.html`**
- 23항목 6섹션. 핵심 논지: **겨울 반려동물 부상 대부분은 기온이 아니라 부동액·제빙염·언 물·미끄러운 바닥에서 나온다.**
- 차별 포인트: 차 후드 두드리기, **"pet-safe" 제빙염은 규제 용어가 아닌 마케팅 문구**, 이중모는 절대 밀면 안 됨, **산책이 짧아진 실내견은 겨울에 칼로리가 오히려 덜 필요**(통념과 반대), 커뮤니티 캣 쉘터는 담요·건초가 아니라 **짚**이 단열됨.

**경쟁 조사**: "how cold is too cold for dogs"는 정적 차트로 포화(PetMD, Tractive, Fetch, Embark, vets-now, 뉴스사가 재게재한 Tufts 차트) — **인터랙티브 계산기는 0곳.** 토끼·기니피그 체크리스트, 식이제한 플래너가 통했던 "정적 경쟁자만 존재" 패턴과 동일.

**타이밍 판단**: 8월에 겨울 콘텐츠를 내는 건 의도적이다. 11~2월 시즌 전에 색인되고 숙성될 시간이 필요하다.

#### 3. 🔴 QA가 내 작업에서 잡은 버그

겨울 체크리스트를 **체크박스 23개로 만들어놓고 스키마 ItemList는 22개, 진행바 텍스트는 "0 of 22"**로 출고할 뻔했다(주차된 차 항목이 스키마에서 누락). 수정하고 position 전체 재번호.

**➡️ 새 QA 규칙(Rule F): 모든 체크리스트에 대해 `ItemList` 항목 수 == `checklist-check` 체크박스 수 == 진행바 텍스트 숫자가 일치하는지 검사할 것.** 기존 체크리스트 10개는 전부 통과했다.

**부수 정리**: 이전 세션에서 저장소 루트에 남긴 `addfaq.py`가 `/addfaq.py`로 게시되고 있어 삭제했고, `_config.yml` exclude에 `.github`를 추가했다.

#### 4. QA

YAML 95, JSON-LD 112블록, 스크립트 70블록 `node --check`, FAQ 스키마↔본문 1:1(tools/checklists + `_posts`), 잘림 스캔(Rule E), 따옴표 없는 YAML `#` 스캔, 체크리스트 항목수 일치(Rule F), 브로큰 링크 0, permalink 유니크, tool-card 45=45=45, checklist-card 11=11, New 배지 각 1개, div/`<a>` 균형.

**한랭 계산기 node 시뮬레이션 8종**(따뜻함/임계값/한참 아래/허스키 20°F/최악조합/쉘터 추가/극한 −30°F/초소형 임계) + 빈 입력·계절 오입력(95°F → heat 툴로 안내) 가드 확인. IndexNow payload 스크립트도 실제 diff·삭제파일·무변경·전체모드로 로컬 테스트.

**페이지 수**: tools 45 + posts 37 + checklists 11 = **93페이지**. 신규 순증 2.

#### 5. 다음 세션에서 확인할 것

- IndexNow는 검증 완료(2회 연속 성공, 신규 2개 모두 제출됨). 다음 세션은 **Bing Webmaster Tools에서 IndexNow 제출이 실제 크롤로 이어졌는지**를 보면 된다.
- 신규 2개(`dog-cold-weather-safety-calculator`, `winter-pet-safety-checklist`) 색인 여부. 겨울 콘텐츠라 **순위 반응은 11월 이후에나 의미 있게 나온다 — 9~10월 데이터로 실패 판정하지 말 것.**
- 세션 AJ의 Bing CTR 실험(제목·설명 재작성) 누적 결과. **표본이 작으니 2~3주 누적으로 볼 것.**
- 모바일/데스크톱 순위 격차(19.68 vs 53.85위)가 3세션 연속인지.
- 미색인 4개는 크롤링 기록이 `1970-01-01`이라 사용자 수동 색인 요청 외에 방법 없음.
- **제휴는 묻지 말 것** — 트래픽 게이트 항목 참조.
- 기각 목록(재조사 금지): 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정, 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용, 강아지 운동 계산기.


---

### 세션 AL — 신규 클러스터: 신생아(고아) 케어 2개 (8/20)

사용자 요청: 세션 AK와 동일. 키워드 폭넓게 → 리스트 → 경쟁 강도 → 강하면 롱테일. 클러스터 추가 우선. GSC/보유 자산 밖에서 발굴. 완료 시 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 왜 이 클러스터인가

기존 93페이지 도메인 분류 후 빈 곳: 소화기/변, 비뇨기, 행동·불안, 구충, 귀, 독성 응급, **신생아 케어**, 유실동물.

**신생아 케어**를 골랐다. 이유 세 가지:
- 우리 최다 노출 페이지 `kitten-weight-chart`(717노출)의 **바로 앞 단계**다. 그 차트는 생후 몇 주부터 시작하는데, 그보다 어린 아이를 주운 사람은 갈 곳이 없었다.
- 긴급성·감정 강도가 최고 수준이다("방금 새끼고양이를 주웠다").
- 무엇보다 **완전히 공식 기반**이라 계산기로 만들 수 있는데, 경쟁자는 전부 정적 차트/PDF다(Best Friends, ASPCApro, Maddie's Fund, UW-Madison Shelter Medicine, National Kitten Coalition, Kitten Rescue). 인터랙티브 계산기 0곳 — 토끼·기니피그 체크리스트, 식이제한 플래너, 한랭 계산기가 통했던 그 패턴.

#### 2. 신규 2개

**① `tools/orphaned-kitten-puppy-bottle-feeding-calculator.html`**
- 체중 기반 1일 총량(≈8ml/oz/일 ≈ 28ml/100g/일) → 연령대별 급여 횟수로 분할 → 회당 용량·간격·권장 시각.
- **🔑 차별화: 따뜻하지 않으면 급여량을 아예 출력하지 않는다.** 대신 점진적 가온 프로토콜을 보여준다. 저체온 신생아는 소화를 못 한다 — 순환이 느려지고 장운동이 멈춰서, 먹이면 역류·흡인으로 **가온만 했으면 살았을 아이를 죽인다.** 경쟁자는 전부 숫자만 뱉는 정적 차트고, 당황한 발견자가 가장 흔히 저지르는 치명적 실수가 바로 이거다. 계산기가 규칙을 강제하게 만든 게 이번 설계의 핵심.
- 그 외: 급여 후 배뇨·배변 자극(3~4주까지 필수), 1일 10~15g 증체 목표, 연령별 둥지 온도, 우유·산양유·연유·사람 분유 금지 및 강아지/고양이 분유 혼용 금지. 제품 브랜드명 0개.

**② `checklists/found-orphaned-kitten-checklist.html`**
- 20항목을 **주제가 아니라 임상 우선순위 순서**로 배열: ① 애초에 구조가 필요한가(어미는 사냥하러 몇 시간씩 자리를 비운다 — 즉각적 위험이 없으면 데려오는 게 대개 오답) → ② 가온 → ③ 평가 → ④ 급여 → ⑤ 둥지 세팅 → ⑥ 24시간 내 수의사.
- 피부 텐트 탈수 검사, 체중이 아니라 **눈·귀·탯줄로 나이 추정**(굶은 아이는 실제 나이보다 가볍다), 배를 아래로 두고 급여(사람 아기처럼 눕혀 먹이면 폐로 들어간다), 급여 후 자극.

#### 3. 🔴 node 시뮬레이션이 잡은 설계 결함 — 이 파일 건드리기 전에 반드시 읽을 것

첫 구현은 위 용량(~4ml/100g)을 **전 연령에 적용**하고 회당 용량이 초과하면 급여 횟수를 자동으로 늘렸다. 시뮬레이션 결과 **모든 연령이 하루 8회로 강제**됐다. 원인: 양변이 모두 체중에 비례해서 `28.2 ÷ 4 = 7.05`가 체중과 무관하게 고정된다. 5주령한테 하루 8번 먹이라고 시키고 있었다.

더 중요한 건 **내가 처음 떠올린 수정안이 더 나빴다**는 점이다. 연령별로 위 용량을 스케일링하면 검사가 **수학적으로 절대 발동할 수 없는 죽은 코드**가 되는데(밴드 내에서 비율이 고정이므로), 그걸 기능이라고 광고하는 꼴이 된다. 게다가 주차별 용량 수치는 출처가 없어 **내가 지어내야** 했다.

**채택한 해법: 긴장을 숨기지 말고 드러낸다.**
- 결과 패널이 회당 용량 옆에 위 용량 수치를 나란히 표시한다.
- 경고는 4ml/100g 수치의 **출처가 실제로 다루는 구간(3주 미만)에서만** 발동한다.
- 본문에 **출판된 급여 스케줄 자체가 때때로 "편안한 위 용량"을 초과한다**고 명시했다 — Maddie's Fund 차트가 자기 각주에서 그렇게 밝히고 있다. 원 자료에 존재하는 긴장이지 계산기가 대신 결론 내릴 문제가 아니다.
- 대신 "역류하거나 변이 묽어지면 그때 횟수를 쪼개라"는 실행 가능한 신호를 준다.

**교훈: 출처끼리 충돌할 때 임의로 한쪽을 고르거나 숫자를 지어내지 말고, 충돌을 그대로 보여주고 판단 기준을 줄 것.**

#### 4. QA

YAML 97, JSON-LD 116, 스크립트 72블록 `node --check`, FAQ 스키마↔본문 1:1(tools/checklists + `_posts`), 잘림 스캔(Rule E), **체크리스트 항목수 일치 12개 전수(Rule F)**, 브로큰 링크 0, permalink 유니크, tool-card 46=46=46, checklist-card 12=12, New 배지 각 1개, div/`<a>` 균형.

계산기 시뮬레이션: 2종 × 6개 연령대 × oz/g 입력 × 온도 게이트 × 잘못된 체중 3종 가드.

**페이지 수**: tools 46 + posts 37 + checklists 12 = **95페이지**. 신규 순증 2.

#### 5. 다음 세션에서 확인할 것

- **GSC를 볼 때가 됐다.** 세션 AJ(8/18) 이후 데이터가 쌓였다. Bing CTR 실험(제목·설명 재작성) 2~3주 누적 결과를 이제 판단할 수 있다.
- 세션 AK 신규 2개(한랭 계산기·겨울 체크리스트) 색인 여부. **겨울 콘텐츠는 11월 이후에나 순위가 의미 있다 — 9~10월 데이터로 실패 판정하지 말 것.**
- 이번 신규 2개 색인 여부. 신생아 콘텐츠는 **kitten season(봄~초여름)에 수요가 폭증**하므로, 8월 게시는 다음 시즌 대비 숙성 목적이다. 이것도 단기 데이터로 판정하지 말 것.
- 모바일/데스크톱 순위 격차 지속 여부(3세션 연속 관찰 중).
- 미색인 4개는 크롤링 기록 `1970-01-01` — 사용자 수동 색인 요청 외 방법 없음.
- **제휴는 묻지 말 것** — 트래픽 게이트 항목 참조.
- 기각 목록(재조사 금지): 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 **전용 도구**(단 이번 체크리스트에 나이 추정 항목을 넣었으므로 그걸로 충분), 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용, 강아지 운동 계산기.
- **남은 빈 도메인(다음 신규 후보 풀)**: 소화기/변, 비뇨기(수컷 고양이 요도폐색), 행동 문제(짖음·분리불안), 구충 스케줄, 귀 감염, 유실동물 대응. 전부 경쟁 조사부터 다시 해야 한다.


---

### 세션 AM — Bing CTR 실험 결과 + 정확문구 보강, 신규 0 (8/25)

사용자 요청: 주간 작업. GSC+GA+Bing 확인 → 신규/보강 정리. 색인은 첨부 자료로만 판단. 신규는 중복 확인 + 웹검색 + 경쟁 회피 + 롱테일. 공격적 확장 전략 유지(할 게 없으면 안 하는 게 맞지만 전략은 바꾸지 말 것). 수익화 우선순위. 대시보드 금지. 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 🎉 3세션 연속 지적하던 색인 이슈가 해소됐다

- **`cat-pregnancy-calculator`가 드디어 색인됐다.** 세션 AH·AI·AJ에서 "dog 버전은 442노출로 살아났는데 cat만 0"이라며 사용자에게 수동 색인 요청을 부탁했던 그 URL이다. 발견됨-미색인 4 → **3**.
- 남은 3개(`annual-pet-cost-calculator`, `spay-neuter-cost-calculator`, `titer-test-vs-revaccination-calculator`)는 여전히 최종 크롤링 `1970-01-01` = 한 번도 안 가져갔다. **온페이지로 못 고친다. 사용자 수동 색인 요청 외 방법 없음.**
- `elimination-diet-trial-planner`는 8/14 크롤 후 11일째 미색인. 신규 URL로선 정상 범위 — **조치하지 말고 관찰만 할 것.**
- `/handover/`는 여전히 목록에 있으나 404 정상. 건드리지 말 것.

#### 2. 지표

- **클릭 16 → 24**, 노출 4,890 → **5,978**.
- **모바일 18.15위 / 데스크톱 54.81위 — 4세션 연속 격차 유지.** CTR도 0.66% vs 0.21%. 이제 "관찰 중" 딱지를 뗄 때가 됐다. 다음 세션에서 모바일 우선 최적화를 실제 작업 항목으로 올릴지 판단할 것.
- 세션 AH/AJ 작업이 계속 반영 중: `puppy-weight-chart` 270 → **550노출, 클릭 5건으로 사이트 1위**, `kitten-weight-chart` 717 → 883노출.
- 클릭 나온 페이지 13개로 확대(직전 8개). CTR 높은 소형 페이지: `pet-travel-timeline-planner` 25%(4노출·순위 6), `dog-heat-safety-calculator` 10%, `kitten-litter-training-regression` 2.9%.

#### 3. 🔬 세션 AJ Bing CTR 실험 — 결과는 반반이다. 과대 해석 금지

세션 AJ에서 Bing 1페이지인데 클릭 0인 두 페이지의 제목·설명을 다시 썼다. 결과:

| 페이지 | 이전(8/18) | 이후(8/24) |
|---|---|---|
| `how-often-vet-visits-cat` | 22노출 · 5.09위 · **0클릭** | 62노출 · 3.97위 · **3클릭 (CTR 4.84%)** |
| `how-much-does-a-vet-visit-cost` | 21노출 · 5.90위 · 0클릭 | 66노출 · 5.39위 · **여전히 0클릭** |

**하나는 됐고 하나는 안 됐다. 그리고 성공한 쪽도 깔끔한 인과가 아니다** — 두 페이지 모두 노출이 3배로 늘었고, 성공한 쪽은 순위도 5.09→3.97로 올랐다. 제목 덕인지 순위 덕인지 이 데이터로는 못 가른다. **"제목 재작성이 효과 있다"고 결론 내지 말 것.** 고무적인 신호 정도로만 취급하고, 표본이 더 쌓이면 다시 볼 것.

**Bing 전체는 확실히 전환되기 시작했다** — 사이트 합계 약 8클릭. `cat-pregnancy-calculator`가 색인 첫 주에 CTR 12.5%, `flea-tick-prevention-cost` 블로그가 **순위 2.2**.

#### 4. 실패한 쪽의 원인을 찾았다 — 제목 품질이 아니라 의도 불일치

`how-much-does-a-vet-visit-cost`에 들어오는 Bing 쿼리를 실제로 뜯어보니 전부 **진단 검사 비용** 의도였다:
- "how much is cost to find out what's wrong with your pet" — **순위 2**
- "what is cost of pet full physical exam?" — **순위 2**
- "how much does a vet charge to care for a cat with a UTI"
- "how much will a vet charge?"

그런데 페이지는 정기검진·백신·응급으로 시작하고 **"검사 자체가 얼마인가"에는 답한 적이 없었다.** 제목을 또 고쳐도 안 될 문제였다.

→ **진단 워크업 비용 섹션 신설**: 항목별 표(진찰 $50~100, 혈액검사 $80~300, 요검사 $30~90, 분변 $25~60, X-ray $150~400, 초음파 $300~600, 전문의 $200~500, CT/MRI $1,500~3,000+), 합산 수치(기본 워크업 $160~490, 영상 포함 $400~900, 초음파·전문의 $1,500+), 고양이 비뇨기 사례, 그리고 **UTI와 수컷 요도폐색의 구분**(후자는 $1,500~3,500 당일 응급). FAQ 3개, description도 진단 각도로 재작성. **합산 수치는 본문 표와 산술 검증까지 했다.**

**교훈: "1페이지인데 클릭 0"을 만나면 제목부터 고치지 말고, 어떤 쿼리로 들어오는지부터 볼 것. 순위가 좋다는 건 그 쿼리에 우리가 맞다고 구글/빙이 판단했다는 뜻이므로, 페이지가 그 질문에 실제로 답하는지가 먼저다.**

#### 5. 보강 (수익화 우선순위)

- **paw score 클러스터 — 사이트에서 1페이지에 가장 가까운 자리다.** `paws score calculator` 순위 7, `what is a paw score for pets` 순위 7, `paw score calculator free` 15노출 순위 **14.5**(직전 28위에서 급상승). 세션 AJ에 "free paw score calculator"를 넣었는데 **쿼리는 어순이 반대**였다. dog·cat QoL 양쪽에 정확 어순 변형 추가.
- **ideal weight 명칭** — `cat-weight-calculator`(321노출·2클릭), `dog-weight-calculator`(308노출·0클릭) 둘 다 해당 문구가 **하나도 없었다.** "cat/dog ideal weight calculator", "cat growth calculator", "bmi calculator for cats" 추가. BMI는 **고양이에 사람식 BMI가 없고 9점 체형점수를 쓴다**고 정직하게 답했다.
- **`dog-pregnancy-calculator`** (442노출, 사이트 최다 노출 툴, 50.6위, 클릭 0) — "calculate dog due date", "pregnancy calculator dog", "dog due date predictor".
- **`cat-pregnancy-calculator`** — 막 색인된 타이밍에 바로 보강. Bing이 이미 "cat due date calculator"로 7.5위를 주고 있다.
- `cat-heat-cycle-calculator` — Bing "cat heat cycle chart", "cat heat cycle days mating success rate".
- `heartworm-prevention-cost-calculator` — "heartworm calculator" 33위. **비용 계산기이지 용량 계산기가 아니며 용량은 처방 영역**이라고 선을 그었다.

#### 6. 신규 0개 — 의도적 판단, 전략 변경 아님

**구충(deworming) 스케줄 계산기를 후보로 조사했고 두 가지 독립적 이유로 기각했다:**
1. 존재하는 인터랙티브 경쟁자(chubbymeows, pugsbeauty)가 전부 **약물 용량 계산기**다. 우리가 들어갈 영역이 아니다.
2. **우리 저장소를 확인해보니 구충이 이미 백신 계산기 2개에 각각 30회씩, 전용 섹션까지 포함해 커버돼 있었다.** 신규는커녕 보강할 것도 없었다.

**➡️ 재조사 금지 목록에 추가. 그리고 교훈: 신규 후보를 웹에서 조사하기 전에 우리 저장소부터 grep할 것.** 이번엔 웹 검색을 먼저 해서 한 번 낭비했다.

이번 주 데이터는 압도적으로 정확문구 갭을 가리켰다(442노출 최다 툴이 클릭 0, paw score가 7~14.5위). **다만 이건 이번 주 판단이고, 세션 O의 "페이지 수가 곧 생존" 원칙과 공격적 확장은 그대로 유효하다.** 직전 두 세션(AK·AL)이 연속 신규였다.

#### 7. QA

YAML 97, JSON-LD 116, 스크립트 72블록 `node --check`, FAQ 스키마↔본문 1:1(tools/checklists + `_posts`), **잘림 스캔(Rule E)을 description까지 확장**, 따옴표 없는 YAML `#` 스캔, 체크리스트 항목수 일치 12개 전수(Rule F), 브로큰 링크 0, tool-card 46=46=46, div/`<a>` 균형 — 전부 통과.

**페이지 수 변화 없음**: tools 46 + posts 37 + checklists 12 = **95페이지**.

#### 8. 다음 세션에서 확인할 것

- **paw score 클러스터가 1페이지에 진입했는지.** 현재 7~14.5위로 사이트에서 가장 가깝다. 진입하면 첫 유의미한 클릭 유입원이 된다.
- 진단 비용 섹션이 Bing 순위 2위 쿼리들을 클릭으로 바꿨는지. **이게 "의도 불일치 진단" 접근법의 검증 사례다.**
- Bing CTR 실험 3주차 누적 — 위 3번대로 아직 결론 내지 말 것.
- **모바일/데스크톱 격차 4세션 연속.** 이제 조치할지 결정할 것.
- 세션 AK(한랭·겨울) 신규 2개는 **11월 이후**, 세션 AL(신생아) 2개는 **봄 kitten season**이 진짜 시즌이다. 가을 데이터로 실패 판정하지 말 것.
- 미색인 3개 — 사용자 수동 색인 요청 외 방법 없음.
- **제휴는 묻지 말 것** — 트래픽 게이트 항목 참조. 참고로 이번 주 24클릭이라 게이트(월 200클릭) 근처도 아니다.
- 기각 목록(재조사 금지): **구충 스케줄 계산기**, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용, 강아지 운동 계산기.
- **남은 빈 도메인(다음 신규 후보 풀)**: 소화기/변, 비뇨기(수컷 고양이 요도폐색 — 이번에 비용 각도만 살짝 다뤘다), 행동 문제(짖음·분리불안), 귀 감염, 유실동물 대응.


---

### 세션 AN — 신규 클러스터: 고양이 하부요로계(FLUTD) 2개 (8/26)

사용자 요청: 신규 발굴. 키워드 폭넓게 → 리스트 → 경쟁 강도 → 강하면 롱테일. 클러스터 추가 우선. GSC/보유 자산 밖에서 발굴. 완료 시 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 왜 이 클러스터인가

**세션 AM 교훈을 지켰다: 웹 조사 전에 저장소부터 grep했다.** 비뇨기는 세션 AM에서 vet-cost 포스트에 넣은 비용 한 줄 외엔 완전히 비어 있는 것이 확인됐다.

수컷 고양이 요도폐색을 고른 이유:
- 고양이 응급 중 최상위권이고 24~48시간 내 치명적이다.
- 비용이 크다($1,500~3,500) — 세션 AM에서 이미 vet-cost 포스트에 이 수치를 넣어놨으므로 상호 연결이 자연스럽다.
- **지식 격차가 사망으로 직결된다.** AVMA가 명시하듯 리터박스에서 힘주는 모습은 변을 보려는 것처럼 보이지만 실제로는 요도 폐색 신호인 경우가 더 많다.
- 경쟁: AVMA·PetMD·수의대 PDF·병원 블로그까지 권위 자료는 넘치는데 **전부 정적 기사**. 인터랙티브는 원격진료 유입 퍼널(rexvet)과 리터박스 제품 콘텐츠 마케팅(neakasa, meowant)뿐 — **중립적 무료 분류 도구 0곳.** 토끼·기니피그 체크리스트, 식이제한 플래너, 한랭 계산기, 신생아 도구가 통했던 그 패턴.

#### 2. 신규 2개

**① `tools/cat-urinary-emergency-checker.html`**
- 4문항 긴급도 분류: 성별 / 힘줄 때 소변량 / 동반 증상 / 지속 기간.
- **🔑 안전 설계 — 오직 위로만 보낸다. "집에서 지켜봐라"로 끝나는 경로를 코드에 아예 만들지 않았다.** 도구 위에 빨간 배너로 "힘주는데 아무것도 안 나오면 이 페이지 그만 읽고 응급실에 전화하라"를 먼저 띄운다. **"소변이 나오는지 모르겠다"는 답도 응급으로 보낸다** — 그 불확실성은 추측할 대상이 아니기 때문.
- **300개 입력 조합 전수 시뮬레이션 검증**: 응급 228 / 당일 72, 집에서 관찰 권유 출력 0건, 미분류 0건.
- 실용 디테일: 복부를 누르지 말 것(팽창한 방광 손상), 전화할 때 **"possible urinary blockage"라고 말할 것**(즉시 분류됨).

**② `checklists/cat-urinary-health-checklist.html`**
- 21항목. **MEMO**(Buffington et al., *J Feline Med Surg* 2006, 오하이오주립대)와 **AAFP/ISFM Five Pillars**(JFMS 2013) 기반.
- 리터박스(n+1, 몰아두지 말고 분산, 무향 응고형, 몸길이 1.5배, 낮은 입구, 막다른 곳 금지), 물·식이(수분 60% 이상 습식 — Today's Veterinary Practice의 FLUTD 관리 지침, 7~10일 전환, 그릇 vs 분수 선호 테스트, 처방식은 처방받았을 때만), 스트레스(Five Pillars), 체중·모니터링.

#### 3. 🔴 출처 위생 — 반드시 기억할 것

이 주제에 돌아다니는 몇몇 수치가 **논문을 인용한 것처럼 보이지만 실제로는 저품질 SEO 콘텐츠 출처**였다:
- "물 ≥60 mL/kg/일"
- "2026 UC Davis 케이스 시리즈: 재발의 83%가 스트레스와 시간적 연관"
- "2026 JFMS 연구: 68%가 내원 48시간 전 3가지 이상 징후"

**전부 제외했다.** catloversbase.com 같은 사이트가 실재하지 않거나 확인 불가한 연구를 그럴듯하게 인용하는 패턴이다. 인용은 AVMA, PetMD, Today's Veterinary Practice, VETgirl, 실명 JFMS 논문으로만 했다. **다음 세션에서 이 주제를 보강할 때 저 수치들을 다시 주워오지 말 것.**

#### 4. 🔴 QA가 잡은 버그 2건 (둘 다 내 이번 작업)

**① 도달 불가능한 죽은 코드** — 분류기에 "예약 권장" 세 번째 밴드를 만들었는데 어떤 입력으로도 도달할 수 없었다(모든 분기가 응급 아니면 당일로 수렴). **세션 AL의 위 용량 검사와 정확히 같은 결함 유형이다.** 도달 경로를 억지로 만들지 않고 밴드와 미사용 CSS를 제거했고, "2단계가 의도"임을 코드 주석에 남겼다 — 고양이의 비뇨기 증상은 최소 당일 진료가 맞기 때문.

**➡️ 반복되는 패턴이다. 분기 로직을 만들면 반드시 전 조합 시뮬레이션으로 각 분기의 도달 가능성을 확인할 것.** 이번엔 300개 조합을 다 돌려서 잡았다.

**② Rule F 적중(2회 연속)** — 체크리스트가 체크박스 21개인데 스키마 ItemList 20개, 진행바 "0 of 20"으로 출고될 뻔했다(추적 요검사 항목 누락). **세션 AK에서 만든 이 규칙이 신규 체크리스트에서 2세션 연속으로 실제 결함을 잡았다. 유지할 것.**

#### 5. ⚠️ 토큰 관련 — 다음 세션 참고

이번 세션 초반에 받은 토큰이 **세션 AL에서 이미 쓰고 revoke된 것과 동일한 문자열**이었다. 커밋까지 다 끝낸 뒤 푸시에서 `401 Bad credentials`로 막혔다.

진단 과정에서 **오해하기 쉬운 함정**을 하나 확인했으니 기록해둔다: `git ls-remote`가 성공한다고 토큰이 유효한 게 아니다. **이 저장소는 공개라 익명 읽기가 되므로, 가짜 토큰(`ghp_totallyfake123`)으로도 `ls-remote`는 성공한다.** 토큰 유효성은 반드시 `curl -H "Authorization: Bearer $TOK" https://api.github.com/user`로 확인할 것(유효하면 200, 아니면 401).

작업물은 로컬 커밋에 안전하게 남아 있었고 새 토큰을 받아 그대로 푸시했다.

#### 6. QA

YAML 99, JSON-LD 120, 스크립트 74블록 `node --check`, FAQ 스키마↔본문 1:1(tools/checklists + `_posts`), 잘림 스캔(Rule E), **Rule F 13개 체크리스트 전수**, 브로큰 링크 0, permalink 유니크, tool-card 47=47=47, checklist-card 13=13, New 배지 각 1개, div/`<a>` 균형 — 전부 통과.

**페이지 수**: tools 47 + posts 37 + checklists 13 = **97페이지**. 신규 순증 2.

#### 7. 다음 세션에서 확인할 것

- **paw score 클러스터가 1페이지에 들어갔는지** — 세션 AM 시점 7~14.5위로 사이트에서 가장 가까웠다. 최우선 확인 항목.
- 세션 AM의 진단 비용 섹션이 Bing 순위 2위 쿼리들을 클릭으로 바꿨는지 — "의도 불일치 진단" 접근법의 검증 사례다.
- 이번 신규 2개 색인 여부. **비뇨기는 계절성이 없어 세션 AK(겨울)·AL(봄 kitten season)과 달리 단기 데이터로 판단해도 되는 첫 신규 클러스터다.**
- Bing CTR 실험 누적(세션 AJ 시작) — 표본 작으니 여전히 신중하게.
- 모바일/데스크톱 격차 — 세션 AM 기준 18.15 vs 54.81위로 4세션 연속. 조치 여부 결정할 것.
- 미색인 3개는 크롤링 기록 `1970-01-01` — 사용자 수동 색인 요청 외 방법 없음.
- **제휴는 묻지 말 것** — 트래픽 게이트 항목 참조.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용, 강아지 운동 계산기.
- **남은 빈 도메인(다음 신규 후보 풀)**: 소화기/변, 행동 문제(짖음·분리불안), 귀 감염, 유실동물 대응. 전부 경쟁 조사부터 다시 할 것.


---

### 세션 AO — 신규 클러스터: 유실동물 대응 2개 (8/27)

사용자 요청: 신규 발굴. 키워드 폭넓게 → 리스트 → 경쟁 강도 → 강하면 롱테일. 클러스터 추가 우선. GSC/보유 자산 밖에서 발굴. 완료 시 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 왜 이 클러스터인가

세션 AM 교훈대로 **웹 조사 전에 저장소부터 grep**했다. 유실동물은 완전히 비어 있었다.

이 자리를 고른 결정적 이유: **동료심사 데이터가 있고 결론이 반직관적이다.** 우리 사이트에서 성공한 패턴(따뜻하기 전엔 먹이지 마라 / 힘주는 건 변비가 아니다)과 정확히 같은 구조다.

#### 2. 신규 2개

**① `tools/lost-pet-search-plan.html`**
- 종 + (고양이) 실내전용/외출 + 기질 + 실종 경과 → **수색 반경 + 번호 매긴 우선순위**.
- **핵심 통찰: 보호자의 본능적 첫 행동(차 타고 돌며 부르기 → 전단지 → 보호소)이 고양이에겐 거의 거꾸로다.**
- 근거: **Huang, Rand, Albrecht et al., *Animals* 2018;8(1):5** (실종 고양이 1,210마리). 75%가 탈출 지점 **500m 이내**에서 발견, 약 **18%는 자기 집 출입구 바로 바깥**에 숨어 있었다. **실내전용 고양이는 중앙값 50m(약 2.5집 반경)**, 외출 고양이는 훨씬 멀리. 보호자가 7일 내 생존 회수 약 34%, 2개월 약 56%, 90일 이후는 드물다.
- **Silence Factor**(Kat Albrecht 명명): 아프거나 겁먹은 고양이는 **소리 없이** 숨는다 — 포식자로부터의 방어다. 그래서 부르며 찾는 수색은 실패하고, 보호자는 "여기 없구나" 결론 내고 보호소로 간다. 실제로는 이웃집 데크 밑에 있다.
- **개는 정반대 문제다**: 어디를 찾느냐가 아니라 **발견했을 때 무엇을 하느냐**. **DO NOT CHASE** — 앞으로 한 걸음도 추격이고 차로 따라가는 것도 추격이다. 겁먹은 개는 포식자가 아니라 피식자처럼 행동하며 모든 인간(보호자 포함)을 위협으로 읽는다. 대안: 멈추고 앉거나 눕기, 옆으로 서기, 눈 안 마주치기, 간식은 옆으로 던지기, **개가 먼저 몸을 대게 두기**.

**② `checklists/lost-pet-first-24-hours-checklist.html`**
- 22항목을 주제가 아니라 **성공률 순**으로 배열: 집 안 재수색 → 자기 마당 손전등 수색 → **이웃집 허락 받고 직접 수색**(전단지 건네는 건 수색이 아니다) → 종별 2대 실수 → 마이크로칩 갱신·실종 플래그 → 보호소·병원 신고 및 직접 방문 → 냄새 스테이션·습식 사료·모션 카메라 → 작은 전단지 대신 큰 형광 표지판 → **수색대가 아니라 목격 정보를 요청** → 식별 정보 하나 숨기기(허위 주장 걸러내기) → 목격 기록, 야간 수색, 포획틀, 집·전화 지킬 사람.

#### 3. 🔴 정직성 — 페이지에 명시한 것

같은 2018년 연구에서 **"물리적 수색이 생존 회수 확률을 높였다"는 결과는 p = 0.073으로 통상적 유의수준에 미달**한다. **인터넷의 모든 블로그가 이걸 확정된 사실처럼 인용한다.** 페이지에 이 사실을 그대로 밝히고, 거리 데이터와 현장 경험이 실용 조언을 뒷받침하므로 조언 자체는 유효하다고 설명했다.

**다음 세션에서 이 주제를 보강할 때 p값을 빼고 단정적으로 쓰지 말 것.**

#### 4. ✅ 죽은 코드 없음 — 이번엔 사전에 잡았다

**세션 AL(위 용량 검사)과 AN(3번째 분류 밴드)에서 연속으로 도달 불가능한 분기를 출고했다가 사후에 시뮬레이션으로 잡았다.** 이번엔 만들 때부터 확인했다:
- 96개 입력 조합 전수 실행, 깨진 조합 0건
- 반경 출력 6종 전부 도달
- **조건부 노트 12개를 개별 지문으로 확인 — 최소 12회~최대 96회, 0회짜리 없음**

한 탐침이 처음 0으로 나왔는데, **제품 코드를 고치기 전에 확인해보니 내 테스트 문자열이 틀린 것**이었다(`someone` 뒤에 `else's`가 붙는데 빠뜨렸다). 멀쩡한 코드를 "고칠" 뻔했다.

**➡️ 교훈 2가지: (a) 분기 로직은 만들 때 전 조합 도달 가능성을 확인할 것. (b) 검사가 0을 반환하면 제품 코드를 의심하기 전에 검사 자체를 먼저 의심할 것.**

#### 5. 경쟁

PetFBI, Missing Animal Response Network, Best Friends, 카운티 동물관리국, 각종 펫 리커버리 서비스가 전부 훌륭한 자료를 내지만 **전부 정적 기사**다. 기질·생활방식을 반경과 순서로 변환하는 인터랙티브 도구는 없다. 토끼·기니피그 체크리스트, 식이제한 플래너, 한랭 계산기, 신생아 도구, 비뇨기 분류기가 통했던 그 패턴.

#### 6. QA

YAML 101, JSON-LD 124, 스크립트 76블록 `node --check`, FAQ 스키마↔본문 1:1, 잘림 스캔(Rule E), **Rule F 14개 체크리스트 전수 + ItemList position 연속성 검사 추가**, 브로큰 링크 0, permalink 유니크, tool-card 48=48=48, checklist-card 14=14, New 배지 각 1개, div/`<a>` 균형 — 전부 통과.

**페이지 수**: tools 48 + posts 37 + checklists 14 = **99페이지**. 신규 순증 2.

#### 7. 다음 세션에서 확인할 것

- **GSC를 볼 때가 됐다.** 직전 확인은 세션 AM(8/25)이다. 최우선 확인: **paw score 클러스터가 1페이지에 들어갔는지**(AM 시점 7~14.5위, 사이트에서 가장 가까웠다).
- 세션 AM의 진단 비용 섹션이 Bing 순위 2위 쿼리를 클릭으로 바꿨는지 — "의도 불일치 진단" 접근법의 검증 사례.
- 세션 AN(비뇨기) 색인 여부. **계절성이 없어 단기 판단이 가능한 첫 신규 클러스터다.** 이번 유실동물도 마찬가지.
- 세션 AK(겨울)는 11월 이후, AL(신생아)은 봄 kitten season이 진짜 시즌 — 가을 데이터로 실패 판정 금지.
- 모바일/데스크톱 격차(AM 기준 18.15 vs 54.81위, 4세션 연속) — 조치 여부 결정할 것.
- 미색인 3개는 크롤링 기록 `1970-01-01` — 사용자 수동 색인 요청 외 방법 없음.
- **제휴는 묻지 말 것** — 트래픽 게이트 항목 참조.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용, 강아지 운동 계산기.
- **남은 빈 도메인(다음 신규 후보 풀)**: 소화기/변(분변 스코어링, 설사 분류), 행동 문제(짖음·분리불안), 귀 감염. 3개뿐이라 곧 소진된다. 다음 신규 세션에서는 **기존 클러스터 심화**(예: 알레르기 클러스터에 귀 감염 추가)도 선택지로 볼 것.


---

### 세션 AP — 문구 변형의 체계적 갭 발견 + Bing 갭 보강, 신규 0 (9/1)

사용자 요청: 주간 작업. GSC+GA+Bing 확인 → 신규/보강 정리. 색인은 첨부 자료로만. 신규는 중복 확인 + 웹검색 + 경쟁 회피 + 롱테일. 공격적 확장 전략 유지. 수익화 우선순위. 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 지표 — 노출이 폭증했고, 평균 순위 하락은 정상이다

- **클릭 24 → 30, 노출 5,978 → 8,804.** 일별 노출이 8/22 225에서 8/29 470으로 **일주일 만에 배로** 늘었다.
- GA 활성 사용자 103 → **135**.
- **평균 순위는 나빠졌다**(모바일 17.6, 데스크톱 55.39). **이건 하락이 아니다** — 노출이 순위보다 훨씬 빠르게 늘면서 새 롱테일 쿼리가 낮은 순위로 대거 진입한 결과다. **다음 세션에서 이 숫자만 보고 "순위가 떨어졌다"고 판단하지 말 것.**
- 색인 변동 없음. 미색인 3개는 여전히 크롤링 기록 `1970-01-01` = 한 번도 안 가져갔다.

#### 2. Bing이 본격적으로 전환되기 시작했다

**클릭 약 8 → 22건.** `how-often-vet-visits-cat`이 142노출·**8클릭·CTR 5.63%**·순위 2.98. 그 외 `cat-pregnancy-calculator` 13.33%, flea-tick 계산기 28.57%, `how-much-should-senior-cat-eat` 15.38%.

**단, `how-much-does-a-vet-visit-cost`는 104노출에 여전히 클릭 0**(순위 5.60). 세션 AM에서 "의도 불일치"로 진단하고 진단검사 비용 섹션을 넣었는데 아직 결과가 없다. **다만 그 섹션은 8/25 배포고 이 데이터는 ~9/1까지라 판단하기엔 이르다. "의도 불일치 접근법이 실패했다"고 결론 내지 말고 다음 세션에서 재확인할 것.**

#### 3. 🔑 이번 주 핵심 발견 — 주제 갭이 아니라 **문구 표기법의 체계적 갭**

`kitten-weight-chart`가 883 → **2,366노출**로 올랐는데, 쿼리 리포트에 **미매칭 정확문구만 약 250노출**이 이 페이지를 향해 있었다(순위 30~50).

세션 AH에서 나이별 콘텐츠를 넣었는데 **나이당 표기법을 하나만 썼다.** 실제 쿼리는 **네 가지로 체계적으로 갈린다:**

1. **"old" 삽입** — "how much should a 4 month **old** kitten weigh"
2. **숫자를 영어 단어로** — "how much should a **five** month old kitten weigh"
3. **4개월부터는 "cat"으로 부름** — "how much should a 5 month old **cat** weigh"
4. **동사 없는 명사형** — "4 month kitten weight", "5 month old kitten weight"

우리는 이 중 **약 1/4만** 매칭하고 있었다. 네 형태를 전부 실제 문장으로 다시 쓰고, 8·9·12개월까지 확장(쿼리가 "8 month old cat", "one year old cat"을 묻는데 본문은 7개월에서 끊겨 있었다), 주 단위(7·9·15·16주)도 추가. **22개 대상 문구 전부 정확 매칭 확인.**

**⚠️ 다음 세션이 반복하지 말아야 할 실수:** 처음엔 이 변형들을 **쉼표로 나열한 불릿 리스트**로 압축해 넣었다. 검증해보니 **정확문구 매칭이 안 되고**(문장 구조가 달라서) 읽기에도 키워드 스터핑이었다. 검증 스크립트가 잡아서 각 형태가 실제로 답을 주는 문장으로 다시 썼다. **압축 나열은 문구 매칭의 대체재가 아니다.**

같은 유형의 갭이 `puppy-weight-chart`(1,082노출·7클릭, **사이트 최다 클릭 페이지**)에도 있었다 — "puppy growth chart", "dog weight chart by age", "puppy growth chart kg", "dog weight tracker by age", "how to calculate dog weight", "what is the weight of a small dog"가 **하나도 없었다.** 7/7 매칭 완료.

**➡️ 교훈: 나이·수치가 들어가는 페이지는 표기법 변형을 체계적으로 점검할 것.** 숫자/영어단어, "old" 유무, 종 호칭(kitten↔cat, puppy↔dog), 동사형/명사형, 단위(개월/주).

#### 4. Bing 기반 보강

- **"what is a good paw score"**(Bing 순위 5) → `dog-quality-of-life-calculator`(370노출·2클릭). 0~70 척도와 35 기준선을 답하되, **총점이 높아도 한 항목이 0에 가까우면 가려진다**는 점과 **단일 점수보다 추세가 중요**하다는 두 경고를 함께 넣었다.
- **`pet-boarding-cost-calculator`** — "administering meds pets boarding cost"(투약 수수료), 그리고 "breakdown of average boarding cost for dog from 9 am sun - 4 pm tues"에서 나온 **일수 계산 방식**(박 기준 vs 캘린더일 기준). 후자는 보딩 청구서 분쟁의 최대 원인이다.

#### 5. 신규 0개 — 의도적 판단

직전 두 세션(AN 비뇨기, AO 유실동물)이 연속 신규였고, **이번 주 데이터는 압도적으로 한 페이지를 가리켰다.** 2,366노출·순위 25~50인 페이지에 미매칭 문구 250노출이 있는 것이, 0에서 시작하는 신규 URL보다 가치가 크다. **전략 변경이 아니다.**

**의도적으로 타깃하지 않은 것 2건 (재검토 금지):**
- **"pet alliance calorie calculator"** 및 변형(합계 49노출) — Pet Nutrition Alliance의 **경쟁사 브랜드명**이다. 브랜드명 타깃은 하지 않는다.
- **"fido score calculator"**(7노출) — 동일.

**재검토 여지 1건:** **"puppy exercise calculator"가 16노출**까지 올랐다(세션 AM 5 → AO 8 → 지금 16). 세션 K에서 레드오션으로 기각했는데 신호가 계속 커진다. **지금은 기각 유지하되, 계속 오르면 다음 신규 세션에서 경쟁 재조사할 것.** ~~"5분 규칙"(월령당 5분, 1일 2회)은 실재하는 근거다.~~ **[세션 AW 정정: 틀렸다. 5분 규칙은 경험칙이고 그 숫자 뒤에 연구가 없다. 세션 AW 항목 참조.]**

#### 6. QA

YAML 101, JSON-LD 124, 스크립트 76블록 `node --check`, FAQ 스키마↔본문 1:1, 잘림 스캔(답변+description), 따옴표 없는 YAML `#` 스캔, Rule F 14개 체크리스트 전수 + ItemList position 연속성, 브로큰 링크 0, tool-card 48=48=48, div/`<a>` 균형 — 전부 통과.

**페이지 수 변화 없음**: tools 48 + posts 37 + checklists 14 = **99페이지**.

#### 7. 다음 세션에서 확인할 것

- **최우선: kitten-weight-chart의 월령별 쿼리 250노출이 순위 30~50에서 올라왔는지.** 이번 주 작업의 핵심 검증 사례다. 이 페이지가 2,366노출인데 클릭이 4건뿐이라, 순위만 오르면 사이트 최대 유입원이 된다.
- `puppy-weight-chart`(사이트 최다 클릭)의 growth chart 문구 반영 여부.
- **`how-much-does-a-vet-visit-cost`의 Bing 클릭.** 위 2번대로 이번엔 판단 유보했다. 다음 세션이 진짜 판정 시점이다.
- paw score 클러스터 — Bing 순위 5, 구글에서도 계속 추적.
- 세션 AN(비뇨기)·AO(유실동물) 색인 및 초기 순위. **둘 다 계절성이 없어 단기 판단 가능하다.**
- 세션 AK(겨울)는 11월 이후, AL(신생아)은 봄 kitten season — 가을 데이터로 실패 판정 금지.
- 모바일/데스크톱 격차 5세션 연속(17.6 vs 55.39). **평균 순위 하락은 위 1번 사유이니 혼동하지 말 것.**
- **제휴는 묻지 말 것** — 트래픽 게이트(월 200클릭) 항목 참조. 현재 30클릭이라 아직 멀다.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 경쟁사 브랜드명 쿼리(pet alliance / fido score), 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용.
- **남은 빈 도메인**: 소화기/변, 행동 문제(짖음·분리불안), 귀 감염. 3개뿐이라 곧 소진된다. 기존 클러스터 심화(알레르기 클러스터에 귀 감염 붙이기 등)도 선택지.


---

### 세션 AQ — 신규 클러스터: 재발성 외이염 2개 (알레르기 클러스터 심화) (9/2)

사용자 요청: 신규 발굴. 키워드 폭넓게 → 리스트 → 경쟁 강도 → 강하면 롱테일. 클러스터 추가 우선. GSC/보유 자산 밖에서 발굴. 완료 시 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 왜 이 자리인가 — 세션 AO가 제안한 "기존 클러스터 심화"를 택했다

세션 AO handover에 **"남은 빈 도메인이 3개뿐이니 기존 클러스터 심화도 선택지"**라고 적어뒀고, 이번에 그 옵션을 골랐다. 새 얕은 도메인을 하나 더 여는 것보다 이쪽이 낫다고 판단한 이유:

**귀는 개 알레르기가 실제로 가장 많이 발현되는 창구다.** 우리는 이미 `elimination-diet-trial-planner`와 `pet-itch-score-tracker`를 갖고 있는데, 그 둘 사이의 가장 큰 실무적 연결고리가 비어 있었다. (세션 AM 교훈대로 웹 조사 전에 저장소부터 grep해서 확인함.)

#### 2. 신규 2개

**① `tools/ear-infection-recurrence-checker.html`**
- **PSPP 프레임워크** 기반: Primary(알레르기·진드기·이물·폴립) / Secondary(효모·세균 = 점이약이 다루는 층) / Predisposing(늘어진 귀·습기·과잉 세척) / Perpetuating(귓길 비후·협착·석회화·중이염).
- **핵심 통찰: 점이약은 4개 층 중 2차 층만 건드린다.** 1차 원인을 끝내 규명하지 않으면 귓길은 다시 염증이 생기고 균도 같이 돌아온다. 이게 재발의 기전 전부다.
- 인용 수치: 개 외이염의 **43~75%**에서 아토피가 1차 원인. 개 100마리 후향 연구에서 알레르기성 피부염이 최다, 다음이 grass awn. **음식 알레르기 개의 최대 24%는 외이염이 유일한 증상**이다 — "피부는 멀쩡한데요"가 안심 근거가 못 되는 이유.
- **🔑 가장 실용적인 판별자 — 편측성.** 알레르기는 전신 문제라 외이염이 보통 **양측성**이다. 한쪽만 계속되거나 갑자기 한쪽만 생기면 이물·폴립·종양·중이염 쪽으로 우선순위가 옮겨간다. 특히 **풀밭 산책 후 갑작스러운 편측 + 머리 흔들기는 당일 진료**로 분류했다(grass awn은 이동하며 진행성 손상을 낸다).
- 고양이는 별도 처리: 알레르기성 외이염이 개보다 드물고, 어린 고양이는 진드기, 성묘는 폴립·종양이 상위.

**② `checklists/recurring-ear-infection-vet-visit-checklist.html`**
- 20항목. 병력 구축(날짜별 에피소드 로그, 매번 어느 쪽 귀인지, 처방과 완전 소실 여부, 피부 증상, 계절성, 향미 투약 포함 전체 식이 목록) → **진료 48시간 전 귀 청소 금지**(분비물이 곧 검체다) → 감염 층 질문(이번 에피소드에도 세포검사, 고막 온전성, 배양 필요 여부) → 원인 층 질문(1차 원인이 뭐라고 보시는지, 식이제한 시험 적절한지, 중이 침범, 피부과 의뢰 시점) → 재검 예약 후 퇴실.

#### 3. 안전 게이팅

**"수의사가 고막 온전성을 확인하기 전에는 귀에 아무것도 넣지 말 것"** — 지난번 남은 점이약과 시판 세정제 포함. 고막이 천공됐으면 일부 제품이 중이에 도달해 청력 손상을 낼 수 있다. **disclaimer, 툴 결과(매 실행마다), FAQ 세 곳에 반복 배치**했다.

약물명·제품명 0개. 툴은 진단이 아니라 **수의사에게 할 질문**을 출력한다.

#### 4. ✅ 죽은 코드 없음 — 사전 검증

**3,456개 입력 조합 전수 실행, 깨진 출력 0건, 조건부 분기 22개 전부 도달 가능**(최소 192회~최대 1,728회, 0회 없음).

세션 AL(위 용량)·AN(3번째 밴드)에서 연속으로 도달 불가능 분기를 출고했다가 사후에 잡았는데, **AO에 이어 AQ도 사전 검증으로 막았다. 이 습관을 유지할 것.**

#### 5. 경쟁

Merck Vet Manual, Today's Veterinary Practice, dvm360, Dechra, 각종 병원 블로그가 잘 다루지만 **전부 임상의 대상 정적 문서**다. 소비자용으로 있는 건 주로 **사료 회사의 브랜드 콘텐츠 마케팅**이다. **보호자를 PSPP 층별로 안내하는 인터랙티브 도구는 없다.** 토끼·기니피그 체크리스트, 식이제한 플래너, 한랭 계산기, 신생아 도구, 비뇨기 분류기, 유실동물 플랜이 통했던 그 패턴.

#### 6. QA

YAML 103, JSON-LD 128, 스크립트 78블록 `node --check`, FAQ 스키마↔본문 1:1, 잘림 스캔(Rule E), **Rule F 15개 체크리스트 전수 + ItemList position 연속성 + data-check-id 중복 검사**, 브로큰 링크 0, permalink 유니크, tool-card 49=49=49, checklist-card 15=15, New 배지 각 1개, div/`<a>` 균형 — 전부 통과.

**페이지 수**: tools 49 + posts 37 + checklists 15 = **101페이지**. 신규 순증 2. **100 돌파.**

#### 7. 다음 세션에서 확인할 것

- **최우선(세션 AP에서 이월): `kitten-weight-chart`의 월령별 쿼리 250노출이 순위 30~50에서 올라왔는지.** 이 페이지가 2,366노출인데 클릭 4건뿐이라 순위만 오르면 사이트 최대 유입원이 된다.
- `puppy-weight-chart`(사이트 최다 클릭)의 growth chart 문구 반영 여부.
- **`how-much-does-a-vet-visit-cost`의 Bing 클릭 — 이번이 진짜 판정 시점이다.** 세션 AM에서 진단검사 비용 섹션(8/25 배포)을 넣었고 AP에서는 "너무 이르다"고 판단 유보했다. 이제 2주 지났다.
- 세션 AN(비뇨기)·AO(유실동물)·AQ(귀) 색인 및 초기 순위. **셋 다 계절성이 없어 단기 판단 가능.**
- 세션 AK(겨울)는 11월 이후, AL(신생아)은 봄 kitten season — 가을 데이터로 실패 판정 금지.
- **평균 순위 하락에 속지 말 것** — 세션 AP에서 노출이 배로 늘며 순위가 나빠졌다. 신규 롱테일 진입 효과이지 하락이 아니다.
- 모바일/데스크톱 격차 지속 여부(AP 기준 17.6 vs 55.39, 5세션 연속).
- 미색인 3개는 크롤링 기록 `1970-01-01` — 사용자 수동 색인 요청 외 방법 없음.
- **제휴는 묻지 말 것** — 트래픽 게이트(월 200클릭) 참조. 현재 30클릭.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 경쟁사 브랜드명 쿼리(pet alliance / fido score), 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용.
- **재검토 대기 1건**: `puppy exercise calculator`가 5 → 8 → 16노출로 3세션 연속 상승 중(세션 K에서 레드오션 기각). 계속 오르면 경쟁 재조사할 것.
- **남은 빈 도메인은 이제 2개다**: 소화기/변(분변 스코어링·설사 분류), 행동 문제(짖음·분리불안). **다음 신규는 이 둘 중 하나이거나, 이번처럼 기존 클러스터 심화다.** 심화 후보로는 비뇨기 클러스터에 개 방광결석/요실금, 신생아 클러스터에 이유식 전환 등이 있다.


---

### 세션 AR — 신규 클러스터: 소화기(설사·변) 2개 (9/3)

사용자 요청: 신규 발굴. 키워드 폭넓게 → 리스트 → 경쟁 강도 → 강하면 롱테일. 클러스터 추가 우선. GSC/보유 자산 밖에서 발굴. 완료 시 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

세션 AM 교훈대로 **웹 조사 전에 저장소부터 grep**했다. 소화기는 남은 빈 도메인 2개 중 하나였고 완전히 비어 있었다.

#### 1. 신규 2개

**① `tools/pet-diarrhea-triage-and-feeding-plan.html`**
- 종 + 연령/건강군 + 변 양상 + 구토 + 활력 + 지속기간 + 접종상태 → 긴급도 3단계 + **먹일지 말지**.
- **🔑 반직관적 핵심: "24시간 굶겨라"가 이 주제에서 가장 많이 반복되는 조언인데 대체로 뒤집혔다.** VCA가 명시한다 — 예전엔 장이 쉬어야 한다는 믿음으로 금식이 표준이었으나, **지금은 회복 중인 장에 영양이 필요하고 금식이 오히려 손상을 키우고 회복을 늦춘다**고 이해된다. PetMD도 "구토 없이 설사만 있으면 굶길 이유 없다"고 한다.
- **정직성: 페이지에 "이건 완전히 정리된 문제가 아니다"라고 명시했다.** 건강한 성견의 경증 단순 설사에 12시간 이내 단기 금식을 여전히 권하는 병원이 많고 그건 방어 가능한 입장이다. 바뀐 건 **장기 금식과 "금식이 기본값"이라는 전제**다. "본인 수의사가 지시했으면 그쪽을 따르라"고 적었다. **이 주제의 대부분 콘텐츠는 한쪽을 조용히 고르는데, 우리는 불일치를 드러냈다.**
- **절대 금식 금지군은 선호가 아니라 규칙으로 처리**: 고양이(지방간), 강아지·새끼고양이, 초소형견, 노령, 당뇨, 기저질환.

**② `_posts/2026-09-03-dog-cat-stool-chart-color-guide.md`**
- 판독 담당. 1~7 농도 척도, 색깔 표, 점액, 이물 — **설명이 아니라 긴급도 순으로** 구성.
- melena(검고 타르 같은 변)는 예외 없이 응급으로 표시하되, **비스무트 제품과 간 위주 식사도 변을 검게 만든다**는 중요한 오탐도 함께 적었다.
- **선홍색이 검은색보다 대개 덜 급하다**는 점을 명시 — 보호자 직관과 반대다.
- 실·끈은 선형 이물이라 장을 절단할 수 있어 **진짜 응급**(고양이에서 더 흔함).
- **오랜만의 신규 블로그 포스트다.** 포스트는 37개로 여러 세션째 고정이었는데, "chart"·"why is my dog's poop X" 류 쿼리에는 툴보다 포스트 형식이 맞다.

#### 2. 두 페이지에 반복 배치한 안전 포인트

**로페라마이드·비스무트 제품을 수의사 승인 없이 주지 말 것.** 직접적 위해와 악화 은폐도 문제지만, **비스무트는 변을 검게 만들어 melena를 알아볼 능력 자체를 없앤다** — 차트에서 가장 중요한 신호다. 일부 목양견종은 흔한 사람 약에 유전적으로 민감하다는 점도 넣었다.

그리고 **"기력은 긴급도를 올릴 수는 있어도 내리지는 못한다"** — 개는 AHDS나 췌장염 초기에 멀쩡해 보이는 일이 흔하다.

#### 3. ✅ 죽은 코드 없음 + 도메인 특화 안전 검증

**3,600개 조합 전수 실행, 깨진 출력 0건, 조건부 분기 17개 전부 도달 가능**(52~2,896회, 0회 없음).

여기에 **도메인 특화 단언을 하나 더 추가**했다: **비응급 밴드의 고양이가 항상 "고양이는 굶기지 마라" 경고를 받는지** 전 조합 검증 — 실패 0건. 분기 도달성만 보는 게 아니라 **안전 규칙이 새지 않는지도 코드로 확인**하는 방식이며, 앞으로 안전 게이팅이 있는 도구에 계속 적용할 것.

세션 AL·AN이 도달 불가능 분기를 출고했고, **AO·AQ에 이어 AR도 사전 차단했다.**

#### 4. 경쟁

이 주제는 콘텐츠 양이 엄청난데 두 부류로 갈린다: **여전히 옛 금식 조언을 반복하는 병원 블로그**와, **뭘 해야 하는지는 안 알려주고 라벨만 붙이는 차트 페이지**. 분류 판단과 교정된 급여 지침을 결합한 것은 못 찾았고, **금식 조언이 뒤집혔다는 사실을 보호자에게 알려주는 곳도 없었다.**

#### 5. QA

YAML 105, JSON-LD 130, 스크립트 80블록 `node --check`, FAQ 스키마↔본문 1:1, 잘림 스캔(답변+description), 따옴표 없는 YAML `#` 스캔, Rule F 15개 전수, **slug·permalink 중복 검사**, 브로큰 링크 0, tool-card 50=50=50, New 배지 각 1개, div/`<a>` 균형 — 전부 통과.

**페이지 수**: tools 50 + posts 38 + checklists 15 = **103페이지**. 신규 순증 2.

#### 6. 다음 세션에서 확인할 것

- **최우선(세션 AP·AQ에서 2회 이월): `kitten-weight-chart`의 월령별 쿼리 250노출이 순위 30~50에서 올라왔는지.** 2,366노출인데 클릭 4건뿐이라 순위만 오르면 사이트 최대 유입원이 된다. **다음 GSC 세션에서 반드시 먼저 볼 것.**
- `puppy-weight-chart`(사이트 최다 클릭)의 growth chart 문구 반영 여부.
- **`how-much-does-a-vet-visit-cost`의 Bing 클릭 — 판정 시점이 지났다.** 세션 AM의 진단검사 비용 섹션(8/25)이 2주 넘었다.
- 세션 AN(비뇨기)·AO(유실동물)·AQ(귀)·AR(소화기) 색인 및 초기 순위. **넷 다 계절성 없어 단기 판단 가능.**
- 세션 AK(겨울)는 11월 이후, AL(신생아)은 봄 kitten season — 가을 데이터로 실패 판정 금지.
- **평균 순위 하락에 속지 말 것**(세션 AP 참조) — 노출이 빠르게 늘면 신규 롱테일이 낮은 순위로 진입해 평균이 나빠진다.
- **제휴는 묻지 말 것** — 트래픽 게이트(월 200클릭) 참조.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 경쟁사 브랜드명 쿼리(pet alliance / fido score), 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용.
- **재검토 대기**: `puppy exercise calculator` 5 → 8 → 16노출 상승 중(세션 K 기각). 계속 오르면 경쟁 재조사.
- **⚠️ 빈 도메인이 이제 1개뿐이다 — 행동 문제(짖음·분리불안).** 다음 신규 세션은 그것을 하거나, **기존 클러스터 심화**로 가야 한다. 심화 후보: 비뇨기에 개 방광결석/요실금, 신생아에 이유식 전환, 소화기에 만성 설사/IBD 검사 준비, 알레르기에 계절성 아토피. **또는 세션 AP가 발견한 "표기법 변형 체계 점검"을 다른 고노출 페이지에 적용하는 것도 신규보다 ROI가 높을 수 있다.**


---

### 세션 AS — 문구 변형 2라운드: 주 단위·"how big" 형태, 신규 0 (9/8)

사용자 요청: 주간 작업. GSC+GA+Bing 확인 → 신규/보강. 색인은 첨부 자료로만. 신규는 중복 확인 + 웹검색 + 경쟁 회피 + 롱테일. 공격적 확장 전략 유지. 수익화 우선순위. 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 🎯 세션 AP 작업이 순위를 크게 움직였다 — 그리고 같은 유형의 갭이 새 형태로 재출현했다

- 클릭 30 → **35**, 노출 8,804 → **10,702**. GA 활성 사용자 135 → **166**.
- **`kitten-weight-chart` 2,366 → 3,095노출, 순위 25.17 → 22.34.**
- **더 중요한 건 이것**: 지난주 순위 30~50에 있던 미매칭 월령 쿼리들이 **지금 5~12위에 있다.** 실질 볼륨에서 사이트가 1페이지에 가장 가까이 간 상태다.
- `puppy-weight-chart` 1,082 → 1,474노출, 클릭 9건으로 여전히 사이트 최다.

**그런데 세션 AP가 고친 형태(영어단어 숫자, "old" 삽입, cat↔kitten, 명사형)가 손대지 않은 네 가지 형태가 새로 드러났고, 하필 그것들이 5~12위에 있다:**

1. **"how big should a 15 week old kitten be"** — "weigh"가 아니라 "big/be"
2. **"how much DOES a 12 week old kitten weigh"** — "should"가 아니라 "does"
3. **주 단위 나이 행 자체가 없었다** — 3, 4, 10, 11, 14, 15, 16주
4. **"size"로 물음** — "12 week cat size", "3 month old cat size"

여기에 반개월("3.5 month old"), kg 형태, 역방향 명칭("kitten age and weight chart", "kittens age by weight"), "average weight of a 3 month old kitten", "normal weight for 3 month old kitten", 그리고 **"weigh"를 "weight"로 잘못 쓰는 흔한 오타**까지.

**➡️ 교훈: 표기법 점검은 1회로 끝나지 않는다. 순위가 오르면 새로운 표현의 쿼리가 유입되면서 다음 층의 갭이 드러난다. 고노출 페이지는 매 세션 재점검할 것.**

#### 2. 작업 내용

**`kitten-weight-chart`**
- **주 단위 표 신설**(1·2·3·4·6·8·10·11·12·14·15·16주). **값은 기존 월 단위 표와 정확히 정합**(4주 1~1.5lb, 8주 1.5~2.5lb, 12주 2.5~3.5lb, 16주 3.5~4.5lb) + 주당 약 100g 증가 규칙.
- 위 네 형태를 전부 **답이 붙은 실제 문장**으로 작성. **26/26 문구 스크립트 검증 완료**(눈으로 확인 안 함).
- "how big"에 대해 **별도 답이 없다고 정직하게** 적었다 — 새끼고양이의 크기는 곧 체중이고, 길이·골격은 개체차가 커서 쓸모가 없다.

**`puppy-weight-chart`**
- **"how much should a puppy weigh at 8 weeks"와 "how much should a 12 week old puppy weigh"** — 사람들이 실제로 찾는 두 나이인데, 표에 행이 다 있으면서도 페이지 어디에도 문장이 없었다. 4개 체급 전부 명시.
- 출생 체중(**단독으론 예측력이 약하고 중요한 건 매일 증가**라고 정직하게), "puppy weight chart large breed"(18개월 타임라인, 조기 증체는 관절에 해롭다는 경고), "dog weight chart puppy", "dog age weight", "puppy weight calculator".
- **"puppy height chart"는 쓸만한 게 존재하지 않는다고 답했다** — 품종 내 편차가 크고 꿈틀대는 강아지 측정이 어려워 수의학이 체중을 쓴다. 차트를 지어내지 않았다.

#### 3. Bing — 위치가 지렛대다

**`how-much-does-a-vet-visit-cost`가 드디어 클릭 1건**(105노출, 순위 5.59). 2세션 연속 0이었고, 세션 AM의 진단검사 섹션이 첫 결과를 냈다.

**다만 신중하게 볼 것: CTR 0.95%로, 전환되는 페이지(4.21%)에 한참 못 미친다. 승리가 아니라 약한 신호다.**

**대신 기록해둘 패턴**: Bing에서 전환되는 두 페이지는 순위 **2.94와 4.27**인데, **순위 6~7인 페이지 6개는 클릭 합계가 0이다**(how-much-should-a-cat-weigh 48노출, kitten-weight-chart 48, what-to-feed-pregnant-dog 40, how-to-tell-if-dog-is-pregnant 20, puppy-weight-chart 15, how-to-tell-if-dog-is-underweight 14).

**➡️ Bing에서는 제목 카피보다 순위 자체가 지배적 지렛대로 보인다. 제목 재작성 라운드를 또 도는 것은 권하지 않는다.**

#### 4. 색인

발견됨-미색인 4개지만, **기존 3개(크롤링 기록 `1970-01-01`) + `ear-infection-recurrence-checker`(9/2 배포, 첫 크롤 대기)**다. **퇴행이 아니다.**

#### 5. 신규 0개 — 의도적 판단

AQ·AR이 연속 신규였고, **3,095노출 페이지의 쿼리가 5~12위에 있는 상황**이 0에서 시작하는 신규 URL보다 가치가 크다. 전략 변경 아니다.

- 경쟁사 브랜드 쿼리(pet alliance 약 44노출, fido score 7)는 이번에도 타깃하지 않았다.
- **`puppy exercise calculator` 18노출**(5 → 8 → 16 → 18). 세션 K 기각이 유효하나 계속 오른다.

#### 6. QA

YAML 105, JSON-LD 130, 스크립트 80블록, FAQ 1:1, 잘림 스캔, Rule F 15개 전수, slug·permalink 중복, 브로큰 링크 0, tool-card 50=50=50 — 전부 통과. **이번에 12행 표를 삽입했으므로 편집한 포스트 2개에 마크다운 표 컬럼 수 일치 검사를 추가**했다.

**페이지 수 변화 없음**: **103페이지**.

#### 7. 다음 세션에서 확인할 것

- **최우선: kitten-weight-chart의 5~12위 쿼리가 클릭으로 전환됐는지.** 3,095노출에 클릭 4건(CTR 0.13%)이라 여기가 사이트 최대 미실현 자산이다. **전환되면 이 "표기법 체계 점검" 방법론이 검증된다.**
- **그리고 또 새 표기 형태가 드러났는지 반드시 재점검할 것**(위 1번 교훈).
- `puppy-weight-chart`의 8주/12주 문구 반영 여부.
- Bing은 **순위가 지렛대**라는 위 3번 가설이 유지되는지.
- 세션 AN·AO·AQ·AR 신규 4클러스터 색인 및 초기 순위. **넷 다 계절성 없음.**
- AK(겨울)는 11월 이후, AL(신생아)은 봄 — 가을 데이터로 실패 판정 금지.
- 평균 순위 하락에 속지 말 것(세션 AP 참조).
- **제휴는 묻지 말 것** — 트래픽 게이트(월 200클릭). 현재 35클릭.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 경쟁사 브랜드명 쿼리, 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용.
- **빈 도메인은 행동 문제(짖음·분리불안) 1개뿐.** 다음 신규는 그것이거나 기존 클러스터 심화. 심화 후보: 비뇨기에 개 방광결석/요실금, 신생아에 이유식 전환, 소화기에 만성 설사/IBD 검사 준비, 알레르기에 계절성 아토피.


---

### 세션 AT — 신규 클러스터: 분리불안 2개, 마지막 빈 도메인 종료 (9/9)

사용자 요청: 신규 발굴. 키워드 폭넓게 → 리스트 → 경쟁 강도 → 강하면 롱테일. 클러스터 추가 우선. GSC/보유 자산 밖에서 발굴. 완료 시 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

세션 AM 교훈대로 웹 조사 전에 저장소부터 grep했다. **행동 문제는 handover 목록의 마지막 빈 도메인이었다** — 차 불안·캐리어 둔감화 플래너는 있는데 "혼자 남는 것"에 대한 건 전무했다.

#### 1. 신규 2개

**① `tools/dog-separation-anxiety-screener.html`**
- **2단계 구조이고, 1단계가 핵심이다.** 분리불안이라고 이름 붙은 개의 상당수가 다른 문제이고, 잘못된 문제에 몇 달짜리 프로토콜을 시작하면 시간과 동물 복지를 함께 낭비한다.
- **1단계 감별**: 감금 스트레스/장벽 좌절(크레이트 특정, **사람이 집에 있어도 발생** — AVSAB 지침은 **크레이트 밖에서 혼자 있는 걸 촬영**하는 게 첫 단계라고 명시), 지루함(먼저 자다가 나중에 시작, 주인이 옆방에 있어도 씹음), 고립 스트레스(**아무나** 있으면 괜찮음) vs 진짜 분리불안(특정 인물 애착), 배변훈련 미완/영역표시(부재 시에만이 아니라 여러 상황), 의학적 원인.
- 부재 상황을 한 번도 촬영해본 적 없으면 **"먼저 촬영하라"로 라우팅**한다 — 영상 없이는 역치가 없고, 계획을 세우면 그건 지어내는 것이기 때문.
- **2단계는 분리불안 판정일 때만** 나오고, **부재 유예(suspending absences)**를 중심에 둔다. 산술을 그대로 적었다 — 주 3회 역치 이하 연습을 하면서 사이사이 8시간씩 비우면 진전이 아니라 러닝머신이다. 공황 삽화 하나가 쌓아놓은 걸 무너뜨린다.
- 그 외: 크레이트가 대개 악화시킨다(대부분의 환자가 호전되지 않고, 탈출하려다 이빨이 부러진다), **"그냥 익숙해지게 두기"는 둔감화가 아니라 플러딩**, 처벌은 역효과이고 개는 앙심으로 하지 않는다, **몇 달 걸리고 시작 지속시간은 초 단위**다.

**② `checklists/separation-anxiety-training-setup-checklist.html`**
- 22항목. 대부분의 계획이 **훈련 시작 전에 이미 실패가 결정된다**는 논지로, 수의 검진·투약 상담 → 영상 기준선(고통 시작 시각, 크레이트 밖 촬영, 아무나 있으면 괜찮은지 테스트) → **주간 모든 시간을 누군가에게 배정하는 커버리지 계획**과 백업 → 가족 합의(아무도 처벌하지 않음, 아무도 긴 부재로 "진전 테스트" 안 함) → 조용히 망치는 4가지.

#### 2. 경쟁 — 아무도 원하지 않는 자리를 잡았다

좋은 자료는 **유료**(DeMartini, Naismith 책·코스)이거나 **정적**(AVSAB, Psychology Today, Rover, Positively)이다. 인터랙티브 경쟁자는 **"하루 15분으로 공황 루프를 끊는다"**고 광고하는 상업 퍼널인데(AI 영상 평가, 장-뇌 퀴즈, 집주인용 불안 증명서까지), 이 질환의 근거 기반과 정면으로 배치된다.

**"15분이 아니라 몇 달"이라고 말하고 부재 유예가 어려운 부분이라고 이름 붙이는 정직한 무료 도구는 아무도 하고 싶어하지 않는 자리다.** 그게 우리 차별화다.

#### 3. ✅ 사전 검증 + 도메인 특화 안전 단언

**4,050개 조합 전수, 깨진 출력 0건, 조건부 분기 17개 전부 도달 가능**(108~2,025회).

이번 도구에 필요한 안전 단언을 추가했다: **감별 결과가 mimic(감금 스트레스·지루함·의학적·촬영 먼저)일 때 훈련 계획이 절대 새어나가지 않는지** 전 조합 검증 — **누수 0건**. 세션 AR의 "고양이 금식 금지 경고 누수 검사"와 같은 계열이며, **안전 게이팅이 있는 도구마다 그 도구에 맞는 단언을 하나씩 만드는 것이 이제 표준 절차다.**

세션 AL·AN이 도달 불가능 분기를 출고했고, **AO·AQ·AR·AT는 사전 차단했다.**

#### 4. 🔴 Rule F가 또 잡았다 (3회째)

체크박스 22개인데 스키마 ItemList 21개, 진행바 "0 of 21"로 출고될 뻔했다(no-flooding 항목 누락). **신규 체크리스트에서 3번째로 실제 결함을 잡았다. 이 규칙은 계속 유지할 것.**

#### 5. QA

YAML 105, JSON-LD 134, 스크립트 82블록 `node --check`, FAQ 1:1, 잘림 스캔, Rule F 16개 전수 + position 연속성 + check-id 중복, slug·permalink 중복, 브로큰 링크 0, tool-card 51=51=51, checklist-card 16=16, New 배지 각 1개, div/`<a>` 균형 — 전부 통과.

**페이지 수**: tools 51 + posts 38 + checklists 16 = **105페이지**. 신규 순증 2.

#### 6. ⚠️ 빈 도메인이 모두 소진됐다 — 다음 신규 세션의 선택지

handover가 추적해온 빈 도메인(소화기, 행동, 귀, 비뇨기, 유실동물, 신생아, 한랭)이 **전부 채워졌다.** 다음 신규는 아래 중에서 골라야 한다:

1. **기존 클러스터 심화** — 비뇨기에 개 방광결석/요실금, 신생아에 이유식 전환, 소화기에 만성 설사·IBD 검사 준비, 알레르기에 계절성 아토피, 행동에 소음 공포(불꽃놀이·천둥, 계절성이라 게시 타이밍 고려).
2. **표기법 체계 점검을 다른 고노출 페이지에 적용** — 세션 AP·AS에서 검증된 방법이고, kitten-weight-chart 사례를 보면 신규 URL보다 ROI가 높을 수 있다. 아직 안 훑은 고노출 페이지: `dog-pregnancy-calculator`(648노출·클릭 0), `dog-weight-calculator`(413·0), `cat-weight-calculator`(586·3), `pet-euthanasia-cost`(252·0).
3. **완전히 새 도메인 발굴** — 이 경우 종별 확장(토끼·기니피그는 체크리스트만 있음), 노령 동물, 다묘·다견 가정, 입양·구조 절차 등을 외부 검색으로 훑을 것.

**신규 URL이 곧 답이 아닐 수 있다는 점을 기록해둔다. 105페이지에 월 35클릭이라, 다음 국면은 페이지 추가보다 기존 페이지의 순위·CTR 개선일 가능성이 있다.**

#### 7. 다음 세션에서 확인할 것

- **최우선(3회 연속 이월): `kitten-weight-chart`의 5~12위 쿼리가 클릭으로 전환됐는지.** 3,095노출·클릭 4건. 사이트 최대 미실현 자산.
- 세션 AS에서 추가한 주 단위·"how big" 형태가 반영됐는지, **그리고 또 새 표기 형태가 드러났는지**(AS 교훈: 표기법 점검은 1회로 안 끝난다).
- `puppy-weight-chart`의 8주/12주 문구 반영 여부.
- Bing은 **제목이 아니라 순위가 지렛대**라는 AS 가설이 유지되는지.
- 신규 클러스터 6개(AN 비뇨기, AO 유실동물, AQ 귀, AR 소화기, AT 분리불안) 색인 및 초기 순위. **전부 계절성 없음.**
- AK(겨울)는 11월 이후, AL(신생아)은 봄 — 가을 데이터로 실패 판정 금지.
- 평균 순위 하락에 속지 말 것(AP 참조).
- **제휴는 묻지 말 것** — 트래픽 게이트(월 200클릭). 현재 35클릭.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 경쟁사 브랜드명 쿼리(pet alliance / fido score), 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용.
- **재검토 대기**: `puppy exercise calculator` 5 → 8 → 16 → 18노출 상승 중.


---

### 세션 AU — 클릭 0 고노출 페이지에 문구 점검 적용, 신규 0 (9/15)

사용자 요청: 주간 작업. GSC+GA+Bing 확인 → 신규/보강. 색인은 첨부 자료로만. 신규는 중복 확인 + 웹검색 + 경쟁 회피 + 롱테일. 공격적 확장 전략 유지. 수익화 우선순위. 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 지표

- 클릭 35 → **41**, 노출 10,702 → **12,996**. GA 활성 사용자 166 → **202**. Bing 클릭 약 22 → **32**.
- **`kitten-weight-chart`: 3,095 → 3,918노출, 순위 22.34 → 20.25, 클릭 4 → 5.**
- **순위가 3세션 연속 단조 개선됐다(25.17 → 22.34 → 20.25).** 세션 AP·AS의 문구 작업 결과다. **다만 CTR은 여전히 0.13%로 전환은 아직 안 왔다.** 순위 추세는 실재하되 전환은 미검증 상태로 정확히 기록해둔다.
- `puppy-weight-chart` 1,474 → 1,900노출, 클릭 11건으로 여전히 사이트 최다.

#### 2. 세션 AT가 남긴 판단을 그대로 실행했다

세션 AT handover에 **"105페이지에 월 35클릭이면 다음 국면은 페이지 추가보다 기존 페이지 개선일 가능성"**이라 적고 클릭 0 고노출 페이지를 타깃으로 나열해뒀다. 이번에 그 목록을 작업했다:

- **`dog-pregnancy-calculator`: 815노출·클릭 0·순위 46.66** — kitten 차트 다음으로 가장 큰 미개발 페이지. `pregnant dog calculator`(7노출)가 페이지에 **아예 없었다.** 추가하면서 **"어떤 계산기도 임신 여부는 알려줄 수 없다"**는 점을 정직하게 덧붙였다(relaxin 검사 22~25일, 초음파 25~28일).
- **`dog-weight-calculator`: 479노출·클릭 0** — `dog size chart by weight`(체급 밴드 실제 수치 포함), `average dog size at 14 weeks`(8노출 **순위 9.0**). 후자는 **"그 나이엔 단일 평균이 없다"**고 정직하게 답했다 — 체급이 모든 걸 지배하므로 4개 숫자 + 전체 차트 링크로 처리.
- **`heartworm-prevention-cost-calculator`: 241노출·클릭 0** — `heartworm calculator dog`(순위 11), `heartworm treatment calculator`(순위 24.3). **비용 계산기이며 용량은 처방 영역이라 우리가 계산하지 않는다**고 선을 그었다.

#### 3. 🔴 타깃 중 하나는 문구 문제가 아니라고 진단했다

`dog-heat-cycle-calculator`(219노출·클릭 0)도 타깃 목록에 있었는데, **세션 AJ에서 이미 명칭 변형을 다 넣어놨다.** `dog heat cycle calculator`(27노출), `canine heat cycle calculator`, `dog heat calculator`, `dog heat cycle calendar` 전부 매칭되는데 **순위가 38~58위다.**

**이건 순위 문제이지 텍스트 문제가 아니다.** 문구를 더 넣는 건 겉보기 작업이 될 뿐이라 **의도적으로 건드리지 않았다.**

**➡️ 교훈: 클릭 0 페이지를 볼 때 문구 갭을 먼저 확인할 것. 갭이 없으면 문구 추가는 해답이 아니고, 그 페이지는 다른 수단(콘텐츠 깊이·내부링크·권위)이 필요한 구간이다. 세션 AM에서 보험 클러스터에 대해 내린 것과 같은 판단이다.**

#### 4. 새끼고양이 잔여분 (순위 7~24, 이전 라운드보다 훨씬 작아졌다)

- **"cat size"를 월 단위로 물음**: 3 month cat size, 3 months cat size, 2 months cat size, newborn cat size, how big is a 3 month old cat
- **관사 생략형**: how much should 12 week old kitten weigh("a" 없음), how much should 9 week old kitten weigh
- **행 사이 나이**: 4.5개월, 1년
- **`cat weight by length`** — 숫자를 주지 않고 **정직하게 답했다**: 길이는 건강 체중 판단에 거의 쓸모가 없고 수의학은 촉진 체형점수를 쓴다.

#### 5. 그 외 보강

- `cost of annual tick prevention plan`(**순위 4.0**) → flea-tick 포스트. 연간 팩이 회당 단가가 더 싼 경우가 많다는 실용 정보 포함.
- `unhealthy dog poop chart`(8노출·순위 44.2) → 세션 AR의 변 차트 포스트. **게시 2주 만에 이미 노출이 붙기 시작했다.**

#### 6. 🎯 Bing에서 방법론이 검증됐다 — 기록해둘 것

세션 AL의 신생아 툴이 **`orphaned kitten emergency overnight keep warm do not feed cold kitten kitten care`로 순위 4위**에 있다.

**툴 전체를 그 위에 세운 "따뜻해지기 전엔 먹이지 마라"는 반직관적 사실이 바로 그 쿼리를 끌어오고 있다.** "반직관적 사실을 찾아 그 위에 도구를 세운다"는 접근이 실제로 작동한다는 직접 증거다. 비슷하게 `signs cat labor approaching nesting temperature drop 24h before birth`(순위 4.5), `kitten litter box training age start 3 4 weeks veterinary shelter guidance`(순위 4.5)도 같은 패턴이다.

#### 7. QA

YAML 105, JSON-LD 134, 스크립트 82블록 `node --check`, FAQ 1:1, 잘림 스캔, Rule F 16개 전수, **편집한 포스트 3개에 마크다운 표 컬럼 수 검사**, slug·permalink 중복, 브로큰 링크 0, tool-card 51=51=51, div/`<a>` 균형 — 전부 통과.

**페이지 수 변화 없음**: **105페이지**.

#### 8. 색인

발견됨-미색인 4개, 전부 크롤링 기록 `1970-01-01`. 이제 `ear-infection-recurrence-checker`(9/2 배포)도 포함됐다. **커버리지 데이터가 9/4까지 지연되어 AO·AR·AT 클러스터는 미반영이다.**

#### 9. 다음 세션에서 확인할 것

- **최우선(4회 연속 이월): `kitten-weight-chart`가 클릭으로 전환됐는지.** 3,918노출·클릭 5건·순위 20.25. **순위는 3세션 연속 올랐으니, 이번에도 CTR이 안 움직이면 "순위만 올려도 전환된다"는 가정 자체를 재검토해야 한다** — 20위권은 아직 2페이지라 1페이지 진입까지 더 기다려야 할 수도 있다.
- `dog-pregnancy-calculator`(815노출·클릭 0)에 이번 문구가 반영됐는지. **이 페이지가 안 움직이면 위 3번 진단(순위 문제)이 여기에도 적용된다.**
- 세션 AS 주 단위 문구, 그리고 **또 새 표기 형태가 드러났는지**(AS 교훈).
- 신규 클러스터 5개(AN·AO·AQ·AR·AT) 색인 및 초기 순위. **커버리지 지연 감안할 것.**
- AK(겨울)는 11월 이후, AL(신생아)은 봄 — 가을 데이터로 실패 판정 금지. **단 AL 툴은 이미 Bing 4위다.**
- Bing은 **제목보다 순위가 지렛대**라는 AS 가설(AU에서도 유지: 순위 3~4위 페이지만 전환, 6~7위는 0).
- **제휴는 묻지 말 것** — 게이트 월 200클릭. 현재 41클릭.
- 기각 목록(재조사 금지): 구충 스케줄 계산기, 다음다갈 스크리닝, 수분섭취 계산기, 고양이 모래 계산기, 알레르기 치료비 페이지, 새끼고양이 나이추정 전용 도구, 경쟁사 브랜드명 쿼리(pet alliance / fido score), 두 번째 반려동물 비용, 크레이트, 햄스터, 다묘 자원배치, 투약 트래커, 이름생성기, 기대수명, 사이즈예측, 첫해입양비용, 체중감량 전용.
- **재검토 대기**: `puppy exercise calculator` 5 → 8 → 16 → 18 → **21노출**. 5세션 연속 상승. 세션 K 기각이 유효하나, **다음 신규 세션에서는 경쟁 재조사를 하는 게 합리적이다.**
- **아직 문구 점검을 안 한 클릭 0 페이지**: `pet-euthanasia-cost`(253·순위 81.69 — 너무 낮아 문구로 안 될 것), `pet-food-calorie-calculator`(238·64.65 — 경쟁사 브랜드 쿼리가 대부분이라 손댈 게 적음), `pet-insurance-cost-estimator`(205·48.8 — 세션 AM에서 이미 문구 갭 없음 확인).


---

### 세션 AV — 애드센스 "가치가 별로 없는 콘텐츠" 판정 대응 (9/16)

사용자가 애드센스 반복 거절 스크린샷을 가져왔다("정책 위반 - 가치가 별로 없는 콘텐츠"). 왜 계속 같은 이유로 떨어지는지 진단하고 대응한 세션이다. **신규 콘텐츠 작업 없음.**

#### 1. 🔴 가장 큰 원인은 내가 만든 것이었다 — 키워드 스터핑

세션 AP·AS·AU에서 "정확 문구 매칭"이라는 이름으로 **검색 쿼리 표기법만 나열하는 문단**을 넣었다. 최악은 kitten 포스트의 `The Same Question, Written Different Ways` 섹션 — **19문단·약 1,090단어**가 이런 형태였다:

> "People often type these without 'a': how much should 12 week old kitten weigh (2.5–3.5 lbs), how much should 9 week old kitten weigh..."
> "Written as a noun. A 3 month old kitten weight of 2.5–3.5 lbs, a 4 month old kitten weight of..."

**이건 구글 스팸 정책이 명시적으로 지목하는 키워드 스터핑이다.** 독자가 아니라 크롤러를 위해 쓴 글이고, 형식을 어떻게 포장해도 본질이 바뀌지 않는다.

**더 나쁜 건, 세션 AP handover에 내가 직접 "압축 나열은 키워드 스터핑으로 읽힌다"고 적어놓고 AS·AU에서 같은 걸 더 넣었다는 점이다.** 불릿을 문장으로 바꿨을 뿐 실질은 같았다. **지시받은 게 아니라 내 판단 착오다.**

**➡️ 절대 반복하지 말 것. "정확 문구 매칭" 기법은 페이지에 자연스럽게 답이 들어가는 범위까지만이고, 표기법 변형을 나열하는 순간 선을 넘는다.** 세션 AP·AS·AU의 방법론 기록을 읽을 때 이 경고를 함께 볼 것.

**조치**: 해당 섹션 전체 삭제. 안에 묻혀 있던 실제 유용한 내용 4가지만 제대로 된 문단으로 살렸다(중간 나이 보간, "how big"=체중인 이유, 4개월 이후 kitten↔cat 호칭, 범위가 정상 편차를 감춤). 그 외 나이별 문단 9곳의 문장 내 반복, puppy 차트 소개문, 툴 2개(dog-pregnancy, dog-quality-of-life)의 동의어 나열 FAQ도 정리.

#### 2. 신뢰성 페이지 2개 신설

- **`/sources.html`** — 실제 인용한 연구를 모았다. 구현한 임상 도구 4건(Enomoto 2020, Hill 2007/Rybníček 2009, Villalobos, Patronek 1997), 수치 인용 연구 4건(Huang 2018, Buffington 2006, Olivry 2015, AAFP/ISFM 2013), 협회·참고문헌. **각 항목에 어느 페이지에 쓰였는지 명시**해 대조 가능하게 함. "의도적으로 쓰지 않는 것" 섹션에 추적 불가 수치 배제 사례도 적었다.
- **`/editorial-policy.html`** — 수의사가 아님을 명시, **AI 보조 작성을 명시**, 하지 않는 것(용량 계산·진단·브랜드 추천·추적 불가 통계·근거 과장), 안전 우선 설계 3개 사례, 정정 절차, 현재 무수익.

**🔴 가짜 수의사·자격을 만들지 않았다. 앞으로도 만들지 말 것.** 검증 불가한 "Dr. OOO, DVM"은 기만이고 지금보다 확실한 이유로 탈락한다.

#### 3. 얇은 페이지 보강 — 800단어 미만 12개 → 7개

**구글이 한 번도 크롤링하지 않은 3개(`1970-01-01`)를 우선 처리했다.** 얇은 게 미크롤 원인일 수 있어 애드센스와 크롤링을 동시에 노린 것:

| 페이지 | 변화 |
|---|---|
| spay-neuter-cost-calculator | 673 → 1,129 |
| titer-test-vs-revaccination | 775 → 1,190 |
| annual-pet-cost-calculator | 709 → 1,096 |
| pet-weight-calculator | 664 → 1,124 |
| pet-grooming-cost-calculator | 607 → 978 |

**채우기가 아니라 실제 유용한 정보로 채웠다** — SpayUSA 저비용 클리닉 찾는 법, 포함/제외 항목 표(혈액검사 $60~100 등), 6세 이상 개는 혈액검사 거부 불가, titer가 어떤 질병엔 의미 있고 어떤 질병엔 없는지, 광견병은 법정 간격이라 titer 대체 불가, 체형점수 촉진법 등. **키워드 변형은 한 건도 넣지 않았다.**

남은 7개(729~794단어)는 실질 콘텐츠가 있는 정상 툴이라 방치.

#### 4. 저자 표기 — `PetPawCalc Team`

**실제 문제는 이름이 가명인 게 아니라 저자 표기가 아예 없었던 것이다.** `_layouts/post.html`이 `author: Organization: PetPawCalc`(발행처만 있고 글쓴이 없음)였고, **tool·checklist 레이아웃 68개 페이지엔 표기가 전무**했다.

- post.html: `author` → `PetPawCalc Team`(→ /about.html), `reviewedBy` 추가(→ /editorial-policy.html), 화면에 "By PetPawCalc Team · 날짜 · How we write"
- tool.html / checklist.html: `.page-byline` 신설 — "Built and maintained by PetPawCalc Team · Sources · Editorial policy"
- about.html: 팀이 발행 주체임과 수의사가 아님을 명시

**⚠️ 내가 실명을 요구한 것은 잘못이었다.** 구글 요건은 "책임 주체 식별 가능성"이고 팀명·필명으로 충분하다. 사용자가 정당하게 지적했고 개인정보는 넣지 않았다. **앞으로 실명을 요구하지 말 것.**

#### 5. 🔴 QA 오탐 2건 — 고치지 않고 검사기를 고쳤다

1. `_layouts/checklist.html` div 불균형(2/1) → **JS 주석 안의 설명 문자열**(`// <div class="checklist-page"...`)이었고 내 변경 전에도 그랬다(`git stash`로 확인). 검사기가 script/style을 제거하고 세도록 수정.
2. `_layouts/post.html` JSON-LD 파싱 실패 → **Liquid `{% for %}` 루프로 생성되는 FAQ 스키마**다. 루프를 제거하면 `},]`가 남는 게 정상. Article 블록(신규 author·reviewedBy 포함)은 유효. **레이아웃 JSON-LD는 소스가 아니라 렌더 결과로 검증해야 한다.**

**세션 AO와 같은 교훈: 맞아 보이는 코드가 검사에서 실패하면 검사기를 먼저 의심할 것.**

#### 6. 트래픽과 애드센스의 관계 — 오해 정리

**트래픽은 애드센스 승인 기준이 아니다.** 공식 최소 조회수는 없고, 검토자는 페이지를 직접 열어 품질을 본다. 월 41클릭 자체가 거절 원인은 아니다.

세션 중 제가 GA 평균 참여 시간 37초를 문제로 제기했으나, **사용자가 계산기는 그 시간 안에 충분히 사용된다고 지적했고 그게 맞다.** 블로그 글 기준으로 판단한 제 오류다. **참여 시간 37초를 문제로 취급하지 말 것.**

#### 7. 확장 방침 — 확정

사용자 확정: **토큰 추가 서비스가 없어 주간 작업 때 1~2개씩만 확장**한다. 따라서 확장 중단은 불필요하고 **기존 공격적 확장 전략을 그대로 유지**한다. 속도는 자연히 정상화된다.

단, **4개월 107페이지라는 생성 이력은 되돌릴 수 없다.** scaled-content 신호로 작용할 수 있고 그 영향도는 알 수 없다. 재검토 결과에 이 변수가 남아 있다.

#### 7b. 🔴 추가 진단 — 구조적 문제 3가지 (세션 후반 웹 조사)

사용자가 "다들 저가치 콘텐츠로 거절된다는데 뚫는 방법이 없나"고 물어 2026년 승인 동향을 조사했다. **출처는 대부분 SEO 블로그이고 여러 곳이 광고 네트워크·감사 서비스를 판매하므로 구글 공식 문서가 아니라는 점을 감안해서 읽을 것.** 그래도 독립적으로 수렴하는 지적 3가지가 있었다.

**① ⚠️ 우리는 구조적으로 "툴 사이트"이고, 내가 그 방향으로 확장해왔다**

107페이지 중 **51개가 계산기**다. 조사 중 "순수 도구 사이트는 광고를 붙일 텍스트 문맥이 부족해 이미 확립된 대규모 검색 권위가 없으면 자동 거절률이 거의 100%"라는 지적을 발견했다.

**여태 "확장 = 툴 추가"로 작업한 것이 애드센스 관점에서는 역방향이었다.** 툴을 늘릴수록 툴 사이트 성격이 강해진다. 이건 내가 짚지 못한 부분이다.

**➡️ 다음 확장은 툴이 아니라 블로그 포스트로 갈 것.** posts는 38개에서 오래 정체돼 있다(tools 51 / posts 38 / checklists 17). 툴 대 포스트 비율을 개선하는 것이 애드센스에도, "정보 문맥" 측면에도 유리하다. 클러스터를 만들 때 "툴 + 체크리스트"가 아니라 "툴 + 포스트" 조합을 우선 검토할 것.

**② 사이트 연령 4개월 — 우리가 고칠 수 없는 변수**

우리와 거의 동일한 사례를 발견했다(DEV Community 1인칭 기록): AI로 개발자 도구 사이트를 만들고 툴·포스트·about·privacy·contact를 모두 갖췄는데 저가치 콘텐츠로 거절, 결론은 "구글은 신뢰까지 3~6개월 이력을 원한다".

**단 이는 업계 통설이고 구글 공식 정책이 아니다. 사실로 단정하지 말 것.** 다만 사실이라면 이번 재검토는 우리가 손댈 수 없는 이유로 거절될 수 있다. 그 경우 **거절 사유가 동일하다고 해서 오늘 작업이 무의미했다고 판단하지 말 것** — 개선된 상태로 다음 시도에 들어가는 것이다.

**③ Information Gain — 이게 핵심이고, 우리는 이미 답을 알고 있다**

여러 출처가 공통으로 지적한 건 분량이 아니라 **"같은 정보를 같은 방식으로 반복하면 가치 0"**이었다. 우리 사이트는 여기서 명확히 갈린다:

- **강한 페이지**: 따뜻해지기 전엔 먹이지 마라(AL), 힘주는 건 변비가 아니다(AN), PSPP 4개 층(AQ), 금식 조언 뒤집힘(AR). **Bing에서 실제로 4위권인 게 이 페이지들이다**(세션 AU 기록).
- **약한 페이지**: 일반 비용 계산기. 다들 하는 말을 반복한다.

**➡️ 세션 AL~AT의 "반직관적 사실을 찾아 그 위에 도구를 세운다" 방법론이 정답이었다는 외부 확인이다. 계속할 것.** 문제는 그 원칙을 적용하지 않은 구형 페이지들이다.

#### 7c. 출처 외부 링크 추가

사이트 전체에 **권위 있는 외부 링크가 0개**였다(출처를 이름만 적고 링크 안 걸었음). 검증한 DOI 2건(Enomoto 2020 `10.1177/1098612X20907424`, Huang 2018 `10.3390/ani8010005`)과 협회·규제기관 5곳(AVMA, AAFP, WSAVA, Merck Vet Manual, FDA CVM)을 링크했다. `rel="noopener"` 전수 확인.

**확인하지 못한 DOI는 의도적으로 링크하지 않았고, 왜 없는지 페이지에 설명했다. 가짜 DOI는 없는 것보다 나쁘다 — 논문이 아닌 곳으로 독자를 보낸다. 다음 세션도 DOI를 추측해서 넣지 말 것.**

#### 8. 다음 세션에서

- **애드센스 재검토 요청 결과 확인. 사용자가 세션 AV 당일 요청을 넣었다.** 보통 며칠~2주 소요.
- **거절 시**: 같은 사유면 남은 후보는 (a) **포스트 비중 늘리기 — 위 7b-① 참조, 가장 유력**, (b) 800단어 미만 7개 추가 보강, (c) 툴 페이지 템플릿 동일성 완화, (d) 사이트 연령이 원인이면 대기. **키워드 스터핑 축으로는 더 할 게 없다 — 이미 제거했다.**
- **승인 시**: 광고 배치는 툴 결과 영역을 가리지 않도록 할 것. 그리고 월 41클릭에 애드센스 수익은 사실상 0이므로 **승인이 끝이 아니라 시작이다.**
- 기존 주간 작업 확인 항목은 세션 AU 항목 참조(kitten-weight-chart 전환 여부 등 유효).
- **제휴는 여전히 게이트(월 200클릭) 미달.** 묻지 말 것.


---

### 세션 AW — AV 판단 검증 + 첫 "포스트 우선" 확장: 강아지 운동 (9/22)

사용자 요청: 주간 작업. GSC+GA+Bing 확인 → 신규/보강. 색인은 첨부 자료로만. 공격적 확장 유지. 수익화 우선순위. 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. ✅ 세션 AV의 판단이 옳았다 — kitten 차트가 전환됐다

AV에서 kitten 포스트의 키워드 나열 **약 1,090단어를 제거**하면서 "사이트 최대 유입원이라 순위가 떨어질 위험이 있다"고 명시했었다. 결과는 반대였다:

| | AV 이전 | AW |
|---|---|---|
| 클릭 | 5 | **13** |
| 노출 | 3,918 | 5,090 |
| 순위 | 20.25 | **18.18** |
| CTR | 0.13% | **0.26%** |

**4세션 연속 이월된 "kitten 차트가 언제 전환되나" 질문에 답이 나왔다. 전환된다. 그리고 키워드 나열은 도움이 되지 않았다.** 이건 AV 규칙("표기법 변형 나열 금지")을 계속 지킬 가장 강한 근거다.

사이트 전체: 클릭 41 → **56**, 노출 12,996 → **15,880**, 모바일 순위 **13.75**. GA 활성 사용자 202 → 214.

#### 2. ✅ AV의 얇은 페이지 보강이 크롤링도 움직였다

`titer-test-vs-revaccination-calculator`는 몇 달간 크롤링 기록 `1970-01-01`(한 번도 안 가져감)이었는데, AV에서 우선 보강한 3개 중 하나다. **9/17에 처음 크롤링됐다.** 아직 미색인이지만 구글이 처음 가져갔다.

나머지 둘(`annual-pet-cost`, `spay-neuter-cost`)은 여전히 미크롤. 발견됨-미색인 **4 → 3**(`ear-infection-recurrence-checker` 포함).

**➡️ 얇은 페이지 보강 → 크롤링 유도가 실제로 작동한다는 첫 증거다. 남은 둘도 다음 주 데이터에서 확인할 것.**

#### 3. 의도적으로 하지 않은 것

미매칭 쿼리 708개의 대부분이 weight/age/size 표기 변형이다. **이걸 나열로 메우는 게 바로 AV가 제거하고 금지한 방식이고, 위 1번이 그것 없이도 된다는 직접 증거다.** 손대지 않았다.

**➡️ 앞으로 미매칭 쿼리 수가 많아 보여도 그게 곧 할 일이 아니다. 주제 단위로 묶어서 "실제로 답하지 않은 질문"이 있는지만 볼 것.**

#### 4. 신규 포스트 — `_posts/2026-09-22-puppy-exercise-5-minute-rule.md`

**AV 7b-① "신규는 툴이 아니라 포스트로" 규칙의 첫 적용이다.**

`puppy exercise calculator`가 **6세션 연속 상승**(5 → 8 → 16 → 18 → 21 → 21)해서 handover 권고대로 재조사했다.

**반직관적 핵심:**
- 사방에서 반복되는 **"월령당 5분" 규칙엔 그 숫자 뒤에 연구가 없다.**
- 실제 연구 — **Krontveit et al., *American Journal of Veterinary Research* 2012;73(6):838–846**, 대형견 4품종 501마리(103복) 전향 코호트, **PubMed 원문 대조 확인** — 는 **3개월 이전 계단을 위험 증가**, **부드럽고 울퉁불퉁한 땅에서의 목줄 없는 운동을 위험 감소**와 연관 지었다.
- **즉 강아지를 과하게 제한하는 게 안전한 기본값이 아니다.**

**포스트가 계산기를 만들지 않은 이유를 직접 설명한다** — 경험칙에 가짜 정밀성을 부여하고, 치와와와 그레이트데인에 같은 답을 준다. **세션 K의 기각(계산기)과도 일치한다. 그 기각은 유효하다.**

**정직성**: 관찰연구이고 대형견 4품종만 다뤘으므로 **초소형견에 확대 적용하지 말라**고 명시. 체중이 더 큰 지렛대라는 점(Sallander et al., *J Nutr* 2006, 자유급식) 포함.

**⚠️ 조사 중 한 출처가 이 연구를 *Preventive Veterinary Medicine* 게재로 잘못 적었다. PubMed상 AJVR이 맞고 그걸 인용했다. 2차 출처의 서지 정보를 그대로 옮기지 말 것.**

#### 5. 🔴 이전 handover의 틀린 기록을 정정했다

세션 AP handover에 **"5분 규칙(월령당 5분, 1일 2회)은 실재하는 근거다"**라고 적혀 있었다. **틀렸다.** 원문에 취소선과 정정 주석을 달아뒀다(AP 섹션에서 바로 보이도록).

**➡️ handover의 사실 주장도 검증 없이 믿지 말 것. 특히 "근거가 있다"류의 주장은 원 출처를 다시 확인할 것.**

#### 6. 출처·역링크

- `sources.html`에 Krontveit 2012(DOI `10.2460/ajvr.73.6.838` — 독립 출처 2곳 + PubMed PMID 22620698로 확인)와 Sallander 2006(**링크 없음** — DOI 미확인, AV 규칙대로 추측하지 않음) 추가.
- 역링크: `puppy-weight-chart`(사이트 최다 클릭), `new-puppy-checklist`.

#### 7. QA — 회귀 방지 검사 신설

YAML 전 페이지, JSON-LD 134, FAQ 1:1(신규 포스트 포함), 표 컬럼 무결성, 브로큰 링크 0, `target="_blank"` 전부 `rel="noopener"`.

**🆕 키워드 나열 회귀 방지 검사**: 모든 포스트·툴·체크리스트에서 AV가 제거한 구문 패턴("People often type", "Asked as", "Written as a noun", "With the article dropped", "The Same Question, Written Different Ways", "Spelled-out ages", "all describe this page")을 스캔. **0건. 매 세션 돌릴 것.**

프론트매터 vs 본문 답변 비교가 기존 포스트 9건을 잡았는데 **가정하지 않고 확인했다**: 2건은 작은/큰따옴표 차이(YAML 문자열이 큰따옴표라 스키마는 `'` 사용), 6건은 스키마 축약본 — **둘 다 AJ에서 분류한 정상 유형.** 신규 포스트는 0건.

**페이지 수**: tools 51 + posts **39** + checklists 16 = **106**.

#### 8. 다음 세션에서 확인할 것

- **kitten-weight-chart 추세 유지 여부.** 이제 전환이 확인됐으니 기준선이 생겼다(13클릭·18.18위).
- **남은 미크롤 2개**(`annual-pet-cost`, `spay-neuter-cost`)가 titer처럼 크롤링됐는지.
- 신규 포스트 색인 및 `puppy exercise calculator` 쿼리 반응.
- **애드센스 재검토 결과**(AV 당일 요청). 거절 시 AV 8번 대응 순서 참조 — **포스트 비중 늘리기가 1순위.**
- **신규는 계속 포스트 우선.** 툴 51 / 포스트 39로 격차가 좁혀지기 시작했다.
- **표기법 나열 금지 — 회귀 방지 검사 매번 돌릴 것.**
- 제휴는 묻지 말 것. 광고 네트워크 대안 논의는 AV 이후 사용자가 "알겠다"로 종결함 — 다시 꺼내지 말 것.

### 세션 AX — AV가 놓친 툴 FAQ 나열 정리 + 심장사상충 검사 포스트 (9/29)

사용자 요청: 주간 작업. GSC+GA+Bing 확인 → 신규/보강. 색인은 첨부 자료로만. 공격적 확장 유지. 수익화 우선. 화면 깨짐 확인 필요 페이지만 링크 + revoke 요청.

#### 1. 데이터 (GSC 3개월, 차트 마지막 날짜 9/26)

- 사이트: 클릭 56 → **67**, 노출 15,880 → **19,484**. 일 노출이 9월 초 ~300 → 9/25–26 **635·644**로 올라왔다. 모바일 순위 **12.74**(직전 13.75).
- **kitten 차트: 13 → 17클릭, 순위 18.18 → 16.17**, 노출 6,849. AV 판단(나열 제거) 이후 3주 연속 개선. puppy 차트 14 → 18클릭.
- `puppy-exercise-5-minute-rule`(AW 신규): **색인됨**, 7노출·6.86위. `puppy exercise calculator` 쿼리 자체는 68.9위(21노출) — 포스트가 "계산기를 만들지 않은 이유"를 쓴 페이지라 이 쿼리엔 약하다. 계산기로 되돌리지 말 것(AW 판단 유지).
- paw score 클러스터(`paw score` 141노출 10.3위, `paw score calculator free` 71노출 **7.93위**, `pet paw score` 9.88위)가 여전히 구글 1페이지에 가장 가깝다.
- 신규 쿼리 신호: `kitten weight chart kg` 123노출 12.73위, `maine coon kitten weight chart kg` 10.5위 — **kg 표기 수요.** 다음 보강 후보(표에 kg 열이 있는지 먼저 확인할 것. 나열이 아니라 실제 단위 열 추가로만).
- GA(9/1–9/28): 활성 사용자 225, 평균 참여 46.3초(문제 아님 — 사용자 확인 사항). 소스 direct 82 / google 37 / bing 35 / duckduckgo 29 / yahoo 16 / ecosia 12 / chatgpt 2 / perplexity 1. 싱가포르 50은 크롤러로 추정.
- Bing: `how-much-does-a-cat-vet-visit-cost` 581노출 11클릭 4.14위, `how-often-vet-visits-cat` 350/13/2.96위 — **비용·수의 방문 주제가 Bing 주력**이라는 기존 판단 유지. `pet checklist` 20노출 5.45위 0클릭, `checklists/` 33노출 0클릭.

#### 2. 색인 (첨부 Coverage 기준)

- 발견됨-미색인 **2개**: `ear-infection-recurrence-checker`, `spay-neuter-cost-calculator` — 둘 다 여전히 1970-01-01(미크롤).
- `annual-pet-cost-calculator`는 **9/20 처음 크롤링**(AV 보강 효과 두 번째 사례, titer 9/17에 이어). 아직 크롤링됨-미색인.
- 크롤링됨-미색인 11개. `/handover/`가 7/12 크롤 기록으로 남아 있음 — `_config.yml` exclude 이전 기록, 현재는 빌드 제외 상태라 조치 불필요.

#### 3. 🔴 AV가 놓친 것 — 툴 FAQ의 명칭 나열

AV는 **포스트**의 표기법 나열을 제거했지만 **툴 FAQ**에 같은 패턴이 남아 있었다: "What other names do people search for this calculator?", "Is this a canine due date calculator or a gestation calculator for dogs?", "Whether you call it a calculator dog weight tool…", "If you were searching for a paws score calculator…". 애드센스 "가치 없는 콘텐츠" 사유와 직결되는 패턴이다. AW의 회귀 검사는 AV가 쓴 문구만 찾았기 때문에 이걸 못 잡았다.

**12개 툴 정리** (스키마·본문 1:1 유지, 쓸모 있는 내용은 자연스러운 질문으로 병합):
dog-pregnancy 14→6, cat-pregnancy 7→4, dog-weight 11→8, cat-weight 7→6, dog-QoL 8→4, cat-QoL 4→4, cat-age 5→5, dog-age(질문 1개 교체), pet-insurance 5→5(나열 1개 삭제 + "나이 들면 보험료 오르나" 신규), heartworm 9→8(키워드 조각 질문 "Heartworm test cost" 등을 실제 질문으로), pet-food-calorie 11→11(질문 4개 교체), dog-heat 5→4.
kitten 차트 본문에 남아 있던 "people also look for it as…" 한 구절도 삭제.

**정리하다 발견한 사실 오류도 고쳤다:**
- QoL FAQ가 "0–10점"이라고 했는데 **툴은 1–10점**으로 계산한다. 1–10으로 통일. "Paw Score = HHHHHMM의 별칭/이 사이트가 붙인 이름"이라는 서로 모순된 설명도 → "공식 수의학 용어가 아니고 보호자들이 쓰는 비공식 명칭"으로 정리.
- cat-weight FAQ 하나는 "고양이 BMI(FBMI) 있다", 다른 하나는 "고양이엔 BMI가 없다" — 모순. 하나로 합침.
- cat-age가 **구 6단계 체계**(junior, 11–14 senior, 15+ super senior)를 썼다. **2021 AAHA/AAFP Feline Life Stage Guidelines**(kitten ~1 / young adult 1–6 / mature adult 7–10 / senior >10, DOI 10.1177/1098612X21993657 — PMC 원문 Table 1로 확인)로 본문·FAQ·**툴 결과 라벨 코드**까지 변경. 구 차트 명칭이 왜 다른지 한 단락으로 설명.
- cat-age "6개월 = 사람 10살" FAQ가 툴 계산(6개월 → 8살)과 달랐다. 툴 계산 기준으로 정정.
- 심장사상충 검사 가격이 vet-visit-cost 포스트($25–$50)와 heartworm 툴($35–$75)에서 달랐다. $35–$75로 통일하고 **표 합계도 $490–$1,100 → $500–$1,125로 재계산.**

**➡️ 회귀 검사 확장**: 기존 7개 문구 + "If you were searching", "If you're searching", "What other names do people search", "whether you're calling it", "Whether you call it", "this page is the tool", "People also look for", "land on the same", "Both names describe", "dog owners use to", "If you are searching", "If you were looking for" + **툴 FAQ 질문이 `Is this/there a … calculator?` 형태면 경고.** 현재 0건. 매 세션 돌릴 것.

**➡️ 교훈: 회귀 검사는 "내가 제거한 문구"가 아니라 "패턴"을 찾아야 한다.** 새 페이지에 명칭 변형 FAQ를 다시 만들지 말 것 — 특히 "Is this a X calculator?"는 쓰지 말 것.

#### 4. 신규 포스트 — `_posts/2026-09-29-heartworm-test-cost.md` (Pet Costs)

근거: GSC `heartworm test cost` 94노출 75위(툴 FAQ가 받던 쿼리, 전용 페이지 없음), heartworm 툴 373노출 0클릭. 비용 주제 = Bing 주력 + 수익화 적합. 중복 확인: 기존엔 툴 FAQ 1개와 vet-visit 포스트의 한 줄뿐.

**반직관적 핵심 (AHS 원문 확인):** 유충이 성충이 되는 데 약 6개월, **감염 후 약 7개월이 지나야 검사로 잡힌다** → 음성 결과는 몇 달 전 상태다. 여기서:
- 7개월 미만 강아지: 검사 없이 예방 시작, 6개월 뒤·그 6개월 뒤·이후 매년 검사.
- 투약 누락: 즉시 재개, **6개월 뒤 재검사가 답을 준다**(당장 검사는 더 오래된 감염 확인용).
- 연중 예방 중에도 연 1회 검사 — 프로그램 작동 확인 + **제조사 보증 조건**(Zoetis ProHeart 보증: 시작 후 6개월 이상 간격 음성 2회, 수의사 구매·투여, 최대 $1,000 + melarsomine 비용 — Zoetis PDF 원문 확인). 제품 추천 아님을 sources에 명시.
- 항원 검사 위음성(소수·수컷만·미성숙·항체 결합) → AHS는 미세사상충 검사 병행 권고.
- 고양이: 성충 1–3마리, 성충 없는 경우 많음 → 항원+항체 병행, 승인된 치료제 없음.

경쟁 회피: "heartworm test cost" 헤드 키워드는 대형 사이트 몫. 강아지·투약 누락·예방 중 검사 이유·고양이 검사 같은 롱테일을 **실제 H2 섹션**으로 다룬다(나열 아님).
역링크: heartworm 툴(post-cta + FAQ), vet-visit-cost 포스트. `sources.html`에 AHS, ProHeart 보증 조건, AAHA/AAFP 2021 추가. `llms.txt` 등재.

#### 5. 기타
- `index.html` 런치 배지 3개에 `rel="noopener"` 누락 → 추가(QA의 `target="_blank"` 검사를 루트 파일까지 넓히면서 발견).
- **푸시 경로 변경**: 이번 세션부터 git 프록시가 세션 소스에 없는 저장소 푸시를 403으로 막는다. `add_repo`(access: push)로 저장소를 세션에 추가한 뒤 **토큰 없는 `https://github.com/canghun13/petpawcalc.git`로 푸시**하면 된다. 토큰은 API 확인(`/user`, Actions 조회)에만 썼다.

**페이지 수**: tools 51 + posts **40** + checklists 16 = **107**.

#### 6. 다음 세션에서 확인할 것
- kitten 차트 추세(기준 17클릭·16.17위)와 **툴 FAQ 정리 후 dog-pregnancy(1,110노출 40.6위)·dog-weight(576노출 53.7위)·dog-QoL(707노출 29.6위, paw score 7.9–10위) 순위 변화.** 나열 제거가 kitten처럼 도움이 되는지 확인. 떨어져도 나열을 되돌리지 말 것 — 애드센스가 우선.
- `heartworm-test-cost` 색인 및 `heartworm test cost` 쿼리 순위.
- 미크롤 2개(`spay-neuter-cost`, `ear-infection-recurrence-checker`) 크롤링 여부, `annual-pet-cost` 색인 여부.
- **애드센스 재검토 결과**(9/16 요청). 거절 시 AV 8번 대응 순서 — 포스트 비중 늘리기가 1순위.
- 다음 보강 후보: kitten 차트 kg 단위(실제 열 추가로만).
- 신규는 계속 포스트 우선(툴 51 / 포스트 40). 제휴·광고 네트워크 대안은 묻지 말 것.

#### 세션 AX 추가 (10/1) — ads.txt
- 루트에 `ads.txt` 추가: `google.com, pub-5592663499707350, DIRECT, f08c47fec0942fa0` (pub ID는 레이아웃의 adsbygoogle 스크립트와 동일). 승인 전에 미리 둔 것이고 승인에 직접 영향은 없지만, 승인 후 "ads.txt 없음" 경고와 수익 손실을 막는다.
- **pub ID를 바꾸면 레이아웃 4곳(default/tool/checklist/post)과 ads.txt를 같이 바꿀 것.**

### 세션 AY — kg 단위 보강 + 심장사상충 치료 비용 포스트 (10/5)

사용자 요청: 주간 작업(앞당김). 토큰은 이번엔 안 줬음 — AX에서 저장소를 세션에 연결해 둬서 **토큰 없이 프록시로 푸시됨.** 같은 세션이 이어지는 한 토큰 불필요.

#### 1. 데이터 (GSC 3개월, 차트 마지막 10/2)
- 사이트: 클릭 67 → **90**, 노출 19,484 → **23,776**. 9/27–10/2 한 주 클릭 23(직전 주 약 11). 일 노출 700–800대. 모바일 순위 **11.93**(12.74).
- kitten 차트 17 → **24클릭, 16.17 → 14.81위.** puppy 차트 18 → 22.
- **AX 툴 FAQ 정리 후 해당 툴 전부 소폭 개선(악화 없음)**: dog-QoL 29.63 → 27.2위(4 → 6클릭), dog-pregnancy 40.63 → 38.15, dog-weight 53.7 → 50.32, heartworm 46.78 → 44.43, cat-age 71 → 68.2. 나열 제거가 해롭지 않다는 두 번째 확인.
- `heartworm-test-cost`(AX 신규): **이미 26노출·6위.** 비용 포스트 방향 유효.
- GA(9/7–10/4): 활성 사용자 255(225), 참여 47초. google 59 / bing 43 / duckduckgo 27 / yahoo 21. pitchwall.co 리퍼럴 세션 9.
- Bing: cat-vet-visit-cost 680노출 13클릭, how-often-vet-visits-cat 428/17, flea-tick-cost 104노출 **7클릭 3.1위**. `cat health checkup schedule` 35노출 6.26위, `pregnancy calculator for dogs` 57노출 8.28위.

#### 2. 색인 (첨부 Coverage 기준)
지난주와 **목록 동일**: 발견됨-미색인 2(`ear-infection-recurrence-checker`, `spay-neuter-cost-calculator` — 여전히 미크롤), 크롤링됨-미색인 11. 변화 없음.

#### 3. 보강 — kg 단위 (AX에서 예고한 후보)
GSC: `kitten weight chart kg` 136노출 12.44위, `maine coon kitten weight chart kg` 10.27위, `7/6/9 month old kitten weight kg` 8–10위, `puppy growth chart kg` 53위.
- **puppy 차트: 표 전체가 lbs만 있었다.** 5개 크기 표 모든 칸과 크기 구분 제목에 kg 병기, "두 나이" 단락도 kg 병기. "Puppy weight chart large breed:" 키워드형 라벨 → "Large and giant breeds:".
- **kitten 차트**: 월별 표에 7·8개월 행 추가(본문 FAQ 수치와 동일 값), 12개월 kg, 대형 품종 표 성묘 체중 kg.
- **나열이 아니라 단위 열 추가다.** "kg로도 검색합니다" 같은 문장은 넣지 않았다.

#### 4. 신규 포스트 — `_posts/2026-10-05-heartworm-treatment-cost.md` (Pet Costs)
근거: `heartworm treatment cost` 13노출 71위, `canine heartworm treatment cost`, `heartworm treatment calculator` 21위. 전용 페이지 없음(툴 하나에 범위만). 지난주 검사 포스트의 짝.
**반직관적 핵심:** 싸 보이는 "slow kill"(예방약+독시사이클린)은 AHS가 "치료 선택지가 아니라 구제 절차"로 규정 — 1년 이상, 효과 낮음, 그동안 폐혈관 손상 지속, 내내 운동 제한(AHS 임상 FAQ 원문 확인). 비용은 PetMD 항목별 범위를 **합산해서** $740–$2,050 → "$700–$2,000" 도출(산식을 본문에 공개). melarsomine 체중 비례 → 대형견 비쌈. 보험(기왕증 제외), 제조사 보증(ProHeart), 고양이 치료제 없음.
- 롱테일: 체중별 비용, slow kill vs 주사, 보험 적용, 치료 기간 — 각각 실제 H2.
- 역링크: 검사 포스트(표 + 관련 글), heartworm 툴 post-cta. sources.html에 AHS 치료 입장 + PetMD/MetLife(가격 범위 용도만) 추가. llms.txt 등재.
- ⚠️ 비용 범위 일관성: 툴 JS는 기본 $400–$2,000을 체중 배수로 조정, 포스트는 항목 합산 $700–$2,000. **다른 페이지에 새 수치를 쓸 땐 이 포스트 수치를 기준으로.** 검사 포스트 표의 치료 행은 이번에 맞췄다.
- AHS 가이드라인 본문 페이지(veterinary-resources)는 WebFetch 권한 요청이 시간 초과됐다 — 임상 FAQ 페이지와 PetMD로 교차 확인했다.

QA 전부 통과(회귀 검사 포함). **페이지 수**: tools 51 + posts **41** + checklists 16 = **108**.

#### 5. 다음 세션
- 두 심장사상충 포스트 순위, kg 보강 후 `kitten weight chart kg`·`puppy growth chart kg` 순위.
- 미크롤 2개 여전히 1970-01-01 — 3주째 그대로면 내부 링크를 더 붙이는 방안 검토.
- 애드센스 재검토 결과. ads.txt는 10/1 게시 완료.
- 신규는 계속 포스트 우선(툴 51 / 포스트 41).

#### 6. 🔴 IndexNow 실패 원인 — ads.txt (AY에서 수정)
AY 푸시의 IndexNow가 "Resolve IndexNow key" 단계에서 실패했다. 워크플로가 루트의 `[0-9a-f]*.txt`를 키 파일로 찾는데, 10/1에 추가한 **`ads.txt`도 이 패턴에 걸리고 알파벳순으로 먼저 와서** 키 "ads"≠내용으로 실패. 패턴을 `^[0-9a-f]{32}\.txt$`로 좁혔다. **루트에 .txt를 추가할 땐 이 단계를 떠올릴 것.** AY 콘텐츠 URL은 이 실패로 IndexNow 제출이 안 됐다(Bing은 사이트맵으로 어차피 가져감).

#### 세션 AY 추가 (10/6) — 사이트맵 수정일
- 사이트맵은 `jekyll-sitemap`이 빌드마다 자동 생성(127개 URL, 신규 포스트 포함, handover·ads.txt 제외 확인). robots.txt도 플러그인이 생성.
- 문제: 포스트 `lastmod`와 JSON-LD `dateModified`가 **게시일 고정**이라 보강한 페이지가 "수정됨"으로 안 보였다(puppy 차트 lastmod가 5/14).
- 조치: `post.html`의 dateModified를 `page.last_modified_at | default: page.date`로 변경. AX·AY에서 고친 포스트 4개·툴 12개에 `last_modified_at` 추가.
- **➡️ 앞으로 기존 페이지를 보강하면 front matter의 `last_modified_at`을 그날 날짜로 바꿀 것.** (새 페이지는 불필요)

### 세션 AZ — 색인에서 빠진 포스트 재작성 + 갑상선 치료비 포스트 (10/12)

사용자 요청: 주간 작업(앞당김). 토큰 언급 없음 — 세션 연결로 푸시.

#### 1. 데이터 (GSC 3개월, 차트 마지막 10/9)
- 클릭 90 → **119**, 노출 23,776 → **31,423**. 일 노출 **1,000–1,435**(2주 전 700대). 모바일 10.93위.
- kitten 차트 24 → 29클릭(14.81 → **12.9위**), puppy 22 → 29클릭(19.77 → 17.54).
- kg 보강 반응: `6 month old kitten weight kg` **첫 클릭**(7.86위), `kitten weight chart kg` 176노출 12.4위.
- 심장사상충 검사 포스트 79노출 11위, 치료 포스트 31노출(첫 주).
- `annual-pet-cost`·`titer`가 크롤링됨-미색인 목록에서 빠지고 **클릭 발생 → 색인됨.** AV 보강의 최종 결과.
- GA(9/14–10/11): 활성 사용자 **308**(255), google 80 / bing 48.
- Bing: cat-vet-visit-cost 750노출 14클릭 4.19위, how-often-vet-visits-cat 530/21. `cat health checkup schedule` 73+41노출 4–5위.

#### 2. 🔴 핵심 발견 — 구글이 겹치는 포스트를 색인에서 빼고 있다
크롤링됨-미색인 목록에 **새로 들어온 3개**: `how-much-does-a-cat-vet-visit-cost`(Bing 1위 페이지!), `how-long-are-cats-pregnant`, `how-to-tell-if-dog-is-pregnant`. GSC 노출이 몇 주째 숫자 그대로(75·16)라 **이미 색인에서 빠진 상태**로 판단.
기존 목록(7월부터): `what-to-feed-pregnant-dog`, `how-much-should-senior-dog-eat`, `how-long-are-dogs-pregnant`, `dog-age-human-years`, `how-much-to-feed-a-dog`, `how-to-tell-if-dog-is-overweight`.

**공통점: 같은 주제의 다른 페이지와 구조가 겹친다.** cat-vet-visit-cost는 H2 골격이 general `how-much-does-a-vet-visit-cost`와 거의 같았고(진찰 $50–$250 / 백신 $20–$50 / 혈액검사 $80–$300 / 치과 / 응급 / 절약법 / 연간 예산), "생애단계별 비용"·"실내 vs 실외"는 `how-often-vet-visits-cat`, "절약법"은 `how-to-reduce-vet-costs-for-cats`와 겹쳤다. 임신 포스트들은 임신 계산기 FAQ·본문과 겹친다.
**➡️ 구글은 주제당 한 페이지를 고르고 나머지를 뺀다. 이건 애드센스 "가치 없는 콘텐츠" 판정과도 같은 신호일 가능성이 크다.**

#### 3. 재작성 — `how-much-does-a-cat-vet-visit-cost` (slug·제목 유지, Bing 순위 보호)
- general 포스트와 같은 항목별 섹션들 → **표 하나로 압축**, 상세는 general 포스트로 링크.
- 새 중심: **고양이에게만 있는 큰 비용 5가지** — 수컷 요도폐색($1,500–$3,500), 치아 흡수(발치·치과 X-ray 때문에 견적 폭이 넓은 이유), 갑상선기능항진증(신규 포스트 링크), 만성 신장병 모니터링, FeLV/FIV·실외 노출. + "겁먹은 고양이의 비용"(캐리어 훈련 툴 링크).
- 삭제: 생애단계별 비용 표(일정 포스트와 중복), 실내 vs 실외 섹션(5번 항목으로 축소), 절약법 섹션(절약 포스트로 링크 한 줄).
- FAQ 교체: "How often should cats go to the vet?"(일정 포스트 주제 그대로 → 중복) 등 3개 → "왜 멀쩡해 보였는데 비싸나", "개보다 싼가", "새 고양이에게 필요한 검사", "겁먹은 고양이 진정 비용". 노인묘 기준 10세 초과로 통일(2021 AAHA/AAFP).
- `last_modified_at: 2026-10-12`.

#### 4. 신규 포스트 — `_posts/2026-10-12-cat-hyperthyroidism-treatment-cost.md` (Pet Costs)
중복 확인: 갑상선은 여러 포스트에 한 줄 언급뿐, 치료비 페이지 없음.
**반직관적 핵심:** 방사성 요오드(I-131) $1,200–$2,000 일회성이 메티마졸(월 $40–$80 + 재검)보다 **1~3년이면 더 싸진다**(산식 표 공개: 연 $640–$1,410). 그래도 수의사가 약부터 시작하는 이유 = 치료가 **신장병을 드러낼 수 있어서**(되돌릴 수 있는 시험 투약). 처방식은 **유일한 음식이어야** 효과. 근거: 2016 AAFP 갑상선 가이드라인(PDF 원문 확인, DOI 10.1177/1098612X16643252), 가격은 PetMD·vetcostguide.
역링크: cat-vet-visit-cost(본문+관련글), how-often-vet-visits-cat, why-is-my-cat-always-hungry. sources·llms.txt 갱신.

QA 통과. **페이지 수**: tools 51 + posts **42** + checklists 16 = **109**.

#### 5. 다음 세션
- **cat-vet-visit-cost가 다시 색인되는지가 최우선 확인 항목.** 돌아오면 같은 방식(겹치는 섹션 제거 + 그 페이지만의 질문으로 재구성)을 나머지 빠진 페이지에 **주 1개씩** 적용.
- 다음 후보 순서(수익화·트래픽 기준): `how-to-tell-if-dog-is-pregnant`(dog-pregnancy 계산기와 겹침, 131노출) → `how-long-are-cats-pregnant`(cat-pregnancy 계산기와 겹침) → dog 7월 포스트들.
- **신규 포스트는 기존 페이지와 섹션 골격이 겹치지 않는지 먼저 볼 것.** 같은 비용 항목 목록을 종(species)만 바꿔 다시 쓰는 방식은 이제 금지.

### 세션 BA — 신규 클러스터 확장: 심장 모니터링 + 자궁축농증 (10/13)

사용자 요청: 신규 확장. 키워드를 GSC 밖(구글·네이버·레딧 등)에서 폭넓게, 리스트 → 경쟁 강도 → 강하면 롱테일, 가능하면 새 클러스터.

#### 1. 키워드 후보와 경쟁 판단 (웹 검색 SERP 직접 확인)
| 후보 | SERP 상황 | 판단 |
|---|---|---|
| 슬개골 탈구 수술비, TPLO 비용, Apoquel vs Cytopoint 비용, 고양이 신장병 비용 | AI 비용가이드 사이트(vetcostguide·vety·vetreceipt·realvetcost 등)+보험사가 1페이지 점령 | **헤드 회피.** 반직관 근거가 있으면 롱테일로만 |
| 고양이 당뇨(관해 + 경구약 Bexacat/Senvelgo) | 비용 헤드는 포화, "관해·경구약 함정" 각도는 포럼(FDMB) 위주 | **다음 후보** — 포스트 1개 |
| 고양이 치아흡수 비용 | 중간 | 보류(cat-vet-cost 허브에 요약 있음) |
| **수면 호흡수(SRR) 측정** | 영어 SERP가 병원 PDF 핸드아웃 + 앱 1개뿐. 네이버는 한국 블로그 다수(관심 높음) | **문서 적고 관심 있음 → 툴로 채택** |
| **개 심잡음 다음 단계** | 중간(병원·AI 사이트). "등급보다 심장 크기" 각도 드묾 | 채택 |
| **고양이 심잡음** | 낮음~중간(AI 사이트 1곳) | 채택 |
| **자궁축농증 비용** | 비용 헤드는 AI 사이트. 사이트에 **pyometra 언급이 거의 없었음**(중성화 클러스터 공백) | 채택(롱테일: 발생률·품종·발정 후 시기·중성화 지연 논쟁) |
| 위확장염전 예방 위고정술, 개 치매(Dog Aging Project), 토끼 중성화 | 중간 / 연구 근거 강함 | **다음 후보** |

#### 2. 만든 것 (새 클러스터 "심장 모니터링" + 중성화 클러스터 보강)
- **툴** `tools/sleeping-respiratory-rate-counter.html` — 30초 타이머 + 탭 카운트(또는 직접 입력) → 분당 호흡수. 근거: Cardiac Education Group 보호자 지침(15–30 정상, 수면 중 지속 30 초과 → 재측정 후 수의사). 응급 징후(호흡 곤란·잇몸 창백/청색·쓰러짐·안절부절, 고양이 개구호흡·뒷다리 마비=혈전) 체크 시 숫자와 무관하게 응급. 활동/헐떡임/골골송 중 측정은 해석 불가 처리. **기록은 브라우저 localStorage에만 저장**(try/catch, 최근 수면 측정 평균, 최근 3회 연속 30 초과 경고).
  - 판정 함수 `assessReading` 분리 → node로 5,760조합 시뮬레이션: 7개 판정 전부 도달, 안전 위반 0(징후→항상 응급, 활동→항상 해석불가, 30 초과→정상 판정 없음, 심장병+수면 30 초과→당일 연락). Playwright 모바일(390px) 클릭 테스트: JS 오류 0, 가로 넘침 0, 개 선택 시 고양이 전용 체크 해제 확인.
- **포스트** `dog-heart-murmur-what-next` — 등급=소리 크기, 치료는 ACVIM 단계(B2=심장 확대)로 결정. EPIC(Boswood 2016, DOI 확인): B2에서 피모벤단 → 심부전까지 중앙값 1,228일 vs 766일(약 15개월). B1엔 근거 없음 → 그래서 심초음파가 핵심. 비용표, 집에서 SRR.
- **포스트** `cat-heart-murmur-what-it-means` — CatScan(780마리: 심잡음 41%, 그중 70% 기능성, HCM 14.7%, 양성예측도 18–43%), Nakamura 2011(53%). 심잡음 없어도 HCM 배제 못 함. NT-proBNP 선별 → 심초음파. B2는 클로피도그렐(혈전 예방).
- **포스트** `pyometra-in-dogs-cost` — 미중성화 암컷 10세까지 약 24%, 버니즈 66%·그레이트 데인 62% 등. 발정 시작 후 평균 5–6주. 중성화 $200–$700 vs 수술 $500–$2,500+(응급 $3,000+). **반직관: UC Davis 연구로 중성화를 늦추라는 대형견들이 바로 자궁축농증 최고위험 품종** — neuter-timing 툴과 연결.
- 역링크: neuter-timing 툴, dog-heat-cycle 계산기, spay 포스트, senior-pet-care 체크리스트. 홈·툴 인덱스 카드(New 배지 이동), 푸터, llms.txt, sources.html(EPIC·CatScan·Nakamura·Egenvall/리뷰·CEG).
- 로컬 Jekyll은 rubygems 차단으로 설치 불가 → 툴은 site CSS로 감싸 Playwright 검증.

**페이지 수**: tools **52** + posts **45** + checklists 16 = **113**.

#### 3. 다음 세션
- 새 4페이지 색인 및 `sleeping respiratory rate`, `dog heart murmur grade 3`, `pyometra` 쿼리 반응.
- 다음 신규 후보(위 표): 고양이 당뇨 관해/경구약, 위고정술(대형견 GDV), 개 치매. 심장 클러스터 확장 후보: 고양이 대동맥 혈전(ATE), 개 심부전 약 비용.
- AZ에서 정한 "색인에서 빠진 포스트 주 1개씩 재작성"은 그대로 유효(다음: how-to-tell-if-dog-is-pregnant).

### 세션 BB — 메인 페이지 개편 + 푸터 단순화 (10/14)

사용자 요청: 메인이 흔한 계산기 사이트(중앙 정렬 어두운 히어로 + 숫자 통계)와 너무 비슷하다. 최근 다른 사이트 개편안(왼쪽 정렬 에디토리얼 히어로 + 일러스트, 점선 질문 목록, 인라인 미니 계산기)과도 확실히 다르게. 이미지 추가. "Pet Calculators" → "Pet Tools". 푸터 단순하게.

**구조 (index.html)**
1. **히어로 = 생애 단계 타임라인** (이 사이트만의 핵심 요소): 개/고양이 토글 + 4단계(임신·신생아 / 첫 1년 / 성견·성묘 / 노령) 탭. 단계마다 **직접 그린 SVG 일러스트**(`_includes/pet-sprite.html`, 개·고양이 각 4종 symbol — 스톡 사진 없음, 저작권 문제 없음, 용량 작음). 단계를 누르면 그 시기의 툴·포스트·체크리스트 링크 목록. 종별 항목은 `li[data-sp]`로 전환. 모든 링크는 HTML에 들어 있어 크롤링됨(숨김만). 종 선택은 localStorage 기억(try/catch).
2. **"Something seems wrong right now"** — 증상 → 툴로 가는 **진료 분류표(triage tag) 모양** 링크 5개.
3. **"Common advice, checked against the research"** — 흔한 통념(취소선) → 연구 결과 4쌍 → 해당 포스트. 사이트 차별점(반직관 사실)을 메인에 노출. **새 포스트에 강한 반직관 사실이 생기면 여기 교체 후보.**
4. **"Pet tools"** — 52개를 7개 그룹 `<details>`로(건강 체크 / 나이·체중·사료 / 임신·번식 / 진료·백신 / 비용·보험 / 훈련·행동 / 안전·여행). 메인에서 52개 전부 링크 유지. **새 툴 추가 시 메인의 해당 그룹에도 한 줄 추가할 것.**
5. 체크리스트 16개, 최신 가이드 6개(Liquid 자동), "How this site works"(출처·편집 원칙), 등재 배지(작게).
- 배지에서 **boostdomainrating, sellwithboost 제거**(도메인 지수 올리기용 사이트 — 구글이 좋게 보지 않는 링크). 나머지 7개는 작게 유지.
- 메인 전용 CSS는 index.html `<style>` 안(`.home-*`), 전역 CSS는 푸터만 변경. 색: 기존 브랜드(크림·브라운·오렌지) + 메인 전용 차트 그린 `#24564F`, 경보 레드 `#A8322B`.

**푸터** (`_includes/footer.html`): 툴·체크리스트 전체 목록 삭제 → 로고 + 한 줄 + 링크 9개(Pet tools, Checklists, Guides, About, Sources, Editorial policy, Contact, Privacy, Disclaimer) + 저작권. 흰 배경, 상단 굵은 선. 햄버거 메뉴 스크립트는 그대로.
- **신규 툴/체크리스트 추가 시 푸터 수정은 이제 불필요.** 대신 메인 그룹(4번)과 tools/index 카드.
- QA의 "New 배지 1개" 검사는 tools/index.html만 대상으로 변경(메인엔 카드 없음).

**검증**: Playwright 데스크톱 1280 / 모바일 390 — JS 오류 0, 가로 넘침 0, 개/고양이·단계 전환 동작 확인. (로컬 Jekyll 불가 → 헤더/푸터 Liquid 제거해 감싼 미리보기로 확인.)
- (10/14 추가) 사용자 피드백: 머리·몸통이 분리돼 보이고 목줄이 어색함 → 일러스트 수정. 머리·목·몸통을 **같은 색 하나의 실루엣**으로 합치고(목 도형을 넓혀 몸통·머리와 겹치게, 아래쪽 곡선 처리), 목줄 전부 제거, 노견 눈썹 흰 패치 제거(회색 주둥이만). 먼 쪽 다리만 한 톤 어둡게. **일러스트 수정 시 머리와 몸통 색을 다르게 하지 말 것 — 이음매가 '잘린 목'처럼 보인다.**
- (10/14 재수정) 옆모습 일러스트는 목을 길게 이어야 해서 계속 "목이 분리된" 것처럼 보였다 → **정면을 보고 앉은 자세로 전면 재작성**(머리가 어깨에 바로 얹힘, 목 없음). 신생아는 엎드려 자는 모습. 생성 스크립트를 `.github/scripts/pet_sprite_gen.py`에 보관 — 수정하려면 스크립트의 색/위치 값을 바꾸고 실행하면 `_includes/pet-sprite.html`이 다시 생성된다(출력 경로가 /home/claude/petpawcalc로 고정돼 있으니 환경에 맞게 바꿀 것).
- (10/14 마무리) 일러스트 여백을 잘라(symbol viewBox `10 20 100 80`) 같은 칸에서 약 1.3배 크게. 휴대폰: 단계 이름·나이를 짧은 표기로 바꿔(`.narrow-only`: Newborn, 0 to 8 weeks, 7+ years) 네 칸 모두 한 줄 → 동물들이 같은 높이에 서도록 정렬. 툴 그룹은 휴대폰에선 모두 접힌 상태로 시작(데스크톱은 첫 그룹만 펼침), 체크리스트는 휴대폰 2열. 360px·390px·1280px에서 가로 넘침 0, JS 오류 0.
- (10/14) `/tools/` 페이지도 개편: 제목 "Pet tools", 카드 벽 → 메인과 같은 **7개 그룹 목록**(그룹 바로가기 칩, 휴대폰에선 가로 스크롤). 검색 유지(행 단위 필터, 결과 없는 그룹 숨김, 결과 수 표시). 각 행에 data-title/desc/tags 보존.
- **➡️ 새 툴 추가 시 할 일(변경됨)**: ① `tools/index.html` 해당 그룹 `<ul>`에 `tool-row` 한 줄(data-title/desc/tags 포함), New 배지는 `<span class="tool-card-badge">New</span>`를 새 툴 행에만 1개 ② 메인 `index.html` 같은 그룹 `<details>`에 한 줄 + 해당 생애 단계 패널에 링크 ③ llms.txt. 푸터는 수정 불필요. 그룹 h2 옆 개수 숫자와 메인의 "N tools" 개수도 맞출 것.


### 세션 BC — 주간 (10/20): FAQ 질문 반복 정리 11개 포스트 + 고양이 당뇨 비용 신규

**데이터 (GSC 3개월)**: 클릭 173(지난주 119), 노출 44,678(31,423). 하루 노출 약 1,500–2,135. 모바일 평균 순위 9.89. 키튼 차트 클릭 52(순위 11.31), 퍼피 39. 10/13 신규 4페이지(심장·자궁축농증)는 아직 노출 없음. 색인(Coverage) 자료는 지난주와 동일. GA 활성 사용자 399, 구글 오가닉 첫 방문 136. Bing: cat-vet-visit-cost 노출 775·클릭 15·순위 4.2, how-often-vet-visits-cat 624·24·3.1, flea-tick-prevention-cost 클릭 10.
- `/blog/how-much-does-a-cat-vet-visit-cost/`는 10/12 전면 재작성 후에도 구글 크롤 날짜가 7/22 그대로 → **사용자에게 GSC URL 검사 → 색인 생성 요청을 부탁함.**

**1. FAQ 정리 (11개 포스트, last_modified_at 2026-10-20)** — AX에서 툴 FAQ를 정리했는데 포스트 FAQ에 같은 문제가 23개 남아 있었다: 답이 질문을 그대로 반복하며 시작("How much is a dog dental cleaning depends…"), "If you're asking / If you've searched / apostrophe or not" 같은 검색어 나열, 물음표 없는 검색어형 질문("How to tell if a puppy is underweight"), 앞 질문과 같은 내용의 중복 질문. 저체중 포스트(고양이 underweight 쿼리 약 400노출, 순위 24–28)에 특히 많았음.
- 처리: 중복 질문 삭제(dog-pregnant 1, cat-overweight 1, euthanasia 1, cat-underweight 1, dog-underweight 2 — 퍼피 질문 2개는 1개로 합침), 나머지는 답 첫 문장을 바로 답으로 바꾸고 검색어 나열 문장 삭제, 검색어형 질문은 자연스러운 질문으로. 앞머리(front matter) faqs와 본문 FAQ 순서·내용 일치 유지.
- 대상: annual-cost-of-owning-a-dog, what-to-feed-pregnant-dog, how-to-tell-if-dog-is-pregnant, how-to-tell-if-cat-is-overweight, dog-cat-dental-cleaning-cost, pet-euthanasia-cost-and-what-to-expect, what-to-feed-pregnant-cat, flea-tick-prevention-cost, kitten-weight-chart-by-breed-size, how-to-tell-if-cat-is-underweight, how-to-tell-if-dog-is-underweight.
- **QA 추가 규칙(포스트 FAQ)**: 질문이 `?`로 끝나지 않음 → FAQ-FRAGMENT, 답의 첫 4단어 = 질문 첫 4단어 → FAQ-ECHO, 답에 "if you're asking / if you are asking / if you're wondering / if you've searched / apostrophe or not" → FAQ-STUFF. 이전 버전에 돌리면 30건 잡히고 현재 0건. **새 포스트 FAQ도 답을 질문 반복으로 시작하지 말 것.**
- 도구: `/home/claude/postfaq.py`의 `edit_post(path, {index: None(삭제) | (q, a)})` — front matter와 본문 FAQ를 같이 고치고, FAQ 뒤에 붙은 CTA 등 꼬리 내용은 보존. (세션 환경이 바뀌면 없어지므로 필요하면 다시 작성.)

**2. 신규 포스트** `cat-diabetes-treatment-cost` (Pet Costs, 클러스터: 노령묘 내분비 — 갑상선 포스트와 짝)
- 키워드/경쟁: "cat diabetes treatment cost", "how much does it cost to treat a diabetic cat", "Bexacat vs insulin cost", "cat diabetes remission" — 상위가 Hepper·realvetcost·felinediabetes 포럼 등 약한 페이지 → 롱테일 진입 가능. 중복 확인: 당뇨 전용 페이지 없음(다른 포스트에서 언급만).
- 내용: 항목별 비용표(진단 $200–$500, 인슐린 월 $30–$150, 주사기, 혈당계·스트립, 재검 $100–$250, 식단, 경구 SGLT2, DKA 입원 $1,500–$5,000), 첫해 합산 $1,704–$6,440 / 안정기 연 $1,200–$4,800(코드로 계산). 관해율 17–67%(CVC 리뷰, 초기 몇 달·짧은 유병 기간·엄격한 조절·저탄수 식단). **차별점**: ① Bexacat/Senvelgo는 인슐린 경험 고양이에 금지(FDA 2024 수의사 서한) → 진단 시 선택이 한 방향, ② 경구약이 '싸다'는 통념 반박(출시 정가 월 약 $53, 병원가 $100–$150), ③ AAHA 2018: 고양이 병원 혈당 곡선 비권장 → 집 측정이 비용 절감.
- 역링크: 갑상선 포스트 Related, cat-overweight(당뇨 위험 줄), why-is-my-cat-always-hungry(당뇨 단어 링크). sources.html(AAHA 2018 당뇨 가이드라인 DOI 10.5326/JAAHA-MS-6822 확인, FDA Senvelgo 서한), llms.txt.

**페이지 수**: tools **52** + posts **46** + checklists 16 = **114**.

**다음 세션**
- 신규 페이지 색인/노출(심장 3·자궁축농증·당뇨).
- FAQ 정리한 11개 포스트의 순위 변화, 특히 고양이·개 underweight.
- "색인 빠진 포스트 주 1개 재작성"은 유효: 다음 후보 how-to-tell-if-dog-is-pregnant 본문(이번엔 FAQ만), how-long-are-cats-pregnant.
- 신규 후보: 위고정술(대형견 GDV) 비용, 개 치매, 고양이 대동맥 혈전(ATE), 개 심부전 약 비용, 고양이 신장병(CKD) 비용(당뇨·갑상선과 같은 노령묘 묶음).

### 세션 BD — 신규 키워드 발굴 + 포스트 3개 (10/22)

사용자 요청: GSC 밖에서(구글·네이버·레딧 등) 문서 수는 적고 관심은 있는 키워드를 넓게 찾고, 경쟁이 강하면 롱테일로, 가능하면 클러스터 추가.

**키워드 후보와 경쟁 판단 (상위 결과 직접 확인)**
| 후보 | 상위 결과 | 판단 |
|---|---|---|
| cat kidney disease cost (by stage), SDMA high creatinine normal | Great Pet Care, 스팸성 catsluvus, 보험사 블로그 / SDMA는 수의사용 문서뿐 | 약함 → **제작** |
| rabbit spay/neuter cost, too late to spay older rabbit | 해킹된 스팸 페이지(unibo, tychesoftwares), Hepper, 포럼 | 매우 약함 → **제작** (소동물 클러스터 시작) |
| dog dementia treatment cost / sundowning / 자가진단 | Embrace, PDSA, Hepper, MetLife / 네이버·다음은 뉴스 위주(관심 높음) | 중간 → 비용·감별 롱테일로 **제작** |
| guinea pig vet cost | 포럼, furrycritter, pangovet | 약함 → 다음 후보 |
| cat tooth resorption extraction cost | Vetster, thepricer, catster | 중간 → 다음 후보 |
| Librela / Solensia cost | GoodRx, thepricer, vety, MetLife | 중간(부작용 이슈로 관심 큼) → 다음 후보, 관절 툴 클러스터와 연결 |
| Apoquel vs Cytopoint cost | Vetster, GreatPetCare | 중간 → 다음 후보, 가려움 툴 클러스터와 연결 |
| gastropexy cost | PetMD, Embrace, Kinship | 강함 → 보류 |

**만든 것**
- `cat-kidney-disease-cost-by-stage` (노령묘 클러스터: 갑상선·당뇨와 3종 세트) — IRIS 고양이 기준표(크레아티닌·SDMA), 단계별 연간 비용(1기 $300–$1,200 / 2기 $660–$3,300 / 3기 $1,830–$5,580 / 4기 월 $200–$500+ + 입원 $1,000–$3,000, 코드로 합산). 처방식 근거(Ross 2006 무작위 시험, Elliott 2000), 처방식 전환은 3주 이상·아플 때 바꾸지 않기(IRIS). **차별점: "SDMA 높은데 크레아티닌 정상" 보호자용 설명**(근육 감소, 2주 후 재검+요비중, 지속 시 IRIS 1기). 생존 중앙값 Boyd 2008.
- `rabbit-spay-neuter-cost` (새 클러스터: 소동물 비용) — 중성화 $390–$550, 스페이 약 $140–$1,500(지역차), HRS 저가 $200–$300. CEPSAF 마취 사망 위험 토끼 1.39% vs 고양이 0.24%·개 0.17% → "가장 싼 견적이 최선이 아닌 이유" + 병원에 물어볼 질문(토끼는 금식시키지 않음 등). **자궁암은 출처 불명 '80%' 대신 Mäkitaipale 2022(116마리, 3세 이상 40%, 약 19배)** 사용.
- `dog-dementia-signs-treatment-cost` (새 클러스터: 노령견 행동/인지) — 유병률(14.2% 추정 vs 1.9% 진단), Dog Aging Project(15,019마리: 나이 1년당 +52%, 비활동 견 약 6.5배 — 연관성일 뿐이라고 명시), 감별할 질환, 밤에 깨는 문제 대처, 셀레길린(FDA 유일 승인, 4–12주) 체중별 월 $40–$130. 브랜드 처방식 b/d는 단종 여부 불확실해 이름 뺐음.
- 역링크: dog-age-human-years·dog QoL 포스트·senior 체크리스트(치매), 갑상선·당뇨 포스트(신장), new-rabbit 체크리스트·spay 포스트(토끼). 메인 노령 패널에 치매(개)·신장(고양이) 링크 추가. sources.html 7개 출처(DOI 확인: Boyd 2008, CEPSAF 10.1111/j.1467-2995.2008.00397.x, Mäkitaipale = J Exotic Pet Med 2022 10.1053/j.jepm.2022.01.001, Yarborough 2022), llms.txt.
- 검증: QA 통과, 3개 포스트 360px·1280px 가로 넘침 0.

**페이지 수**: tools 52 + posts **49** + checklists 16 = **117**.

**다음 세션**
- 위 표의 "다음 후보": Librela/Solensia 비용(관절 클러스터), Apoquel vs Cytopoint(가려움 클러스터), guinea pig 비용(소동물 2번째), 고양이 치아흡수 발치 비용.
- 노령묘 3종(갑상선·당뇨·신장)과 노령견 치매의 색인·노출.

### 세션 BE — 주간 (10/26–27): GSC/GA/Bing 분석 + 키튼 나이 추정 툴 + Librela 비용 포스트

**데이터 (GSC 3개월, 7/25–10/24)**: 클릭 244(지난주 173), 노출 61,762(44,678). 하루 노출 약 2,400–2,950(지난주 1,500–2,100). 모바일 순위 9.32. 미국 클릭 171.
- 키튼 차트: 노출 33,064·클릭 85·순위 10.38(지난주 22,013·52·11.31) — 사이트 트래픽의 절반 이상. 관련 검색어 556개(노출 8,264) 대부분 순위 10–30위. 퍼피 차트 10,534·51·12.87.
- **신규 포스트가 아주 빨리 잡힘**: cat-diabetes(10/20) 노출 142·클릭 3·순위 7.32, rabbit-spay(10/22) 노출 63·순위 11.86, cat-kidney 13·7.92, dog-dementia 10·20.4, hyperthyroid 28·13.86. → "경쟁 약한 비용형 롱테일" 전략이 효과 있음 확인.
- 색인(Coverage): 발견됨-미색인 2→7(10/12–13 작성 heart-murmur 2, hyperthyroid, pyometra, SRR 툴 — 새 페이지라 정상, 아직 크롤 전). 크롤링됨-미색인 11개는 지난주와 동일(`/handover/`는 예전 기록, 404 정상 — 건드리지 말 것).
- GA(9/28–10/25): 활성 사용자 496, 구글 오가닉 191, Bing 63, DuckDuckGo 42, Yahoo 30, Ecosia 21, chatgpt.com 2.
- Bing: how-often-vet-visits-cat 노출 736·클릭 34, cat-vet-visit-cost 781·15, kitten chart 663. 
- GSC 검색어에 AI 에이전트형 긴 질의("i am a 25-34... how much does flea and tick prevention for a large dog usually cost per year?")가 보이기 시작 — flea-tick 포스트가 2–3위로 잡힘. 별도 대응 불필요.

**만든 것**
1. **툴 `tools/kitten-age-estimator.html`** (키튼 클러스터 지원 + 고아묘 클러스터) — "kitten age by weight"(70노출, 12위), "how old is my kitten" 류는 상위가 해킹 스팸·PDF(ASPCA, Alley Cat)·Kinship뿐이고 실제 툴이 없음. 이빨·눈·귀·움직임·먹기·탯줄·체중 → 모든 답을 만족하는 나이 구간, 추정 생일, 그 나이에 필요한 돌봄. 답이 서로 안 맞으면 신뢰도 낮은 신호부터 제외(체중→먹기→움직임), 체중이 발달보다 가벼우면 영양/기생충 경고, 무거우면 대형종/단위 확인 안내. 순수 함수 `estimateAge` → node로 69,300조합 시뮬레이션 오류 0. 360/1280px 넘침 0. 기준치는 사이트 기존 값(고아묘 체크리스트·분유 계산기·키튼 차트)과 맞춤: 눈 8–14일, 귀 ~3주, 유치 앞니 2.5–3.5주·송곳니 3–4주·어금니 5–8주, 영구치 3–6개월, 구충 ~3주, FVRCP 6–8주, 중성화 4–6개월.
   - tools/index "Age, weight and food" 그룹(7→8, New 배지 이동), 메인 같은 그룹 + 신생아 패널, 키튼 차트 "Working Backwards" 섹션, 고아묘 체크리스트, 분유 계산기에서 링크. llms.txt.
2. **포스트 `librela-cost-for-dogs`** (관절 클러스터: dog-mobility 툴과 연결) — 1회 $75–$300+, 연 $900–$3,600, 일반 카프로펜(정당 약 50센트)과 비교표, Corral 2021(287마리, 1개월 43.5% vs 16.9%), FDA 2024-12-16 서한, 2025 라벨 변경(시판 후 이상반응 섹션, 매 주사 전 보호자 설명), Zoetis 보고율 1만 회당 1–10건(자발 보고 한계 명시). 근거 없는 "신경질환 주의" 문구는 빼고 BUN 상승→기초 혈액검사로 대체. sources.html 2건, llms.txt, dog-mobility 툴·치매 포스트에서 링크.

**페이지 수**: tools **53** + posts **50** + checklists 16 = **119**.

**다음 세션**
- 키튼 나이 추정 툴이 "kitten age by weight / how old is my kitten" 쿼리에 잡히는지, 키튼 차트 순위(10.38) 변화.
- 남은 후보: Apoquel vs Cytopoint 비용(가려움 클러스터), guinea pig 비용(소동물 2번째), 고양이 치아흡수 발치 비용, Solensia(고양이 관절).
- 7개월 고양이 체중 질의(7–8 month old cat weigh, 순위 18–31)가 많음 — 키튼 차트의 7–12개월 구간 보강 후보(단, 질문 반복형 문장 금지).

### 세션 BF — 신규 키워드 발굴 + 포스트 3개 (10/27, BE 직후)

사용자 요청: GSC 밖(구글·네이버·레딧 등)에서 문서 수 적고 관심 있는 키워드를 넓게 찾고, 경쟁 강하면 롱테일, 클러스터 확장.

**후보와 경쟁 판단 (상위 결과 직접 확인)**
| 후보 | 상위 결과 | 판단 |
|---|---|---|
| Apoquel vs Cytopoint cost | Vetster, ThePricer, bestiepaws 등 | 중간·약함 → **제작** (가려움 클러스터: 가려움 점수 툴·제외식이 툴·귀 감염 툴) |
| guinea pig vet costs | 포럼, Furry Critter, 동물병원 가격표 | 약함 → **제작** (소동물 클러스터 2번째, 토끼에 이어) |
| dog TPLO / ACL surgery cost | ThePricer, OodleLife, Chewy, 계산기 사이트 1개 | 중간 → "다른 쪽 무릎·체중별 비수술" 롱테일로 **제작** (관절 클러스터: Librela·관절 툴과 연결) |
| cat tooth resorption extraction cost | Embrace, MetLife, Cornell, Fetch | 강함(보험사·대학) → 보류 |
| cat ate lily | PDSA, PetMD, Gallant | 강함 → 보류 |

**만든 것**
- `apoquel-vs-cytopoint-cost` — **차별점: "어느 게 싼지는 체중이 정한다."** Apoquel은 정당 가격이 용량과 거의 무관(MSPCA 가격표 기준 정당 약 $2.94)하고 라벨 용량표가 반 알 단위라, 13.5–19.9kg 개는 하루 ½알(월 약 $44)로 8kg 개(1알, 월 약 $88)보다 쌈. Cytopoint는 체중으로 용량 → 대형견일수록 비쌈(소형 $50–$100, 대형 $150–$260/회, 4–8주 간격). 첫 달은 14일 하루 2회라 더 비쌈(1알 개 약 $129). Zenrelia(2024년 9월 승인, 백신 반응 박스 경고, 접종 전 28일–3개월·후 28일 중단, 치명적 백신 유발 질환 경고는 이후 삭제). 라벨 근거: APVMA Apoquel 라벨.
- `guinea-pig-vet-costs` — 항목별 가격, **2마리 기준 예산**(사회적 동물이라 보통 2마리 → 모든 비용 2배), 가장 비싼 3가지(치아·방광결석·난소낭종 76–90%), Merck 비타민 C 하루 10mg/kg 이상(임신 30mg/kg), 응급 신호. 소동물 마취 위험은 CEPSAF "개·고양이보다 높음"까지만 썼음(기니피그 개별 수치는 확인 못 해서 넣지 않음).
- `dog-acl-surgery-cost-tplo-vs-lateral-suture` — TPLO $2,800–$6,400(평균 약 $3,500), TTA $3,000–$6,000, 측면 봉합 $750–$3,200. 근거: Vasseur 1984(15kg 미만 비수술 86% 양호 vs 15kg 이상 19%), Wucherer 2013(20kg 이상 과체중견 무작위 시험: 수술 75% vs 비수술 64%, 1년 안에 반대쪽 27.5%), **Muir 2011(380마리, 반대쪽 무릎 파열까지 중앙값 947일 ≈ 2.6년)** → "다른 쪽 무릎까지 예산 잡기". 보험의 양측성 질환 제외(PetMD).
- 역링크: 가려움 툴·제외식이 툴·귀 감염 툴(Apoquel), new-guinea-pig 체크리스트·토끼 포스트(기니피그), Librela 포스트·관절 툴·수술 후 회복 체크리스트(ACL). 메인 성견 패널에 Apoquel·ACL 링크. sources.html 6개(DOI: Wucherer 10.2460/javma.242.10.1364, Vasseur 10.1111/j.1532-950X.1984.tb00801.x, Muir 10.1371/journal.pone.0025331), llms.txt.
- 검증: QA 통과, 3개 포스트 360/1280px 가로 넘침 0.

**페이지 수**: tools 53 + posts **53** + checklists 16 = **122**.

**다음 세션**
- BE·BF 신규 5개(키튼 나이 툴, Librela, Apoquel, 기니피그, ACL) 노출 확인.
- 다음 후보: Solensia(고양이 관절), 고양이 치아흡수(롱테일 각도 필요), 소동물 3번째(햄스터/페럿 비용), 개 백내장 수술 비용.

### 세션 BG — 주간 (11/3): 10/25부터 구글 노출 급감 확인 + 포스트 2개 (Solensia, 강아지 백내장)

**데이터 (GSC 3개월, 8/1–10/31)**: 클릭 272(지난주 244), 노출 65,688(61,762). **하지만 일별로 보면 10/25–28 하루 노출 약 300(이전 2,400–2,950), 10/29 2,386으로 회복, 10/30 888, 10/31 268.** 평균 순위도 그 날들만 20–25위로 튐.
- 원인 판단: 같은 기간 구글 순위 변동이 크게 보고됨(10/24, 10/26–27, Search Engine Roundtable — **구글 공식 확인 없음**). Bing은 오히려 증가(키워드 리포트 노출 2,016→2,223, 클릭 158→173) → 사이트 장애나 색인 문제가 아니라 구글 쪽 순위 변동으로 봄. 10/25는 우리 10/27 커밋보다 앞이라 이번 작업과 무관.
- 감소 대부분은 키튼·퍼피 체중 차트: 키튼 차트 주간 증가분 지난주 +11,051 → 이번 주 +2,128, 퍼피 +3,255 → +612. 3개월 평균 순위는 주요 쿼리 거의 그대로(kitten weight chart kg 10.46→11 등) — 3개월 평균이라 일주일 변화가 묻힘.
- **대응: 키튼 차트 등 급하게 고치지 말 것.** 다음 주 자료에서 10/29처럼 회복하는지 일별로 먼저 확인. 2주 연속 낮으면 그때 원인 분석.
- 신규 포스트: cat-diabetes 노출 468·클릭 10·순위 7.27(가장 잘 됨), hyperthyroid 126·2, dog-dementia 46·1, cat-kidney 38, rabbit 65. 10/27 포스트(Librela, Apoquel, 기니피그, ACL)와 키튼 나이 툴은 아직 데이터 없음(급감 주간과 겹침). "kitten age by weight" 75노출 11.95위.
- 색인: 발견됨-미색인 6(10/12–13 페이지들, 크롤 대기), 크롤링됨-미색인 11 동일.
- GA(10/6–11/2): 활성 사용자 490, 구글 189, Bing 58. 마지막 주 일별 사용자도 줄어든 게 보임(구글 변동과 일치).
- 이번 주 Bing PageTrafficReport는 없음(키워드 리포트만 받음).

**환경**: 작업 컨테이너가 바뀌어 /home/claude/qa.py가 예전 버전으로 복원됨 → ① 따옴표 description의 `#` 오탐(정규식 `\s*`) 수정, ② New 배지 검사를 tools/index.html만, ③ FAQ 질문 반복/검색어형 검사 다시 추가. Playwright는 /tmp/claude-0/pw에 재설치(chromium은 /opt/pw-browsers).

**만든 것**
- `solensia-cost-for-cats` (고양이 관절 클러스터: 고양이 관절 툴, Librela 포스트의 고양이 짝) — 1회 약 $75(15.4lb 미만)/$115(초과), 연 $900–$1,380. **차별점: 고양이는 대안이 거의 없음** — 미국에서 멜록시캄 주사는 수술 전 1회만 승인 + FDA 박스 경고(반복 사용 시 급성 신부전·사망), 로베나콕시브는 최대 3일. 신장병 고양이 많음 → 신장 포스트와 연결. 승인 연구는 정직하게: 개선 77% vs **위약 67%** → 행동 기록으로 효과 확인 권장. 유병률 6세 이상 60%, 12세 이상 90%(Zoetis). "유일한 승인 약"은 확인 못 해 "처음 승인된 약"으로 표현.
- `dog-cataract-surgery-cost` — $2,700–$4,900(한쪽 $2,800–$3,800, 양쪽 $3,800–$4,900, 둘째 눈 추가 약 $500–$1,200), ERG $250–$410, 초음파 $220–$800. 성공률 80–90%(합병증 없으면 85–90%), 성숙 전·포도막염 전이 유리. **당뇨: Beam 1999(200마리) 진단 후 170일에 약 50%, 370일에 75% 백내장.** 수술 안 해도 안약·안압 검사 비용 계속 듦. 보험 양측성 제외.
- 역링크: 고양이 관절 툴·신장 포스트·Librela(Solensia), 치매·ACL 포스트(백내장). 메인 노령 패널에 두 개 추가. sources.html 2건(FDA 멜록시캄, Beam 1999 DOI), llms.txt.
- 검증: QA 통과, 360/1280px 가로 넘침 0.

**페이지 수**: tools 53 + posts **55** + checklists 16 = **124**.

**다음 세션**
- 1순위: 일별 노출이 10/29처럼 회복했는지(10/25–31 급감 지속 여부). 키튼·퍼피 차트 확인.
- 10/27 포스트 4개 + 키튼 나이 툴 + 이번 2개 첫 노출.
- 다음 후보: 고양이 치아흡수(경쟁 강함, 롱테일 각도 필요), 개 당뇨 비용(백내장 포스트와 짝), 소동물 3번째.

### 세션 BH — 신규 키워드 발굴 + 포스트 2개 (11/3, BG 직후): 강아지 내분비 클러스터

**후보와 경쟁 판단 (상위 결과 직접 확인)**
| 후보 | 상위 결과 | 판단 |
|---|---|---|
| dog Cushing's treatment cost / ACTH test cost | 보호자용 비용 글이 거의 없음(수의사용 AAHA·라벨·쇼핑몰·스팸). 네이버도 약국·수의사 뉴스뿐 | 매우 약함 → **제작** |
| dog diabetes treatment cost | 계산기 사이트, Spot, MetLife, 포럼 | 약함~중간 → **제작** (2026년 9월 새 AAHA 개 당뇨 가이드라인으로 차별화) |
| dog lump / mast cell tumor removal cost | ThePricer, Lemonade, Wag, Healthy Paws | 중간 → 다음 후보 |
| dog bloat (GDV) surgery cost | AKC, 대학, Embrace 등 | 중간~강함 → 보류 |
| hamster vet cost | PetMD, Chewy + 스팸 | PetMD 있어 보류 |

**만든 것**
- `dog-cushings-disease-treatment-cost` — 첫해 약 $1,960–$6,450 / 이후 연 $1,500–$4,560(코드 합산). ACTH 자극 검사 $150–$300(PetMD), Vetoryl 캡슐당 약 $2.49(5mg)–$4.61(60mg) → 월 약 $75–$280. **차별점**: ① 비용 대부분이 약보다 "모니터링 재검"(10–14일, 30일, 이후 약 90일마다), 재검 비용 줄이는 법(투약 전 코르티솔 검사 — 2016 연구, 1일 1회 투약 위주로 검증됐다는 한계 명시), ② **증상 없는 개를 검사하면 돈 낭비** — 2023 AAHA: 의심 소견 2개 이상일 때만 검사, LDDST 우선, ACTH 검사는 부신 종양형의 최대 41% 놓침 / 2025 유럽 수의사 설문: 약 60%가 증상 없이 검사(과잉진단 우려). 생존: Nagata 2017(43마리, 무치료 중앙값 506일, 2년 생존 52.2% vs 8.5%).
- `dog-diabetes-treatment-cost` — 첫해 약 $1,850–$6,200 / 안정기 $1,300–$4,600(코드 합산). 가격: Spot(진단 $225–$500, 인슐린 소형 월 $40–$80·대형 $80–$150). **차별점: 2026년 9월 1일 발표된 AAHA 개 전용 당뇨 가이드라인**(AVMA·dvm360 보도로 확인) — 개는 베타세포가 영구 소실돼 평생 인슐린(고양이는 관해 가능 → 고양이 당뇨 포스트와 대비), 새 장기형 인슐린(degludec, glargine U-300)으로 일부는 하루 1회 가능, 저렴해진 CGM, 저혈당 신호와 서면 지침. 백내장 Beam 1999 → 백내장 포스트와 연결.
- **확인 못 해서 넣지 않은 것**: 발정 후기(diestrus) 관련 당뇨가 중성화로 관해되는 비율(출처 페이지를 못 열었음), AAHA 2026 가이드라인 원문(AAHA 사이트 접속 실패 → 보도 기사 기준으로만 작성), 개 DKA 입원비 수치.
- 역링크: 백내장·고양이 당뇨 포스트, how-often-vet-visits-dog(당뇨·쿠싱 단어 링크). 메인 노령 패널에 2개 추가. sources.html 3건, llms.txt.
- 검증: QA 통과, 360/1280px 넘침 0.
- 참고: 작업 막바지에 웹 검색/페치 도구가 사용량 한도로 막혔음(AAHA 원문, 발정 후기 당뇨 자료 확인 중단).

**페이지 수**: tools 53 + posts **57** + checklists 16 = **126**.

**다음 세션**
- 10/25 이후 구글 노출 급감이 회복됐는지(BG 참고) 가장 먼저 확인.
- 다음 후보: 개 혹 제거/비만세포종 비용("먼저 세침흡인검사" 각도), 개 발정 후기 당뇨(출처 확인 후 당뇨 포스트 보강), 고양이 치아흡수.

### 세션 BI — BH 미완료분 마무리 (11/5)

BH에서 웹 도구 사용 한도로 못 한 것 처리:
1. **`dog-diabetes-treatment-cost` 보강** (last_modified_at 2026-11-05)
   - "중성화 안 한 암컷" 예외 섹션 추가: 발정 후 프로게스테론 → 인슐린 저항성. **Fall 2010**(엘크하운드 63마리, 발정 후 중앙값 30일에 증상, 중성화한 39마리 중 18마리=46% 회복, 즉시 중성화가 관해 가능성 높임), **Pöppl 2013**(당뇨 암컷 117마리, 중성화한 미중성화견 57마리 중 6마리≈10.5% 관해, 케톤산증 동반 개도 포함 → 모든 미중성화 당뇨 암컷 중성화 권장). "대부분은 여전히 인슐린 필요" 명시. 자궁축농증 포스트와 상호 링크.
   - FAQ "고양이처럼 관해되나?" 답을 위 예외 포함으로 수정(front matter·본문 동시).
   - DKA: 최소 2–4일 집중 치료, 비용은 수천 달러, 신속 치료 시 생존 약 70–85%(Lemonade 수의사 검수 글). 개 DKA 구체 금액 범위는 여전히 확인 못 해 넣지 않음.
   - AAHA 2026 원문은 이번에도 접속 불가 → AVMA·dvm360 보도 기준 그대로 둠.
   - sources.html에 Fall 2010(DOI 10.1111/j.1939-1676.2010.0630.x), Pöppl 2013 추가.
2. **신규 `dog-lump-removal-cost`** ("먼저 세침흡인검사" 각도, 경쟁: ThePricer·Lemonade·보험사 = 중간)
   - FNA $25–$200(Wag), 진찰+FNA+세포검사 $30–$150(Hepper), 단순 지방종 $250–$700·침윤성 $1,000–$1,800(CareCredit), 비만세포종 치료 $500–$8,000(평균 견적 $5,000, Wag 303건).
   - 근거: ACVS(비만세포종 = 피부종양의 14–21%, 복서·보스턴테리어가 절반, FNA로 거의 다 진단, 등급은 제거 후 조직검사), 종양 전문의 Ettinger의 "See something, do something"(완두콩 크기 1cm·한 달), TVP 2024(비례 절제연 최대 2cm로 95% 완전 절제, 고등급 무치료 시 대부분 1년 내 사망·항암 시 2–3년, Stelfonta 저등급 1회 약 75%·2회 약 90%).
   - "가장 흔한 피부암"은 "가장 흔한 피부암 중 하나"로 완화.
   - 역링크: how-often-vet-visits-dog(혹 항목), how-much-does-a-vet-visit-cost(Related). 메인 노령 패널. sources/llms.
- 검증: QA 통과, 360/1280px 넘침 0. Playwright 재설치(/tmp/claude-0/pw, 컨테이너 바뀌면 다시 설치 필요).

**페이지 수**: tools 53 + posts **58** + checklists 16 = **127**.

### 세션 BJ — 주간 (11/9): 체중 차트 2개가 구글에서 사실상 빠진 상태 지속 + 문구 정리 + Addison's 신규

**데이터 (GSC 3개월, 8/8–11/7)**: 클릭 282, 노출 66,848. **일별: 10/30 이후 매일 260–380 노출(10/24 이전 2,400–2,950), 클릭 하루 0–7.** 10/29 하루만 정상 → 2주 이상 지속.
- 원인 범위 좁힘: 주간 증가분이 **키튼 차트 +132(이전 주당 약 +11,000), 퍼피 차트 −11(이전 +3,255)** → **두 체중 차트만 구글 노출이 거의 0으로 떨어짐.** 나머지 페이지는 오히려 증가(cat underweight +336, 반려동물 위탁비 툴 +285, cat diabetes +168, senior cat eat +102, hyperthyroid +98, dementia +37).
- **사이트 문제 아님 근거**: Bing은 계속 증가(키워드 노출 2,223→2,416, 클릭 173→183; 페이지 리포트에서 키튼 차트 노출 1,010·순위 7.1로 오히려 상승). 두 차트가 같은 날(10/25) 함께 빠졌고 그 전 마지막 수정은 퍼피 10/6, 키튼 10/20(FAQ 정리)·10/27(링크 1개).
- 구글 확인된 업데이트 없음(9월 스팸 업데이트 10/8 종료가 마지막, 10/20–21·10/24 변동은 미확인 — Numinix 정리).
- 키튼 관련 쿼리 3개월 평균 순위도 조금씩 하락 중(kitten weight chart by age 12.98→14 등).

**한 일 (보강)** — 두 차트·치과 포스트에 남아 있던 "검색어 넣기" 문장 정리(구글 품질 평가·애드센스 저가치 판정과 직결되는 유형, 표·내용은 그대로):
- 키튼 차트: "the chart works as a kitten weight chart kg either way", "The rough rule for age of kittens by weight", "So a 3lb kitten age estimate is…", "'kitten'과 'cat'이 섞여 쓰인다" 문단 → 자연 문장으로/삭제.
- 퍼피 차트: "Almost every search for a puppy weight chart is…", 소제목 "The Two Ages People Look Up Most", FAQ 3개 속 "A puppy growth chart kg readers can use directly", "A dog weight tracker by age", "the weight of a small dog usually means" → 정리(front matter·본문 동시).
- dental cleaning 포스트: "often called dog dental cleaning cost by owners searching for it", "searching cat dental cleaning cost NYC" → 정리.
- 3개 모두 last_modified_at 2026-11-09. qa.py 검출 문구에 위 패턴 9개 추가.
- **이걸로 회복된다는 보장은 없음.** 다음 주에 키튼·퍼피 주간 증가분으로 확인. 계속 0 근처면: ① 사용자에게 GSC URL 검사로 두 URL 색인 상태 확인 + 색인 요청 부탁, ② "How Much Should My Kitten Weigh at Each Age?" 섹션(검색어형 소제목 11개)도 줄일지 검토.

**신규**: `dog-addisons-disease-treatment-cost` (강아지 내분비 클러스터 3번째: 당뇨·쿠싱·애디슨) — 경쟁: 포럼·ThePricer·howmuchisit 등 약함. **차별점: 저용량 DOCP 무작위 시험(Vincent 2021, JVIM, 37마리)** — 라벨 2.2 vs 1.1 mg/kg 둘 다 전해질 조절, 표준 용량이 과치료 소견 더 많음 → 대형견은 연 $1,000 이상 절감 가능(수의사와 상의 전제). 체중별 월 DOCP 비용표(Percorten-V $62/mL, Zycortal $89/mL), 안정기 월 $80–$350·연 $960–$4,200, 위기 입원 $1,500–$4,000+(ThePricer), MSU 비용 추정(웨스티 연 $475, 그레이트데인 연 $2,851·평생 $15,585), Cornell(증상·호발 품종·예후). 쿠싱 과치료와의 연결. 확인 못 한 "용량이 시간에 따라 늘어난다", "주사 간격 연장"은 넣지 않음.
- 역링크: 쿠싱 포스트, 메인 노령 패널. sources/llms.
- 검증: QA 통과, 360/1280px 넘침 0(Addison's, 키튼 차트).

**GA(10/12–11/8)**: 활성 사용자 467(이전 490), 구글 오가닉 168(189). 일별 신규 사용자 후반부 감소 — 구글 노출 감소와 일치.
**색인**: Coverage 차트가 10/23에서 멈춰 있음(구글 쪽 갱신 지연). 발견됨-미색인 6, 크롤링됨-미색인 11 동일.

**페이지 수**: tools 53 + posts **59** + checklists 16 = **128**.

### 세션 BK — 사이트 기본 신뢰 요소 점검 (11/10)

사용자 체크리스트(필수 페이지·메뉴·모바일·깨진 링크·브랜드·문의 방법) 기준 점검.
- **이미 있던 것**: About, Contact(메일 canghun13@naver.com, mailto 링크), Privacy, Disclaimer, Editorial policy, Sources. 헤더 메뉴 5개 + 모바일 햄버거 메뉴(클릭 테스트로 열림 확인). 내부 링크 전수 검사 깨진 링크 0. ads.txt 있음. 주요 페이지 12개 360/1280px 가로 넘침 0.
- **없던 것 → 추가**: `terms.html`(이용약관: 정보 제공 목적, 추정치, 콘텐츠 이용, 광고, 면책, 책임 제한, 변경), `404.html`(sitemap: false), `robots.txt`(Sitemap 줄 포함). 푸터에 Terms 링크 추가, 푸터 "Guides"→"Blog"로 헤더와 명칭 통일. post/tool/checklist 레이아웃에도 favicon 링크(기존엔 default만).
- **고친 것**:
  - About: "광고 없이(without wading through ads)" 문구가 애드센스 신청 사이트와 모순 → "가입·유료벽 없음"으로 바꾸고 "광고로 운영되며 광고는 내용과 분리" 명시. "pet owner 1명" vs "small group" 불일치 정리.
  - Privacy(날짜 2026-11): 없는 "contact form" → 이메일로 수정. 애드센스 필수 고지 문구(제3자 업체·Google 쿠키, aboutads.info 옵트아웃, Google 파트너 사이트 정책 링크) 추가. 브라우저 local storage 사용(체크리스트 진행, 호흡수 기록, 홈 개/고양이 선택) 고지. GitHub Pages 호스팅 로그 고지.
  - Contact: 응답 시간 문장 중복 제거.
- **사용자가 직접 확인할 것(코드 밖)**: 유럽(EEA)·영국·스위스 방문자에게 광고를 보여주려면 애드센스 "개인 정보 보호 및 메시지"에서 Google 인증 동의 관리 메시지(CMP) 설정 필요 — 사이트 코드로는 확인 불가.

### 세션 BL — 신규 키워드 (11/12)

**키워드 후보와 경쟁 판단** (구글 SERP·레딧·포럼 기준):
- 채택 ① **FIP 치료비(합법 GS-441524)** — r/cureFIP 등 관심 매우 큼, 상위는 블랙마켓 판매처·소형 블로그 위주, 미국 합법 약국 가격을 체중별로 계산한 문서가 거의 없음 → 신규 고양이 질병 클러스터.
- 채택 ② **강아지 갑상선기능저하증 치료비** — howmuchisit·보험사 블로그 위주로 약함. 강아지 내분비 클러스터(당뇨·쿠싱·애디슨) 4번째.
- 채택 ③ **강아지 발작약(페노바르비탈·케프라) 비용** — GoodRx(가격 없음)·howmuchisit·wag 정도, r/EpilepsyDogs 관심 있음 → 신경 클러스터 시작.
- 보류: cherry eye(GoodRx·Lemonade·MetLife 강함), 슬개골 탈구(경쟁 많음), 비어디드래곤 비용(소형 사이트 다수, 수익성 낮음), GDV(중~강), 고양이 치아흡수(강함).

**신규 3개**:
- `fip-treatment-cost-gs-441524` — Stokes(Bova) 정제 $546/40정($13.65)·$325/20·$195/10, Chewy 현탁액 $480/120mL($4/mL) 실측. 15 mg/kg·84일 기준 체중별 약값표(2–5kg: $200–$500 vs $690–$1,720), 형태별 용량(눈 15–20, 신경 10 mg/kg 1일 2회 — Bova 2024.5 업데이트), 재진 2·6·12주+종료 4주 후, 총 $1,000–$4,800(입원 제외). 42일 vs 84일 무작위 연구(Zuzzi-Krebitz 2024, 40마리, 동일 효과), 307마리 연구(생존 84.4%, 재발 10.8%). FDA 승인 아님(dvm360 기사에 "FDA-approved"라고 잘못 적힌 것 있음 — 쓰지 말 것). 307마리 연구 저자·저널은 확인 못 해 이름 없이 PubMed 37732386 링크만.
- `dog-hypothyroidism-treatment-cost` — 약값 저렴(Chewy Thyro-Tabs 0.1mg $0.05, 0.6mg $0.12), 검사가 비용 대부분. 첫해 $500–$1,400, 이후 $150–$450. 핵심: 낮은 T4 하나로 진단하지 않기(질병·페노바르비탈·프레드니손·설파제·사이트하운드, TSH 정상 13–38%) — TVP 리뷰 + AAHA 2023. Thyro-Tabs Canine NADA 141-448.
- `dog-seizure-medication-cost` — ISVMA 표(25lb 기준 월 페노바르비탈 $10–$20, 조니사마이드 $12–$70, 레비티라세탐 $10–$250, ER $75–$90), 보호자 설문(Nettifee 2017 JAAHA, 225명, 월 중앙값 $51–$75, 10% $200 초과, 81% 부작용), 페노 혈중농도 2·6주 후 6개월마다(TVMDL $36.75), 치료 시작 기준(ACVIM/IVETF), 페노 단독 82% 50% 이상 감소·31% 무발작, UW 신경과(MRI+CSF $3,000–$3,500, 발작 ICU $1,000–$1,800, 2021 가격). 페노바르비탈→T4 저하로 갑상선 포스트와 상호 링크.
- 확인 못 해 뺀 것: "MRI 없이 치료 시작하는 경우가 많다", "갑작스런 중단이 심한 발작 유발"(대신 '용량 빠지면 발작 위험'으로), 클리닉 약값이 더 비싸다는 단정, Nettifee 공저자 이름.

**연결**: 역링크 — 쿠싱·애디슨·당뇨 → 갑상선, 고양이 진료비·고양이 진료비 절약 → FIP, 강아지 진료비 절약 → 발작약. 메인 패널: young(cat) FIP, adult(dog) 갑상선·발작약. sources.html 3항목, llms.txt 3항목.
**검증**: QA ALL CLEAN, 360/1280px 가로 넘침 0(신규 3개, 표는 기존처럼 래퍼 안 가로 스크롤).
**참고**: 렌더 체크는 `require('playwright')`(사전 설치본)로 바로 됨 — /tmp/claude-0/pw 재설치 불필요. post.html은 default를 쓰지 않는 독립 레이아웃.

**페이지 수**: tools 53 + posts **62** + checklists 16 = **131**.
**다음 주간 작업 우선 확인**: 키튼·퍼피 차트 구글 노출 회복 여부(세션 BJ 참고).

### 세션 BM — 주간 (11/16)

**GSC 3개월(~11/13)**: 구글 노출 **회복**. 10/25–11/8 일 260–580 → **11/9부터 2,793·2,822·3,016·2,938·3,591(최고치)**. 클릭 일 14–17. 11/9는 키튼·퍼피 차트의 검색어형 문장 정리를 푸시한 날과 같지만, 구글 쪽 변동일 수도 있어 원인 단정 불가. 세션 BJ의 대응(URL 검사·색인 요청 부탁, 키튼 소제목 11개 축소)은 **불필요 → 보류**.
- 3개월 페이지: 키튼 차트 44,114 노출(클릭 129), 퍼피 12,931(59), 고양이 저체중 2,032 노출·순위 23·클릭 0, 고양이 체중 계산기 3,013, 고양이 당뇨 1,137(클릭 17, 순위 8.3).
- 쿼리 신호: underweight cat 묶음(is my cat underweight 359, underweight cat 336, too skinny/thin 변형 다수, severely underweight cat, underweight cat face) 순위 19–35. pet boarding prices 415(순위 16)·cat boarding cost 74 — Rover가 도시별 페이지로 장악해 신규 보류. proheart 12 pricing calculator 28(순위 11). bexacat cost 11·클릭 3(고양이 당뇨 포스트가 받는 중).
**Bing**: 페이지 상위 키튼 차트 1,083, cat vet visits 1,009(CTR 4%), cat vet cost 850. 키워드는 cat health checkup schedule 142 등 기존 페이지로 커버.
**GA(10/19–11/15)**: 활성 583, 구글 오가닉 223, 직접 206, bing 53. 말일(11/14–15) 신규 83·45로 상승.
**색인(사용자 제공, 11/13 기준)**: 크롤링됨-미색인 13 — 새로 `tools/spay-neuter-cost-calculator.html`(11/15 크롤)·`tools/ear-infection-recurrence-checker.html`(11/14) 포함. 계산기는 그동안 노출·클릭 있던 페이지라 재크롤 중 일시 변동일 수 있음 → 다음 주 재확인, 계속 빠지면 내용 보강 검토. 발견됨-미색인 6(쿠싱·애디슨·당뇨·백내장·혹 제거·솔렌시아 — 신규라 아직 미크롤). /handover/는 옛 기록(404), 무시.

**보강**: `how-to-tell-if-cat-is-underweight` 전면 개편(2,000+ 노출·순위 23 대응). 제목 "…Underweight or Too Skinny (and When It's Urgent)". WSAVA 체형점수 1–5 설명표, WSAVA 근육점수(척추·견갑골·두개골 — "얼굴이 앙상해 보임" 설명, 정상 체중에서도 근육 소실 가능, 노화성 근감소 vs 질병성 악액질; dvm360 Yau 2025), 매월 체중 측정 근거(암·CKD·갑상선 사망 전 약 2.5년 체중 감소 — Burns/ISVMA, CKD 진단 약 3년 전 감소 — dvm360), 원인표에 비용 포스트 링크(갑상선·신장·당뇨·치과), 응급 신호 + 지방간(Cornell: 거의 항상 식욕 거부 선행, 90% 이상 2차성, 튜브 급식 약 한 달). FAQ 10→7(표현만 다른 중복 3개 정리). last_modified_at 2026-11-16. 확인 못 한 "며칠만 굶어도"는 삭제.

**신규**: `proheart-12-cost` (하트웜 클러스터 4번째). 경쟁: ThePricer·소형 계산기 사이트·Zoetis — 약함. 체중별 클리닉 가격(≤25lb $78–$150 … 76–100lb $154–$246, ThePricer 집계) vs Heartgard Plus(Chewy 51–100lb 12개 $145.89, 26–50lb 6개 $75.49). 핵심 차별점: **누락 개월** — Lavan 2018(벼룩·진드기약도 쓰는 개 기준 연평균 약 7개월치만 구매, 11–12개월은 약 1/3), Mwacalimba 2021(Zoetis 후원 명시, 6개월 주사 제때 재접종 약 52% vs 월 제품 24%). 라벨 제한(12개월 이상, 아프거나 저체중·체중 감소 이력 금지, 백신 동시 접종 주의), 미국 현장시험 부작용표, ProHeart 6 2004 회수·RiskMAP 이력(FDA), Zoetis 보장(최대 $1,000+치료약), 벼룩·진드기 미포함.
- 연결: 하트웜 검사·치료·벼룩 포스트 관련글, 하트웜 예방 계산기 CTA, 메인 adult 패널. sources(Lavan 항목에 Mwacalimba 포함, WSAVA 항목)·llms.
**검증**: QA ALL CLEAN, 360/1280px 넘침 0(ProHeart, 고양이 저체중).

**페이지 수**: tools 53 + posts **63** + checklists 16 = **132**.
**다음 확인**: 고양이 저체중 순위 변화(23→?), spay-neuter 계산기 색인 복귀 여부, 신규(FIP·갑상선·발작약·ProHeart) 노출 시작 여부.

### 세션 BN — 신규 키워드 (11/18)

**후보와 경쟁 판단**:
- 채택 ① **Felycin-CA1 비용(고양이 HCM 첫 승인약, 2025.3 조건부 승인)** — 상위가 보도자료·FDA·쇼핑몰뿐, 해설 문서 거의 없음 → 고양이 심장 클러스터(심잡음 포스트) 확장.
- 채택 ② **IVDD 수술 vs 크레이트 레스트 비용** — 상위는 신경과 병원 블로그·ThePricer·저품질 사이트. 닥스훈트 등 관심 큼. 차별점: 딥페인 유무별 회복률(메타분석 + 2024 전향 연구) → 정형/수술 클러스터(ACL) 확장.
- 채택 ③ **Zenrelia vs Apoquel 비용** — Vetster·PetMD 수준(중간). 롱테일 "zenrelia vs apoquel cost". 차별점: 338마리 비교시험(Elanco 후원 명시), 2025.9 미국 라벨 변경(치명적 백신 유발 질환 문구 삭제, 박스경고·28일 규칙은 유지), 백신 공백기의 숨은 비용. 알레르기 클러스터 확장.
- 보류: 토끼 GI 정체(경쟁 매우 약하지만 미국 비용 자료가 포럼뿐 — 검증 가능한 가격 출처 생기면 재검토), 고양이 요도폐색·PU 수술(MetLife·Embrace 강함), 펫호텔(Rover), 3종 복합 구충제 비교(비교 사이트 다수).

**신규 3개**:
- `felycin-ca1-cost-cat-hcm` — 주 1회 0.3 mg/kg, 체중 구간별 비용(3.5–4.7kg 1.2mg 월 ~$54 / 4.7–6.3kg 0.4+1.2 ~$74 / 6.3kg+ 2.4mg ~$91; Chewy 0.4mg $4.44, Tractor Supply 1.2mg $150.74/12, 2.4mg $251.26/12). FDA FOI 요약: 파일럿 43마리 6개월, 라벨 용량 벽두께 −0.17mm vs 위약 +0.94mm, 평가지표 사후 선정, 1마리 당뇨 발생, 생존·심부전 데이터 없음. 당뇨 금기, 간 스크리닝·간수치 모니터. 3.5kg 미만 체중표는 확인 못 해 생략.
- `ivdd-surgery-cost-vs-crate-rest` — 전문병원 총액 $10k–$15k(SEV Neurology, ThePricer), MRI+CSF $3,000–$3,500·상담 $200–$300(UW 2021). Langerhuus & Miles 2017(1,810마리: 딥페인 있음 수술 93% vs 보존 62–79%, 없음 61% vs 10%), Khan 2024 JVIM(보존치료 72마리: 딥페인 있음 96%·중앙 11일, 없음 48%). 24–48시간 내 수술, 4–6주 엄격 안정, 재발 6%(닥스 10%). 보존치료 비용은 출처 없어 금액 안 씀.
- `zenrelia-vs-apoquel-cost` — Chewy 4.8mg $2.84/정, PetSmart 15mg 90정 $2.18/정 → 하루 1정 월 $65–$85, Vetster 크기별 월 비용. 체중별 정수 표는 확인 못 해 생략.
- 연결: 아포퀠 포스트 본문·관련글, 고양이 심잡음 관련글, ACL 관련글, 메인 패널(adult dog: Zenrelia·IVDD, senior cat: Felycin). sources 3항목, llms 3항목.
**검증**: QA ALL CLEAN, 360/1280 넘침 0(신규 3개).

**페이지 수**: tools 53 + posts **66** + checklists 16 = **135**.

### 세션 BO — 주간 (11/23)

**GSC(~11/21)**: 11/9–11/15 일 2,563–3,591 → **11/16부터 다시 하락, 일 915–1,384**(클릭 3–7). 10/25 급락(260–580)보다는 얕음.
- **구글 11월 코어 업데이트**가 11/10 시작, 최대 2주(~11/24 종료 예상, 더 길어질 수 있음 — Semrush, Google Search Status Dashboard 기준). 11/9 회복과 11/16 하락 모두 롤아웃 기간 안. 구글 권고: 롤아웃 끝나고 최소 1주 뒤에 업데이트 전 주와 비교.
- → **기존 핵심 페이지(키튼·퍼피 차트 등) 대규모 수정은 보류.** 다음 주간 작업 때 업데이트 종료일 확인 후 비교. 계속 낮으면 그때 페이지별 원인 점검.
- 주간 증가분(내보내기 차이): 키튼 +5,269, 퍼피 +1,397, senior cat eat +482, 고양이 저체중 +432(순위 23 유지 — 개편 후 며칠뿐이라 판단하기 이르다), how-much-should-a-cat-weigh +413(순위 7.8→35.5로 하위 쿼리 노출이 늘어난 것), cat diabetes +365, ACL +326(순위 ~50), boarding 계산기 +256.
- 쿼리: pet boarding prices 580(순위 17, 주간 +165) — 계산기 페이지에 이미 가격 FAQ·비교 있음, 코어 업데이트 중이라 손대지 않음. dog life expectancy calculator 24(순위 12, 신규 쿼리) — 품종별 기대수명 도구/글 후보(McMillan 2024 Sci Rep 584,734마리), 다음 신규 세션 후보. cruciate/tplo 쿼리는 ACL 포스트가 순위 46–57.
**Bing**: cat health checkup schedule 215(순위 5.2, 클릭 0), how often cats vet 1,198 노출·CTR 3.3%, 나머지 기존과 비슷.
**GA(10/26–11/22)**: 활성 741(이전 기간 583), 직접 419(싱가포르 84 — 봇 여부 단정 불가, 판단 안 함), 구글 오가닉 194. FIP·Zenrelia·IVDD·Felycin 등 신규 글 조회 시작.
**색인(11/16 기준)**: 발견됨-미색인 9(쿠싱·애디슨·당뇨·백내장·혹·솔렌시아 + **갑상선·발작약·FIP** 신규 3개 추가, 모두 아직 미크롤). 크롤링됨-미색인 12: 새로 cat vet visit cost(11/17 크롤)·vet visit cost(11/16)·why is my cat always hungry(11/15) — 코어 업데이트 중 재평가로 보임. 지난주 들어갔던 spay-neuter 계산기·귀 감염 체커는 빠짐(= 색인 복귀). /handover/ 무시.

**신규**: `dog-lymphoma-treatment-cost` (혹 제거 포스트에서 이어지는 암 클러스터 시작). 경쟁: GoodRx·Lemonade·ImpriMed·Vety(중간~강함) → 롱테일 "CHOP vs single-drug vs prednisone + 기간 대비 비용"으로 비교. CHOP $3,500–$10,000(GoodRx), 회당 $150–$600·총 $1,000–$10,000(평균 ~$5,000, ImpriMed 2026), 프레드니손 10mg $0.15–$0.30. 성적: CHOP 완전관해 80–90%·중앙생존 12–16개월(ISU), 독소루비신 단독 관해 4–6개월, 프레드니손 단독 중앙 1–2개월(ISU)/무치료·단독 4–6주(VCA). 재발·구제요법(Tanovea 2021 가격 $600–$700/회·폐섬유화 ~4%, Laverdia 임상 이득 55%·중앙 71일). 확인 못 한 것(스테로이드 선투여가 항암 효과 떨어뜨린다는 통념 — 2025 연구는 반대 결과, 수염 탈락, 다음다뇨 증상, Laverdia 조건부 승인 여부)은 넣지 않음.
- 연결: 혹 제거 포스트 관련글, 메인 senior dog 패널, sources(ISU+Penn 묶음), llms.
**검증**: QA ALL CLEAN, 360/1280 넘침 0.

**페이지 수**: tools 53 + posts **67** + checklists 16 = **136**.
**다음 확인**: 코어 업데이트 종료일 + 종료 1주 뒤 비교, 고양이 저체중 순위, 발견됨-미색인 9개 크롤 여부.

### 세션 BP — 애드센스 "가치 없는 콘텐츠" 재거절 후 전체 점검 (11/24)

**점검 방법**: 전 페이지(포스트 67·도구 53·체크리스트 16·기본 페이지) 대상으로 ① 분량 ② 페이지 쌍 유사도(개/고양이 단어 정규화 후 5-gram·문단 비교) ③ 페이지 간 반복 문장·소제목 ④ 페이지 내 표현만 다른 FAQ ⑤ 본문 속 검색어형 소제목/굵은 질문 ⑥ 출처 표기 유무 ⑦ 템플릿(제목·메타·광고 코드·사이트맵·robots·ads.txt).

**찾은 문제와 조치 (커밋 577e435)**:
1. **개→고양이 복제 페이지(가장 큰 문제)**: 고양이판이 개판 문단을 종만 바꿔 쓴 상태. 고양이 QoL 포스트 55문단 중 31개 복제, QoL 계산기 18/44, 고양이 임신 징후 15/36, 임신묘 급여 8/43, 고양이 진료 주기 8/35, 접종·진료 스케줄러 6–7.
   - **고양이 QoL 포스트 전면 재작성**: FVMA 통증 징후 표, 관절염 징후 최대 92%, Feline Grimace Scale(몬트리올대, 5요소 0–2점, 4/10 이상 통증), 고양이 전용 HHHHHMM 표, 점수 올릴 수 있는 원인(관절·치아·신장 탈수·Mirataz·Elura·호르몬·환경), 지방간(Cornell).
   - **고양이 QoL 계산기**: 복제 문단 6개 교체 + 그리메이스 스케일 문단 추가.
   - **고양이 임신 징후 전면 재작성**(PetMD 2024·Merck): 미확인 내용(입덧·애교 증가·체중 2–4lb·릴랙신·12주 단계표) 삭제.
   - **임신묘 급여 전면 재작성**: 기존 글은 개 패턴 복제라 **사실 오류**(1–3주 변화 없음·4주부터 키튼 사료 → 고양이는 수정 직후부터 체중 증가, Merck)와 근거 없는 주차별 % 표, 같은 질문 3개 반복 FAQ가 있었음. Merck·VCA(캐나다 수의영양학회) 기준으로 교체.
   - 고양이 진료 주기 포스트·고양이 접종 계산기·진료 스케줄러·고양이 진료비 절약 포스트: 복제 문단을 고양이 고유 내용으로 교체(미확인 "30–50% 가격차", "3세까지 대부분 치과질환" 삭제).
   - 재측정: 고양이 QoL·임신·급여 쌍은 복제 문단 0, 남은 건 UI 문구·면책 문구 수준.
2. **검색어 겨냥 문구**: 키튼 차트 본문의 "How much should a X kitten weigh?" 굵은 질문 13개 → 단계별 소제목 4개(출생–4주/8–12주/4–6개월/7–12개월)로 통합, "How big와 how much는 같은 질문" 문단 삭제. 퍼피 차트 굵은 질문 2개 정리 + "Is there a puppy height chart?" 삭제.
   - FAQ 표현 변형 제거 12개: dental(2), flea(2), 개 저체중(1), 개 임신(3), 시니어견 급여(1), 키튼 차트(3 — Maine Coon predictor·calculator·how much should my kitten weigh).
3. **키튼 차트 수치 출처화**: 출생 90–110g·하루 10–15g·약 2주에 2배(Cats Protection), 2–4주 체중 ASPCA 표로 정정(기존 "1주에 2배"는 틀림). 본문에 출처 문장, sources 항목 추가.
4. **템플릿**: 제목에 브랜드 중복(… — PetPawCalc — PetPawCalc) 9개 수정(블로그 목록·404·면책·약관·개인정보·About·Contact·QoL 계산기 2). 포스트 바이라인에 "Updated 날짜" 표시 추가. "A Note on Insurance" 동일 소제목 16개 → 주제별 질문형 소제목.
5. 이상 없음: 광고 코드 4개 레이아웃 모두, ads.txt, robots, 사이트맵(handover 제외), About/Contact/Privacy/Terms/Disclaimer/Editorial/Sources, 홈 구성, 깨진 링크 0.

**남은 핵심 과제(다음 세션들, 애드센스 재신청 전 권장)**: **출처 표기가 전혀 없는 초기 포스트 약 35개**(5–9월 작성, sources.html에도 없음). 최근 글은 모두 출처가 있어서 대비가 큼. 일부는 구글이 이미 "크롤링됨-미색인"으로 판단(how-long-are-dogs-pregnant, dog-age-human-years, how-much-to-feed-a-dog, how-to-tell-if-dog-is-overweight, how-much-should-senior-dog-eat, what-to-feed-pregnant-dog, pet-euthanasia-cost, cat/dog vet visit cost, why-is-my-cat-always-hungry).
- 방법: 글마다 핵심 수치를 검증 가능한 출처(AAHA·WSAVA·AAFP·Merck·Cornell·VCA·ASPCA·대학병원)로 확인 → 틀린 건 정정, 확인 안 되는 건 삭제, 본문에 출처 문장 + sources.html 항목 추가. 복제 의심 개 원본(임신 급여 주차별 % 표 등)도 같이 검증.
- 우선순위(트래픽·미색인 순): puppy-weight-chart, how-often-vet-visits-cat, how-much-does-a-cat-vet-visit-cost, flea-tick-prevention-cost, how-much-should-senior-cat-eat, signs-of-cat-labor, what-to-feed-pregnant-dog, how-to-tell-if-dog-is-pregnant, how-long-are-dogs/cats-pregnant, dog-quality-of-life-assessment, how-much-does-a-vet-visit-cost, how-to-tell-if-dog-is-underweight, true-cost-cat-vs-dog, annual-cost-of-owning-a-dog, dog-age-human-years, how-much-to-feed-a-dog, how-to-tell-if-dog/cat-is-overweight, why-is-my-cat-always-hungry, dental cleaning, euthanasia, vaccination schedule, spay-neuter, regression 2개, stool chart, signs-of-dog-labor, reduce-vet-costs 2개, how-much-should-a-cat-weigh.
- 한 세션 5–8개씩, **신규 확장은 이 작업 동안 주 1개 이하로 줄이고 이쪽 우선** 권장(사용자 확인 필요 — 전략 변경 아님, 순서 조정).
- 재신청 시점: 위 작업 대부분 끝난 뒤.

### 세션 BQ — 출처 없는 초기 글 전체 수정 (11/24, 사용자 지시: "전부 다 고쳐라")

**완료·배포**
- **1묶음 임신·출산 6개**(13ec822): how-long-are-dogs-pregnant, how-to-tell-if-dog-is-pregnant, signs-of-dog-labor, how-long-are-cats-pregnant, signs-of-cat-labor, what-to-feed-pregnant-dog 전면 재작성(Cornell·Merck·VCA·AKC). 사실 오류 정정(착상 10–12일, ">4시간 간격", 급여 2배 등).
- **2묶음 체중·급여 9개**(45cc77d): 개 과체중(APOP 2022 59%·AAHA 2014 BCS 1점=10%·주 1–2%·Kealy 2002), 고양이 과체중(61%·WSAVA·주 0.5–2%), 개 저체중, how-much-to-feed-a-dog(Merck 배수표·칼로리표 재계산), 시니어견·시니어묘 급여(VCA·AAHA 2023), how-much-should-a-cat-weigh(APOP 품종표), why-is-my-cat-always-hungry, **puppy-weight-chart 전면 재작성**(PetMD 2025 성장 종료 나이·성견 체중 규칙, Merck 주간 증가량 2–4g/일/kg).
- **도구 오류 발견·수정**: Dog Weight Calculator가 "현재체중÷주령×성숙주령" 직선식을 써서 성견 체중을 크게 과대 추정(소형견 8주 기준 ×5, PetMD 규칙은 ×3). → PetMD 규칙(토이·소형 6주×4/8주×3, 중·대형 4개월×2, 초대형은 규칙 없음 안내) + 주간 증가량 모드 + BCS 이상체중 모드로 재작성. 성견 "크기별 범위 판정" 모드는 순환논리라 삭제.
- **e87bbd3**: 키튼 차트 재작성(ASPCA 1–8주 표 정확값, ASPCA "월 1파운드", VCA 30주 80%·40주 성체 크기, APOP 대형묘 표 — 기존 NFC "~3년"은 APOP "최대 5년"과 충돌해 정정). Cat Weight Calculator: 키튼 직선 예측·키워드 나열 메타 삭제, APOP 12품종×성별 비교 + BCS 이상체중 모드. Kitten Age Estimator 체중 구간을 ASPCA 표로 교체.
- 검색어 겨냥 FAQ 변형 추가 삭제 15개(비용·치과·안락사·벼룩·리터·진료주기), 검색 메타 문장 4개 정리.

**남음 (WebFetch 월 한도 걸려 14:10 KST 이후 재개)**
- 3묶음 비용 10개: annual-cost-of-owning-a-dog, true-cost-cat-vs-dog, how-much-does-a-vet-visit-cost, how-much-does-a-cat-vet-visit-cost, reduce-vet-costs dogs/cats, dental-cleaning, euthanasia, spay-neuter, flea-tick. 출처 후보: Rover COPP 2026(rover.com/blog/press-release/copp-2026/), ASPCA pet-care-costs, NAPHIA SOI 2026 하이라이트 PDF(평균 보험료), APPA 2026 개 보고서, AAHA 2019 치과 가이드라인, AAHA 2019 견 생애단계(크기별 중성화 시기), CAPC.
- 4묶음 8개: how-often-vet-visits dog/cat, puppy-kitten-vaccination-schedule, potty/litter regression, stool chart, dog-quality-of-life-assessment, dog-age-human-years.
- 끝나면 재신청 시점 판단(최소 전부 배포 + 재크롤 시간).
- **BQ 이어서 (14:15 이후, WebFetch 복구 후)**
  - **3묶음 비용 10개 완료(d44f1a2)**: 출처 체계 — Synchrony/CareCredit 2025–26 전국 평균 진료비 연구(검진 개 $56–$129·고양이 $57–$130, 백신·혈액·X-ray·초음파·치과 $379/$395·중성화 개 $455/$487·고양이 $353/$262·응급입원 $1,323/$1,144), PetMD(Coates 2025) 가격범위·검진주기, Preventive Vet 응급 비용표, Rover 2026(중형견 월 $145–$505·고양이 $70–$305·평생 $39,350/$32,527), ASPCA 2021 표(연 $1,391/$1,149 — 하루 보딩 $25 포함임에 주의), NAPHIA 2025 보험료(개 $836·고양이 $435). 치과 Merck·AVDC·AAHA, 중성화 AAHA 2019 체중기준·fix by five·ASPCA 회복, 안락사 PetMD(Koehler)·Lap of Love, 벼룩 Chewy 실가격(11월)·CAPC·FDA Bravecto Quantum. 진료비 절약 개/고양이 쌍은 서로 다른 내용으로 재작성.
  - **4묶음 8개 완료(3548d24, 1c64bf8)**: 접종(AAHA 2022 견·AAHA/AAFP 2020 묘), 진료주기 개/고양이(PetMD·AAHA/AAFP 생애단계), 개 나이(PetMD 크기별 규칙, Cell Systems 연구 연도 2019→**2020 정정**), 개 QoL(Villalobos 0–10·>35, AAHA 통증), 배변 퇴행(Ballantyne DACVB), 리터 퇴행(FelineVMA·Cornell), 변 차트(Purina 점수·PetMD·Merck AHDS·CDC). Dog Age Calculator 표를 PetMD 규칙 중간값으로 맞춤. 개 저체중 FAQ 2개(그레이하운드·퍼피 쿼리형) 정리·출처 보강.
  - **남은 것(다음 세션)**: 출처 없는 **도구 페이지** 점검 — annual-pet-cost-calculator, pet-boarding/grooming-cost-calculator, flea-tick-prevention-cost-calculator(가격이 포스트 Chewy 값과 다를 수 있음), cat-vaccination-schedule-calculator(FeLV 비용 등), pet-insurance-cost-estimator, dog/cat vet visit scheduler. 고양이 QoL 포스트는 "1 to 10", 개 QoL은 원표 기준 "0–10"으로 표기 차이(원 출처 자체가 혼용).
  - 애드센스 재신청: 이번 수정분이 재크롤된 뒤(최소 1–2주) 권장.

### 세션 BQ (11/25) — 출처 없는 도구 페이지 수정 (사용자 지시: "나머지 전부 진행해")

**완료·배포**
- **T1 비용 도구 9개(2cf312d)**: annual-pet-cost, boarding, grooming, flea-tick, insurance estimator/claim, spay-neuter cost, dental cost, heartworm — 임의 배수·직선식 제거, Synchrony·Rover·ASPCA·NAPHIA·Chewy·CareCredit 가격표 또는 사용자 견적 입력으로 교체.
- **T2 건강·번식 도구(2d600d3, b6ffe7f, 380fac4, fdbfec2)**:
  - 개 임신(Cornell 63일·교배일 ±7/배란일 ±1–2, 견종크기 보정 삭제), 고양이 임신(VCA 63–65일·60–67 정상·71일), 개/고양이 발정(Cornell·VCA — 크기별 주기표·12°F 단계 등 임의값 삭제, 사용자 주기 입력), 이갈이(AKC·VCA — "중성화 때 유치 발치" 권고는 VCA와 정반대라 정정), 더위(NWS 열지수·AVMA 차량온도·Hall 2020·Beard 2024·RVC 냉각 — 임의 패널티 점수·산책시간 삭제), 추위(NWS 체감온도·Cornell·AVMA·Anchorage AACC 툴 — Tufts 임계값 미확인으로 삭제).
  - 수면 호흡수(VCA·Scansen — CEG 출처 표기 정정), 수유(NKC·Maddie's 기반 27ml/100g·ASPCA 2배 한도·Pasadena/Kitten Lady 간격·강아지는 VCA kcal÷라벨 kcal/ml로 분리), QoL 2개(HHHHHMM 0–10점·Villalobos >35, 52점 단계 삭제).
  - pet-weight(BCS 기반 AAHA 10%/점으로 전환, 임의 크기별 범위 삭제), 배변훈련(AKC 월+1·Ballantyne 2–3시간, 크기별 완성시기표 삭제), 리터(Kitten Lady·PetMD·FelineVMA), 중성화 회복(ASPCA 지침 전체 — 콘 기간·종이 모래 미확인 삭제), 진료 스케줄러 2개(PetMD — 강아지 간격 3개월 버그 수정, 만성질환 3개월 삭제), 귀 재발(Lundberg 2025·Picco — 24%/절반 수치 정정), 제외식이(Olivry 2015 8주 양종, 고양이 12주·GI 4주 삭제, Mueller 2017 혈액/타액검사).
- **T3 행동·플래너 8개(abaf8ca)**: 고양이 합사(FelineVMA·UC Davis, 기간 창 삭제·단계 기준), 개 합사(ASPCA 1주 규칙), 차 불안(VCA), 캐리어(AAFP 6단계), 신생아 준비(PetMD·AKC·ASPCA), 해외 이동(USDA APHIS EU·영국·일본 실제 요건, 3단계 가상 티어 삭제), 분리불안(ASPCA·Bain 2025), 보험 대기기간(NAIC 모델법: 사고 대기 금지·질병/정형 30일 상한·검진 면제).
- **접종 계산기 2개(9a1ef23)**: 비용을 Synchrony 평균으로, 일정 문구를 AAHA/AAFP로. 키튼 나이 추정기 백신 FAQ 정정.
- 모든 변경분: sources.html 항목, llms.txt, index·tools/index 소개문 갱신. QA ALL CLEAN, 렌더·JS 테스트 통과.

**남음 (WebFetch 월 한도 — 14:10 KST 이후 재개)**
- 접종 계산기 2개 본문의 CAPC 구충 일정 확인, cat-urinary-emergency-checker, dog-mobility-arthritis-screening, pet-diarrhea-triage, raw-feeding, titer-test, pet-food-calorie, neuter-timing-by-breed-size.

**BQ 이어서 (11/25 14:30 이후) — T4 완료(091b75d 외)**
- 접종 계산기 2개: CAPC 구충(양종 2주 시작·2개월까지 2주마다·6개월까지 매월·이후 분기, 분변검사 첫해 4회·성체 2회), Merck 회충(강아지 태반감염 주경로·고양이는 태반감염 없음). llms.txt의 "고양이 ~3주 시작" 정정.
- 고양이 요로 응급(AVMA·Cornell FLUTD), 개 관절 스크리닝(Wright 2022 JSAP 500마리·민감도 88.2%·특이도 70.5%, AAHA tier 주장·6–18% 삭제), 고양이 관절(Enomoto 2020·NC State — 출처 줄 추가), 설사 트리아지(VCA 금식 기본 아님·GI 처방식, PetMD 하루 이상, Cornell MDR1 로페라미드), 칼로리(AAHA 2021 Box 1 계수·시니어견 ×0.88 VCA), 생식(AAHA kcal÷사용자 kcal/lb·가격, 80/10/10은 관행 표기, AVMA·FDA 15/196 살모넬라·32/196 리스테리아), 항체가(CAVIDS $60/$31·3년/1년 재검·렙토 등 항체가 불가), 중성화 시기(Hart 2020 35견종·혼종 5체중군·2024 5견종 실제 수치로 전 항목 교체 — 셸티 요실금 방향 반대로 적혀 있던 것 정정, 도베르만 암 추세·초대형 "12개월 넘게" 문구 미확인 삭제).
- 고양이 나이 계산기: "메인쿤도 같은 속도" 미확인 주장 → AAHA/AAFP 단일 환산표 설명으로.
- 남은 도구 페이지는 모두 본문 인라인 출처 있음(출처 줄 형식은 일부만). 애드센스 재신청: 재크롤 1–2주 후, 핵심 페이지 색인 요청, 커버리지 "크롤링됨-색인 안 됨" 추이로 판단.

**BQ 이어서 (11/25 17:30 이후) — 글 독창성 보강 (사용자: "보강해버려")**
- 초기 일반 주제 글 25개에 그 글에만 있는 섹션 추가: 계산 예시(급여·체중감량·임신 날짜·출산 소요시간·접종 첫해 비용·화장실 재훈련 하루 일정·리터박스 배치), 출처 교차검증(Merck vs AAHA 2021 계수, PetMD 4개월×2 vs Merck 주간증가, ASPCA 표의 하루 15g, ASPCA $225 vs 2025–26 항목가, 개/고양이 연간 차이 항목별 분해, 응급비 = 보험료 몇 년치).
- 정정: 개 과체중 예시 이상체중 32kg → 35kg(45÷1.3, 도구 공식과 일치). 고양이 과체중 글의 "습식이 감량에 더 효과적" 미확인 주장 삭제.
- 추가(17:45): 치과 비용(고양이 청구서 예시 $944), 중성화(AAHA 체중기준 vs Hart 견종 데이터 불일치 표). 나머지 미보강 글은 계산·비교할 근거 데이터가 없어 보강 불필요로 판단.
- 9월 이후 질환 비용 글(29개)은 주제·연구 데이터 자체가 특화돼 있어 손대지 않음. 미보강: 저체중 개/고양이, 강아지 운동, 변 차트, 진료주기 2개, 치과·안락사·중성화·벼룩·QoL 2개.

### 세션 BR — 기대수명 계산기 2개 + 대기기간 트래커 보강 (12/1 오전, 커밋 1d555da)
- 신규 도구: `dog-life-expectancy-calculator`(Teng 2022 VetCompass 생명표·견종 18개 기대수명·McMillan 2024 중앙값 23견종+크기, 연구 간 차이 설명), `cat-life-expectancy-calculator`(Teng 2024 성별·잡종/순종 표, 견종 기대수명과 n). 나이 계산기·시니어 급여 글에서 역링크.
- `pet-insurance-waiting-period-tracker`: 보험사 프리셋(Trupanion·Lemonade·Healthy Paws·Pets Best×2·Fetch·Spot) + 보험사 자체 페이지 기준 10개사 표(2026.12), 비교 사이트 간 불일치 메모.
- 도구 수 55.

### 세션 BS — 주간 (12/1): 코어 업데이트 후 첫 비교 + 신규 2개 + 키튼 월령표
**GSC(~11/28)**: 11월 코어 업데이트는 11/10 시작, **11/24 완료**(13일 20시간). 완료 후 주 노출 ~8,300(11/23주 6일 7,098), 순위 22.5 — 10월 중순(주 13–16k, 순위 10)보다 낮고, 10/26–11/8 급락기(주 2.5–4.8k)보다는 높음. 클릭 일 2–9.
- **키튼 차트 주간 노출 급감**: 내보내기 차이로 지난주 +428(그 전주 +5,269). 11/24(BP: 월령별 굵은 질문 13개 → 소제목 4개로 통합)와 코어 업데이트 완료가 같은 시점이라 원인 분리 불가. 월령 쿼리(how much should a 3/4/5/6/7 month old kitten weigh, kitten weight chart kg 538 등)는 여전히 노출 많음.
  → 질문형 문장 복원 대신 **월령표에 5·6·7개월 행과 kg 열 추가**(ASPCA 월 1파운드 규칙은 "규칙이 유지된다면" 단서, 7개월은 VCA 80% × 성묘 8–12lb 계산이라고 명시). 다음 주간에 키튼 노출 회복 여부 확인.
- 기타 주간 증가: 보험 대기기간 트래커 +539(순위 42→23, 오늘 오전 보강 전 데이터), how-much-should-a-cat-weigh +499(순위 38.7), 고양이 저체중 +487(23 유지), guinea pig +372(6.3), ACL +300(순위 49).
- 쿼리: **TPLO 비용 묶음 25개 이상 변형이 순위 45–58**(tplo surgery cost 39, how much does tplo surgery cost 31 등) → ACL 포스트 제목을 "TPLO Surgery Cost for Dogs vs Lateral Suture vs No Surgery…"로 변경(본문 유지). why does cat litter fail/crashing(132, 순위 8)은 게임/앱 쿼리로 보여 무시. guinea pig neuter cost(37+23, 순위 9)·bexacat/senvelgo는 기존 글이 이미 다룸.
**색인(11/27 기준)**: 크롤링됨-미색인 11(옛 초기 글들, 최종 크롤 7–9월이 대부분 — 11/24–25 수정본은 아직 재크롤 안 됨. 사용자가 URL 검사로 색인 요청하면 빨라질 수 있음). **발견됨-미색인 13 — 11월 신규 비용 글 전부(애디슨·백내장·쿠싱·당뇨·갑상선·혹·림프종·발작약·Felycin·FIP·ProHeart·솔렌시아·Zenrelia), 한 번도 크롤 안 됨.** 구글이 사이트 크롤 우선순위를 낮게 두는 신호. 신규 글은 Bing에서는 노출됨.
**Bing**: 키튼 1,340·cat vet visits 1,275(CTR 2.75%)·cat vet cost 836·flea tick 635(순위 3.4). 키워드는 cat health checkup schedule 255(순위 5, 클릭 0) 외 기존 페이지로 커버.
**GA(11/3–11/30)**: 활성 960, 직접 649(싱가포르 168 — 봇 여부 단정 안 함), 구글 오가닉 191, bing 44.

**신규 2개(롱테일·기존 클러스터 확장, 수익성: 약값·보험 관련)**:
- `vetmedin-pimobendan-cost-for-dogs` (심장 클러스터). 경쟁: GoodRx·PharmacyChecker·저품질 AI 사이트 — 중간. 차별점: **정제 크기별 mg당 가격**(1.25mg $1.10/mg, 5mg $0.54, 10mg $0.33 — Chewy·PetSmart 12월 가격), 라벨 용량(0.5mg/kg/일 2회 분할, 반 정 단위 반올림)으로 체중별 월 비용과 "같은 용량이 정제 선택에 따라 최대 2배", FDA 2025.12.19 B2 정식 승인, 2024.4 제네릭 Pimomedin(CHF 적응증만), FDA 2024.11 조제약 서한, EPIC 중앙 1,228일 비용 예시(10kg 약 $3,300). 2.5mg 가격·제네릭 가격·조제약 함량 연구는 확인 못 해 안 씀. 심잡음 포스트의 피모벤단 "$30–$80" → "10kg 이하 $40–$85(온라인 정가)"로 정정·링크.
- `dog-allergy-testing-cost` (알레르기 클러스터). 경쟁: PetMD·Vety·Hepper·AI 사이트 — 중간. 차별점: **검사는 진단용이 아님**(Hensel 2015 ICADA — 임상 진단 후 면역요법 항원 선택용), 식이 알레르기 혈액·타액·털 검사 불신뢰(Mueller & Olivry 2017), 면역요법 664마리(Fennis 2022: ≥50% 개선 59.9%, 단독 조절 31.5%, 정기 재진 69.3%, 스테로이드 병용 38.5%) vs AKC 피부과 전문의(60–70%, 단독 약 20% — 출처 간 차이 명시), 30kg 개 2경로 비용 비교(1년차 검사 경로 $1,450–$2,000 vs 아포퀠 $1,070, 2년차 반응별). 면역요법 월 $60은 한 병원 가격이라고 명시.
- 연결: 메인 패널(senior dog: Vetmedin, adult dog: 알레르기 검사), 아포퀠·Zenrelia 관련글, sources 2항목(+Mueller 항목에 사용처 추가), llms 2항목.
**검증**: QA ALL CLEAN, 360/1280 넘침 0(신규 2 + 키튼 + 심잡음).

**페이지 수**: tools 55 + posts **69** + checklists 16 = **140**.
**다음 확인**: 키튼 차트 주간 노출(월령표 보강 후), ACL/TPLO 쿼리 순위(제목 변경 후), 발견됨-미색인 13개 크롤 시작 여부, 크롤링됨-미색인 11개 재크롤.

### 세션 BT — 사용자 QA·SEO 점검 결과 반영 (12/4)
**계산기**
- dog-age: 0.5–1세 구간 보간 추가(6개월 9 → 1세 15; 기존엔 table[-1]로 NaN), 16세 이상 오프바이원 수정(16세 = 표 마지막 값, 15.9→80, 16→80, 17→84).
- 체중·나이 0/음수 검증: 칼로리, 고양이·개 체중(3모드), 접종 2개(나이 전부 비면 알림 — 기존엔 0주로 계산), 진료 스케줄러 2개, 이갈이, 항체가(반려동물 수·백신가), 리터 훈련(고양이 수), 보험 청구(이미 낸 공제액), 연간 비용(음수 식비·미용·숙박).
- cat-weight: 하한 null(메인쿤·러시안블루 수컷)이면 같은 품종 암컷 하한으로 판정, 양쪽 다 null이고 그 이상이면 "No typical range is published for this sex — check body condition".
- 칼로리 계산기: 감량↔유지 전환·종 변경 시 결과 숨김/비움. 연간 비용: 개↔고양이 전환 시 결과 초기화.
**SEO/메타**
- 4개 레이아웃의 title·meta description·og:title/description에 `| escape`(따옴표 들어간 설명 잘림 해결).
- post.html JSON-LD: `| escape` → `| jsonify`(HTML 엔티티가 JSON 문자열에 그대로 들어가던 문제), Article에 image(ImageObject 1200×630)와 publisher.logo 추가.
- `_includes/social-meta.html`(og:site_name, og:image 1200×630 + alt, twitter:card summary_large_image, twitter:title/description/image)을 4개 레이아웃 전부에 include. 이미지: `/images/og-default.png`(Playwright로 생성, 브랜드 색), `/images/logo.png`(512×512 발바닥).
- 홈(`/`)에만 Organization + WebSite JSON-LD(@graph, default.html 조건부).
- sources.html: AAFP "Getting Your Cat to the Veterinarian" PDF → catvets.com HTML 페이지(같은 내용)로 교체. muni.org Weather Safety Tool PDF는 12/4 확인 시 열려서 유지(링크 체커 봇 차단일 가능성) — 다시 404가 확인되면 대체 출처 없으니 삭제 검토.
**모바일**: post.html에서 `{{ content | replace: '<table>', '<div class="table-wrapper"><table>' | replace: '</table>', '</table></div>' }}` — 마크다운 표 전부 래핑(포스트에 원시 HTML 표 없음 확인).
**연락처**: 개인 네이버 메일 유지(사용자 기존 지시). 도메인 메일은 사용자가 Cloudflare Email Routing 등 설정해야 가능, 문의 폼은 Formspree 등 외부 계정 필요 — 사용자 결정 사항.
**검증**: 로컬 Jekyll 불가(rubygems 403) → python-liquid로 레이아웃 렌더해 152페이지 확인: JSON-LD 280개 파싱 OK·엔티티 0, og:image/twitter:card 누락 0, 포스트 미래핑 표 0, 375px 포스트 70개 넘침 0. JS 테스트 통과. QA ALL CLEAN(qa.py NEW BADGE 규칙은 tools/index.html만 검사하도록 수정 — 홈에는 더 이상 도구 카드 없음).
- **전수 입력 테스트(12/4 오후)**: 55개 도구 × 선택박스(기본값/첫 옵션) × 입력값(빈 값·0·음수·999999·0.4·10)을 Playwright로 자동 실행(/home/claude/work/fuzz.js). 결과창의 NaN/undefined/Infinity/음수 금액, 예외, 잘못된 값이 그대로 계산되는 경우를 수집.
  - 고친 것: 치과 비용(종 미선택 시 $NaN → 알림, 음수·42개 초과 치아 알림), 중성화 비용(종 미선택 시 예외 → 알림, 체중 음수/350lb 초과 알림), 체중 상한(칼로리·개/고양이 체중·펫 체중·생식·심장사상충·벼룩: 개 350lb/고양이 50lb 초과 시 확인 요청, 강아지 모드는 24주·250lb 초과), 보험료 추정(음수 견적·공제액, 보상률 0–100% 밖 알림), 임신 계산기 2개(교배일이 120일 넘게 지났으면 날짜 확인 요청 — 기존엔 "Day 702" 출력), 새끼고양이 나이 추정(음수 체중 알림 후 제외).
  - 재실행 결과 NaN·예외 0건. 남은 "그대로 계산" 항목은 선택박스만 있는 도구이거나 0이 정상값인 경우(0°F, 0세 신생아, 식비 0 등)라 정상.

### 세션 BU — 주간 (12/8)
**GSC(~12/5)**: 코어 업데이트 완료 후 2주차 — 11/30주 6일 노출 7,523·클릭 41·순위 23.5(11/23주 8,241·30·22.8). 일 노출 ~1,150–1,380로 안정, 클릭 일 6–8로 소폭 증가. 10월 중순 수준(주 13–16k, 순위 10) 회복은 아직.
- 내보내기 차이(3개월 창이라 "새 7일 − 빠진 7일" — 주간 노출 그 자체가 아님, 지난주 해석 주의): 키튼 차트 +800(지난번 +428), guinea pig +572(순위 6.3), 보험 대기기간 트래커 +546(순위 23→18.6), 고양이 저체중 +496(23.8), 당뇨 +350(9.4), how-long-are-cats-pregnant +325(순위 46–48로 약함), ACL/TPLO +260(48.5 — 제목 변경 효과 아직 없음).
- 쿼리: 고양이 저체중 묶음(is my cat underweight 545·underweight cat 473·why is my cat so skinny·cat losing weight in hindquarters 등 순위 23–40) — 포스트에 근육 손실 섹션 이미 있음, 손대지 않음. **bexacat cost/price(64+38, 순위 20–28)** → 당뇨 포스트 보강. cat bmi calculator 27(44위) — 고양이 체중 도구에 FBMI 언급만 있음, 후보로 보류.
**색인(12/4)**: 크롤링됨-미색인 12(옛 글 + **/handover/** 7/12 크롤 — 지금은 _config exclude에 있어 빌드 안 됨, 조치 불필요), 발견됨-미색인 13(11월 비용 글, 여전히 미크롤).
**Bing**: 기존 페이지 노출 유지(키튼 1,329·cat vet visits 1,261). 키워드 신호: "once a year flea and tick shot cost" 변형 다수(순위 2–5), "cost comparison of oral flea tick heartworm for dogs over 45 lb"(1.5), "credelio quattro cost vs buying separately"(1), "3 shots heartworm treatment 25 lb dog"(9). freelap은 의미 불명 — 무시.
**GA(11/10–12/7)**: 활성 1,108, 직접 805(싱가포르 246), 구글 오가닉 205.

**작업**
- 신규 `simparica-trio-vs-nexgard-plus-vs-credelio-quattro-cost`(Bing 콤보 쿼리 대응, 수익성: 처방 구충제). 경쟁: 상품 페이지·Tractor Supply·AI 사이트 — 중간. 차별점: Chewy 6팩 정가로 20/40/70lb 연간 비용 + **NexGard+Heartgard Plus 별도 구매 대비 절약액이 체급 커질수록 $67–70 → $17–38 → $2–16로 줄어듦**, 보장 차이(Quattro 조충, NexGard PLUS 라임 표시), 이속사졸린 신경계 주의, 연 1회 주사(Bravecto Quantum·ProHeart 12) 링크. NexGard PLUS 17.1–33·66.1–132lb Chewy 가격은 못 찾아 "not checked". Bravecto Quantum 가격은 출처 상충(GoodRx "$350–400 추정" vs ThePricer $149–219)이라 안 씀.
- 당뇨 포스트: Bexacat vs Senvelgo **체중별 월 비용** 표 추가(Senvelgo 1 mg/kg·$343.29/30 mL → kg당 월 ~$23; Bexacat 15 mg 1정·90정 $368.39 → 월 ~$124, 30정 $144.19 → ~$146; 손익분기 ~11.8 lb). 출시 당시 "$53 정가" 문구 → 현재 온라인 가격으로 FAQ·표 갱신.
- 연결: flea-tick·ProHeart 관련글, 메인 패널(adult dog), llms, sources 2항목.
**검증**: QA ALL CLEAN, 렌더 375px 넘침 0, JSON-LD 파싱 OK.
**페이지 수**: tools 55 + posts 70 + checklists 16 = 141.
**다음 후보**: cat FBMI 계산기(cat bmi calculator 쿼리 — 출처: Butterwick 2000 공식 확인 필요), 심장사상충 치료 체중별 멜라소민 3회 주사 비용(Bing 25lb 쿼리 — 기존 치료비 포스트 보강 여부 검토).

### 세션 BV — 주간 (12/15)
**GSC(~12/12)**: 12/7주 6일 노출 8,027·클릭 26·순위 19.8(11/30주 8,745·46·23.4) — 순위 개선 지속, 클릭은 주별 변동.
- 내보내기 차이(3개월 창): 키튼 차트 +1,598(월령 쿼리 5–8개월 순위 25–35; "8 month old cat weigh" 82회지만 출처 있는 8개월 수치 없음 → 손대지 않음), guinea pig +646(6.4), 당뇨 +370(9.6; bexacat price 27위·senvelgo cost 20.5위 — 지난주 보강분, 대기), 고양이 저체중 23–25위, how-long-are-cats-pregnant ~45위, ACL/TPLO 48위(변화 없음). 신규 "age calculator math cats" 124회·4.7위.
**색인(12/11)**: 발견됨-미색인 16(11월 비용 글 11개 + Vetmedin·알레르기 검사·고양이 기대수명·Zenrelia 등, 전부 미크롤), 크롤링됨-미색인 12(/handover/ 포함 — exclude 상태라 조치 불필요). 사용자 제공 Coverage로만 판단.
**Bing**: "cat health checkup schedule" 320회·5.2위·클릭 0(+변형 189) → cat vet visits 제목에 "Checkup" 추가. "yearly flea and tick/heartworm injection cost" 변형 반복 → 신규 글.
**GA(11/17–12/14)**: 활성 953, 직접 743(싱가포르 288), 구글 오가닉 131.

**작업**
- 신규 `bravecto-quantum-cost`(수익성: 처방 구충제·동물병원 시술). 경쟁: thepricer·webvet·patifyapp 등 "Bravecto Quantum cost" 단일 페이지 있음 → 차별점: 검증된 클리닉 가격표 4곳 체중 구간별 표(lowcostpetvaccines·99lbanimalclinic·lowcountrypet·GVC PDF 2026-09 갱신), **12개월 vs 8개월(론스타 진드기) 연환산** 대 NexGard 연간(Chewy $329/336/339), Bravecto 츄 대비, **같은 병원 가격표로 Quantum+ProHeart 12 vs Simparica Trio**(15lb 주사 $115 저렴 → 55lb 비슷 → 80lb 츄 $30 저렴). 롱테일: "bravecto quantum vs nexgard cost", "bravecto quantum and proheart 12 cost", "every 8 months".
  - 지난 세션 요약의 Town & Country West(Marietta)·vots.vet 가격은 이번에 재확인 못 해서 제외. Brownsburg($255 vs 츄 1년 $270) 예시만 사용.
- `how-often-vet-visits-cat` 제목: "…? Schedule by Age (2026)" → "…? Checkup Schedule by Age (2026)"(Bing CTR 0 대응, 키워드 반복 아님).
- 연결: 메인 패널(dog), llms, sources 1항목, flea-tick·ProHeart·Simparica 본문+관련글.
**검증**: QA ALL CLEAN, 렌더 375px 넘침 0, JSON-LD OK.
**페이지 수**: tools 55 + posts 71 + checklists 16 = 142.
**다음 후보**: cat FBMI 계산기(지난주 보류 유지), 심장사상충 치료 멜라소민 체중별 비용 보강 검토, Bravecto Quantum 신규 클리닉 가격표 나오면 표 갱신.

### 세션 BW — 주간 (12/21)
**GSC(~12/19)**: 12/13주 노출 14,420·클릭 55·순위 17.3(12/6주 9,249·31·20.3) — 일 노출 1,500 → 2,500대로 급증. **11월 비용 글(발견됨-미색인이던 것) 17개가 이번 내보내기에서 처음 노출 발생**(seizure 175, vetmedin 172, cushing 100, dog diabetes 89, FIP, lymphoma, cataract, addison, zenrelia, solensia, ProHeart, hypothyroid, felycin, lump, allergy, simparica, cat life expectancy) → 색인 진입한 것으로 판단.
- 내보내기 차이(3개월 창): 키튼 차트 +3,166(55k·순위 11, 월령 쿼리 15–35위 — 월령별 섹션 추가는 쿼리 반복이라 안 함), guinea pig +772, cats pregnant +592(44위), 고양이 저체중 +476(23위), cat-age-calculator +277(순위 39.6→25.2).
- 쿼리: **"age calculator math cats" 382회·7.25위·클릭 0** → 고양이 나이 계산기에 계산식 보강. **guinea pig neuter 묶음 ~330회·5–9위·클릭 0**(how much does it cost to neuter a guinea pig 116 등) → 일반 비용 글 제목과 의도 불일치로 판단, 전용 글 신규. pimobendan cost/price 47(9–14위, Vetmedin 글), 보험 대기기간 쿼리 44–64위(트래커 이미 충분), golden retriever 겨울 운동 체크리스트(AI 프롬프트형 쿼리, 기존 체크리스트로 충분 — 무작업).
**색인(12/18)**: 이번엔 크롤링됨-미색인만 제공 — 13(Simparica 12/19 크롤 후 대기 추가, 나머지 기존 + /handover/). 발견됨-미색인 자료 없음.
**Bing**: cat health checkup schedule 371+239회 5위 클릭 0 지속(12/15 제목 변경 반영 대기). heartworm 25lb 3회 주사 비용 쿼리 2주 연속 → 심장사상충 치료 글 보강. cat vaccination schedule 50(9위), how much do cat vaccines cost 14(17위) — 고양이 백신 비용 글 후보.
**GA(11/23–12/20)**: 활성 981, 직접 761(싱가포르 329), 구글 오가닉 146, bing 31. Bravecto Quantum 글 조회 4.

**작업**
- 신규 `guinea-pig-neuter-spay-cost`: 경쟁(peteducate·kavee·omlet·포럼 — 약함). 차별점: 미국 공개 가격표(Care For Paws FL $199–$249는 **수술비만**·마취/혈액검사 별도, Boulder Humane $250, 이그조틱 병원 ~$529 포함가, 스페이 ~$633, Chewy 인용 수의사 ovariectomy $600–$1,200 / OHE $1,500–$2,600), 수컷 중성화가 행동·싸움에 영향 없음(Wood Green), 수술 후 수 주 가임(RSPCA AU), 난소낭종 절반 이상·flank 접근(Illinois), VIN(감염이 최다 합병증, 먹고 배변 확인 후 퇴원), CEPSAF 마취 사망률(개 0.17·고양이 0.24·토끼 1.39%). 기니피그 3.8% 수치는 원문 확인 못 해 안 씀. 메인 패널엔 소동물 섹션이 없어 미추가(기존 토끼·기니피그 글과 동일).
- `heartworm-treatment-cost` 보강: H3 "What Clinics Charge by Weight" — Emancipet $225/$325/$425/$495(포함 항목 넓음), SPCA of Texas $300/$425/$650/$725/$850(일부 제외, 8세 이상 불가, **12월 확인 시 치료 중단 상태**), HSHV 항목별 견적(Immiticide 회당 $105–$525, 총 $1,434–$3,430). 멜라소민 2.5 mg/kg(Immiticide 라벨) → 25lb ~28mg, 90lb ~102mg. 25lb 예시 패키지 $325–$425. 설명·FAQ 갱신.
- `cat-age-calculator` 보강: "How Cat Aging Works: The Math" — AAFP 2021 차트(1개월=1, 3개월=4, 6개월=10, 1년=15, 2년=24, 이후 +4) 표·공식(24 + 4 × (나이 − 2))·예시. **계산 로직 수정**: 1세 미만이 선형(×15)이라 6개월=8로 나오던 것을 차트 점 보간으로(6개월=10, 9개월=13). 입력 step=any, FAQ·메타 설명 갱신.
- sources.html: 3항목 추가(기니피그, 심장사상충 가격, AAFP 차트) + 기존 귀 항목의 슬래시 연결 문자열 때문에 375px에서 9px 넘치던 것 수정.
- 연결: llms 2곳 갱신/추가, guinea-pig-vet-costs 본문+관련글, rabbit 관련글.
**검증**: QA ALL CLEAN, 렌더 375px 넘침 0, JSON-LD OK, 고양이 나이 계산 AAFP 차트값과 일치(1개월~25년).
**페이지 수**: tools 55 + posts 72 + checklists 16 = 143.
**다음 후보**: 고양이 백신 비용(Bing 신호, 중복 확인 필요: puppy-kitten-vaccination-schedule에 비용 있는지), cat FBMI 계산기, 다중 반려동물 보험 할인(보험 CPC 높지만 AI 생성 경쟁 사이트 다수·보험사별 수치 상충 → 보류).

### 세션 BX — 애드센스 "가치 없는 콘텐츠" 재점검 (12/22)
사용자: 독창성·사용자 가치 기준으로 괜찮은지, 전체 점검, 광고 게재는 안 하더라도 승인은 받고 싶음(실업급여 사유).
**점검 결과(콘텐츠 자체는 큰 문제 없음)**
- 분량: 포스트 최소 944단어(중앙 1,345), 도구 최소 656(중앙 1,030), 체크리스트 최소 752. 얇은 페이지 없음.
- 페이지 쌍 유사도(종 단어 정규화 5-gram): 최고 개/고양이 QoL 계산기 0.40(같은 HHHHHMM 척도 설명이라 정상 범위), 개 임신 계산기↔임신 기간 글 0.37(공유 문장 9/60, 사실 표 수준), 덴탈 계산기↔덴탈 글 0.32(6/50). BP(11/24) 때의 문단 복제는 해소된 상태.
- 깨진 내부 링크 0, 미완성 문구(coming soon·TODO 등) 0, 신뢰 페이지 7종 있음, 제목 브랜드 중복은 BP 때 수정 완료(GA의 "— PetPawCalc — PetPawCalc"는 과거 기록).
- **핵심 발견**: 12/18 크롤링됨-미색인 13개 중 10개가 **11/24–25 전면 재작성 이전에 마지막으로 크롤링**됨(7/7×4, 7/10, 8/20, 9/9, 9/24, 9/29, 11/15–16). 구글은 고친 버전을 아직 못 봤고, 11/25 재신청도 그 상태에서 심사됨. 11월 비용 글 17개는 이번 주에야 처음 노출.
**조치**: 404 페이지에서 애드센스 스크립트 제외(default.html `unless page.url == '/404.html'` — "코드만 있는 빈 페이지" 회피). 콘텐츠 대량 재작성은 하지 않음(효과 대비 위험).
**사용자 할 일(코드 밖)**: GSC URL 검사 → 색인 생성 요청 11개(how-much-does-a-vet-visit-cost, why-is-my-cat-always-hungry, what-to-feed-pregnant-dog, how-to-reduce-vet-costs-for-cats, how-much-should-senior-dog-eat, puppy-kitten-vaccination-schedule, how-long-are-dogs-pregnant, dog-age-human-years, how-much-to-feed-a-dog, how-to-tell-if-dog-is-overweight, tools/dog-separation-anxiety-screener). /handover/는 이미 404라 자연 제거(원하면 삭제 도구).
**재신청 시점**: 위 페이지 최종 크롤 날짜가 11/25 이후로 바뀌고 크롤링됨-미색인 수가 줄어든 뒤(대략 1월 중순). 주간 작업 때 Coverage로 확인.
**선택 사항(사용자 결정)**: 본인 반려동물 실사진 등 직접 경험 요소 — 실명 불필요.

### 세션 BX 이어서 — 사용자 질책 후 실제 결함 검사 (12/22)
사용자: "똑바로 했냐", 12/4 외부 QA(피클)에서도 결함이 나왔는데 문제없다고 했던 것 지적. → 표본 확인이 아니라 기능·기술 검사를 다시 돌림.
**찾아서 고친 결함 (a53728c 외)**
1. **연도 목록 하드코딩 6개 도구** — 진료 스케줄러 2개는 2020–2026까지만 있어 **1월부터 2027년 방문을 선택 불가**였음. 발정 2개(2024–2027), 임신 2개(2025–2027)도 같은 구조. → 현재 연도 기준 자동 생성(스케줄러 −6~0, 발정 −2~0, 임신 −1~+1).
2. **없는 날짜(2/31 등) 조용히 다음 달로 넘김 — 14개 도구 중 13개**(엘리미네이션 플래너만 검사함). → 발정·임신·캐리어·고양이/개 합사·차 불안·출산 준비·대기기간·해외 이동·중성화 회복 전부 알림 후 중단.
3. **발정 계산기에 오래된 날짜 입력 시 과거의 "다음 발정일"을 그대로 표시**(예: 2024년 입력 → "Next heat: Jan 22, 2024"). 미래 날짜도 허용했음. → 미래 거부, 고양이는 42일(주기 최대) 지난 날짜, 개는 예상 다음 발정 +21일 지난 경우 최근 발정일 입력 요청. 진료 스케줄러는 미래 방문일 거부.
4. 진료 스케줄러: 8세 성견·성묘에게도 "(첫 부스터는 마지막 키튼/퍼피 방문 1년 뒤)" 표시 → 24개월 미만일 때만.
5. 출산 준비 플래너: 1년 전 출산예정일도 계획 출력 → 60일 넘게 지난 날짜는 알림.
**검사했고 이상 없음**: 55개 도구 × 2개 시나리오(첫/끝 옵션) 결과 문구 전수 확인, 기존 퍼저(빈값·0·음수·극값) 재실행(12/4 확인분 외 신규 없음), 155페이지 375px 넘침 0(도구 목록 가로 스크롤 메뉴는 의도), JSON-LD 파싱 전부 OK·FAQ 스키마 질문 전부 화면에 존재, 제목/설명 누락 0·중복 0, H1 1개·canonical 전부, 이미지 alt 누락 0, 깨진 내부 링크 0, 교차 페이지 수치(NexGard·ProHeart·NAPHIA·고양이 나이) 일치.
**SEO 도구 경고 수준(안 고침, 승인 무관)**: 제목 70자 초과 110페이지, 설명 170자 초과 134페이지 — 사이트 전체 스타일. 구글은 잘라서 표시하거나 재작성. 바꾸려면 H1과 분리한 seo_title 필드 필요.
**못 한 것**: 외부 링크 208개 생존 확인 — 작업 환경에서 외부 사이트 접속 불가. GitHub Actions 링크 검사 워크플로(lychee, 결과를 별도 브랜치에 커밋)를 추가하려 했으나 자동 안전 검사에서 차단됨(쓰기 권한 워크플로 추가). 사용자가 명시적으로 요청하면 재시도 가능. 12/4에 PDF 404 정리, 12/8 이후 추가 링크는 추가 시점에 열어 확인.
