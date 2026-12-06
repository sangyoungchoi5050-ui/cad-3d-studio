# 사용기술서 — CAD 3D 스튜디오 영상 (Pro Studio v2.0)

## 1. 한 줄 구조

`DXF/DWG/STEP/STL` → (레이어 분류·압출) → Three.js 장면(PBR + IBL) → 카메라 애니메이션 →
`MP4/WebM` (MediaRecorder + muxer). 단일 HTML, 서버 없음.

## 2. 파일 구성

| 구성 | 내용 |
|---|---|
| 런타임 | three.js r160, mp4-muxer 5.2.2, webm-muxer 5.1.4 — **파일 안에 포함**(오프라인) |
| DXF 파서 | 내장(경량). $INSUNITS로 단위 판별(4=mm) |
| DWG | libredwg-web(CDN `cdn.jsdelivr.net/npm/@mlightcad/libredwg-web`, 실패 시 `vendor/libredwg-web/`). 인식 후 사용자가 변환 버튼을 눌러 실행 |
| STEP/STP | `vendor/occt-import-js/` 필요(미포함) |
| 출력 | 1080p/720p, 24/25/30fps, H.264 MP4(지원 브라우저) 또는 WebM |

## 3. 데이터 흐름

1. **읽기**: 엔티티를 레이어별로 수집(LINE·LWPOLYLINE·POLYLINE·TEXT·3DFACE·솔리드).
2. **분류**: 레이어를 벽 / 솔리드 / 선 / 제외로 매핑. 벽은 폴리라인을 닫아 높이만큼 압출, 솔리드는 두께만큼 압출.
3. **정규화**: 단위 → m 환산, 원점·경계 자동 계산, 구도 자동 맞춤.
4. **재질·조명**: MeshPhysicalMaterial + IBL(PMREMGenerator) + ACESFilmicToneMapping, 무한 호리존 바닥(알파맵)과 접지 AO.
5. **카메라**: 오빗/플라이바이/턴테이블을 시간 함수로 계산, 충돌·프레이밍 검사.
6. **인코딩**: 캔버스 캡처 → muxer → Blob 다운로드. 미리보기(R3)와 출력(RX) 렌더러에 같은 톤매핑을 적용해 색 차이를 없앰.

## 4. 실측 결과 (2026-12-06)

| 시험 | 방법 | 결과 |
|---|---|---|
| 오프라인 로드 | `file://`, 네트워크 차단 상태 | 실패 요청 0건, `THREE` 로드 확인 |
| DXF 2룸 | 자체 생성 DXF(경로 5·레이어 2·mm) | 벽 3D 생성 확인 |
| MP4 | 방법 3, 2초 | `H.264 / 1920×1080 / 24fps / 2.00s / 1.70MB` (ffprobe) |
| DWG | `aerial_buildings_3d.dwg` | `AC1024` 인식 후 변환 대기 상태 확인 |
| 키 노출 | 정적 grep | `AIza…` 패턴 0건 |
| 민감정보 | 정적 grep | 회사명·거래처·특허번호·서버경로 0건 |

## 5. 한계

- STEP은 vendor 미포함 시 동작하지 않습니다(공개 데모는 DXF 기준으로 안내).
- 레이어 이름이 `WALL`인 폴리라인은 자동으로 벽이 되지만, 그 외 이름은 **레이어별 3D 처리**에서 직접 지정해야 합니다(임의 레이어 자동 판별은 미검증).
- 긴 영상(수 분)은 브라우저 메모리·저장 한계가 있습니다. 고화질 장편은 방법 2(Blender/Colab) 권장.
- 모바일 브라우저는 WebGL·MediaRecorder 제약으로 권장하지 않습니다.
- 외부 CDN(libredwg)은 오프라인에서 실패하며, 그때는 DWG 대신 DXF를 씁니다.

## 6. 확장 아이디어

- 카탈로그용: 같은 도면으로 테마 6종 × 카메라 3종 = 18편 자동 생성(스크립트로 반복).
- 영업용: 견적서 품번과 파일명을 매핑해 고객별 1편씩 뽑는 배치 모드.
- 사내 표준: 레이어 규칙(WALL/PAD/DIM/TEXT)과 단위 mm를 표준 프롬프트에 고정.
