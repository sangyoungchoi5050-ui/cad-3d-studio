# CAD 3D → 스튜디오 영상 (Pro Studio v2.0)

2D 도면과 3D 부품 파일을 넣으면 **스튜디오 조명이 잡힌 3D 장면**을 만들고, 그 장면을
**브라우저 안에서 MP4로 저장**하는 단일 HTML 도구입니다. 서버·업로드·유료 렌더팜이 필요 없습니다.

- **프로그램**: `01-pgm/dwg_video_tool_pro_v2.0.html` (더블클릭, 설치 없음)
- **샘플 도면**: `01-pgm/samples/floorplan-2room.dxf` — 직접 만든 가상 2룸 평면(WALL·DIM·TEXT 레이어). 공개해도 되는 파일입니다
- **실행 증빙**: `evidence/` — 화면 캡처와, 이 도구로 실제 뽑은 2초 1080p MP4
- **실행 환경**: PC의 Chrome 또는 Edge. `file://`로 열어도 동작합니다

## 무엇을 하는 도구인가

| 단계 | 기능 |
|---|---|
| 1. 도면 열기 | DXF · DWG · STEP · STP · STL. 레이어를 벽/솔리드/선/제외로 나눠 높이·두께를 주고 3D로 만듭니다 |
| 2. 카메라·3D | 드론 오빗 · 플라이바이 · 턴테이블, 구도 자동 맞춤, 8~30초·24/25/30fps, 단위(mm/cm/m)·벽 높이·솔리드 두께·화각·고도·회전량·충돌/프레이밍 검사 |
| 3. 색감 | 테마 6종(스튜디오·다크메탈·**반도체골드**·블루프린트·건축노을·원본색상), IBL 프리셋 4종(쇼룸 소프트박스·다크 럭셔리·골든아워·사이버 네온), 반사·코팅·노출·스튜디오링 |
| 4. 제작 | ① AI 실사(첫 프레임 PNG + 영문 프롬프트 → Google Flow) ② Blender 번들/Colab(무료 GPU) ③ 브라우저 즉시(1080p MP4/WebM) |
| 5. 확인 | 프리뷰·ffmpeg 음량 QA(AI 경로)·로그 |

## 검증한 것 (2026-12-06, 헤드리스 Chromium + SwiftShader)

| 항목 | 결과 |
|---|---|
| 네트워크 없이 로드 | 정상 — three.js r160 · mp4-muxer 5.2.2 · webm-muxer 5.1.4가 파일 안에 들어 있음 |
| 샘플 「블랙 SUV」 | 스튜디오 장면에서 렌더 확인(`evidence/v2-suv.png`) |
| 직접 만든 DXF(2룸) | 경로 5개·레이어 2개 인식 → 벽체 3D 생성(`evidence/v2-dxf-loaded.png`) |
| MP4 내보내기 | `evidence/export_test_dwgvideo_orbit_1080p.mp4` — H.264 1920×1080 24fps 2.00초 |
| DWG | 파일 인식·파싱(`AC1024` 감지) 후 변환 버튼으로 진행 |
| STEP/STP | HTML 옆에 `vendor/occt-import-js/`가 있어야 동작(이 패키지에는 미포함) |
| API 키 | 하드코딩 키 없음. 선택 입력한 Gemini 키는 그 브라우저 `localStorage`에만 저장되고 `generativelanguage.googleapis.com` 외에는 전송하지 않음 |

## 반도체·부품에 쓸 때

- 단위 **mm**, 솔리드 두께 0.001~0.002 m(패키지·PCB), 0.005~0.015 m(방열판)
- 외곽·패드 = 솔리드, 회로·표기 = 선, 치수(DIM)·문자 = 제외
- 턴테이블 360°/8초, 테마 **반도체골드** + IBL **다크 러셔리**, 반사 160~200%·코팅 70~90%
- 고객 도면은 절대 공개 저장소에 넣지 않습니다. 샘플은 직접 만든 가상 도면만 사용합니다

## 라이선스·출처

three.js(MIT) · mp4-muxer(MIT) · webm-muxer(MIT) — 파일 머리에 출처 표기가 남아 있습니다.
DWG 변환은 libredwg-web(CDN 또는 `vendor/libredwg-web/`)을 사용합니다.

## 5종 세트

| 구분 | 위치 |
|---|---|
| ① 동작 PGM | `01-pgm/` |
| ② 표준 프롬프트 | `02-standard-prompts/` |
| ③ 사용설명서 | `03-user-guide/` |
| ④ 사용기술서 | `04-tech-spec/` |
| ⑤ 보안 입력 데이터 | `05-secure-data/` |
