# docker-frigate-eval

> [Frigate NVR](https://github.com/blakeblackshear/frigate) 자체의 사용성·성능을 격리된 Docker 환경에서 평가하기 위한 PoC. AMD CPU + OpenVINO 검출 + iOS RTSP 소스 조합에서의 실전 트러블슈팅 기록 포함.

## Goals / Non-goals

**Goals**
- Frigate 0.17.1을 본인 OS와 완전 격리해 띄우기 (Docker Compose)
- AMD Ryzen + Radeon iGPU 환경에서의 검출/녹화/Semantic Search 평가
- 평가 끝나면 한 줄로 깨끗하게 제거

**Non-goals**
- 기존 NVR 시스템(예: 멀티보드 뷰어, mediamtx)에 통합 ❌
- 다채널 운영 시나리오 ❌ (단일 카메라 PoC)
- K3s/Kubernetes 배포 ❌ (Docker Compose에서 끝)

## Architecture

```
[iPhone (or any RTSP camera)]
   │ rtsp://...:8554/live
   ▼
┌────────────────────────────────────────────────┐
│  Docker container: frigate-eval                │
│  ┌─────────────┐    ┌─────────────────────┐    │
│  │   go2rtc    │───▶│ Frigate ffmpeg      │    │
│  │  (RTSP fix) │    │ + OpenVINO detector │    │
│  └─────────────┘    │ + nginx + FastAPI   │    │
│                     └─────────────────────┘    │
└─────────────────┬──────────────────┬───────────┘
                  │ host:5001        │ /dev/dri/renderD128
                  ▼                  ▼ (VAAPI hwaccel)
        [Browser / PWA]      [AMD GPU video decode]
```

- **go2rtc**: 비표준 RTSP 소스(예: iOS LibStreaming)를 흡수해서 표준 RTSP로 재송출
- **Frigate ffmpeg**: 정제된 RTSP를 OpenVINO detector + 녹화 파이프라인에 공급
- **AMD GPU 통과**: `/dev/dri/renderD128` 단순 패스스루로 VAAPI 디코딩 활성화

## Prerequisites

- Linux 호스트 + Docker 25+ / Docker Compose v2+
- `docker` 그룹에 사용자 추가 (`sudo usermod -aG docker $USER` 후 재로그인)
- RTSP 소스 1개 (PoE IP 카메라 / iOS 앱 / Android 앱 / 노트북 웹캠 등)
- AMD GPU 가속 원하면 `/dev/dri/renderD128` 존재 확인
- 디스크 여유 6GB+ (이미지 5.45GB + 녹화)

## Quick Start (3 steps)

```bash
# 1. 클론 후 secrets 파일 복사
git clone https://github.com/squid55/docker-frigate-eval.git
cd docker-frigate-eval
cp .env.example .env
cp config/config.yml.example config/config.yml

# 2. config/config.yml에서 카메라 RTSP URL 채우기
#    go2rtc.streams.phone 의 USER/PASS/CAMERA_LAN_IP 수정
nano config/config.yml

# 3. 기동
docker compose up -d
docker logs frigate-eval --tail 50  # 시작 로그 확인
```

웹 UI: `http://localhost:5001` (다른 기기에서는 `http://<host-ip>:5001`)

첫 기동 시 Frigate 로그에 admin 계정 비밀번호가 한 번 출력됩니다:
```
*** Auth is enabled, but no users exist.
*** Created a default user:
*** User: admin
*** Password: <random hex>
```

## Configuration 핵심

| 파일 | 역할 |
|---|---|
| `docker-compose.yml` | 컨테이너 껍데기 — 이미지/포트/볼륨/디바이스 |
| `.env` | 환경 변수 (FRIGATE_RTSP_PASSWORD 등) |
| `config/config.yml` | Frigate 동작 — 카메라/검출기/녹화/모델 |

**포트 매핑** (호스트 측 기본): 5001(웹 UI) / 9554(RTSP 재송출) / 9555(WebRTC). 기본 5000/8554/8555가 점유돼 있으면 `docker-compose.yml`에서 호스트 측만 바꾸세요.

**Detector**: 본 PoC는 AMD CPU + OpenVINO. Intel iGPU면 `config.yml`의 `detectors.ov.device`를 `GPU`로. Coral USB TPU면 `type: edgetpu`로 교체.

## Troubleshooting (실제 만난 이슈 5개)

### 1. `5000 포트 이미 사용 중` 에러
호스트의 다른 프로세스(Flask 개발 서버 등)와 충돌. `docker-compose.yml`에서 `"5001:5000"` 처럼 호스트 측만 바꾸기.

### 2. Frigate 0.17 OpenVINO: `model_path is None`
0.17부터 `model.path` 명시 필수. `config.yml.example`의 `model:` 블록 확인:
```yaml
model:
  path: /openvino-model/ssdlite_mobilenet_v2.xml
  labelmap_path: /openvino-model/coco_91cl_bkgr.txt
  width: 300
  height: 300
```

### 3. `Server returned 401 Unauthorized`
IP Camera Lite 등 iOS 앱은 기본 자격이 `admin:admin`. URL에 자격 포함:
```
rtsp://admin:admin@192.168.x.x:8554/live
```

### 4. iOS LibStreaming의 AAC 오디오로 인한 30초 주기 ffmpeg crash
**증상**: `[aac] Queue input is backward in time`, `No frames received in 20 seconds`, ffmpeg 재시작 반복.

**원인**: iOS RTSP 송출 앱의 오디오 트랙이 backwards timestamp 송출.

**해결**: ffmpeg input_args에 `-an` + `-allowed_media_types video`. `config.yml.example` 기본값에 포함.

### 5. iOS 백그라운드 제한으로 RTSP 서버 정지
iOS는 백그라운드 앱의 네트워크 송출을 제한. iPhone IP Camera Lite를 평가용으로 쓸 거면:
- 자동잠금 "안 함"
- 앱을 포그라운드 + 화면 ON 유지
- 충전 케이블 연결

운영 환경엔 PoE IP 카메라(Reolink/Dahua/Hikvision/Amcrest) 권장.

### 보너스: `preset-rtsp-restream` 부적절 사용
이 preset은 **go2rtc 재송출 입력**에만 적합. 카메라 직접엔 `preset-rtsp-generic` 또는 본 레포처럼 명시적 args 사용.

## Cleanup (완전 제거)

```bash
docker compose down -v                                     # 컨테이너 + 볼륨
cd ..
rm -rf docker-frigate-eval                                 # 호스트 마운트 데이터
docker image rm ghcr.io/blakeblackshear/frigate:stable     # 5.45GB 이미지 회수
docker system prune -f                                     # 잔여 캐시
```

## Evaluation Summary (2026-05-17)

| # | 항목 | 결과 |
|---|---|---|
| 1 | 검출 정확도 | 양호 |
| 2 | 라이브뷰 지연 | 허용 범위 |
| 3 | 이벤트 클립 자동 생성 | 동작 |
| 4 | 타임라인 스크러빙 | 동작 |
| 5 | Semantic Search | 동작 |
| 6 | PWA 모바일 알림 | 확인 |
| 7 | CPU 부담 (AMD Ryzen 5 PRO 4650U, 1ch 5fps) | 견딜만함 |

**판정**: 대체로 만족 — 채택 고려 단계.

상세 트러블슈팅 기록은 옵시디언 `Frigate-단독평가-Docker-PoC-2026-05-17.md` 참조 (개인 노트, 비공개).

## References

- [Frigate NVR 공식](https://github.com/blakeblackshear/frigate) / [docs.frigate.video](https://docs.frigate.video)
- [go2rtc](https://github.com/AlexxIT/go2rtc) — RTSP 호환성 게이트웨이
- [OpenVINO toolkit](https://github.com/openvinotoolkit/openvino) — 검출 추론
- ffmpeg `-allowed_media_types`, `-fflags +genpts+discardcorrupt` 옵션

## License

MIT — see [LICENSE](LICENSE).
