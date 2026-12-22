# 주PD엔터 · 홈페이지 배포 번들 (`jupd-ent-web`)

「주PD엔터」 대외 홈페이지를 GitHub(`jupdboss/jupd-ent`) → GitHub Pages · Netlify 등에 그대로 올리기 위한 정적 사이트 묶음입니다. (2026-12-22 기준, 아직 푸시 전 로컬 준비 상태)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 본체 (한 파일 · 외부 스크립트 없음) |
| `sticker_jiseon.png` | 멤버 카드 이미지 — 베이스 정지선 |
| `sticker_jongwoo.png` | 멤버 카드 이미지 — 기타 유종우 |
| `sticker_nix.png` | 멤버 카드 이미지 — 드럼 닉스 |
| `sticker_jupd.png` | 멤버 카드 이미지 — 프로듀서 주PD |
| `README.md` | 이 문서 |

> `index.html`과 스티커 PNG 4장은 반드시 **같은 폴더**에 함께 있어야 합니다. (상대경로 `sticker_*.png`)

## 미니앱 원본과 다른 점 (웹 복사본에만 추가)

원본: `apps/jupd-ent-showcase/index.html` (Pickle 「주PD엔터」 미니앱, 네트워크 차단 환경)
이 웹 복사본은 `<head>`에 아래 두 가지만 더했습니다. 마크업·스타일·스크립트(문의 초안 폼, 이메일 복사, `메일로 보내기 ↗` mailto)는 원본과 동일합니다.

1. **웹폰트 CDN 로드** — Pretendard(jsDelivr), Hahmlet · JetBrains Mono(Google Fonts)
2. **공유 미리보기 메타** — Open Graph(`og:title`, `og:description`, `og:type`, `og:site_name`, `og:locale`), Twitter 카드, `theme-color`(원본에 있음)

## 미리보기

`index.html`을 브라우저로 열면 됩니다. (웹폰트는 인터넷에 연결돼 있어야 불러옵니다. 오프라인이면 시스템 폰트로 보입니다.)

## 배포 방법

1. GitHub에 `jupdboss/jupd-ent` 저장소 생성
2. 이 폴더의 파일(`index.html`, `sticker_*.png`, `README.md`)을 저장소 루트에 푸시
3. **GitHub Pages**: Settings → Pages → Source `Deploy from a branch` → `main` / `/(root)` 저장 → 잠시 뒤 `https://jupdboss.github.io/jupd-ent/` 공개
   - 또는 **Netlify**: 사이트로 이 폴더를 드래그&드롭
4. 배포 후 할 일(선택): 도메인이 정해지면 `<head>`에 `og:url`과 대표 이미지 `og:image`(1200×630, 예: 멤버 4인 스티커 합본)를 추가하면 카톡·인스타 공유 미리보기가 더 풍부해집니다.

## 문의 창구

- 공식 접수 메일: **jupd.boss@gmail.com** — 페이지 안 `복사` 버튼(클릭 시 클립보드 복사 + `복사됐어요` 토스트), 문의 초안 폼의 `메일로 보내기 ↗`(`mailto:jupd.boss@gmail.com?subject=...&body=...`, 일반 브라우저에서 메일 앱으로 열림)
- 유튜브: [@JuPD_Ent](https://www.youtube.com/@JuPD_Ent) DM·커뮤니티

## 수정할 때

미니앱 원본(`apps/jupd-ent-showcase/index.html`)을 먼저 고쳐 `mini-app update`로 배포한 뒤, 이 폴더 `index.html`로 복사하고 `<head>`의 OG·웹폰트 블록을 다시 넣는 순서가 기준입니다. (역순으로 고치면 원본과 웹 복사본이 어긋납니다.)
