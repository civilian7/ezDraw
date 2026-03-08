# ezDraw

화면 위에 자유롭게 필기할 수 있는 전자칠판 프로그램입니다.
시스템 트레이에 상주하며 단축키 한 번으로 즉시 실행됩니다.

![Windows](https://img.shields.io/badge/Windows%2010%201903+-0078D6?logo=windows&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?logo=cplusplus&logoColor=white)
![Direct2D](https://img.shields.io/badge/Direct2D-GPU%20Accelerated-green)
![License](https://img.shields.io/badge/license-proprietary-lightgrey)

---

## 주요 기능

### 3가지 모드

| 모드 | 설명 | 기본 단축키 |
|------|------|-------------|
| **빈 칠판** | 녹색 배경의 전통적인 칠판 | `Ctrl+Alt+1` |
| **스냅샷** | 현재 화면을 캡처한 후 그 위에 필기 | `Ctrl+Alt+2` |
| **라이브 오버레이** | 실시간 화면 위에 투명하게 필기 | `Ctrl+Alt+3` |

### 드로잉 도구

- **펜** — 필압 감지 필기 (와콤 등 펜 태블릿 지원)
- **형광펜** — 반투명 하이라이트 (별도 두께 관리)
- **직선 / 화살표** — 5가지 선 스타일 (실선, 점선, 쇄선 등)
- **도형** — 28가지 (사각형, 원, 삼각형, 별, 하트, 블록화살표 등)
- **텍스트** — 클릭 위치에 텍스트 입력
- **레이저 포인터** — 빨간 점 포인팅 (잔상 효과)
- **이미지 붙여넣기** — `Ctrl+V`로 클립보드 이미지 삽입, 이동/크기조절 가능

### 편집

- **Undo / Redo** — `Ctrl+Z` / `Ctrl+Y` (잉크, 텍스트, 이미지, 삭제 모두 지원)
- **전체 지우기** — 툴바 버튼
- **마우스 휠** — 두께 조절

### 내보내기

- **이미지 저장** — BMP / PNG / JPEG
- **Lottie 애니메이션** — 필기 과정을 JSON으로 내보내기 (웹/앱 재생용)

### 내장 툴바

- 도구, 색상(16색 팔레트), 두께, 편집 버튼 그룹
- 4방향 도킹 (상/하/좌/우 가장자리 스냅) 또는 플로팅
- 더블클릭으로 도킹 ↔ 플로팅 토글
- 드래그로 위치 변경

---

## 기술 스택

| 기술 | 용도 | 장점 |
|------|------|------|
| **C++17 / Win32 API** | 앱 전체를 네이티브 코드로 구현 | 외부 런타임(.NET, Java) 불필요, 설치 없이 실행 |
| **Direct2D** | 스트로크, 도형, 텍스트 렌더링 | GPU 가속으로 복잡한 드로잉도 부드러운 60fps |
| **Windows Ink (WM_POINTER)** | 펜 태블릿 필압/기울기 감지 | OS 네이티브 통합, 별도 드라이버 SDK 불필요 |
| **Windows Graphics Capture API** | 라이브 오버레이 화면 캡처 | GPU에서 직접 프레임 획득, 낮은 지연시간 |
| **GDI** | 내장 툴바 렌더링 | 경량 구현, 아이콘 리소스 파일 불필요 |
| **WIC** | 이미지 저장 (PNG/JPEG/BMP) | Windows 내장 코덱, 추가 라이브러리 불필요 |
| **INI** | 설정 저장 (단축키) | 사람이 읽을 수 있는 텍스트 포맷 |

### 기술적 장점

- **제로 의존성** — DLL 2개(`sc_whiteboard_x64.dll` + `sc_engine_x64.dll`)만으로 실행. 외부 프레임워크 설치 불필요
- **GPU 가속 렌더링** — Direct2D로 수백 개의 스트로크도 실시간 렌더링
- **네이티브 필압** — Windows Ink API 직접 통합. 와콤/Surface Pen 등 모든 WM_POINTER 디바이스 지원
- **낮은 리소스** — 유휴 시 CPU 0%, 메모리 약 20~40MB
- **자기캡처 방지** — 라이브 모드에서 `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` 적용. 칠판 자체가 캡처에 포함되지 않음
- **코덱 없는 라이브 배경** — Graphics Capture API의 원본 BGRA 프레임을 직접 전달 (`SC_FRAME_RAW`). 인코딩/디코딩 오버헤드 없음

---

## 시스템 요구사항

### 최소 사양

| 항목 | 요구사항 |
|------|----------|
| **OS** | Windows 10 버전 1903 (19H1) 이상, 64비트 |
| **CPU** | x64 프로세서 (Intel Core i3 / AMD Ryzen 3 이상) |
| **RAM** | 4GB 이상 |
| **GPU** | DirectX 11 호환 (Direct2D 가속용) |
| **디스크** | 약 10MB |

### 권장 사양

| 항목 | 권장사항 |
|------|----------|
| **OS** | Windows 10 22H2 또는 Windows 11 |
| **CPU** | Intel Core i5 / AMD Ryzen 5 이상 |
| **RAM** | 8GB 이상 |
| **입력장치** | 와콤 등 필압 지원 펜 태블릿 |

> **참고:** 라이브 오버레이 모드는 Windows Graphics Capture API를 사용하므로 **Windows 10 1903 이상**이 필수입니다. 내장 GPU(Intel UHD)로도 충분히 동작합니다.

---

## 설치

별도 설치 과정이 없는 포터블 프로그램입니다.

다음 3개 파일을 같은 폴더에 배치하세요:

```
ezDraw.exe              ← 트레이 앱
sc_whiteboard_x64.dll   ← 전자칠판 엔진
sc_engine_x64.dll       ← 화면 캡처 엔진 (라이브 오버레이용)
```

> **Windows 시작 프로그램 등록:**
> `ezDraw.exe` 바로가기를 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` 폴더에 넣으세요.

---

## 사용법

### 실행

`ezDraw.exe`를 실행하면 시스템 트레이(알림 영역)에 아이콘이 나타납니다.

### 칠판 열기/닫기

- **트레이 아이콘 우클릭** → 모드 선택
- **전역 단축키** — `Ctrl+Alt+1` / `Ctrl+Alt+2` / `Ctrl+Alt+3`
- **ESC** 키로 닫기 (내용 자동 초기화)

칠판이 열린 상태에서 단축키를 다시 누르면 닫힙니다 (토글).

### 드로잉 단축키

| 단축키 | 기능 |
|--------|------|
| `Alt+1` ~ `Alt+8` | 도구 선택 |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `+` / `-` | 두께 조절 |
| 마우스 휠 | 두께 조절 (빠른 조절) |
| `Ctrl+V` | 이미지 붙여넣기 |

### 설정

트레이 아이콘 → **설정** 에서 전역 단축키를 변경할 수 있습니다.
설정은 `ezDraw.ini`에 저장됩니다.

---

## 빌드

### 요구사항

- Visual Studio 2022
- CMake 3.20+
- Windows 10 SDK

### 빌드 순서

sc_engine과 sc_whiteboard DLL을 먼저 빌드한 후 ezDraw를 빌드합니다.

```bash
# 1. sc_engine DLL
cd dll/engine
mkdir build_x64 && cd build_x64
cmake .. -G "Visual Studio 17 2022" -A x64 \
  -DCMAKE_TOOLCHAIN_FILE=c:/tools/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_TARGET_TRIPLET=x64-windows-static
cmake --build . --config Release

# 2. sc_whiteboard DLL
cd ../../whiteboard
mkdir build_x64 && cd build_x64
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release

# 3. ezDraw
cd ../../ezdraw
mkdir build_x64 && cd build_x64
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

빌드 결과물은 `BIN/` 폴더에 출력됩니다.

---

## 프로젝트 구조

```
dll/ezdraw/
├── CMakeLists.txt     # 빌드 설정
├── main.cpp           # 트레이 앱 전체 (~550줄)
└── README.md          # 이 문서

dll/src/
├── whiteboard.cpp/.h           # 칠판 엔진 (Windows Ink + D2D)
├── whiteboard_window.cpp/.h    # Win32 윈도우 (커서, 키보드, 이미지 조작)
├── whiteboard_toolbar.cpp/.h   # GDI 내장 툴바
├── whiteboard_lottie.cpp       # Lottie 애니메이션 내보내기
├── sc_whiteboard_main.cpp      # DLL API 진입점
└── screen_capture.cpp          # 화면 캡처 (Graphics Capture API)

dll/include/
├── sc_whiteboard.h    # 칠판 DLL 공개 API
├── sc_capture.h       # 캡처 DLL 공개 API
└── sc_types.h         # 공통 타입 정의
```

---

## 라이선스

Copyright (c) 2024-2026, Fullbit Computing. All rights reserved.
