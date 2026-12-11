# ASTRAY 내려받기

ASTRAY는 컴퓨터와 휴대폰에서 일정, 알림, 전화, 메일, 파일 찾기를 대신 맡아 주는 비서예요.

**[ASTRAY 설치 파일 내려받기 (Windows)](https://github.com/J0SEPH-K/astray-download/releases/latest/download/ASTRAY-Setup-beta.exe)**

링크는 항상 가장 최신 버전을 내려받아요. 버전별 바뀐 점은 [릴리스 목록](https://github.com/J0SEPH-K/astray-download/releases)에서 볼 수 있어요.

## 필요한 것

- Windows 10 또는 11 컴퓨터
- 안드로이드 휴대폰 (삼성 갤럭시에서 확인했어요)과 USB 케이블
- AI 서비스 키 (설치 중에 넣거나, 나중에 ‘설정 › AI’에서 넣어도 돼요)

## 설치 순서

1. 위 링크를 눌러 `ASTRAY-Setup-beta.exe`를 내려받아요.
2. 내려받은 파일을 열어요. "Windows의 PC 보호" 창이 뜨면 **추가 정보** → **실행**을 눌러요.
3. 설치가 끝나면 ASTRAY가 열리고, 처음 설정을 차례로 안내해요. 건너뛴 단계는 나중에 언제든 할 수 있어요.
4. ‘휴대폰’ 화면에서 휴대폰을 USB 케이블로 컴퓨터에 한 번만 연결해 주세요.
   - 휴대폰에 "USB 디버깅을 허용하시겠습니까?" 창이 뜨면 **이 컴퓨터에서 항상 허용**을 체크하고 **허용**을 눌러요.
   - 휴대폰용 ASTRAY 앱이 자동으로 설치되고 컴퓨터와 연결돼요.
   - 연결이 끝나면 케이블을 빼도 무선으로 계속 쓸 수 있어요.

## 업데이트

새 버전이 나오면 ASTRAY 홈 화면에 "새 버전이 나왔어요"가 뜨고, **지금 업데이트**를 누르면 컴퓨터와 휴대폰 앱이 함께 업데이트돼요.
0.2.8 이하 버전을 쓰고 있다면 위 링크로 한 번만 다시 설치해 주세요. 그다음부터는 앱 안에서 업데이트돼요.

## 확인 정보

각 릴리스에는 설치 파일의 SHA256 값이 적혀 있어요. PowerShell에서 아래처럼 비교할 수 있어요.

```powershell
Get-FileHash .\ASTRAY-Setup-beta.exe -Algorithm SHA256
```
