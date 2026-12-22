# yexna.kr — GitHub Pages 백업

한예나(Yexna) 패션 크리에이터 포트폴리오 `https://yexna.kr`의 정적 사이트 백업입니다.

- **원본 출처**: `https://yexna.kr` (Netlify 호스팅, 2026-12-22 백업)
- **배포 대상**: GitHub Pages — 저장소 `yexnax/yexna-kr` (branch `main`, root `/`)
- **연결 도메인**: `yexna.kr` (`CNAME` 파일)

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 사이트 전체. CSS·JS·프로필 이미지(base64 JPEG)가 한 파일 안에 들어 있습니다. |
| `CNAME` | GitHub Pages 사용자 도메인 `yexna.kr` |
| `.nojekyll` | Jekyll 빌드를 끄는 빈 파일 |
| `.netlify-raw/index.html` | Netlify가 내려준 원본 그대로(Netlify가 덧붙인 `/.netlify/scripts/hud` 스크립트 태그 포함). 로컬 백업 전용이며 `.gitignore`로 저장소에는 올리지 않았습니다. |

## 원본과 다른 점

- `index.html` 끝에 Netlify가 자동으로 넣던 `/.netlify/scripts/hud` 스크립트 태그 1개만 제거했습니다. (GitHub Pages에는 없는 경로)
- 그 밖의 HTML·CSS·JS·이미지는 수정하지 않았습니다.

## 외부 의존

- Pretendard 폰트 CSS: `https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css` (원본과 동일)
- 포트폴리오에 걸린 인스타그램·유튜브·틱톡·샤오홍슈·네이버 클립 링크 및 `mailto:ye@yexna.kr`
