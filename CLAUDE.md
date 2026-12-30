# TurnQueue Audit (#T1) — 프로젝트 공통 지침

> **팀 턴플로우 (TurnFlow)** · 우리인재개발원 AI 과정 최종 프로젝트 (3인 팀)  
> Claude Code, Codex(GPT), Gemini 등 **모든 AI 도구는 이 `CLAUDE.md`를 단일 출처**로 따릅니다.

## 프로젝트 개요

교차로 녹화 영상을 분석해 차로·방향별 대기열, 정지선 통과간격(`h`), 포화도(`v/c`)를 산출하고 **어느 방향의 녹색시간이 모자라고 남는지 진단하는 오프라인 분석 서비스**입니다. *(실시간 신호제어기 미연동)*

사용자는 git 명령과 코드를 직접 입력하지 않는다. 개발, 커밋, push, PR 생성은 AI가 담당한다. *(단, 요청 없는 PR merge는 금지)*

| 폴더 | 내용 | 실행 위치 |
|---|---|---|
| `frontend/` | React 화면 | Vercel |
| `backend/` | FastAPI API | Vercel |
| `analysis/` | 차량 인식·추적, 방향별 대기열·포화도 계산, 녹색시간 재배분(What-if) 진단 | GPU 서버 |

DB, 영상 저장소, 실시간 알림은 **Supabase(PostgreSQL)**를 쓴다. *(인프라 구성은 팀 협의 후 조정 가능)*

---

## 1. 실행법

```bash
# 프론트엔드: http://localhost:5173
cd frontend
npm install
npm run dev

# 백엔드: http://localhost:8000/docs
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload

# 영상 분석 (GPU 서버)
cd analysis
pip install -r requirements.txt
python worker.py
```

- `python app.py`나 `streamlit run`으로 실행하지 않는다.
- Python은 `backend/`와 `analysis/`에 가상환경을 따로 만든다.
- 필요한 환경변수는 각 폴더의 `.env.example`에 이름만 적는다.
- 실행 방법이 바뀌면 이 문서도 같은 PR에서 고친다.

---

## 2. 브랜치 규칙

| 브랜치 | 용도 |
|---|---|
| `main` | 항상 돌아가는 상태만. 직접 push 금지 |
| `develop` | 기능을 모아 확인하는 곳. 직접 push 금지 |
| `feat/기능명` | 기능 추가 (예: `feat/video-upload`) |
| `fix/버그명` | 버그 수정 (예: `fix/upload-error`) |

### 작업 순서

1. `git status`로 현재 브랜치와 저장 안 된 변경사항을 확인한다. 내가 만들지 않은 변경이 있으면 사용자에게 묻는다.
2. 새 작업이면 최신 `develop`에서 브랜치를 만든다. *(Windows PowerShell 5.1 호환을 위해 `&&` 대신 **한 줄씩** 실행한다.)*
   ```powershell
   git switch develop
   git pull
   git switch -c feat/기능명
   ```
3. 개발하고 실행해서 동작을 확인한다.
4. 커밋하고 작업 브랜치에만 push한다.
5. `gh pr create --base develop`으로 PR을 만들고 링크를 알려준다.
6. `develop → main` PR은 사용자가 요청할 때만 만든다.

### 충돌 줄이기

- 브랜치 하나에는 기능 하나만 담고, 작게 자주 PR을 만든다.
- PR을 만들기 전에 최신 `develop`을 합친다.
- 요청과 관계없는 파일은 수정하거나 서식을 바꾸지 않는다.
- 충돌이 나면 한쪽을 임의로 버리지 말고, 쉽게 설명한 뒤 사용자에게 묻는다.

### 하지 않을 것

- `git push --force`
- 요청 없는 PR merge
- `develop` 브랜치 삭제

---

## 3. 커밋 메시지 규칙

한 줄로, 무엇을 왜 바꿨는지 알아볼 수 있게 쓴다.

- `feat:` 기능 추가
- `fix:` 버그 수정
- `docs:` 문서
- `style:` 서식
- `refactor:` 구조 정리
- `chore:` 설정·환경 정리

- 좋은 예: `fix: 긴 영상에서 업로드가 끊겨 제한 시간 늘림`
- 나쁜 예: `수정`, `fix: 버그 수정`

---

## 4. 건드리면 안 되는 파일·폴더

### git에 절대 올리지 않는다 (`.gitignore`에 등록)

- `.env`, 비밀 키, 비밀번호
- 영상 파일과 데이터셋: `data/`, `*.mp4`, `*.avi`
- 모델 파일: `*.pt`, `*.onnx`
- `node_modules/`, `.venv/`, `__pycache__/`, `dist/`

### 사용자에게 먼저 묻고 수정한다

- `CLAUDE.md`
- DB 테이블 구조와 `supabase/migrations/` (이미 적용한 파일은 고치지 않고 새 파일을 추가)
- 배포 설정: `vercel.json`, `.github/`
- 다른 팀원이 작업 중인 기능의 코드

### 직접 편집하지 않는다

- `package-lock.json` (`npm` 명령으로만 변경)
- `data/`의 원본 영상 (결과는 `outputs/`에 새로 저장하고 git에 올리지 않음)

---

## 5. 라이브러리

### 쓰기로 한 것

- **프론트엔드:** React, Vite, `supabase-js`
- **백엔드:** FastAPI, Uvicorn, Pydantic, `supabase-py`
- **영상 분석:** Ultralytics YOLO *(대안: `RT-DETR` / `YOLOX`)*, ByteTrack, OpenCV, `supabase-py`
  - *라이선스 주의:* `Ultralytics YOLO`는 AGPL-3.0이므로, 상용 전환 전 라이선스 검토 또는 `RT-DETR` / `YOLOX` 대체를 검토한다.

### 쓰지 않기로 한 것

- Streamlit, Flask, Django: 화면은 React, API는 FastAPI로 통일
- MySQL, MongoDB, Firebase: DB는 Supabase로 통일
- `backend/`에서 `torch`, `ultralytics`, `opencv`: Vercel에 올릴 수 없으므로 `analysis/`에서만 사용

목록에 없는 라이브러리는 이유를 설명하고 사용자의 동의를 받은 뒤 추가한다. 추가하면 `requirements.txt` 또는 `package.json`과 이 문서에 함께 반영한다.

---

## 6. 구조 규칙

- 영상은 FastAPI를 거치지 않고 Supabase 저장소에 직접 업로드한다.
- GPU 서버가 DB에서 대기 작업을 가져와 처리하고 결과를 DB에 저장한다.
- 작업 상태는 `pending → processing → done` 또는 `failed`만 쓴다.
- Supabase 비밀 키는 `backend/`와 `analysis/`에서만 쓴다. `frontend/`에는 공개용 키만 넣는다.

---

## 7. AI 동작·검증 지침

- **정답 누수 금지:** `AI-Hub 522` 통과차량 `CSV`는 오차 채점(정답지)으로만 사용한다. 서비스 진단 결과를 CSV 직접 집계로 대체하지 않는다.
- **근거·수치 창작 금지:** 실측하지 않은 정확도·한국 법령·통계·URL을 임의로 지어내지 않는다. 화면·문서의 예시 수치에는 반드시 `(예시)`를 표기한다.
- **작업 완료 전 검증:** 코드 수정 후 실행·테스트로 동작을 확인하고, 변경 요약과 검증 결과를 사용자에게 보고한다.
- **다중 에이전트 공통 기준:** 루트의 `AGENTS.md`와 `GEMINI.md`는 이 `CLAUDE.md`를 가리키는 포인터다. 규칙을 바꿀 때는 `CLAUDE.md`만 수정한다.
