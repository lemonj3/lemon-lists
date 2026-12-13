# Lemon Lists 🍋

개인용 리스트 관리 PWA. 순수 HTML/CSS/JS **단일 파일**, 빌드 도구·패키지 매니저 없음.
`index.html` 하나에 HTML·CSS·JS가 전부 들어 있다(약 79KB).

---

## 작업 방식 (먼저 읽을 것)

- 사용자는 개발자가 아니다. **한국어로, 전문용어는 풀어서** 설명한다.
- 코드를 고쳤으면 **반드시 로컬에서 띄워 동작을 확인한 뒤** 커밋·푸시한다.
  추측으로 "됐을 겁니다" 하지 말 것. 확인 못 한 건 못 했다고 말한다.
- **git 커밋·푸시는 Claude가 직접 한다.** 사용자는 GitHub Desktop을 더 이상 쓰지 않는다.
  푸시는 실제 사이트를 바꾸는 작업이므로 하기 전에 사용자에게 알린다.
- 로컬 확인용 서버 설정: `../.claude/launch.json` 의 `lemon-lists` (python http.server, 3333)
  - 앱에 비밀번호 잠금이 있으므로, 테스트할 땐 JS로 잠금화면을 숨기고 `#app`을 보이게 한 뒤 진행
  - 브라우저가 옛 파일을 캐시할 수 있다. 수정이 반영 안 되면 `?v=2` 같은 쿼리를 붙여 다시 로드

### DB 스키마를 바꿔야 할 때 — 순서 중요

새 칼럼이 필요하면 **푸시보다 SQL이 먼저다.**

1. 사용자에게 `ALTER TABLE` SQL을 주고 Supabase 대시보드 SQL Editor에서 실행하게 한다
2. "Success. No rows returned" 확인받는다
3. 그때 푸시한다

순서를 어기면 **모든 탭에서 항목 추가가 실패한다.** `dbAdd()`가 아직 없는 칼럼을 포함해
insert를 보내기 때문에 Supabase가 통째로 거부한다. 과거에 실제로 겪은 사고다.

---

## 관련 저장소

- `lemon-lists` (공개) — 이 프로젝트
- `ethiopia-budget` (**비공개**) — 같은 작업 폴더의 다른 앱. 에티오피아 예산 관리용 단일 HTML,
  데이터는 브라우저 localStorage에만 저장하고 외부 통신 없음. 백업 목적으로만 올려둔 것.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 전체 |
| `sw.js` | 서비스워커 (오프라인 캐시) |
| `manifest.json` | PWA 설치 설정 |
| `icon.svg` | 아이콘 |

## 배포 (같은 코드, 두 곳)

**1) GitHub Pages — https://lemonj3.github.io/lemon-lists/** ← 사용자가 실제로 쓰는 주소

main 에 푸시하면 자동 반영. 휴대폰 PWA도 여기서 설치한 것. **사실상 이쪽이 운영 환경이다.**

**2) VPS — https://heyant3.mycafe24.com** (nginx 1.24.0 / Ubuntu)

**2026-12-13부터 깃허브에서 매일 자동 동기화된다.** 손으로 파일을 복사할 필요 없다.

- `/var/www/lemon-lists` 는 이 저장소의 **git clone** 이다 (예전엔 그냥 복사된 파일 더미였다)
- 배포 스크립트: `/usr/local/bin/lemon-deploy.sh` — `git pull --ff-only` 를 돌리고 로그를 남긴다
  - `--ff-only` 라서 **서버에서 파일을 직접 고쳐두면 pull 이 멈춘다.** 서버에서 직접 수정하지 말 것
- 크론: `0 5 * * *` (매일 05:00). keepalive(04:00)와 한 시간 차이를 둠
- 로그: `/var/log/lemon-deploy.log`
- 즉시 반영이 필요하면 서버에서 `sudo /usr/local/bin/lemon-deploy.sh`

실제로 커밋을 올려 서버가 받아오는 것까지 확인함(`Updating 151811a..1706273`).

**내부 문서는 웹에서 차단되어 있다.** `/root/server/deploy/lemon-lists/app.inc` 끝에
`.md` 파일과 `.git` 경로를 `deny all` 로 막아두었다. 검증: `CLAUDE.md`/`README.md`/`.git/config`
→ 403, 앱·`manifest.json`·`sw.js`·`icon.svg` → 200.

### 주소 변천 (2026-12-13 정리)

예전엔 `lemon.func.co.kr` 를 썼는데, **`func.co.kr` 은 서버를 세팅해준 제3자의 도메인**이다.
12월 초 그쪽 설정이 바뀌면서 `lemon.func.co.kr` 이 이 서버를 더 이상 가리키지 않게 되었다
(현재 180.70.116.28 로 향하며 응답하지 않음).

그래서 **cafe24 가 제공하는 자기 도메인 `heyant3.mycafe24.com` 으로 독립**시켰다.

- `heyant3.mycafe24.com` 용 Let's Encrypt 인증서 발급 (만료 2027-03-13, **자동 갱신 설정됨**)
- nginx 설정(`/etc/nginx/sites-enabled/lemon-lists.conf`)의 `server_name` 과
  `ssl_certificate` 경로를 전부 이 도메인으로 교체
- 원본 백업: `/root/lemon-lists.conf.backup`
- 외부에서 검증 완료: 인증서 주체 `CN=heyant3.mycafe24.com`, HTTP 200, http→https 리디렉션 정상

남아 있는 구 인증서 `lemon.func.co.kr`(2027-01-03 만료)와 `lemonj.func.co.kr` 은
남의 도메인용이라 갱신에 실패할 것이다. 그냥 두거나 나중에 정리하면 된다.

인증서 발급은 **webroot 방식**을 쓴다 (certbot 의 nginx 플러그인은 설치되어 있지 않음):

```bash
sudo certbot certonly --webroot -w /var/www/letsencrypt -d <도메인>
```

## VPS 접속 (cafe24 Hermes Agent VPS 호스팅 Lite, Ubuntu 24.04)

```
ssh root@<IP>        # IP 는 cafe24 관리 페이지 또는 heyant3.mycafe24.com DNS 조회로 확인
```

- 서버 이름 `heyant3`. 접속하면 **커스텀 메뉴**가 먼저 뜬다 — 그냥 엔터(기본 4 = 일반 터미널)
- 웹 파일 위치: `/var/www/lemon-lists` (index.html, sw.js, manifest.json, icon.svg, README.md)
  - 같은 서버에 `/var/www/lemonj`, `/var/www/html`, `/var/www/letsencrypt` 도 있다
- 서버 반영은 **수동**. 자동 배포 설정 안 되어 있음
- 사용자는 리눅스 초보다. 명령어를 줄 때 **무슨 뜻인지 풀어서 설명**하고,
  보기만 하는 명령어(`ls`, `cat`, `pwd`)와 바꾸는 명령어를 구분해 알려줄 것
- 한글 입력 상태로 비밀번호를 치면 조용히 실패한다(실제로 겪음). SSH 로그인이 안 되면 한/영부터 확인

> 개선 여지: 지금은 비밀번호 로그인. SSH 키 방식으로 바꾸면 더 안전하다. 아직 안 함.

## 데이터 — Supabase

프로젝트 `stbhvcfubdhzwbdzeyvu`, 테이블 `todos`.
RLS 켜져 있고 `anon` 에게 전체 허용 정책 하나가 걸려 있다.
API 키는 `index.html` 안에 그대로 있다(공개 저장소라 사실상 공개). 사용자도 알고 수용한 상태.

**칼럼**

```
id, cat, text, due, qty, priority, mediaType, done, created
ship, ordered, mall          -- 쇼핑 택배 추적
status, answered, notes      -- 기도 (notes 는 jsonb)
body                         -- 메모 본문
```

### ⚠️ 무료 플랜 자동정지 — 가장 자주 터지는 문제

**일주일쯤 접속이 없으면 Supabase 프로젝트가 멈춘다.** 지금까지 세 번 겪었다.

- 증상: 앱은 열리는데 **목록이 텅 비어 보인다** (데이터가 지워진 게 아니다)
- 확인: `nslookup stbhvcfubdhzwbdzeyvu.supabase.co` → `Non-existent domain` 이면 멈춘 것
- 해결: Supabase 대시보드 → **Resume project** → 1~2분 대기
- 복구 확인: REST에 `select=id&limit=0` + `Prefer: count=exact` 로 요청하면
  `206` 과 `Content-Range: */N` 이 온다 (N = 항목 수)

**근본 해결: 2026-12-13 적용 완료.** VPS에서 매일 04:00에 Supabase를 한 번 호출해
"사용 중"으로 인식시킨다. 적용 직후 수동 실행에서 `HTTP 200` 확인함.

- 스크립트: `/usr/local/bin/supabase-keepalive.sh`
- 크론: `0 4 * * * /usr/local/bin/supabase-keepalive.sh` (root crontab)
- 로그: `/var/log/supabase-keepalive.log` — 하루 한 줄씩 `날짜 HTTP 200` 이 쌓인다

**확인 방법** — VPS에 SSH로 들어가 `cat /var/log/supabase-keepalive.log`.
매일 한 줄씩 200이 찍혀 있으면 정상.

⚠️ **아직 검증 중.** Supabase가 REST 요청을 "활동"으로 쳐주는지는 공식 확인된 바 없다.
로그에 매일 200이 찍히는데도 또 멈춘다면 다른 방법을 찾아야 한다
(예: 쓰기 작업을 포함시키기, 또는 유료 플랜).
2027년 1월쯤 한 번 멈췄는지 확인해볼 것.

재설치가 필요하면 아래 세 덩어리를 차례로 실행한다.

```bash
# 1) 깨우는 스크립트
sudo tee /usr/local/bin/supabase-keepalive.sh > /dev/null <<'SH'
#!/bin/bash
KEY="sb_publishable_1IUbpDSIlM_YRiEkmcXhhQ_fC792Aqn"
URL="https://stbhvcfubdhzwbdzeyvu.supabase.co/rest/v1/todos?select=id&limit=1"
CODE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 30 "$URL" \
  -H "apikey: $KEY" -H "Authorization: Bearer $KEY")
echo "$(date '+%F %T') HTTP $CODE" >> /var/log/supabase-keepalive.log
SH
sudo chmod +x /usr/local/bin/supabase-keepalive.sh

# 2) 매일 04시 실행 등록
( sudo crontab -l 2>/dev/null | grep -v supabase-keepalive; \
  echo "0 4 * * * /usr/local/bin/supabase-keepalive.sh" ) | sudo crontab -

# 3) 즉시 한 번 실행해 확인 (HTTP 200 이면 성공)
sudo /usr/local/bin/supabase-keepalive.sh && cat /var/log/supabase-keepalive.log
```

적용 후 2~3주는 지켜볼 것. 로그에 매일 200이 찍히는데도 또 멈추면 다른 방법을 찾아야 한다
(Supabase가 REST 요청을 활동으로 치는지 확정 확인된 바 없음).

---

## 카테고리

탭 6개 — `shop` 쇼핑 / `life` 라이프 / `work` 업무 / `media` 보고싶은것 /
`place` 가고싶은곳 / `pray` 기도.
**메모**는 탭이 아니라 헤더 버튼으로 여는 별도 패널(`cat: 'memo'`, 목록에 안 섞임).

탭별 전용 입력칸: 쇼핑=수량+택배, 업무=중요도, 보고싶은것=분류. 기한은 전 탭 공통.

---

## 겪은 함정들 — 다시 밟지 말 것

**1. 서비스워커 캐시**
HTML·manifest는 **네트워크 우선**, 폰트·아이콘은 캐시 우선. 캐시명 `lemon-lists-v4`.
예전엔 전부 캐시 우선이라 코드를 고쳐도 폰에 반영이 안 돼 한참 헤맸다.
전략을 바꾸면 반드시 캐시 버전을 올릴 것.

**2. 안드로이드 설치형 PWA의 상태바 색**
manifest의 `theme_color`는 **설치 시점에 고정**된다. 실행 중 `<meta name="theme-color">`를
바꿔도 안드로이드가 무시한다. 테마 연동은 **불가능하다고 결론 났다.**
지금은 manifest에서 `theme_color`를 빼서 중립색으로 두는 것이 최종 상태. 다시 시도하지 말 것.

**3. 모바일 자판**
`render()`가 입력 폼을 통째로 다시 그려서 포커스가 풀린다.
`addItem()` 에서 `render()` 직후, **`await` 앞에서 동기적으로** `#newText` 에 focus를 준다.
그래야 사용자 조작 흐름이 유지돼 자판이 안 내려간다.
반대로 **관계없는 동작(완료 체크·삭제·필터 변경)에서 focus를 주면 자판이 튀어나와** 사용자가 싫어한다.

**4. 탭 6개 레이아웃**
480px 이하에서 탭 라벨을 `.6rem` 으로 줄여야 "가고싶은곳"이 한 줄에 들어간다.
통계 칸 라벨도 `nowrap` 이 없으면 "📦 배송중"이 두 줄로 쪼개져 그 칸만 높아진다.

**5. 기도 탭의 '응답' 상태**
**흐림·취소선을 절대 적용하지 않는다** (`done=false` 유지). 나중에 다시 볼 기록이기 때문.
`종료`만 `done=true` 로 다른 탭의 완료와 같은 처리를 받는다. 사용자가 명시적으로 요구한 사항.

**6. 메모 복사**
복사되는 건 **언제나 '내용'**. 내용이 비었을 때 제목으로 대신 복사하지 말 것(과거 버그).
펼쳐서 편집 중이면 저장 전이라도 화면에 보이는 값을 복사한다.

**7. 앱 비밀번호**
`LOCK_PW` 상수로 코드에 평문으로 있다. 공개 저장소라 사실상 공개.
사용자가 알고 수용한 상태이며, 개인 리스트라 위험도가 낮다고 판단했다.

---

## 정렬

탭마다 따로 기억(`sortBy`), 새로고침하면 등록시간순으로 초기화.
768px 이상이면 버튼 가로 나열, 미만이면 드롭다운 — CSS 미디어쿼리로 전환.

업무=중요도/등록시간/가나다/마감일, 쇼핑=등록시간/가나다/주문일, 나머지=등록시간/가나다.

> 기본 정렬이 등록시간순이라, 예전처럼 **기한 임박 항목이 자동으로 위로 오지 않는다.**
> 사용자가 불편해하면 되돌리는 것을 검토할 것.
