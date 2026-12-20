# 『자율주행과 로보틱스를 위한 SLAM』 한국어 번역 가이드

이 문서는 Xiang Gao의 *SLAM in Robotics and Autonomous Driving* (`gaoxiang12/slam-in-ad-en`, MIT License)을 출판 수준의 자연스러운 한국어 AsciiDoc(`.adoc`) 도서로 번역하기 위한 지침입니다.

## 1. 문체와 용어

- **기본 문체**: 명확하고 신뢰감 있는 기술서 **하십시오체(`~합니다`, `~습니다`, `~살펴보겠습니다`)**를 사용합니다.
- **수식 및 코드**: 원문의 LaTeX 수식(행렬, 리 군/리 대수, 칼만 필터, 사전 적분, ICP/NDT 등)과 C++ 코드는 정확성을 해치지 않도록 원형 그대로 보존합니다.
- **핵심 용어집**:
  - SLAM (Simultaneous Localization and Mapping) → SLAM(동시적 위치 추정 및 지도 작성)
  - inertial navigation system (INS) → 관성 항법 시스템(INS)
  - IMU (Inertial Measurement Unit) → IMU(관성 측정 장치)
  - GNSS / RTK → GNSS / RTK
  - Error-State Kalman Filter (ESKF) → 오차 상태 칼만 필터(ESKF)
  - pre-integration → 사전 적분(pre-integration)
  - Lie group / Lie algebra (SO(3), SE(3)) → 리 군(Lie group) / 리 대수(Lie algebra)
  - point cloud → 포인트 클라우드(점군)
  - voxel grid → 복셀 그리드
  - Kd-tree / Octree → Kd-트리 / 옥트리(Octree)
  - scan matching → 스캔 매칭
  - ICP / GICP / NDT → ICP / GICP / NDT
  - occupancy grid map → 점유 격자 지도(occupancy grid map)
  - submap → 서브맵(submap)
  - loop closure → 루프 클로저(loop closure)
  - pose graph optimization → 포즈 그래프 최적화
  - tightly-coupled / loosely-coupled LIO → 강결합 / 약결합 LIO(LiDAR-Inertial Odometry)
  - iterated ESKF (IESKF) → 반복 오차 상태 칼만 필터(IESKF)
  - incremental voxel (ivox) → 증분 복셀(iVox)
  - HD map / localization → 고정밀 지도(HD map) / 위치 추정(localization)

## 2. 한국어 AsciiDoc 작성 규칙

1. **파일 상단 속성**:
   ```asciidoc
   ifndef::imagesdir[:imagesdir: images]
   ifndef::stem[:stem: latexmath]
   ifndef::xrefstyle[:xrefstyle: short]
   ```
2. **비제약 강조**: 한글 조사 앞에서는 반드시 `**굵게**은`, `__기울임__을`, ```` ``코드`` ````를 사용합니다.
3. **수식**:
   - 인라인 수식은 `latexmath:[...]`를 사용하며, 수식 내부의 닫는 대괄호 `]`는 반드시 `\]`로 이스케이프합니다.
   - 디스플레이 수식은 `[stem]` + `++++` 블록을 사용합니다 (`\begin{aligned}...\end{aligned}`나 단일 행 수식 등 `mitex`/Typst 호환 표준 LaTeX 사용, `\label`/`\tag` 제거).
4. **이미지**: `/tmp/slam_fig_map.json`에 매핑된 파일명만 `image::파일명[대체 텍스트]`로 참조하며 `[[fig-...]]` 및 `.캡션`을 붙입니다.
5. **인용 및 교차 참조**:
   - 원문의 `\cite{key}`는 `<<key>>` 형태로 연결하거나 자연스러운 문헌 표기(`Author et al. (Year)`)로 병기해 깨진 참조가 없도록 합니다.
   - 챕터/절 참조는 표준 앵커(`[[ch-01]]` ~ `[[ch-10]]`)를 사용합니다.
6. **헤더 계층**:
   - `==` 장 제목, `===` 절 제목, `====` 소절 제목, `=====` 세부 제목.
7. **특수 문자**: 일반 텍스트의 `<<`는 `pass:[<<]`로 이스케이프하고, 블록 앞뒤에는 항상 빈 줄을 유지합니다.
8. **코드 블록**: `[source,cpp]`, `[source,bash]`, `[source,cmake]`, `[source,yaml]` 등 적절한 언어를 지정합니다.
