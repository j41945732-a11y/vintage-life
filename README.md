# VINTAGE LIFE

동묘 시장에서 시작해 빈티지 옷과 액세서리를 발견하고, 사장님과 흥정해 구매한 뒤 가상 리셀 플랫폼 RE:MARKET에 판매하는 2D 픽셀 아트 빈티지 리셀 시뮬레이션·경영 게임입니다.

## 플레이 방법

- 바로 플레이: <https://j41945732-a11y.github.io/vintage-life/> (아이폰 Safari에서 그대로 열림)
- `index.html` 파일을 브라우저에서 열면 바로 플레이할 수 있습니다.
- PC와 모바일 웹을 모두 지원합니다.
- 진행 상황은 브라우저에 저장되며, 새로고침해도 유지됩니다.
- 실제 돈이나 실제 거래는 사용하지 않고, 모든 경제 활동은 게임 내 가상 화폐로만 진행합니다.

## 게임 흐름

1. 동묘 시장에서 옷더미와 상자를 탐색해 아이템을 발견합니다.
2. 사장님과 대화하고 가격을 흥정해 구매합니다.
3. 집에서 감정·세탁·수선을 합니다.
4. RE:MARKET에 희망 가격을 정해 판매 등록합니다.
5. 능력치를 올리고, 새 시장을 열고, 친밀도를 쌓아 나만의 빈티지 가게를 운영합니다.

## 배포 (수정할 때 꼭 확인)

- 게임 본체는 `main` 브랜치의 `index.html`입니다.
- 실제 서비스는 GitHub Pages가 **`gh-pages` 브랜치**를 바라보고 있어, `main`만 고치면 사이트는 바뀌지 않습니다.
- 수정 후에는 `main`에 커밋·푸시한 다음, 같은 `index.html`을 `gh-pages` 브랜치에도 반영해 주세요.

```
git checkout main && git add -A && git commit -m "수정 내용" && git push origin main
git checkout gh-pages && git checkout main -- index.html && git commit -m "deploy" && git push origin gh-pages
git checkout main
```
