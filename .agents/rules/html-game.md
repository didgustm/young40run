# HTML 단일 파일 게임 규칙

- 모든 HTML, CSS, JS는 `index.html` 한 파일 안에 작성한다.
- 세로 모바일 기준(폭 360~520px, `100dvh`, `env(safe-area-inset-bottom)`)으로 맞춘다.
- 터치 버튼 높이는 최소 44px 이상으로 유지한다.
- `localStorage`는 개별 키로만 저장하고 `try/catch`로 감싼다.
- 오디오는 `AudioContext`가 없거나 차단되어도 에러가 나지 않게 처리한다.
- 에셋 추가 전 플로우 단계에서는 `<svg>`, 이미지, 배경 패턴, 그라데이션을 쓰지 않는다.
