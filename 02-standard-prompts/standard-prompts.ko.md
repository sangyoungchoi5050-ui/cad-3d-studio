# 표준 프롬프트 — CAD 3D 스튜디오 영상

이 도구는 규칙 기반이지만, **방법 1(AI 실사)** 과 **도면 해석**에서 프롬프트가 결과를 크게 바꿉니다.
아래 문구를 그대로 붙여 쓰면 됩니다. 영문 프롬프트는 Google Flow·ComfyUI 등 영문 입력 도구용입니다.

## 1. 도면 → 3D 세팅 질문 세트 (도구에 넣기 전 정리용)

```text
너는 3D 시각화 감독이다. 아래 정보를 표로 확정한 뒤에만 장면을 설계하라.
1) 대상: (예) QFN 패키지 외형 / LED 모듈 / 알루미늄 브래킷 / 단독주택
2) 단위: mm / cm / m 중 무엇이며, 도면의 실제 외곽 치수는?
3) 레이어 분류: 벽(압출) / 솔리드(두께) / 선(유지) / 제외(치수·문자)
4) 두께: 패키지·PCB 0.001~0.002 m, 방열판 0.005~0.015 m
5) 영상 목적: 카탈로그 / 분양·홍보 / IR·공장 소개 / 수업 시연
6) 분위기: 스튜디오 / 다크 럭셔리 / 골든아워 / 사이버 네온
7) 길이·비율: 8초 16:9 / 15초 9:16 / 30초 16:9
확정하지 못한 값은 [확인 필요]로 남기고 임의로 채우지 마라.
```

## 2. 방법 1 — AI 실사용 영문 프롬프트 (첫 프레임 고정)

```text
Product showcase shot of {OBJECT}, on an infinite seamless studio floor,
soft large softbox key light from upper left, subtle cool rim light from right,
physically based reflections, clear coat finish, ACES filmic tone mapping,
shallow depth of field, 50mm lens, slow 30-degree orbital camera move,
no text, no watermark, no logo, photorealistic, 16:9, 8 seconds, 24 fps
```

- `{OBJECT}`에 대상만 바꿔 끼웁니다(예: `a 5x5 mm QFN package`).
- **금지**: 실제 고객사 이름·품번·로고·특허 번호를 프롬프트에 넣지 않습니다(외부 서비스로 전송됨).
- 결과 mp4는 이 도구의 드롭 영역에 되넣어 1080p·24fps로 통일합니다.

## 3. 검수 체크리스트

- [ ] 실제 치수와 비율이 맞는가(과장된 두께·높이 없음)
- [ ] 치수선·문자가 3D에 섞이지 않았는가
- [ ] 반사가 과해 형상이 가려지지 않는가(반사 160~200%, 코팅 70~90% 권장)
- [ ] 로고·상호·품번이 화면에 노출되지 않는가
- [ ] 첫 1초에 대상이 화면에 들어오는가(카탈로그는 정지 1초 후 회전 권장)

## 4. 도구에 쓰지 않는 것

- 고객 도면 원본, 단가·견적, 거래처명, 특허 출원번호
- AI 키를 프롬프트나 스크린샷에 노출하는 행위
