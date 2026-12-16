# 달의 뒷면에 있는 작은 상점 · 월본

달의 뒷면을 걷는 2D 도트 게임. 서버 없이 GitHub Pages에서 바로 돌아갑니다.

## 처음 한 번: GitHub에 올리기 (약 10분)

1. GitHub에서 **New repository** → 이름 예: `moon-shop` → **Public** 선택 → Create.
2. 새 저장소 화면에서 **uploading an existing file**을 누르고, 이 폴더 안의 내용(`index.html`, `config.json`, `README.md`, `assets` 폴더, `maps` 폴더)을 통째로 끌어다 놓습니다. → **Commit changes**.
3. 저장소의 **Settings → Pages**로 가서
   - Source: **Deploy from a branch**
   - Branch: **main**, 폴더 **/(root)** → Save.
4. 1~2분 뒤 같은 화면 위쪽에 주소가 뜹니다: `https://아이디.github.io/moon-shop/`
   이 주소를 손님들에게 공유하면 됩니다.

## 관리자: 링크 · 가격 · 문구 바꾸기

고칠 것은 **`config.json` 파일 하나**뿐입니다.

1. GitHub 저장소에서 `config.json`을 누릅니다.
2. 오른쪽 위 **연필(✏️) 아이콘**을 누릅니다.
3. 바꾸고 싶은 글자를 고칩니다.
4. **Commit changes** → 1~2분 뒤 사이트에 반영됩니다. (안 바뀌어 보이면 새로고침)

### 무엇을 어디서 바꾸나요

| 항목 | config.json 위치 | 예 |
|---|---|---|
| 저주 인형 구매 링크 | `links.doll` | `"https://www.idus.com/..."` |
| 가마솥 가챠 상품 페이지 | `links.gacha` | 넣으면 결제 창에 '판매 페이지 열기' 버튼이 생겨요 |
| 아이디어스 / 네이버 스토어 | `links.idus`, `links.naver` | 넣으면 '포이쿠이의 서랍' 창에 버튼이 생겨요 |
| 드라이브(스티커·배경화면) | `links.drive` | |
| 산타이스케이프 미니게임 | `links.minigame` | 선물 미믹을 누르면 열려요 |
| 방구 보드게임 | `links.boardgame` | 방구를 누르면 열려요 |
| 가격 | `prices.doll`, `prices.gacha` | `"4,444원"` |
| 진열장 설명 | `records` | 이름(`name`)과 설명(`text`) |
| 가챠 경품 | `gachaPrizes` | `img`는 그림 이름(crow, books, potion, mandrake, cauldron, hat) |
| 아이오네 운세 | `fortunes` | 운세 문장(`text`)과 행운 아이템(`item`) |
| 저주 부적 | `charms` | `img`는 부적 그림 번호 0~3 |
| 온실 대사 | `greenhouseTalk` | 캐릭터 이름별 대사 목록 |
| 일러스트책 쪽 이름 | `bookPages` | |

### 꼭 지킬 것

- 글자는 항상 **큰따옴표 `" "`** 안에 넣습니다.
- 줄과 줄 사이의 **쉼표 `,`** 를 지우지 마세요. 목록 마지막 줄 뒤에는 쉼표가 없어야 합니다.
- 링크는 `https://`로 시작하는 전체 주소만 받습니다. 비워 두면(`""`) 게임에서 '링크 준비 중'으로 보입니다.
- 설명 안에서 줄을 바꾸려면 `\n` 을 씁니다.
- 실수로 형식이 깨지면 게임은 **원래 기본 문구로** 열립니다(멈추지 않아요). 고친 뒤 새로고침해서 확인하세요.
- `_설명`, `_안내` 줄은 메모라서 게임에 나오지 않습니다.

## 그림 바꾸기

`assets` 폴더의 같은 이름 파일을 새 그림으로 덮어 올리면 됩니다(GitHub에서 **Add file → Upload files**).
크기와 이름을 원래와 똑같이 맞춰야 위치가 어긋나지 않아요.
