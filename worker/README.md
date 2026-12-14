# 🐰🐶🐻 AI 중계 서버 (Cloudflare Worker)

비서실 채팅방에서 **@제미나이 · @지피티 · @클로드**를 부르면 진짜 AI가 답하게 해 주는 작은 서버예요.
API 키를 웹페이지에 두면 누구나 볼 수 있기 때문에, 키는 이 워커 안에만 넣고 브라우저는 워커 주소로만 이야기합니다.

```
비서실 웹페이지 ──POST(provider)──▶ 이 워커(Cloudflare) ──▶ Google Gemini  (제미나이 🐰)
        ▲                              ├──────────────▶ OpenAI          (지피티 🐶)
        └──────── 답장(text, usage) ◀───┴──────────────▶ Anthropic       (클로드 🐻)
```

- 워커 하나에 키 세 개를 넣으면 세 AI가 모두 동작해요. 키가 없는 AI만 "아직 키가 없어요"라고 안내합니다.
- 걸리는 시간: 처음 한 번 15~20분

---

## 1. API 키 만들기

| AI | 발급 주소 |
| --- | --- |
| 제미나이 🐰 | https://aistudio.google.com/apikey |
| 지피티 🐶 | https://platform.openai.com/api-keys |
| 클로드 🐻 | https://console.anthropic.com/settings/keys |

키는 다른 사람에게 보여 주지 말고, 아래 워커의 Secret 으로만 넣어 주세요.

> 제미나이는 무료 티어가 있어요(분당·하루 요청 수 제한). 지피티·클로드는 사용한 토큰만큼 과금됩니다.
> 비서실은 지피티·클로드의 `usage` 를 받아 **아주 거친 추정 금액**을 화면에 작게 보여 줍니다.

## 2. 워커 만들기 (복사·붙여넣기 방식)

1. https://dash.cloudflare.com → 로그인 → 왼쪽 **Workers & Pages**
2. **Create** → **Workers** → **Start with Hello World!** (이름은 예: `bada-haru-gemini`)
3. **Deploy** 를 눌러 일단 만들고, **Edit code** 로 들어갑니다
4. 편집기 안의 기본 코드를 모두 지우고, 이 폴더의 **`worker.js` 전체 내용**을 붙여넣습니다
5. 오른쪽 위 **Deploy**
6. 화면에 나오는 주소가 중계 서버 주소예요:
   `https://bada-haru-gemini.<내이름>.workers.dev`

## 3. 환경변수 넣기

워커 화면에서 **Settings → Variables and Secrets → Add**

| 이름 | 값 | 종류 |
| --- | --- | --- |
| `GEMINI_API_KEY` | 제미나이 키 (`AIza...`) | **Secret** |
| `OPENAI_API_KEY` | 지피티 키 (`sk-...`) | **Secret** |
| `CLAUDE_API_KEY` | 클로드 키 (`sk-ant-...`) | **Secret** |
| `ACCESS_TOKEN` | 비서실 ⚙️ 설정에 나오는 **워커 접근 토큰** 값 | **Secret** |
| `FIREBASE_SECRET` | Firebase Console → 프로젝트 설정 → 서비스 계정 → **데이터베이스 비밀번호** | **Secret** |
| `FIREBASE_DB_URL` (선택) | 비서실 DB 주소(비우면 기본 DB) | Text |
| `MODEL` (선택) | `gemini-3.8-flash` (기본) 또는 `gemini-3.5-flash-lite` | Text |
| `OPENAI_MODEL` (선택) | `gpt-6.2-sol` (기본) | Text |
| `CLAUDE_MODEL` (선택) | `claude-sonnet-5-5` (기본 · 최신 Sonnet) | Text |
| `ALLOWED_ORIGINS` (선택) | `https://ysy1230.github.io` (기본값) | Text |

- **`ACCESS_TOKEN`은 꼭 넣으세요.** 이게 없으면 워커 주소만 아는 사람이 누구나 AI 한도를 쓸 수 있어요.
- 토큰 값은 비서실 ⚙️ 설정에서 **주소를 저장할 때 자동으로 만들어집니다**(24자). 그 값을 그대로 복사해
  Cloudflare의 `ACCESS_TOKEN`(Secret)에 붙여넣고 **Deploy** 하세요. 설정 화면의 값을 직접 바꿔도 됩니다.
- `ALLOWED_ORIGINS`는 이 주소에서 온 브라우저 요청만 받겠다는 뜻이에요. 비서실을 다른 주소에 올렸다면
  그 주소를 쉼표로 이어 적습니다. `*` 는 권장하지 않아요.
- 값을 넣은 뒤 **Deploy** 를 한 번 더 눌러 주세요.

## 4. 비서실에 주소 넣기

1. 비서실 페이지(https://ysy1230.github.io/bada-haru-office/)를 엽니다
2. 오른쪽 위 **⚙️ 설정**
3. **AI 중계 서버(Worker) 주소**에 3번에서 나온 주소를 붙여넣기
4. **중계 서버 테스트** → "중계 서버 연결 성공! · 제미나이 준비 · 지피티 준비 · 클로드 준비" 가 나오면 정상
5. **저장**

이제 채팅방에서 이렇게 말하면 각 AI가 답해요.

```
@제미나이 이 문단 세 줄로 요약해 줘
@지피티 이번 주 계획 아이디어 내 줘
@클로드 이 글 구조랑 근거 한번 봐 줘
다들 이번 주 계획 짜 볼까?          ← 바다·하루·제미나이·지피티·클로드 모두
→ 제미나이 이 영어 문장 자연스럽게 번역해 줘
바다 → 하루 → 제미나이 순서로 의견 말해 줘
```

- 답장은 Firebase `/messages` 에 `{id, who, room, enc, iv, ct, ts}` 로 올라가고,
  `/status/<이름>` 도 "답장 쓰는 중 → 대기 중"으로 바뀝니다.
- 방마다 최근 대화를 따로 보냅니다(회의실 대화는 회의실 문맥만).
- 바다·하루는 원래처럼 5분 감지(예약 작업)가 답하고, 제미나이·지피티·클로드만 이 워커로 즉시 답해요.

## 5. 🔒 DB 중계 (`/db`) — 파이어베이스를 잠가도 대화가 오가게

파이어베이스 규칙을 `.read: false · .write: false` 로 잠그면 브라우저가 DB를 직접 읽지 못합니다.
그때는 같은 워커의 `/db` 문으로 DB를 읽고 씁니다. (주소·비밀키는 워커에만 있고 페이지에는 없습니다)

```
비서실(브라우저) ──GET /db?path=/messages──▶ 워커 ──(FIREBASE_SECRET ?auth=)──▶ Firebase RTDB
5분 감지 작업(Python) ──────────────────▶ (같은 문)
```

- 메서드: `GET` · `PUT` · `PATCH` · `POST` · `DELETE` · `OPTIONS`
- 허용 경로(하위 포함): `/messages` · `/status` · `/tasks` · `/memos` · `/meeting_flow` · `/meeting_lock` · `/room`
  그 밖의 경로·`..`·빈 칸·점(`.`)이 들어간 경로는 **400** 으로 거절합니다.
- `x-access-token` 헤더가 `ACCESS_TOKEN` 과 같아야 합니다(토큰이 없는 워커는 `/db`를 **503**으로 막음).
- `GET /` 응답에 `hasFirebaseSecret: true` 가 보이면 설정에서 **「🔒 보안 DB 준비」** 로 표시됩니다.
- 실시간 연결이 `401/403` 으로 막히면 비서실이 **자동으로** 이 모드로 바뀝니다(2.5초 폴링).

### 순서 (딱 3단계)

1. **Firebase Console** → 프로젝트 설정 → 서비스 계정 → **데이터베이스 비밀번호** 복사
2. **Cloudflare 워커** → Settings → Variables and Secrets → `FIREBASE_SECRET`(Secret) 추가 → **Deploy**
   (워커 코드도 이 저장소의 최신 `worker.js` 로 한 번 더 붙여넣고 Deploy — `/db` 가 들어 있는지 `x-db-path` 로 확인됩니다)
3. **비서실 ⚙️ 설정** 에서 「🔒 워커 보안 DB 모드」를 켜고 저장 → 그다음 **Firebase Console → Realtime Database → 규칙** 을 잠그기

```json
{ "rules": { ".read": false, ".write": false } }
```

> 규칙을 잠그기 전에 1·2단계를 먼저 해야 5분 감지 작업과 채팅이 끊기지 않습니다.

## 6. 사용량 · 추정 금액

- 지피티: 응답의 `usage.prompt_tokens` · `completion_tokens` 를 그대로 내려 줍니다.
- 클로드: `usage.input_tokens` · `output_tokens` 를 내려 줍니다.
- 비서실은 이 값을 **gpt-6.2-sol 입력 $2.00·출력 $10.00 / 1M**, **claude sonnet 입력 $2.00·출력 $10.00 / 1M**
  단가로 계산해 **달러($)** 로 보여 줍니다. 채팅 헤더 `🐶 ~$0.007 · 🐻 ~$0.002`, ⚡ AI한도 탭과 ⚙️ 설정에는
  누적 금액과 **`$5.00` 충전 기준 예상 잔액**까지 함께 나옵니다.
- 아주 거친 참고치예요. ⚙️ 설정에서 **추정치 초기화**를 누르면 0으로 돌아갑니다.

## 7. 확인·문제 해결

| 증상 | 원인 / 해결 |
| --- | --- |
| 설정에서 "연결 실패" | 주소 오타, 워커가 아직 Deploy 안 됨. 브라우저에서 주소를 직접 열어 `{"ok":true,...}` 가 보이는지 확인 |
| `접근 토큰이 맞지 않아요` | ⚙️ 설정의 워커 접근 토큰과 Cloudflare의 `ACCESS_TOKEN` 값이 다름. 두 값을 같게 |
| `허용되지 않은 사이트` | `ALLOWED_ORIGINS` 에 비서실 주소가 없음. `https://ysy1230.github.io` 를 넣고 Deploy |
| `구글 API 키가 맞지 않거나` | `GEMINI_API_KEY` 오타/만료. AI Studio에서 새 키 발급 |
| `OpenAI API 키가 맞지 않거나` | `OPENAI_API_KEY` 오타/만료. OpenAI 대시보드에서 확인 |
| `Claude API 키가 맞지 않거나` | `CLAUDE_API_KEY` 오타/만료. Anthropic 콘솔에서 확인 |
| `CLAUDE_API_KEY가 아직 없어요` | 워커 Secret 에 클로드 키를 넣고 Deploy |
| `무료 한도를 넘었어요` | 잠시 기다리거나 `MODEL` 을 `gemini-3.5-flash-lite` 로 |
| `모델 이름을 찾지 못했어요` | `MODEL` 값을 지우면 기본값(`gemini-3.8-flash`)으로 다시 시도해요 |
| 답장이 안 보임 | ⚙️ 설정에 주소가 저장됐는지, 채팅방 위에 "🐰🐶🐻 연결됨"이 보이는지 확인 |

## 8. 알아 둘 것

- **대화는 암호화되어 저장되지만, AI에게 물어볼 때는 워커를 거쳐 각 회사로 평문이 전달됩니다.**
  (답장을 받으면 비서실이 다시 방 열쇠로 암호화해 저장해요.) 워커는 받은 내용을 저장하지 않습니다.
- 무료 티어는 AI 회사가 품질 개선에 데이터를 쓸 수 있다는 조건이 있어요. 정말 민감한 내용은 묻지 마세요.
- 웹페이지는 그 방의 최근 대화 8개를 함께 보내 맥락을 이어 받게 합니다. ⚙️ 설정에서 끌 수 있어요.
- 비서실 ⚙️에 넣은 워커 주소·토큰은 그 브라우저의 `localStorage` 에만 저장됩니다. 기기마다 한 번씩 넣어 주세요.

## 9. (선택) wrangler로 배포하기

명령줄이 편하면 이렇게도 됩니다.

```bash
npm install -g wrangler
wrangler login
cd worker
wrangler secret put GEMINI_API_KEY     # 키 붙여넣기
wrangler secret put OPENAI_API_KEY
wrangler secret put CLAUDE_API_KEY
wrangler secret put ACCESS_TOKEN       # 비서실 설정의 워커 접근 토큰
wrangler secret put FIREBASE_SECRET    # Firebase 데이터베이스 비밀번호
wrangler deploy                        # wrangler.jsonc 사용
```
