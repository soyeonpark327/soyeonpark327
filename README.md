<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7F9,100:F0C987&height=220&section=header&text=Soyeon%20Park&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Backend%20Developer&descAlignY=58&descSize=18" width="100%"/>

<a href="https://www.gitanimals.org/en_US?utm_medium=image&utm_source=soyeonpark327&utm_content=farm">
<img
  src="https://render.gitanimals.org/farms/soyeonpark327"
  width="600"
  height="300"
/>
</a>

</div>

## Projects

### [Glocalizer](https://github.com/Linkshimcat/Glocalizer)
한국어 이모티콘을 다국어로 현지화하는 SaaS (NAVER OGQ마켓 AI 공모전 출품작). Node.js/TypeScript 백엔드, React 프론트엔드, PaddleOCR·LLM 기반 OCR/번역 파이프라인.

**담당 작업 하이라이트** — 전체 기록은 [portfolio 레포](https://github.com/soyeonpark327/portfolio) 참고
- OCR 엔진 벤치마크 및 아키텍처 전환 — IoU 지표로 PaddleOCR·Gemini·GPT 3개 provider를 직접 비교 평가해 주력 엔진 교체 (IoU 0.637 → 0.914) ([#29](https://github.com/Linkshimcat/Glocalizer/pull/29))
- 배경 정리(cleanup) 최난도 케이스(그라데이션·사진 노이즈·물방울무늬) 합성 벤치마크로 측정해 근본 해결 ([#93](https://github.com/Linkshimcat/Glocalizer/pull/93))
- 클린업 정확도를 17종 합성 벤치마크로 측정·개선, OCR 오독 안전망 설계 등 파이프라인 신뢰성 다수 개선 ([#85](https://github.com/Linkshimcat/Glocalizer/pull/85), [#48](https://github.com/Linkshimcat/Glocalizer/pull/48))

<details>
<summary>전체 작업 내역 보기 (36건)</summary>

- OCR 줄바꿈 병합 로직 개선 — 여러 줄로 나뉜 한글 캡션을 하나의 영역으로 정확히 병합하도록 수정 ([#24](https://github.com/Linkshimcat/Glocalizer/pull/24))
- 이모티콘 변환 완주(다운로드) 횟수 카운팅 기능 설계·구현 — DB 스키마부터 API, 프론트 연동, 관리자 키 기반 접근 제어까지 ([#25](https://github.com/Linkshimcat/Glocalizer/pull/25), [#26](https://github.com/Linkshimcat/Glocalizer/pull/26))
- 폐기된 번역 모델(Groq) 대응 — 공식 문서 기반 사실 확인 후 대체 모델로 교체 ([#27](https://github.com/Linkshimcat/Glocalizer/pull/27))
- OCR 엔진 벤치마크 및 아키텍처 전환 — PIL 기반 ground truth 측정과 IoU 지표로 PaddleOCR·Gemini·GPT 3개 provider를 직접 비교 평가하고, 정확도·안정성·비용을 종합해 주력 OCR 엔진 교체 (PaddleOCR IoU 0.637 → GPT-5.6 Luna 0.914) ([#29](https://github.com/Linkshimcat/Glocalizer/pull/29))
- 이미지 배경 정리(cleanup) 안전 임계값 버그 진단·수정 — 단색/투명 배경에서 정상적인 지우기 비율(71~87%)을 위험으로 오판해 수동 처리로 빠지던 문제를 실제 파이프라인 재현·측정으로 근본 원인 규명 후 수정, manual cleanup 비율 3/8 → 0/8로 개선 ([#46](https://github.com/Linkshimcat/Glocalizer/pull/46))
- 실사용 이미지 재현으로 Luna OCR의 캡션 분절 비결정성 발견·수정 — 같은 캡션이 호출마다 다르게 쪼개져 클린업이 부분적으로만 성공하던 문제를, 기존 PaddleOCR용 같은 줄 병합 로직을 재사용해 provider 무관하게 해결 ([#47](https://github.com/Linkshimcat/Glocalizer/pull/47))
- Vision LLM(Luna) OCR 오독 안전망 설계·구현 — 반복 호출해도 신뢰도 점수로 정답/오답을 구분 못 하는 사례를 실측으로 확인하고, PaddleOCR와 결과를 대조해 불일치 시 자동승인 대신 검수로 전환하도록 처리, 크기가 다른 박스 간 대조를 위해 IoU 대신 겹침 비율 지표 직접 설계 ([#48](https://github.com/Linkshimcat/Glocalizer/pull/48))
- 반복 패턴 배경 인페인팅 스머지 문제 해결 — 색 분산 기반 가설을 실측으로 반증한 뒤, 자기상관(autocorrelation)의 트로프+리바운드 패턴으로 배경의 주기성을 직접 감지하는 알고리즘을 설계해 그라디언트 오탐 없이 반복 패턴만 정확히 걸러내도록 구현 ([#49](https://github.com/Linkshimcat/Glocalizer/pull/49))
- 클린업 잔상 버그 근본 원인 규명·수정 — mask 자체는 완전한데 옅은 글자 잔상이 남는 현상을 mask만 따로 렌더링해 직접 검증하며 원인을 배경색 추정 로직으로 좁히고, 참조 픽셀이 mask상 글자로 표시된 경우를 걸러내도록 수정 ([#50](https://github.com/Linkshimcat/Glocalizer/pull/50))
- 사용자 제보("배경 단순한데 복잡하다고 뜸") 실시간 진단·수정 — 배경 분류 자체는 정상임을 먼저 검증해 원인을 OCR 대조 단계로 좁히고, PaddleOCR가 놓치기 쉬운 문장 끝 구두점 차이를 실제 오독과 구분하도록 대조 로직 보정 ([#55](https://github.com/Linkshimcat/Glocalizer/pull/55))
- 위 수정의 후속으로 에디터 UX 오류까지 추적·수정 — 원인이 배경이 아니라 OCR 검수 필요일 때도 "복잡한 배경" 문구가 뜨던 3곳(안내 문구·지우기 탭·토스트)을 실제 원인 기준으로 분기, 4개 언어 문구 신규 작성 ([#57](https://github.com/Linkshimcat/Glocalizer/pull/57))
- 원문 지우기(수동 클린업)에 브러시 도구 신규 설계·구현 — 사각형 도구를 대체하지 않고 새 모드로 추가, 실시간 미리보기용 캔버스와 실제 내보내기용 오프스크린 마스크를 분리 설계. Playwright로 실제 흐름 전체 검증 중 텍스트 오버레이가 브러시 캔버스의 포인터 입력을 가로채는 문제를 발견해 함께 수정, 다운로드한 PNG를 픽셀 단위로 검사해 투명/단색 두 모드 모두 정확히 동작함을 확인 ([#61](https://github.com/Linkshimcat/Glocalizer/pull/61))
- 대회 사무국 제공 OGQ 마켓 API 연동 설계·구현 — 키를 서버에만 두는 백엔드 프록시로 감싸고, 랜딩페이지 예시 갤러리와 업로드 페이지 샘플 체험 기능에 연결. 검증 과정에서 OGQ 검색 API의 `imageUrl` 필드가 리사이즈 파라미터 누락으로 CDN에서 400이 나는 것과, CDN이 이미지에 잘못된 Content-Type을 내려줘 업로드 파이프라인의 MIME 필터에 걸리는 것을 실측으로 발견해 수정. 그 과정에서 Express 5의 `req.query`가 getter 전용이라 검증 미들웨어의 직접 대입이 strict mode에서 실패하는 프레임워크 레벨 버그도 함께 찾아 수정 ([#66](https://github.com/Linkshimcat/Glocalizer/pull/66))
- Dashboard에 자리만 잡혀있던 "OGQ 출시 검토" 기능 설계·구현 — 완료된 프로젝트의 OCR 캡션을 키워드로 뽑아 OGQ 마켓에 비슷한 스티커가 이미 있는지 검색해 참고 목록과 출시 체크리스트를 보여줌. 실제 회원가입부터 업로드·OCR·번역 파이프라인 완료, 실제 OGQ 검색까지 Playwright로 전 과정 검증하다가, 이번 기능과는 무관한 기존 버그(에디터 다운로드 시 stale regionId로 완료 처리가 실패하는 문제)를 별도로 찾아내 보고 ([#68](https://github.com/Linkshimcat/Glocalizer/pull/68))
- 프로덕션에서 OGQ 연동 기능 전체가 실패하는 문제 진단·수정 — 배포된 Render 백엔드에 OGQ_API_KEY 환경변수가 아예 등록돼 있지 않았던 게 원인임을 render.yaml과 실제 프로덕션 API 응답을 대조해 확인하고, 다른 시크릿과 같은 패턴으로 슬롯을 추가. 환경변수 등록 후 실제 프로덕션 엔드포인트를 다시 호출해 정상 동작 확인 ([#69](https://github.com/Linkshimcat/Glocalizer/pull/69))
- 이전 PR에서 실수로 유실된 커밋 발견·복구 — 샘플 선택 모달 UI 버튼 배치 커밋을 PR이 머지된 뒤에야 브랜치에 푸시해버려 main에 한 번도 반영되지 않았던 걸 git 히스토리 대조로 발견하고 cherry-pick으로 복구. 같은 PR에서 샘플 선택 모달이 12개(3x4) 고정으로만 보이던 것도 24개+스크롤로 확장 ([#70](https://github.com/Linkshimcat/Glocalizer/pull/70))
- 브러시 지우기 도구 후속 개선 2건 — (1) 칠한 자리에 늘 반투명 빨강만 덧그려 실제 지우기 결과(투명/단색)를 다운로드해야만 알 수 있던 것을, 사각형 도구처럼 실제 모드를 그대로 실시간으로 보여주도록 수정 (2) PR #61에서 브러시 스트로크가 텍스트에 가로막히는 걸 막으려 모든 텍스트에 걸었던 pointer-events-none의 부작용으로 브러시 모드에서 텍스트를 아예 선택·이동·크기조절할 수 없었던 원인을 추적해, 선택된 텍스트만 예외로 살려두고 브러시가 선택을 강제 해제하던 로직도 제거. 실제 파이프라인 완료 후 캔버스 픽셀 값과 실제 다운로드 결과물까지 대조해 검증 ([#71](https://github.com/Linkshimcat/Glocalizer/pull/71))
- 번역 시작 버튼이 업로드·언어 선택 후 몇 초간 잠겨 있던 문제 진단·수정 — 원인이 백그라운드 자동저장 상태(cloudSaving)에 버튼을 묶어둔 것임을 찾고, 시작 함수가 이미 저장을 직접 큐에 이어 붙인다는 걸 확인해 조건을 제거. 업로드 API를 4초 지연시켜 저장 중에도 버튼이 즉시 활성화되고 프로젝트가 중복 생성되지 않는 것을 Playwright로 검증 ([#80](https://github.com/Linkshimcat/Glocalizer/pull/80))
- 클린업 후 글자 아래끝 자투리가 남는 문제 근본 원인 규명·수정 — 프로덕션 DB에서 사용자가 올린 실제 원본을 내려받아 파이프라인 코드로 재현하고, 잔상이 전부 OCR 박스 아래 6px 구간(314~319행)에 몰려 있음을 행 단위로 확인해 마스크 스캔 범위가 박스 크기와 무관하게 3px로 고정된 게 원인임을 특정. 이어진 획만 제한 거리까지 따라가는 성장 로직으로 떨어진 캐릭터는 보존하면서 잔상 213px → 2px로 제거, 수정 전 코드에서 실패하는 회귀 테스트 추가 ([#82](https://github.com/Linkshimcat/Glocalizer/pull/82))
- 클린업이 같은 이미지에서 들쭉날쭉하고 단순한 배경을 복잡하다고 판정하는 문제 근본 원인 3가지 규명·수정 — 프로덕션 실제 이미지와 OGQ 스티커에 OCR 박스 흔들림 12종을 적용해 기존 코드와 나란히 비교하는 하니스를 만들어 (1) 링 전체 평균 기반 배경 판정이 캐릭터 몇 픽셀에 뒤집히는 것(투명 스티커 통과율 4/12), (2) Luna/Paddle 글자 판독 불일치 플래그가 배경과 무관하게 자동 정리를 통째로 막던 것, (3) 말풍선 테두리를 참조해 채움색이 회색 얼룩이 되는 것을 각각 실측으로 확인. 변 단위 배경 판정 + 박스 흔들림 다수결로 통과율 12/12로 안정화하고, 합성 복잡 배경으로 오판 위험을 스윕해 임계값(0.85)을 근거 있게 선정, 효과 없던 시도(색 대비 마스크)는 되돌리고 한계로 문서화. 실제 Luna OCR 파이프라인 반복 실행으로 종단 검증 ([#84](https://github.com/Linkshimcat/Glocalizer/pull/84))
- 클린업의 구조적 한계(글자를 일부만 지우고도 "성공" 기록)를 측정 기반으로 보완 — 글자/배경 레이어를 따로 렌더링해 정답 마스크를 자동 생성하는 17종 합성 벤치마크(잔상·부수 피해·박스 흔들림 안정성)를 만들어 기준선을 잡고, 벤치마크가 찾아낸 결함 2개(글자에 붙은 캐릭터 1,922px 훼손, 줄무늬 배경 3,000px 훼손)를 수정. 두께 기준 필터가 네온·외곽선 글자를 지워 회귀를 일으키자 "범위 경계를 넘어 이어지는가"로 기준을 바꿔 해결하고, 실제 코퍼스에서 정상 이미지를 오탐하는 것까지 잡아 임계값 조정. 정리 후 OCR 재검증(미탐·오탐 실측)과, 결과를 OCR 박스 영역 안에만 합성해 박스 밖 픽셀을 보존하는 이미지 편집 API 폴백(기본 꺼짐, 호출 상한)을 설계해 실제 API 호출로 검증 ([#85](https://github.com/Linkshimcat/Glocalizer/pull/85))
- 번역 품질을 측정으로 개선하는 평가 벤치마크 설계·구현 — 호스팅 모델이라 가중치 학습이 불가능한 점을 전제로, 한국어 이모티콘 문구 73개 데이터셋 + 결정론 검사(글자 수·한글 잔존) + LLM 심사(gpt-5.6, gpt-5.5 교차검증)로 프롬프트·모델·추론 강도를 비교. 기존 BEST 후보가 평균 후보보다도 낮았다는 걸 수치로 확인하고(충실도 3.16) "가장 웃긴 것"이 아닌 "원어민이 가장 높게 평가할 것"으로 기준을 재정의, 종합 3.74 → 4.88. Groq 무료 티어의 분당 출력 토큰 한도(≈2캡션/분)가 처리량 병목임을 실측해 OpenAI 주력 + Groq fallback 구조로 전환 ([#86](https://github.com/Linkshimcat/Glocalizer/pull/86))
- 클린업의 남은 어려운 유형(강한 그라데이션, 사진 노이즈 배경, 물방울무늬)을 합성 벤치마크로 측정해 근본 해결 — 항상 대표색 하나로 채우던 방식 대신, OCR 박스 링에 평면을 최소자승으로 맞춰 위치별 배경색을 예측하고 노이즈 배경엔 같은 크기의 결정적 노이즈를 얹어 얼룩이 안 보이게 함(그라데이션 0%→100%, 사진 노이즈 0%→100% 통과). 물방울무늬는 링 색 편차가 낮아 무늬 검사 자체를 건너뛰어 박스가 살짝만 흔들려도 판정이 뒤집히던 걸(63% 안정성) 조건을 재설계해 완전히 안정화(100%) ([#93](https://github.com/Linkshimcat/Glocalizer/pull/93))
- 이모티콘 생성 페이지에서 프로젝트 완료 확정 시 새 작업 페이지로 자동 전환 — 완료 후 수동으로 "새 작업" 버튼을 다시 눌러야 했던 흐름을 자동화. 클릭 시점 렌더에 묶인 activeProject 값을 그대로 쓰면 방금 완료한 프로젝트 자신을 "진행 중"으로 오판해 전환이 막히는 버그를 미리 발견해, 완료 반영 후 재조회한 최신 목록으로 다시 판정하도록 고쳐 피함 ([#115](https://github.com/Linkshimcat/Glocalizer/pull/115))
- 이모티콘 생성 완료 화면에 노출되던 내부 비용·예산 안내 문구 제거 — 예산 집행 로직은 그대로 두고 사용자 화면 노출만 없앰 ([#116](https://github.com/Linkshimcat/Glocalizer/pull/116))
- 팀 README를 실제 코드 기준으로 갱신 — 초기 정보에 머물러 있던 기술 스택·기능 설명을 실측으로 교체. 번역 주력이 문서엔 "Groq"로 남아있었지만 실제(`render.yaml`)는 이미 OpenAI GPT-5.6로 바뀌어 있던 것, `package.json` 대조로 표에서 빠져있던 의존성(구글 로그인용 `@supabase/supabase-js` 등)을 찾아 반영하고 라이선스는 설치된 패키지의 실제 `package.json`에서 직접 확인 ([#117](https://github.com/Linkshimcat/Glocalizer/pull/117))
- 팀원 보고로 안드로이드 일부 기종에서 상단 메뉴 한글이 음절 중간("시작하 기")에서 줄바꿈되는 버그 재현·수정 — 공용 Button 컴포넌트는 whitespace-nowrap이 내장돼 랜딩 CTA는 멀쩡했지만, 상단 네비게이션은 별도로 만든 버튼이라 이 속성이 빠져 있던 걸 컴포넌트 단위로 대조해 찾아냄 ([#121](https://github.com/Linkshimcat/Glocalizer/pull/121))
- W5/W6 실사용자 보고서가 지목한 다운로드 전환율(27.3%) 저해 요인 3가지를 코드로 보완 — 일부 실패해도 상단이 항상 "준비됐어요"로만 뜨던 걸 실패 개수를 세어 경고로 전환, 촘촘한 썸네일 그리드에 묻혀있던 "글자 잔존" 경고를 Editor와 같은 배너 스타일로 격상, 미리보기 열 수를 줄여 카드를 키우고 확대 가능 여부를 돋보기 아이콘으로 드러냄 ([#124](https://github.com/Linkshimcat/Glocalizer/pull/124))
- "기존 글자가 남는다"는 실사용 피드백의 근본 원인 1건을 벤치마크로 재현·수정 — 다른 팀원이 추가해둔 ocr-tight-* 시나리오(OCR 박스가 글자 가장자리를 깊이 잘라낸 경우)가 easy 세트인데도 75%만 통과하는 걸 발견. 패딩을 늘리는 방식은 다른 시나리오에서 회귀를 일으켜 버리고, 연결성분 유지 임계값(0.35→0.3)을 여러 값으로 스윕해 회귀 없이 고치는 최소 변경을 찾음 — 이 변경을 되돌리면 기존 회귀 가드 테스트가 스스로 실패하는 것까지 확인 ([#125](https://github.com/Linkshimcat/Glocalizer/pull/125))
- 여러 캐릭터를 한 번에 등록하면 사람 개입 없이 자동으로 캐릭터 24장 세트를 순서대로 완성하는 일괄 생성 기능 — 새 백엔드 엔드포인트 없이 기존 API를 폴링 기반 오케스트레이션으로 연결. action()이 실패해도 예외를 던지지 않는 기존 패턴 때문에 자칫 실패한 캐릭터가 큐에서 조용히 사라질 수 있던 걸 "성공 확인 전엔 큐에서 빼지 않는다"는 규칙으로 방지하고, 서버가 소유자당 active 프로젝트 1개만 허용하는 제약을 이용해 사용자가 지난 프로젝트를 구경하는 동안 엉뚱한 프로젝트를 자동 확정하지 않도록 가드 ([#126](https://github.com/Linkshimcat/Glocalizer/pull/126))
- OCR이 한글 문구를 하나도 못 찾은 이모티콘을 "번역 실패"로 끝내는 대신, Groq Vision으로 감정·동작·상황을 분석해 한국어 문구 3안을 추천하고 직접 입력도 가능하게 하는 신규 기능 설계·구현 — 업로드 후 감지 → AI 분석·추천 → 일괄 검토 → 에디터 4단계 페이지를 새로 추가하고, 새 백엔드 엔드포인트 하나만 추가해 기존 OCR 리전 추가·재처리 메커니즘을 그대로 재사용. 실제 계정으로 Playwright E2E 검증 중 projectStatus가 completed로 바뀌는 시점과 파일 analysis 데이터가 채워지는 시점 사이의 레이스로 텍스트 없는 이미지가 있어도 에디터로 바로 넘어가버리는 버그를 발견해 수정 ([#142](https://github.com/Linkshimcat/Glocalizer/pull/142))
- 다크 모드 지원 설계·구현 — 색상을 CSS 커스텀 프로퍼티로 토큰화해 다크 모드일 때 값만 바꿔치기하는 구조로 정리하고, 아직 하나하나 다듬지 않은 페이지도 대비가 깨지지 않도록 전역 세이프티넷을 깔아 둠. 작업 중 기존에 중복돼 있던 CSS 변수 체계 2개(studio.css·experience.css)를 발견해 나중에 로드되는 쪽이 실제로 배경색을 덮어쓰고 있다는 걸 확인하고 반영. 에디터·결과 페이지는 실제 OCR·번역 파이프라인을 끝까지 돌려서 라이브로 검증, 그 과정에서 숨겨져 있던 밝은 배경 카드 1곳을 추가로 발견해 수정 ([#148](https://github.com/Linkshimcat/Glocalizer/pull/148))
- 다크 모드 머지 직후 사용자 제보로 가격 페이지 글자가 안 보이는 버그 발견·수정 — 다른 PR로 새로 추가된 페이지라 다크 대응이 전혀 없었는데, 텍스트 색은 고정 어두운 색인 채 배경만 전역 세이프티넷으로 어두워지면서 어두운 글자 위에 어두운 배경이 겹친 게 원인. 같은 패턴이 또 있는지 전체 CSS를 훑어 재발 방지까지 처리. 겸사겸사 처음엔 범위 밖으로 뒀던 랜딩 페이지도 다크 모드로 확장 ([#149](https://github.com/Linkshimcat/Glocalizer/pull/149))
- 실사용자가 실제 폰으로 배포 사이트를 확인하다 제보한 다크 모드 버그 3건 추가 발견·수정 — 로그인·서비스소개 페이지에 같은 "어두운 글자+세이프티넷 미적용 배경" 패턴이 더 있는 걸 찾아 수정하고, 이번엔 아예 투명도 붙은 변형 클래스(border-gray-200/70 등)가 안전망에서 빠져있던 근본 원인을 찾아 8개 파일에 흩어진 걸 안전망 자체 확장으로 한 번에 해결. `<img>` 태그로 불러오는 SVG라 CSS color가 안 먹히던 아이콘 2종은 다크 모드에서 반전시켜 해결. 테마 전환 UI도 헤더에서 설정 페이지 토글 스위치로 재배치 ([#150](https://github.com/Linkshimcat/Glocalizer/pull/150))
- 출시 전 시장 조사를 돕는 "국가별 인기 이모티콘" 탭(한국/일본/중국/미국) 설계·구현 — 한국은 기존 OGQ 연동을 그대로 재사용해 백엔드 변경 없이 끝냄. 일본/중국/미국은 Tenor API가 이미 서비스 종료된 걸 확인해 GIPHY로 구현했다가, 실제 키 발급받아 country_code를 바꿔가며 직접 호출 비교해보니 국가별 결과가 거의 동일하다는 걸 실측으로 확인하고 자동 수집을 포기, LINE(일본)·WeChat(중국)·GIPHY(미국)에서 직접 고른 스티커로 채우는 수동 큐레이션 데이터로 전환. 한국 탭과 개수를 맞춰 4개 탭 모두 24개씩 채워 완성 ([#154](https://github.com/Linkshimcat/Glocalizer/pull/154))
- 신기능이 다른 카드와 똑같이 생겨서 묻히는 문제를 "NEW" 배지로 보완 — 출시일 기준 날짜를 비교해 14일 지나면 자동으로 사라지도록 만들어, 나중에 수동으로 떼는 걸 깜빡할 걱정이 없게 설계 ([#159](https://github.com/Linkshimcat/Glocalizer/pull/159))

</details>
