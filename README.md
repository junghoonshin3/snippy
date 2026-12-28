<p align="center">
  <img src="Snippy.png" alt="" width="100" height="100">
</p>
<h1 align="center">Snippy</h1>
<p align="center">
  <b>첫 줄부터 마지막 줄까지, 한 번의 드래그로.</b><br>
  macOS용 무료 스크롤 캡처 앱
</p>
<p align="center">
  <a href="https://github.com/junghoonshin3/snippy/releases/latest/download/Snippy.dmg"><strong>Mac용 Snippy 무료 다운로드 ↓</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/junghoonshin3/snippy/releases/latest">버전 정보와 체크섬</a>
</p>
<p align="center">
  macOS 14 Sonoma 이상 &nbsp; · &nbsp; Apple Silicon 및 Intel &nbsp; · &nbsp; 한국어
</p>

## 설치하기

1. 위의 **Mac용 Snippy 무료 다운로드**를 눌러 `Snippy.dmg`를 엽니다.
2. **Snippy**를 **Applications(응용 프로그램)** 폴더로 드래그한 뒤, 응용 프로그램 폴더에서 실행합니다.
3. Snippy 설정에서 **화면 기록**과 **손쉬운 사용**을 허용합니다. macOS가 요청하면 앱을 다시 엽니다.
4. 메뉴 막대의 뷰파인더 아이콘에서 **캡처 시작**을 누릅니다.

> [!IMPORTANT]
> 이 버전은 Apple 공증을 받지 않아 macOS가 첫 실행을 차단할 수 있습니다. 다운로드 출처를 신뢰하는 경우에만 [Apple의 앱 안전하게 열기 안내](https://support.apple.com/ko-kr/102445)를 확인하세요. 악성 소프트웨어 또는 앱 손상 경고가 표시되면 실행하지 마세요.

## 앱에서 업데이트하기

- **0.3.2 이하**를 사용 중이면 메뉴 막대에서 Snippy를 종료하세요. [최신 DMG](https://github.com/junghoonshin3/snippy/releases/latest/download/Snippy.dmg)를 열어 기존 앱을 교체하고 다시 실행하세요. 이 과정은 처음 한 번만 필요합니다.
- **0.4.0부터** 메뉴 막대의 Snippy 아이콘 → **업데이트 확인…**에서 새 버전을 설치하고 다시 실행할 수 있습니다. DMG 안에서 실행 중이라면 먼저 응용 프로그램 폴더로 옮겨 주세요.
- **새 버전 자동 확인**을 켜 두면 하루 한 번 GitHub에서 새 버전을 확인합니다. 새 버전이 있으면 메뉴 막대에 다운로드 아이콘이 나타납니다. 설치는 사용자가 선택할 때만 진행합니다. 업데이트 안내 파일과 설치 파일은 서명을 확인합니다.

## 긴 화면 캡처하기

**⌘⇧4**를 쓰려면 **시스템 설정 → 키보드 → 키보드 단축키 → 스크린샷**에서 같은 단축키를 쓰는 기본 영역 캡처 항목을 해제하세요. 기본 단축키를 유지하려면 메뉴 막대에서 시작하세요.

| 원하는 동작 | 사용 방법 |
| --- | --- |
| 일반 캡처 | 시작점을 누르고 원하는 영역까지 드래그한 뒤 놓습니다. |
| 긴 캡처 | 본문에서 드래그한 채 위나 아래 민트색 경계에 머무르면 자동으로 스크롤됩니다. |
| 끝점 조절 | 본문 안으로 돌아오면 멈춥니다. 지나쳤다면 반대쪽 경계로 이동한 뒤 원하는 줄에서 놓습니다. |
| 취소 | 드래그 중 Esc를 누르거나 마우스 오른쪽 버튼을 누릅니다. |

오른쪽 아래 미리보기를 클릭하면 크게 볼 수 있습니다. 우클릭하면 저장, 복사, 버리기를 선택할 수 있습니다. 그대로 두면 5초 뒤 데스크탑에 PNG로 저장하고 클립보드에도 복사합니다.

한 번에 한 화면의 세로 스크롤 영역 하나를 지원합니다. 앱이 스크롤 영역 정보를 제공하지 않아 민트색 경계가 보이지 않으면 일반 캡처만 가능합니다.

## 권한과 개인정보

**화면 기록**은 이미지를 만들 때, **손쉬운 사용**은 스크롤할 영역을 찾고 움직일 때 사용합니다. Snippy가 캡처한 이미지는 Mac 안에서 처리하며 외부 서버에 전송하지 않습니다.

**0.4.1부터 사용 통계 공유가 기본으로 켜집니다.** 일반·스크롤 캡처, 취소, 실패, 저장·복사 및 버리기 횟수를 기기에서 집계하고, 기능 개선을 위해 사용 기록이 있을 때 하루 최대 한 번 PostHog 미국 서버에 보냅니다. PostHog는 연결 시 IP 주소를 받지만 새로 저장하는 통계 이벤트에서는 이 주소를 제외합니다. 이 서버 설정은 0.4.1에도 적용됩니다. 위치 분석과 개인 프로필 생성을 요청하지 않으며, 이미지, 클립보드 내용, 파일명, 창 제목, URL, 사용자 및 기기 ID를 통계에 포함하지 않습니다.

- 메뉴 막대에서 **사용 통계 공유**를 해제하면 전송이 중지되고 이 Mac에 쌓인 통계와 전송 대기분이 삭제됩니다. 이미 전송한 수치는 영향을 받지 않습니다.
- **설정 및 사용법… → 사용 통계…**에서 항목별 횟수와 설정을 확인할 수 있습니다. 통계를 꺼도 캡처와 업데이트 기능을 계속 사용할 수 있습니다.

누구나 무료로 내려받아 사용할 수 있습니다. 이 저장소에는 사용 안내와 아이콘만 담겨 있습니다. 설치할 때는 GitHub가 자동 생성하는 소스 압축 파일 대신 **Snippy.dmg**를 선택하세요.

<details>
<summary><strong>English · Download and quick start</strong></summary>

[Download Snippy for Mac](https://github.com/junghoonshin3/snippy/releases/latest/download/Snippy.dmg) for free. Requires macOS 14 or later on Apple silicon or Intel. The app interface is in Korean.

Open the DMG, drag Snippy to Applications, and launch it there. This build is not notarized by Apple. If macOS blocks it, review [Apple’s safety guidance](https://support.apple.com/en-us/102445) and proceed only if you trust the source.

On version 0.3.2 or earlier, quit Snippy and replace it with the latest version once. From 0.4.0, use **업데이트 확인…** in the menu bar. Snippy checks GitHub daily by default. To turn this off, uncheck **새 버전 자동 확인**. You choose when to install.

Allow Screen Recording and Accessibility, then choose **캡처 시작** from the menu bar. Drag inside a scrollable area and hold near its mint top or bottom edge. Move back inside to stop scrolling and release to capture. Right-click the preview to choose an action. After five seconds, Snippy saves a PNG to the Desktop and copies the image to the clipboard. Captures are processed locally.

From 0.4.1, **usage sharing is on by default**. When the app is used, it sends counts of capture and export actions to PostHog in the US at most once per day. PostHog receives the connection IP address and excludes it from newly stored events, including those from 0.4.1. Reports exclude captures, clipboard contents, filenames, window titles, URLs, and user and device IDs. To stop sharing and clear local and pending counts, uncheck **사용 통계 공유** in the menu bar. This does not delete prior reports.

</details>
