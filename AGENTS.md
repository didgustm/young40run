# 영포티런 (Antigravity Harness)

## 구조
- `index.html`: 단일 파일 HTML5 게임 (Vanilla JS, Web Audio API, `localStorage`)
- `assets/`: 8비트 GBC 도트 배경·스프라이트 에셋
- `docs/game-spec.md`: 게임 기획·설계 기준서 (아트·조작·이동/충돌·스프라이트)
- `docs/tickets/`: 작업 요청 티켓 (할 일·완료 조건·중단 조건·결정하지 않는 것)

## 게임 방향성 및 핵심 스펙
- **아트 스타일**: 포켓몬스터 골드(GBC) 스타일의 투박한 8비트 B급 도트, 2등신 SD 비율 통일 (`image-rendering: pixelated`, `imageSmoothingEnabled = false`).
- **조작 방식**: 포켓몬식 4방향 자유 이동.
  - PC: 방향키(또는 `WASD`) 이동 + `Space`(롱패딩 숨기)
  - 모바일: 배경이 비치는 투명 가상 조이스틱(좌측 하단) + 롱패딩 숨기 버튼(우측 하단)
- **이동 및 충돌**: 도로와 인도 폭 안에서 X/Y축 4방향 자유 이동, 건물 벽/장애물 충돌 처리, Y축 이동에 따른 카메라 추적.
- **캐릭터 스프라이트**: 4방향(상/하/좌/우) 걷기 애니메이션 + 당당하게 지퍼를 올리는 롱패딩 숨기 상태 (모자·상의·신발 착장 변경 고려).

## 핵심 불변 규칙
- 외부 프레임워크·빌드 도구 추가 금지 (GitHub Pages 웹 링크 바로 배포 유지).
- 저장 키(`seongsu_v2_best_m`, `seongsu_v2_clears`, `seongsu_sound`) 호환성 깨뜨리지 않기.
- 거리별 검열관 규칙 유지: `0~35m: 1명`, `36~69m: 2명`, `70~100m: 3명`.
- 100% 각성 문구 `"내돈내산이야!!"`, 검열 통과 후 3지선다(`#choiceModal`) 흐름 유지.
- `git push`·배포·유료 패키지 설치 전에는 반드시 사용자 승인 받기.

## 작업 완료 전 필수
- `index.html`을 수정하면 `.agents/skills/verify-game/SKILL.md`를 읽고 그대로 검증한다.
- 시장조사·기획 문서를 요청받으면 `.agents/skills/market-research/SKILL.md`를 따른다.
- 완료 보고는 ① 바뀐 것 ② 검증 결과 ③ 내가 확인해야 할 것 3줄로 요약한다.
