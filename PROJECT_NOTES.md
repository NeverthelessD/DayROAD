> **이 파일을 읽은 Claude는 작업이 끝날 때마다 이 파일을 업데이트할 것.**
> (구조가 바뀌면 「구조」, 새로 정한 것은 「결정 사항」, 한 일·남은 일은 「진행 사항」에 적고 커밋·푸시까지 할 것)

# DayROAD — 프로젝트 노트

오늘 · 이번 주 할 일 관리 앱 + 바탕화면 위젯. macOS 14 이상 (Apple Silicon). made by. Nevertheless_D
사용자는 개발자가 아니에요. 한국어로 쉽게 설명하고, 터미널 사용을 요구하지 말 것. 결과물은 더블클릭으로 쓸 수 있게.

---

## 진행 사항

작업이 중간에 끊기면 아래 체크리스트에서 **처음으로 체크 안 된 항목부터** 이어서 하면 돼요. 각 단계가 끝날 때마다 커밋 · 푸시.

- [x] 0. 사용자와 기능 정하기 (오늘 · 이번 주 할 일, 위젯, 진행 기록 · 마감, 반복 · 알림 · 넘기기, 분류 추가, iCloud · Google 캘린더 · 아이폰)
- [x] 1. 디자인 시안 (Design 캔버스 'DayROAD 디자인 시안') → 수정 2번 → 2026-11-10 사용자 "확정"
- [x] 2. 저장소 뼈대 (이 파일, CLAUDE.md, VERSION, .gitignore, README)
- [x] 3. 엔진: 할 일 · 분류 저장(data.json + 하루 백업) · 넘기기 · 반복 · 진행 기록 · 위젯 파일 · 업데이트 · 지킴이 · 진단 (go test 통과)
- [x] 4. 화면: 오늘 · 이번 주(끌어 옮기기) · 마감 · 반복 · 언젠가 · 끝낸 일 · 분류 · 자세히 칸 · 설정 · 빠른 추가 글 읽기 (라이트/다크)
- [x] 5. 리눅스에서 Playwright 로 흐름 시험 (맥 연결은 가짜 bridge 로: 캘린더 일정 · 일정 넣기 · 알림 예약 · 미리 알림 보내기/가져오기)
- [x] 6. 맥 껍데기(Swift) + Native.swift(EventKit · 알림) + 위젯(WidgetKit, App Intents) + XcodeGen 프로젝트
- [x] 7. 사용 가이드 이미지 (docs/DayROAD_사용가이드.png)
- [x] 8. 맥 빌드 서버: build=ok · smoke=ok (26/26, macOS 15 · Apple Silicon), 스크린샷 · 위젯 그림이 시안과 같음 확인
- [x] 9. v1.0.0 release.sh → releases/ · download/ · 커밋 · 푸시, '앱 받기' 링크 확인

- [x] 10. v1.1.0 (맥 빌드 서버 26/26 통과 · 내보냄) (사용자 요청 4가지): 하루 · 한 주 · 한 달 단추 + 한 달 화면 · "분류는 ○○," 로 분류(없으면 새로 만듦) · "오후 5시까지" 시간
      · 이름 고치기(두 번 누르기 · ••• 메뉴 '이름 고치기') · 끝낸 일에서 반복하는 일은 한 번만(마지막으로 끝낸 날 · 몇 번 끝냈는지)

- [x] 11. v1.2.0 (맥 빌드 서버 27/27 통과 · M1 창 옮기기 실제 확인 · 내보냄) (사용자 요청 3가지): 자세히 칸 닫기(×는 모든 화면, Esc · 빈 곳 누르기, 고른 할 일이 없으면 칸이 사라짐)
      · 창 옮기기(맨 위 38px 제목 막대: 화면 .dragbar + main.swift DragStrip, 두 번 누르면 맥 설정대로 확대) · 시간 고르기 창(DR.pickTime:
      자주 쓰는 시간 · 오전/오후 · 시 · 분 · 직접 적기 · 시간 없애기) — 할 일 시간 · 알림 · 설정의 아침/마감 알림 시각 · 빠른 추가에서 알아들은 표시를 ×로 빼기

- [x] 12. v1.2.1 위젯이 재시동 뒤 사라지는 문제: ① 업데이트로 보관한 이전 버전 안의 위젯을 끔(PlugIns → PlugIns.off, pluginkit -r,
      되돌리기 때만 다시 켬, 예전 버전이 남긴 보관 앱도 켤 때 정리) ② 임시 서명 + 앱 이름 기준 정체성(--requirements identifier) — 업데이트해도 같은 앱
      ③ 켤 때마다 LSRegisterURL + pluginkit -a/-e use 로 위젯 다시 등록, 맥이 아는 위젯 위치를 launcher.log 에 기록
      ④ smoke X: 사용자에게 나간 버전(download zip)을 깔고, 로컬 업데이트 서버로 진짜 업데이트 → 재시동 흉내(pkd · chronod 다시 시작)
      ⑤ 켤 때 같은 위젯 ID 가 다른 곳(받은 파일 폴더의 압축 푼 앱 등)에도 등록돼 있으면 pluginkit -r + lsregister -u 로 맥에서 지움(파일은 그대로)
      ⑥ 응용 프로그램 폴더 밖(AppTranslocation 포함)에서 열면 옮기기 제안(ditto → xattr -dr quarantine → 다시 열기). 시험은 DAYROAD_NO_MOVE=1 로 끌 수 있음
      ⑦ 빌드 서버: log show 가 서버 접근 열쇠(ghs_)를 담아 결과 올리기가 막혔음 → 프로세스를 좁히고 열쇠 모양은 [가림], ci-mac.sh 도 올리기 전에 가림

- [x] 13. v1.3.0 (사용자 요청): 남긴 '진행 기록' 고치기 — 기록에 마우스를 올리면 연필(고치기) · ×(지우기), 글을 두 번 눌러도 고치기.
      ↩ 저장 · ⇧↩ 줄바꿈 · esc 취소 · 다른 곳을 누르면 저장, 날짜 · 진행 % 는 그대로 (엔진 /api/task/logedit · Store.EditLog · go test)
      · ⌫ 뒤로 가기(ROAD 앱 공통): 지나온 화면 기록(최대 50), 할 일을 골라 둔 때는 ⌫ = 지우기가 먼저, ⌘[ 도 뒤로 → 맥 빌드 서버 통과(M1 창 옮기기 실제 확인) · 내보냄

- [x] 13. v1.3.1 업데이트 뒤 위젯이 사라지는 진짜 원인: 업데이트가 '지금 앱을 보관 폴더로 옮기고 → 새 앱을 넣고 → 다시 시작할 때 등록'이라
      다시 시작하기 전까지 맥이 아는 DayROAD 위젯이 0개(빌드 서버 X 2단계 "no matches"로 확인) → 그 사이 맥이 바탕화면 위젯을 치움.
      고침: engine/swap_darwin.go swapPaths = renamex_np(RENAME_SWAP)로 두 앱 자리를 한 번에 바꾸고(실패하면 예전 방식),
      바꾸자마자 registerApp(lsregister -f + pluginkit -a/-e use), 그다음 보관 앱 위젯 끄기. 관리자 암호 방식 · 되돌리기도 registerApp.
      앱은 켤 때 · 10분마다 · 잠자기에서 깰 때 WidgetCenter.getCurrentConfigurations 로 바탕화면 위젯 수를 launcher.log 에 기록하고,
      맥 목록에 이 앱 위젯이 없으면 다시 등록. smoke Y: v새버전 → 9.9.9 로 스스로 업데이트하며 0.2초마다 등록 여부 확인(빠진 순간 0번).
      주의: 1.3.0 → 1.3.1 업데이트는 1.3.0 의 옛 방식으로 하니까 이번 한 번은 위젯이 또 빠질 수 있음(사용자에게 안내함).

- [x] 14. v1.4.0 (사용자 요청 2026-11-19): 할 일을 iCloud Drive 에도 저장 + 지금 자료 옮기기 — 아이폰 DayROAD 를 위한 첫 단계.
      engine/icloud.go: 'iCloud Drive › DayROAD › data.json' 에 저장, 맥 안의 data.json 은 일하는 사본으로 그대로(하루 백업도).
      처음 켤 때 iCloud 에 파일이 없으면 지금 자료를 복사(옮기기 전 backups/before-icloud-<날짜>.json), 새로 깐 맥이면 iCloud 자료를 받음.
      6초마다 맞추기(할 일 id 별 updated 큰 쪽 · 지운 기록 deleted · 분류 catsUpdated · 충돌 사본 'data 2.json' 합치고 지움).
      맞추기 전에는 iCloud 에 쓰지 않음, 망가진/내려받는 중 파일은 덮어쓰지 않음, 맥이 허락을 묻는 동안 앱이 멈추지 않게 3초 넘으면 건너뜀.
      설정 › iCloud 저장(켜기/끄기 · 상태 · 지금 맞추기 · 맥 설정 열기), /diag 'iCloud' 줄, 옮기면 한 번 알림. go test 4개 + smoke I1~I6.
      → 맥 빌드 서버 49개 통과(f936d91, I1~I6 포함: 가짜 iCloud Drive 폴더에 13개 옮김 · 다른 기기 추가 반영 · 지우기 반영) · 내보냄.
      남은 확인: 사용자 맥에서 실제 iCloud Drive 에 파일이 생기는지, 맥이 허락을 묻는지(물으면 '허용').
- [x] 14b. v1.4.1 (사용자 2026-11-19 "한 주의 시작은 기본 일요일"): 한 주의 시작을 data.json(weekStart · weekStartAt)으로 기기끼리 공유,
      나중에 바꾼 쪽을 따름, 다른 기기에서 바뀌면 맥 설정 · 화면도 따라감. 새로 깐 맥 기본값 일요일(이미 쓰던 맥은 저장된 값 그대로).
      한 주의 시작이 바뀌면 '이번 주 안에' 할 일의 weekOf 도 새 첫날로 맞춤(rollover). go test + smoke I7 · I8.
      합치기에서 updated 가 같을 때: JSON 비교 → taskTieKey/catsTieKey(아이폰 Store.swift 와 같은 글자, 바이트 비교)로 바꿈 — 맥 · 아이폰이 서로 계속 다시 쓰지 않게.
      맥 빌드 서버 51개 통과(65531f9) · 내보냄.
- [x] 16. 맥 v1.5.0 + 아이폰 1.0.2 (사용자 2026-11-19 "아이폰 업데이트도 자동으로" — 아이폰은 스스로 못 바꿈):
      engine/iphone.go: 맥 DayROAD 가 켠 뒤 40초 · 6시간마다 releases/latest-ios.json 을 보고, 새 버전이면 DayROAD-iPhone 폴더(기본 문서 ›, 설정에서 고르기)를
      통째로 새것으로 바꿔 둠 — 예전 project.pbxproj 의 DEVELOPMENT_TEAM · 바꾼 Bundle Identifier 를 새 파일에 옮겨 적고 xcuserdata 도 옮김,
      예전 폴더는 Support/ios-backup.noindex 에 2개. 폴더 확인이 3초 넘게 멈추면(맥이 문서 폴더 허락을 묻는 중) 건너뜀. 설정 › 아이폰 DayROAD (켜기 · 상태 · 지금 확인 · 폴더 고르기=Native pickFolder).
      → 7일마다 ▶ 한 번이면 최신 버전이 들어감. 아이폰 앱도 latest-ios.json 을 보고 설정에 '새 버전이 나왔어요' 표시(AppUpdate).
      아이폰 내보내기: scripts/ios-package.sh "바뀐 점" → download/DayROAD-iPhone.zip · 업데이트 zip · releases/DayROAD-iPhone-<V>.zip · releases/latest-ios.json.
      버전은 ios/VERSION · project.yml · Config/*-Info.plist 셋 다. go test(TestIOSReplace) + smoke P1~P7(진짜 latest-ios.json).
      맥 빌드 서버(ca403f6) 통과 — P0 진짜 피드로 1.0.2 받아 팀 옮김까지 확인 · 아이폰 빌드 서버(수동 재실행, 맥 기계 배정 안 돼서) 통과 · 맥 1.5.0 내보냄.
      스킬(road-mac-app)에 '맥 앱을 아이폰용으로도 만들 때' 절 제안함(iCloud Drive 파일 공유 · 맞추기 규칙 · 아이폰 파일 자동 교체 · 설치 가이드 · 겪은 것).
      사용자 아이폰은 1.0.1 설치됨 → 맥이 1.5.0 으로 바뀌면 문서 › DayROAD-iPhone 을 1.0.2 로 바꿔 둠(문서 폴더 허락 창이 뜰 수 있음).
- [x] 17. 맥 v1.6.0 + 아이폰 1.1.0 (사용자 2026-12-16 "할 일 칸에서 분류 · 시간 · 언제까지를 쉽게"): 빠른 추가 글 읽기 넓힘 (parse.js = Parse.swift)
      분류: #설교, … · [학업] … · 맨 앞 "사역:" "개인," (지금 있는 분류 이름 — 띄어 쓴 '그 외' 는 #그외 도) · #새이름 은 새 분류 · 분류는 ○○, (그대로)
      마감: …까지(그대로) · 마감 12/20 · 마감은 금요일 · ~12/20 · D-3 · 3일 뒤까지 · 일주일 뒤까지 / 날짜: 3일 후 · 일주일 뒤
      입력 칸 아래 도우미 줄: 분류 단추(누르면 #분류 를 앞에 넣고 다시 누르면 뺌) · 시간(고르면 "오후 3시" 를 넣음) · 언제까지("12월 20일까지").
      도우미는 parseQuick(ctx.strip=종류)로 그 종류 글만 빼고 새 글을 넣어요(DR.quickStrip · QuickParse.parse(strip:)). 사용 가이드 이미지 예시도 바꿈.
      node 로 parse.js 시험 21개, 아이폰 -selftest 에 12개 더함.
      빌드 서버: 맥 58개 통과(96ae1cd) · 아이폰 규칙 28개 등 통과(18059dd) — 맥 기계 배정이 안 돼 두 번 다시 돌림(build-mac.yml 에 workflow_dispatch 추가). 맥 1.6.0 · 아이폰 1.1.0 내보냄(맥이 아이폰 폴더도 바꿔 둠).
- [ ] 15. 아이폰 DayROAD (1.0.0 전달, 사용자 설치 확인 남음) (ValoROAD 아이폰과 같은 방식: SwiftUI, 무료 애플 ID 로 사용자 맥 Xcode 설치, 7일마다 다시 설치).
      자료는 위 iCloud Drive 파일을 '파일' 앱에서 한 번 골라 계속 씀(무료 계정은 iCloud(CloudKit) 기능을 못 써서). 맞추기 규칙은 icloud.go 맨 위와 똑같이.
      먼저 아이폰 디자인 시안 → 확정.
      - 2026-11-19 시안 v1: Design 캔버스 'DayROAD 아이폰 시안' (390 폭, 맥과 같은 종이 플래너 색 · 고운바탕 날짜).
        ① 오늘(라이트) ② 오늘(다크) ③ 할 일 자세히(아래에서 올라오는 창: 날짜 · 언제까지 · 알림 · 반복 5가지 · 중요 · 진행 % · 기록 남기기/고치기 · 끝냈어요 · 내일로 · 지우기)
        ④ 이번 주(한 주/한 달, '이번 주 안에' 칸 + 날마다 칸) ⑤ 모아 보기(마감 · 반복 · 언젠가 · 끝낸 일 카드 + 분류) ⑥ 설정(남은 사용 기간 7칸 · iCloud 맞춤 상태 · 알림 · 화면)
        ⑦ 처음 켤 때 '파일'에서 iCloud Drive › DayROAD 폴더 고르기. 아래 탭: 오늘 · 이번 주 · 모아 보기 · 설정. 위젯은 무료 계정에서 되는지 만들면서 확인.
        → 2026-11-19 사용자 "이대로 진행" (made by 는 설정 맨 아래만, 한 주의 시작 기본 일요일)
      - 2026-11-19 아이폰 1.0.0 (ios/): SwiftUI. Store.swift = engine/store.go · icloud.go · widget.go 를 옮긴 것(규칙을 고치면 둘 다).
        Cloud.swift: '파일'에서 고른 폴더 북마크 + NSFileCoordinator 로 iCloud Drive › DayROAD › data.json 읽고 쓰기, 앞에 있는 동안 6초마다 · 바꿀 때마다,
        처음 연결은 iCloud 자료를 그대로 받음, 받은 것과 같으면 안 씀, 충돌 사본 합치고 지움. Parse.swift = parse.js. 위젯은 맥 위젯 코드 그대로(앱 그룹 폴더).
        대상 3개: DayROAD(+DayROADWidget) · DayROAD-NoWidget(앱 그룹 서명이 막히면). project.yml(XcodeGen) → 빌드 서버가 DayROAD.xcodeproj 를 만들어
        ci-results-ios 에 올림 → ios/DayROAD.xcodeproj 로 넣어 둠. 시험 모드(-demo): 앱 안 Documents/DemoCloud 를 iCloud 자리로.
        빌드 서버(build-ios.yml · scripts/ci-ios.sh) 02b4da1: 시뮬레이터 · 실제 아이폰용(서명 없이) · 위젯 없는 판 빌드, 화면 10장, 규칙 시험 16개,
        맞추기 시험(맥이 적은 것 · 지운 것 들어옴 / 아이폰에서 끝낸 것 iCloud 에 씀 / 같으면 안 씀) 모두 통과.
        설치 zip: scripts/ios-package.sh → download/DayROAD-iPhone.zip (+ docs/DayROAD_아이폰_설치.png, python3 scripts/ios-guide.py).
      - 2026-11-19 아이폰 1.0.1: 사용자 아이폰에 설치 성공(키체인 암호 → 맥 로그인 암호 · 항상 허용 안내). 자세히 칸의 분류 고르기 메뉴에 색 점이 안 보임
        (아이폰 Menu 는 아이콘 색을 지움) → Picker(inline) + 색 점을 UIImage(.alwaysOriginal)로 그림(Theme.swift Dot).
        버전은 Config/*-Info.plist 에 숫자로 직접(업데이트 때 사용자가 xcodeproj 를 안 바꿔도 버전이 맞게) — ios/VERSION · project.yml 과 같아야 함(빌드 서버 확인).
        업데이트 전달: download/DayROAD-iPhone-업데이트.zip (DayROAD · Widget · Shared · Config 만, xcodeproj 빼고 덮어쓰기).
        남은 확인: 사용자 아이폰에서 설치(팀 두 곳) · 앱 그룹(위젯)이 무료 애플 ID 로 되는지 · 실제 iCloud 폴더 고르기 · 맥과 맞추기.

### 다음에 할 수 있는 일
- [ ] 사용자 맥에서 실제로 써 보기: 위젯 갤러리에 보이는지, 캘린더 · 미리 알림 허락, 알림

### 작업 기록
- 2026-11-19 v1.4.0 — 사용자: 아이폰용 DayROAD 를 만들고 싶음(아이폰, 무료 애플 ID 7일 방식을 ValoROAD 로 잘 쓰는 중).
  무료 계정은 iCloud(CloudKit) · 앱 그룹 등이 막혀서, 맥과 같은 할 일을 보려면 iCloud Drive 의 파일을 같이 쓰기로 함.
  사용자: "맥용을 먼저 iCloud 에 저장되게 하고 기존 자료가 옮겨지게" → 14번.
- 2026-11-14 v1.3.1 — 사용자: 위젯 또 사라짐(진단 정보: 11-13 21:12 v1.3.0 으로 업데이트 뒤 재시동 없이 계속 켜져 있었음,
  앱 위치 /Applications, 다른 곳 위젯 없음). 즉 재시동이 아니라 '업데이트'가 원인. 처음 신고(재시동 뒤)도 맥 OS 업데이트 재시동과
  v1.2.0 설치가 겹친 때였음. 고친 내용은 13번.
- 2026-11-13 v1.3.0 — 사용자 요청: 기록 남기기로 남긴 글에 오타가 있어도 지우기만 됐음 → 고치기 추가. 같은 날 road-app-skill 에
  '⌫ 뒤로 가기' 공통 규칙이 생겨서 함께 넣음(빠른 추가 · 이름 고치기 등 글 칸에서는 ⌫ 가 원래대로 글자 지우기).
- 2026-11-12 v1.2.1 — 사용자: 재시동하니 DayROAD 위젯만 사라짐. 원인 후보: 업데이트할 때 이전 앱을 backup.noindex 로 옮기는데
  lsregister -u 만 하고 그 안의 위젯 확장(같은 번들 ID)은 pkd 에 남음 → 위젯 둘. 또 임시 서명이라 버전마다 정체성(cdhash)이 달라짐.
  주의: 정체성을 '앱 이름'으로만 정하면, 같은 번들 ID 를 쓰는 다른 임시 서명 앱도 같은 앱으로 보일 수 있어요(개인 앱이라 받아들임).
  진짜 해결은 Apple 개발자 인증서(Developer ID)로 서명하는 것.
  첫 시험(2f59bd2)에서 X6/X8 실패 = 맥이 아는 DayROAD 위젯이 하나가 아님. 사용자도 받은 파일 폴더에 압축 푼 앱이 남아 있을 가능성이 커서
  ⑤ ⑥ 을 더하고, smoke X 는 받은 파일 폴더에 예전 버전을 풀어 등록해 둔 상태에서 시험(X7b).
  확인(405b228): v1.2.0 은 업데이트 직후 맥이 아는 위젯이 '받은 파일 폴더의 것' 하나뿐이고 응용 프로그램 폴더 것이 빠짐 = 사용자 증상.
  v1.2.1 은 켤 때 그것을 지우고 응용 프로그램 폴더 것 하나만 남음, pkd · chronod 다시 시작 뒤에도 그대로. 전부 통과 → 릴리스.
- 2026-11-11 v1.2.0 — 사용자 요청: 오늘 화면에 × 없음 · 창 옮길 곳이 안 보임 · 시간 바꾸기/없애기 표시 없음.
  WKWebView 의 type=time 칸은 맥에서 고르기 창이 없고 지우기 단추도 없어서 직접 만든 시간 고르기 창으로 바꿈.
  WKWebView 는 -webkit-app-region 을 몰라서, 창 옮기기는 Swift 쪽 투명 DragStrip(performDrag)이 맡고 화면은 같은 자리에 제목 막대를 그림.
  smoke M1: CGEvent 로 제목 막대를 끌어 창이 움직이는지 (빌드 서버가 마우스 흉내를 막으면 INFO).
- 2026-11-10 v1.1.0 — 사용자가 실제로 써 보고 요청: ① 보는 범위 넓히기 → 머리에 '하루 · 한 주 · 한 달' 단추(왼쪽 메뉴에도 '이번 달', ⌘3)
  ② 빠른 추가 "분류는 사역," · "분류: 사역" (그냥 '분류'라는 낱말은 건드리지 않게 '는 · 은 · :' 또는 쉼표가 있을 때만) ③ 이름 고치기:
  누를 때 화면을 다시 그려서 브라우저 더블클릭이 안 와요 → 같은 할 일을 450ms 안에 두 번 누르면 직접 고치기 칸으로 ④ 끝낸 일: 반복은 제목+반복+분류로 묶음.
- 2026-11-10 v1.0.0 — 첫 버전. 시안 확정(방향 A 종이 플래너, 아이콘 2번 메모지, 분류 추가 기능 포함) 뒤 제작.
  맥 빌드 서버 첫 실행에서 Xcode(XcodeGen) 빌드 · 26/26 통과. pluginkit 이 위젯을 알아봄, 위젯 체크박스 → 앱 반영 확인,
  `--render-widgets` 로 그린 위젯 그림(라이트 · 다크)이 시안과 같음. 실제 맥 스크린샷에서 분류 단추가 두 줄로 나뉘어 nowrap 으로 고침.
  참고: 빌드 서버 화면이 1024×768 이라 자세히 칸이 서랍으로 보여요(정상). 캘린더 · 미리 알림 · 알림 허락은 빌드 서버에서 시험할 수 없어서
  화면 쪽 동기화 규칙은 리눅스에서 가짜 bridge 로 시험했어요. 임시 서명이라 업데이트 뒤 캘린더 허락을 다시 물을 수 있어요.

## 결정 사항 (확정 디자인)

- 색 (라이트/다크): 종이 #FFFDF8/#1B1F25 · 옆 칸 #F6F2EA/#20252C · 선 #E6DFD2/#2E343D · 글 #1F2A37/#ECE6DA · 흐린 글 #5E6673/#A2A8B2
  · 주홍(강조) #C9502A/#E8703F (글자용 #B4461C/#F2936B, 옅은 바탕 #FBE9E0/#3A2A22) · 끝냄 초록 #3F7D57/#5FA77A · 넘어옴 파랑 #EAF0FA/#2F4F86
- 분류 색 8가지 (palette: blue · orange · purple · green · teal · gold · pink · slate) — engine/store.go 와 css 가 같은 값
- 폰트: 제목 · 날짜 숫자 = 고운바탕 Bold (OFL, 한글 11172자 + 라틴 woff2 432KB) · 본문 = IBM Plex Sans KR (OFL). 위젯은 고운바탕 숫자용 작은 ttf + 맥 기본 글꼴
- 아이콘: 주홍 둥근 네모 + 기울어진 메모지(체크 1개 + 빈 칸 2개) — app/AppIcon.svg → AppIcon.png
- 화면: 왼쪽 메뉴(오늘 · 이번 주 · 마감 다가옴 · 반복하는 일 · 언젠가 · 끝낸 일 · 분류 + 분류 추가 · 캘린더 상태 · 설정 · made by)
  · 가운데(머리 · 7일 띠 · 캘린더 일정 · 빠른 추가 · 넘어옴 알림 · 남은 일 · 끝낸 일) · 오른쪽 자세히 칸(이번 주 화면 · 좁은 창에서는 밀려 나오는 서랍)
- 창: 제목 막대 투명 + 내용이 꽉 차게(fullSizeContentView), 신호등 단추는 왼쪽 메뉴 위에 떠 있음
- 글은 낱말 단위로만 줄바꿈 (`word-break: keep-all`)

## 구조

```
app/shell/main.swift     DayROAD.app 본체(Swift/AppKit): Dock · 메뉴(새 할 일 ⌘N · 설정 ⌘, · 보기 ⌘1~6 · 진단) · WKWebView 창 ·
                         엔진 실행/종료 · Dock 다시 열기 · 업데이트 후 다시 열기(restart-requested → NSWorkspace) · launcher.log
                         Bridge('dayroad') → Native.handle · dayroad:// 주소(위젯 · 알림 누름) → DR.onNative('url') · 창이 앞에 오면 'focus'
                         widget.json 이 바뀌면 WidgetCenter.reloadAllTimelines() · `DayROAD --render-widgets <폴더>` 위젯 그림(시험용)
app/shell/Native.swift   EventKit: 상태 · 허락 · 캘린더 목록 · 일정(여러 날은 날마다) · 일정 넣기/지우기 · 미리 알림 DayROAD 목록 · 보내기/지우기/가져오기
                         알림 센터: 화면이 정한 목록으로 예약 통째로 바꾸기(dr- 접두사, 60개) · 알림을 누르면 dayroad://task/<id>
app/shared/WidgetData.swift   widget.json 모델 · 진짜 홈 경로(getpwuid) · 위젯 체크박스 기록(actions.jsonl) · 앱이 꺼진 채 날짜가 바뀌었을 때의 '오늘'(WToday.make)
app/shared/WidgetViews.swift  위젯 화면(작게 · 중간 · 크게) — 위젯과 앱(그림 만들기)이 같이 씀
app/widget/DayROADWidget.swift WidgetBundle · TimelineProvider(자정 · 15분) · ToggleTaskIntent(App Intent, 위젯 체크박스)
app/Info.plist · Widget-Info.plist · Widget.entitlements(샌드박스 + Support/DayROAD/widget/ 읽기쓰기) · AppIcon.svg/png · fonts/
project.yml              XcodeGen: DayROAD(앱) + DayROADWidget(app-extension, 앱 안 PlugIns 에 들어감). 서명 "-"(ad-hoc)
engine/main.go           설정(settings.json) · 라우트 · 127.0.0.1:47951 + 토큰
engine/store.go          할 일 · 분류 · 넘기기(rollover) · 반복(nextOccurrence, 끝내면 다음 차례 생성/되돌리면 지움) · 진행 기록 · 가져오기 · /api/*
engine/icloud.go         iCloud Drive 저장 · 처음 옮기기 · 여러 기기 맞추기(merge 규칙은 파일 맨 위) · 설정 icloud(기본 켜짐) · /api/cloud/sync
engine/widget.go         Support/widget/widget.json 쓰기 (오늘 · 이번 주 · 앞으로 8일 · 넘기기 설정) · actions.jsonl 2초마다 반영
engine/supervise.go · update.go · diag.go   PaperROAD 와 같음 (이름만 DayROAD)
engine/web/              index.html · css/app.css · js/core.js(요청 · 상태 · 날짜 · 떠 있는 창) · parse.js(빠른 추가 글 읽기)
                         · views.js(화면들: 하루 · 한 주 · 한 달 · 목록) · detail.js(자세히 칸) · settings.js(설정 · 업데이트 · 분류 관리) · sync.js(캘린더 · 미리 알림 · 알림) · main.js
scripts/build-mac.sh     (맥 전용) Go 엔진 → 아이콘 → XcodeGen → xcodebuild → 확인(위젯 · 샌드박스) → zip 2개
scripts/smoke-mac.sh     (맥 전용) 켜기 · 자식 관계 · 할 일 API · 위젯(파일 · pluginkit · 체크박스 반영 · 그림) · 스크린샷 4장 · dayroad:// · 다시 열기 · 고장 복구 · ⌘Q · 종료 · 강제 종료 · 업데이트 재실행
scripts/ci-mac.sh · release.sh · publish-download.sh · feed.py · guide.py   PaperROAD 와 같음
```
엔진 실행 사슬: DayROAD.app(Swift, Dock) → dayroad-engine(지킴이) → dayroad-engine(엔진). 위젯은 맥이 따로 띄워요(엔진 없이 파일만).
기록: ~/Library/Application Support/DayROAD/{launcher.log, requests.log, engine.log, data.json, settings.json, backups/, widget/}

### 동기화 규칙 (sync.js)
- 엔진에서 새 상태를 받을 때마다 바뀐 할 일만: 캘린더(calendar=true 인 날짜 할 일 → 일정, 끄면 지움) · 미리 알림(남은 일은 보내고, 끝냄도 맞춤)
- 미리 알림 가져오기: 켤 때 · 창이 앞에 올 때 · 2분마다. 아이폰에서 끝낸 것 → /api/sync/done, 새로 적은 것 → /api/import
- 알림: 앞으로 8일의 할 일 알림 · 아침 알림 · 마감 미리 알림을 계산해서 통째로 다시 예약

### iCloud 저장 (v1.4.0~)
- 자리: ~/Library/Mobile Documents/com~apple~CloudDocs/DayROAD/data.json (시험: DAYROAD_ICLOUD=<가짜 iCloud Drive 폴더>)
- data.json 에 새 칸: deleted(지운 할 일 id → 시각, 60일 보관) · catsUpdated. 아이폰 앱도 이 칸과 규칙을 지켜야 해요.
- 주의: 넘기기(rollover) · 링크(eventId/reminderId) 는 updated 를 바꾸지 않아요 — 같은 updated 면 JSON 비교로 정해서 기기끼리 같은 답이 나와요.

### 리눅스에서 시험하는 법
```
cd engine && go test ./... && go build -o /tmp/dr-engine .
DAYROAD_SUPPORT=/tmp/drsup DAYROAD_TOKEN=tok DAYROAD_PORT=47951 DAYROAD_UPDATE_URL=http://127.0.0.1:1/x /tmp/dr-engine
```
→ Playwright 로 `http://127.0.0.1:47951/?t=tok`. 맥 연결은 `window.webkit.messageHandlers.dayroad.postMessage` 를 가짜로 만들어 시험해요.
날짜를 바꿔 보려면 `DAYROAD_TODAY=2026-11-11`.
