# Reading with Sophie

고1 영어 독해 수업용 전자칠판 앱. 교무실 PC에서 지문을 넣으면 AI가 네 단계(배경지식 → 어휘 → 구문 → 흐름·주제) 수업 자료를 만들고, 교사가 검토·수정한 뒤 USB로 옮길 수업용 HTML 파일 하나로 저장한다.

자세한 요구사항과 진행 상황은 [PRD.md](PRD.md)를 본다.

**샘플 지문 수업 화면 바로 열기**
- 버셀: https://sophienglishpractice.vercel.app/ (main에 푸시하면 자동 배포)
- 깃허브 Pages: https://sosoland.github.io/sophienglish_practice/ (main 브랜치 루트. 첫 화면 `index.html`이 `player/lesson-player.html`로 이동한다.)

## 버셀(Vercel) 배포

빌드 없이 파일을 그대로 올리는 정적 사이트다. 설정은 [vercel.json](vercel.json)에 있다 (`/`와 `/play` → 수업 플레이어로 이동, HTML은 캐시하지 않아 고친 내용이 바로 보임).

1. https://vercel.com 에서 **Continue with GitHub**로 로그인.
2. **Add New… → Project** → `sosoland/sophienglish_practice` 옆 **Import** (목록에 없으면 *Adjust GitHub App Permissions*에서 이 저장소 허용).
3. Framework Preset은 **Other**, Build Command·Output Directory는 비워 둔 채 **Deploy**.
4. 이후 main에 푸시할 때마다 자동으로 다시 배포된다.

## 폴더

| 경로 | 내용 |
|---|---|
| `prep/index.html` | 수업 준비 앱. Claude 아티팩트로 실행한다 (AI 분석, 검토·고치기, 계정 저장소, 수업용 HTML 저장). 아티팩트에서는 `player.html`이라는 이름으로 수업 플레이어를 함께 올린다. |
| `player/lesson-player.html` | 수업 플레이어. 인터넷 없이 혼자 실행되는 HTML 하나. `<script id="lesson">` 안의 JSON만 바꾸면 다른 지문이 된다. 그림은 파일 끝 `<style>` 블록에 base64로 들어 있다. |
| `player/assets/` | 플레이어에 넣은 그림 원본과 잘라 낸 조각 (표지 기사, 단계 카드, 이전/다음 버튼). |
| `stage0/index.html` | 0단계 기술 검증용 아티팩트. |
| `design/mockups.html` | 디자인 방향 시안 3가지. |

## 수업 흐름

1. 교무실 PC에서 준비 앱에 지문을 붙여 넣고 [AI 분석 시작].
2. "확인할 곳"을 보며 검토하고 고친다 (계정에 자동 저장).
3. [수업용 HTML 저장] → USB → 전자칠판에서 더블클릭.

## 플레이어를 고친 뒤

`player/lesson-player.html`을 고치면 준비 앱 아티팩트의 `player.html`도 다시 올려야 미리 보기와 수업용 HTML 저장에 반영된다.
