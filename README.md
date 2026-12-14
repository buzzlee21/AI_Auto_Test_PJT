# CI/CD 자동화 흐름도

개발자가 GitHub에 코드를 push 하면 CI/CD가 자동으로 실행되고, CI 단계에서 웹과 모바일 자동화 테스트를 수행합니다.

## 요구사항

- 개발자가 코드 수정 및 추가 기능 구현을 GitHub에 push 하면 CI/CD를 자동화한다.
- CI 프로세스에서 모바일 및 웹 자동화 테스트를 수행한다.

## 전체 순서도

```mermaid
flowchart TD
    A([개발자: 코드 수정 / 기능 추가]) --> B[git push → GitHub 저장소]
    B --> C[워크플로우 자동 실행<br/>GitHub Actions]

    subgraph CI [CI - 자동 검사]
        direction TB
        C1[1. 코드 가져오기 checkout] --> C2[2. 환경 준비<br/>Python 설치, 의존성 설치]
        C2 --> C3[3. 정적 검사 lint]
        C3 --> C4[4. 단위 테스트]
        C4 --> C5[5. 빌드]
        C5 --> W[웹 자동화 테스트<br/>브라우저 조작]
        C5 --> M[모바일 자동화 테스트<br/>에뮬레이터 조작]
        W --> R[7. 테스트 리포트 저장<br/>결과 / 실패 스크린샷]
        M --> R
    end

    C --> C1
    R --> D{모든 테스트 통과?}

    D -- 아니오 --> F[❌ 실패 알림<br/>Slack / 메일]
    F --> G([개발자 수정 후 다시 push])
    G --> B

    subgraph CD [CD - 자동 배포]
        direction TB
        D1[8. 배포 파일 준비] --> D2[9. 웹: 서버에 배포]
        D2 --> D3[10. 모바일: 앱스토어 / 테스트 배포 채널]
        D3 --> D4[11. 배포 후 간단 확인]
    end

    D -- 예 --> D1
    D4 --> E([✅ 완료 알림])
```

## 단계 설명

| 단계 | 내용 |
|---|---|
| push | 개발자가 변경한 코드를 GitHub에 올리면 자동화가 시작됩니다. |
| 정적 검사 | 코드를 실행하지 않고 문법과 스타일 오류를 찾습니다. |
| 단위 테스트 | 함수 같은 작은 단위를 검사합니다. |
| 웹 테스트 | 브라우저를 자동으로 띄워 클릭, 입력, 화면을 확인합니다. (예: Playwright-cli, Selenium) |
| 모바일 테스트 | 에뮬레이터(가상 폰)에 앱을 설치해 터치와 화면 이동을 확인합니다. (예: Appium) |
| 실패 시 | 알림을 보내고 배포하지 않으며, 개발자가 수정 후 다시 push 합니다. |
| 성공 시 | CD 단계로 넘어가 자동 배포합니다. |

## 테스트 도구 상세 순서도 (추가)

CI 단계의 테스트별 사용 도구입니다.

```mermaid
flowchart TD
    S([CI 시작: 빌드 완료]) --> U[단위 테스트<br/>pytest]
    U --> UQ{통과?}
    UQ -- 아니오 --> X([❌ 실패 알림 후 중단])
    UQ -- 예 --> P1[웹 자동화 테스트<br/>Playwright]
    UQ -- 예 --> P2[모바일 앱 자동화 테스트<br/>Selenium + Appium]

    P1 --> P1a[브라우저 실행 Chromium 등]
    P1a --> P1b[화면 조작 및 결과 확인]
    P1b --> RP

    P2 --> P2a[Appium 서버 실행]
    P2a --> P2b[에뮬레이터에 앱 설치]
    P2b --> P2c[Selenium 방식 코드로 앱 조작 및 결과 확인]
    P2c --> RP

    RP[테스트 리포트 저장] --> Q{모두 통과?}
    Q -- 예 --> CD([CD 단계로 이동])
    Q -- 아니오 --> X
```

| 구분 | 도구 | 설명 |
|---|---|---|
| 단위 테스트 | pytest | 파이썬 표준급 테스트 도구. `test_`로 시작하는 함수를 찾아 자동 실행 |
| 웹 자동화 | Playwright | 브라우저를 코드로 조작하는 도구 |
| 모바일 앱 자동화 | Selenium, Appium | Appium은 스마트폰 앱을 조작하는 도구이고, Selenium의 WebDriver 방식(화면 요소를 찾아 조작하는 규칙)을 그대로 사용 |

### 테스트 도구별 MCP 서버 현황 (추가)

MCP는 AI(Claude 등)가 외부 도구를 직접 조작할 수 있게 해 주는 연결 규격입니다.

| 도구 | MCP 존재 | 대표 서버 | 비고 |
|---|---|---|---|
| Selenium | 있음 (비공식) | [angiejones/mcp-selenium](https://mcpservers.org/en/servers/angiejones/mcp-selenium) | 가장 널리 알려진 서버. 그 외 [mm541/selenium-mcp-server](https://github.com/mm541/selenium-mcp-server)(파이썬), [fbettag/selenium-mcp](https://awesome.ecosyste.ms/projects/github.com%2Ffbettag%2Fselenium-mcp)(Docker 환경용) 등 |
| Appium | 있음 (공식) | [appium/mcp-appium](https://github.com/appium/mcp-appium) | Android와 iOS 조작. 세션 생성, 요소 찾기, 탭, 스와이프, 스크린샷 등 |
| SonarQube | 있음 (공식) | [SonarQube MCP Server 문서](https://docs.sonarsource.com/sonarqube-mcp-server) | 이슈, 보안 핫스팟, 품질 게이트, 커버리지 정보를 AI에 연결. SonarQube Cloud와 Server 지원 |

- Selenium MCP는 공식이 아닌 커뮤니티 제작물이므로, 사용 전 저장소의 최근 업데이트 여부를 확인합니다.
- SonarQube MCP는 오픈소스가 아닌 Sonar Source-Available License이므로, 재배포 시 라이선스를 확인합니다.
- MCP는 개발 중 AI가 도구를 직접 쓰게 하는 용도입니다. GitHub Actions CI에서 실행하는 테스트는 기존대로 pytest, Playwright, Appium 코드로 작성합니다.
- 위 내용은 검색 결과로 존재 여부만 확인한 것이며, 실제 동작은 확인하지 않았습니다.

### 모바일 앱 자동화: Flutter 앱 (추가)

Flutter는 구글이 만든 앱 개발 도구(프레임워크)로, 코드 하나로 안드로이드와 iOS 앱을 함께 만들 수 있습니다. 화면이 Flutter 자체 방식으로 그려지기 때문에, 일반 Appium 드라이버만으로는 화면 요소를 찾기 어려울 수 있어 Flutter 전용 드라이버를 함께 사용합니다.

```mermaid
flowchart TD
    FA([Flutter 앱 코드]) --> FB[앱 빌드<br/>debug 또는 profile 모드]
    FB --> FC[에뮬레이터에 앱 설치]
    FC --> FD[Appium 서버 실행<br/>+ Flutter 전용 드라이버]
    FD --> FE[Selenium 방식 테스트 코드로<br/>앱 조작 및 결과 확인]
    FE --> FF[테스트 리포트 저장]
```

| 구분 | 내용 |
|---|---|
| Flutter 전용 드라이버 | [appium-flutter-driver](https://github.com/appium/appium-flutter-driver): `appium driver install --source=npm appium-flutter-driver` 명령으로 설치 |
| 대안 드라이버 | [appium-flutter-integration-driver](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver): Flutter의 integration test 방식을 사용하며, 기존 flutter_driver 방식이 더 이상 권장되지 않아 만들어진 드라이버 |
| 앱 빌드 조건 | appium-flutter-driver 사용 시 앱을 `debug` 또는 `profile` 모드로 빌드해야 함 |
| 앱 코드 준비 | appium-flutter-driver 사용 시 `pubspec.yaml`(Flutter 프로젝트 설정 파일)의 `dev_dependencies`에 `flutter_driver`를 추가하고, `main.dart`에 `enableFlutterDriverExtension()`을 넣어야 함 |
| 테스트 코드 | 파이썬으로 작성 가능 (기존 Selenium + Appium 방식과 동일) |

- 위 내용은 각 드라이버의 문서를 기준으로 정리한 것이며, 어느 드라이버를 쓸지는 도입 전에 최신 문서로 다시 확인합니다.

## 테스트 대상 서비스: Trip-mate-lc (추가)

테스트 대상 서비스는 **Trip-mate-lc**이며, 아래 기술로 개발합니다.

| 영역 | 기술 |
|---|---|
| Frontend | React (프레임워크), HTML, CSS |
| Backend | FastAPI |

```mermaid
flowchart TD
    A([개발자: Trip-mate-lc 코드 push]) --> B[GitHub Actions 실행]

    B --> FE
    B --> BE

    subgraph FE [Frontend: React + HTML + CSS]
        direction TB
        F1[의존성 설치] --> F2[React 빌드]
    end

    subgraph BE [Backend: FastAPI]
        direction TB
        K1[의존성 설치] --> K2[pytest 단위 테스트<br/>API 함수 검사]
        K2 --> K3[FastAPI 서버 실행]
    end

    F2 --> RUN[테스트용 환경 구성<br/>Frontend + Backend 함께 실행]
    K3 --> RUN

    RUN --> W[웹 자동화 테스트<br/>Playwright로 React 화면 확인]
    RUN --> M[모바일 앱 자동화 테스트<br/>Selenium + Appium]

    W --> Q{모두 통과?}
    M --> Q
    Q -- 예 --> CD([CD: Trip-mate-lc 배포])
    Q -- 아니오 --> X([❌ 실패 알림 후 중단])
```

| 단계 | Trip-mate-lc에서 하는 일 |
|---|---|
| Frontend 빌드 | React 코드를 브라우저가 실행할 수 있는 HTML, CSS, JS 파일로 만듭니다. |
| Backend 단위 테스트 | pytest로 FastAPI의 API 함수들을 검사합니다. |
| 환경 구성 | 프론트엔드와 FastAPI 서버를 함께 띄워 실제 서비스처럼 만듭니다. |
| 웹 테스트 | Playwright가 React 화면을 열어 클릭, 입력, 결과를 확인합니다. |
| 모바일 테스트 | Selenium + Appium으로 앱 화면을 조작하고 결과를 확인합니다. |

## 용어

- **CI (지속적 통합)**: 코드를 올릴 때마다 자동으로 검사하고 테스트하는 과정
- **CD (지속적 배포)**: 테스트를 통과한 코드를 자동으로 서비스에 내보내는 과정
- **GitHub Actions**: GitHub의 자동화 기능. `.github/workflows/` 폴더의 YAML 파일로 작업 순서를 정의
- **에뮬레이터**: 컴퓨터 안에서 돌아가는 가상 스마트폰
