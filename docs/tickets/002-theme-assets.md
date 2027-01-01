# 002. 성수동 레트로 픽셀아트 테마 및 에셋 교체 구조 적용

> **[이력 참고]** 본 티켓은 테마 컬러·에셋 로더 도입 단계의 기록입니다. 이후 아트 스타일(GBC 8비트 2등신 SD 도트)과 조작·이동(4방향 자유 이동, 벽/장애물 충돌, Y축 카메라 추적) 최신 기준은 `docs/game-spec.md`와 `AGENTS.md`를 따릅니다.

[작업 목표]
현재 와이어프레임 상태의 웹 게임(HTML/CSS/Vanilla JS)에 '성수동 레트로 픽셀아트' 테마 컬러와 에셋 교체용 구조를 적용해줘.

[절대 제약 사항]
1. 게임의 핵심 로직(이동, 충돌 판정, 시야각 계산, 게임 오버/클리어 플로우, #choiceModal)과 Hitbox 크기, localStorage 키(seongsu_v2_best_m, seongsu_v2_clears, seongsu_sound)는 절대 수정하지 마.
2. 기존 레이아웃의 위치와 비율이 틀어지지 않도록 유지해.
3. 단일 index.html 구조라면 파일을 새로 쪼개지 말고 <style> 최상단과 <script> 최상단에 넣어줘. (이미 분리돼 있으면 style.css / assets.js 사용)

[적용할 내용]
1. CSS 최상단 `:root`에 아래 변수를 추가하고, 기존 와이어프레임의 배경·캐릭터·UI 색상을 이 변수로 치환해.
   - --bg-dark: #1e1b24 (전체 배경/아웃라인)
   - --seongsu-brick: #8b4a3c (건물/벽)
   - --asphalt: #4a4e54 (바닥/길)
   - --asphalt-shadow: #2d3036 (그림자)
   - --hero-young40: #e8b84b (주인공 영포티)
   - --inspector-cool: #f2f2f7 (1020 검열관)
   - --danger-neon: #ff2a6d (검열관 시야각/위험)
   - --popup-cyan: #05d9e8 (팝업스토어 목표/성공)
   - --text-retro: #f4efe6 (기본 텍스트)

2. 레트로 도트 감성을 위해 `canvas, img`에 `image-rendering: pixelated; image-rendering: crisp-edges;` 속성을 추가해.

3. 추후 이미지 에셋을 하나씩 안전하게 교체할 수 있도록 상단 `ASSETS` 객체(key, path, width, height)를 만들어 중앙 관리하게 분리해.
   - 단, 이미지 파일이 아직 없거나 로딩 실패(onerror) 시 기존 와이어프레임(컬러 박스)이 그대로 표시되는 fallback 처리를 반드시 유지해. (에러가 콘솔 빨간 오류로 게임 흐름을 막지 않게)

[완료 검증]
- 390×844 모바일 뷰포트에서 시작 → 이동 → 은폐 → 선택 모달 → 재시작 확인
- 수정한 내용과 fallback 동작 여부를 3줄로 요약 보고해줘.
