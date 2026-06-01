# Cat Dodge Game

떨어지는 똥을 피하고 물고기를 모으는 브라우저 미니게임.

## Tech Stack

- **HTML5 Canvas API** — 고양이 캐릭터, 아이템, 파티클 효과를 프레임 단위로 렌더링
- **Vanilla JavaScript** — 프레임워크/라이브러리 없이 순수 JS로 게임 루프 구현
- **CSS3** — UI 레이어(점수판, 시작/종료 화면) 스타일링
- **localStorage** — 최고 점수 자동 저장

외부 의존성 없음. 단일 HTML 파일로 구성.

## How to Play

브라우저에서 `cat-dodge-game.html`을 열면 바로 실행됩니다.

```bash
open cat-dodge-game.html
```

| 조작 | 방법 |
|------|------|
| 이동 | 마우스 또는 `←` `→` 방향키 |
| 시작 | 버튼 클릭 또는 `Space` |

- 🐟 물고기 = +1점
- 💩 똥 = 하트 -1 (3개 시작)
- 시간이 지날수록 난이도 상승 (속도 증가, 스폰 간격 감소)

## Architecture

```
cat-dodge-game.html
├── <style>        — UI 레이아웃, 다크 테마, 버튼 스타일
├── <canvas>       — 게임 렌더링 영역 (480x640)
└── <script>
    ├── drawCat()      — ellipse/arc/quadraticCurve로 고양이 렌더링
    ├── spawnItem()    — 💩/🐟 아이템 생성 (7:3 비율)
    ├── update()       — 충돌 판정, 난이도 조절, 입력 처리
    ├── draw()         — 배경(별), 아이템, 고양이, 파티클 렌더링
    └── loop()         — requestAnimationFrame 게임 루프
```

## Features

- **이미지 없는 캐릭터** — Canvas 도형만으로 고양이 표현 (귀, 눈, 수염, 꼬리 애니메이션)
- **입력 자동 전환** — 마우스/키보드 중 마지막 사용한 입력을 자동 감지
- **터치 지원** — 모바일 브라우저에서도 플레이 가능
- **파티클 효과** — 아이템 획득/피격 시 시각적 피드백
- **반응형 난이도** — 점수에 비례하여 아이템 속도 및 스폰 빈도 증가
