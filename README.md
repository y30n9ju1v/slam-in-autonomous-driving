# 자율주행과 로보틱스를 위한 SLAM

Xiang Gao의 공개 도서 [*SLAM in Robotics and Autonomous Driving*](https://github.com/gaoxiang12/slam-in-ad-en) (MIT License)를 한국어 AsciiDoc 도서로 번역한 저장소입니다.

- 원서 코드 저장소: https://github.com/gaoxiang12/slam_in_autonomous_driving

## 구성

- **서문 (`00-preface.adoc`)**
- **1부: 기초와 핵심 알고리즘 (1~7장)**
  - 1장: 자율주행 개론
  - 2장: 기본 수학 복습 (선형대수, 리 군/리 대수, 칼만 필터, 운동학)
  - 3장: 관성 항법과 통합 항법 (IMU, ESKF, GNSS 융합)
  - 4장: 사전 적분 (Pre-integration)
  - 5장: 기본 포인트 클라우드 처리 (최근접 이웃, Kd-트리, 옥트리, 평면/직선 피팅)
  - 6장: 2D 라이다 위치 추정 및 지도 작성 (스캔 매칭, 점유 격자, 서브맵, 루프 클로저)
  - 7장: 3D 라이다 위치 추정 및 지도 작성 (ICP, NDT, LOAM, 약결합 LIO)
- **2부: 자율주행 시스템 응용 (8~10장)**
  - 8장: 강결합 LIO 시스템 (IESKF, iVox)
  - 9장: 자율주행용 지도 작성 파이프라인 (오프라인 매핑, 포즈 그래프, 루프 클로저)
  - 10장: 실시간 위치 추정 시스템 (융합 위치 추정)
- **참고문헌 (`references.adoc`)**

## 빌드 방법

상위 워크스페이스에서 다음 명령으로 PDF를 빌드하고 검증합니다.

```bash
make render-one BOOK=slam_in_autonomous_driving
make verify
```

## 라이선스

원저와 동일하게 **MIT License**를 따릅니다 (`LICENSE` 참조).
