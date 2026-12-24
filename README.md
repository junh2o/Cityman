# 도시남 귀촌생활 · 번호별 쿠팡 파트너스 링크판

유튜브 `도시남 귀촌생활`(@do1daddy) 채널 프로필 링크용 정적 페이지입니다.
GitHub 저장소는 `junh2o/Cityman`, GitHub Pages 주소는 `https://junh2o.github.io/Cityman/` 입니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 본체 (검색·카테고리 탭·카드 렌더링, 외부 라이브러리 없음) |
| `items.json` | 링크 목록 데이터 (아이템 1개 = 1줄) |
| `.nojekyll` | GitHub Pages Jekyll 처리 건너뛰기 |

## 새 아이템 추가 방법

`items.json` 배열에 **한 줄** 추가하고 커밋·push하면 1~2분 안에 페이지에 자동 반영됩니다.

```json
{"no":"02","title":"제품 이름","category":"난로·요리","description":"한 줄 소개","url":"https://link.coupang.com/a/XXXX","shortsUrl":"https://www.youtube.com/shorts/XXXX","tags":["태그1","태그2"],"image":""}
```

주의: 줄 끝에 쉼표(,)를 빠뜨리지 말고, 마지막 줄에는 쉼표를 넣지 않습니다. 저장 후 `python3 -c "import json;json.load(open('items.json'))"`로 형식을 확인할 수 있습니다.

### 필드 설명

- `no` (필수) — 번호. `"02"` 처럼 두 자리로. 검색에서 `2`, `02`, `#02` 모두 매칭됩니다.
- `title` (필수) — 제품명.
- `category` (필수) — `이색템` · `난로·요리` · `차박·캠핑` · `텃밭` 중 하나. 새 카테고리를 쓰려면 `index.html`의 `CATEGORIES`·`EMOJI`에 추가.
- `description` — 한 줄 설명.
- `url` (필수) — 쿠팡 파트너스 링크 (`https://link.coupang.com/a/...`). `rel="noopener noreferrer sponsored"`로 렌더링됩니다.
- `shortsUrl` — 관련 쇼츠 링크. 비우면 쇼츠 버튼이 표시되지 않습니다.
- `tags` — 태그 배열. 검색에 사용됩니다.
- `image` — 선택. 이미지 URL을 넣으면 카드 상단에 자동 노출됩니다. 비워 두면 번호 배지·타이포 카드로 표시됩니다. (직접 촬영·사용 권한이 있는 이미지만 넣습니다.)

## 로컬 미리보기

`file://`로 열면 `fetch`가 막히므로 간단한 서버로 확인합니다.

```bash
cd projects/do1daddy-links
python3 -m http.server 8765
# 브라우저에서 http://localhost:8765/ 열기
```

## 배포 (GitHub Pages)

저장소 `junh2o/Cityman` → Settings → Pages → Source: `Deploy from a branch` → Branch `main` / `/ (root)` → Save.
