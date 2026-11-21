# 1. 설치와 첫 장부

[매뉴얼 처음](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/Home) · [다음: 장부와 백업](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/02-Books-and-Backup)

## 준비할 것

- Windows x64 컴퓨터
- **.NET 10 Desktop Runtime x64**: [Microsoft 공식 다운로드](https://dotnet.microsoft.com/ko-kr/download/dotnet/10.0)에서 Desktop Runtime의 Windows x64를 선택합니다.
- [v1.6.0 설치 파일](https://github.com/timothy97/NoljaAccountBook2_Release/releases/tag/v1.6.0): `NoljaAccountBook2026_Installer.v1.6.0.exe`

Desktop Runtime은 설치 파일에 포함되어 있지 않습니다. .NET SDK가 없는 일반 사용자도 Desktop Runtime으로 실행할 수 있습니다.

## 설치 순서

1. Desktop Runtime 설치를 완료합니다.
2. 놀자장부 설치 파일을 실행합니다.
3. 사용권 약관을 읽고 동의한 뒤, 현재 사용자 또는 모든 사용자 설치를 선택하고 위치를 확인합니다. 관리자 승인 창이 표시될 수 있습니다.
4. 설치를 완료한 뒤 바탕화면이나 시작 메뉴에서 **놀자장부 2026**을 엽니다.

앱을 시작하거나 장부를 읽을 때는 다음 스플래시에서 진행 상태를 안내합니다. 준비가 끝나면 자동으로 닫힙니다.

등록 인원과 후원 여부에 관계없이 무료로 사용할 수 있습니다. **도움말 → 프로그램 정보**에서 사용권 전문과 제3자 라이선스를 확인할 수 있습니다. 프로그램 안에서 이 매뉴얼을 다시 열려면 **도움말 → 사용자 매뉴얼 (웹)**을 선택하세요. 기본 브라우저가 열리므로 인터넷 연결이 필요합니다.

![프로그램 정보의 사용권 안내](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/15-about.png)

![시작 스플래시](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/00-splash.png)

## 처음 사용할 때

![첫 실행의 장부 시작 화면](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/01-start.png)

### 새로 시작하기

1. **새 장부 만들기**를 누릅니다.
2. 장부의 위치·파일 이름과 필요한 암호 옵션을 지정합니다.
3. 표시 이름, 장부 색상과 다음 시작에 사용할 기본 장부 여부를 확인합니다.
4. 생성 후 연결된 장부의 이름을 제목표시줄과 왼쪽 아래에서 확인합니다.

### 이미 `.nabdb` 장부가 있는 경우

1. **기존 장부 등록**을 누릅니다.
2. 기존 `.nabdb` 파일을 선택합니다.
3. 표시 이름·장부 색상·기본 장부·바로 사용할지 여부를 확인합니다.
4. 등록된 장부를 선택해 **이 장부 사용**을 누릅니다. 암호 장부라면 암호를 입력합니다.

백업 파일만 있다면 **백업에서 새 장부 복원**으로 새 운영 장부를 만듭니다. `.nabx`는 기간 자료 교환 파일이므로 [자료 가져오기](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/02-Books-and-Backup)를 참고하세요.

## 화면 읽는 법

![기본 화면과 업무 메뉴](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/02-income.png)

- **장부 표시**: 제목표시줄에 현재 장부 이름과 지정 색상이 표시됩니다. 장부 전환은 왼쪽 아래 **현재 장부** 영역에서 합니다.
- **상단 메뉴**: 장부 / 자료 / 설정 / 도움말입니다.
- **즐겨찾기**: 기본은 헌금 입력·조회, 지출 입력·조회, 주일 헌금 보고서 3개입니다. 아이콘에 마우스를 올리면 이름이 보이며, 창이 좁으면 나머지는 **더보기**에 표시됩니다.
- **왼쪽 메뉴**: 입력·조회 / 보고서·증빙 / 기초정보 그룹에서 업무를 선택합니다. 제목표시줄의 메뉴 펼침·접기 버튼으로 아이콘만 남기거나 다시 펼칠 수 있습니다.
- **하단 상태**: 현재 장부, 업무 화면, 암호·저장 상태와 자동 백업 상태를 확인합니다.

입력 중 화면을 바꾸거나 장부를 닫으면 **반영 / 버리기 / 취소**를 물을 수 있습니다. 반영은 유효한 초안을 저장하고, 버리기는 미반영 입력만 취소하며, 취소는 현재 화면을 유지합니다.

## 메뉴 접기와 즐겨찾기 편집

제목표시줄에서 **장부 메뉴 왼쪽의 펼침·접기 버튼**을 누르면 왼쪽 메뉴가 아이콘만 남도록 접힙니다. 접힌 아이콘에 마우스를 올리면 메뉴 이름이 표시됩니다.

![왼쪽 메뉴를 접은 화면](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/16-navigation-collapsed.png)

즐겨찾기 옆 **+ (즐겨찾기 편집)**를 누르고 원하는 기능을 체크하면 바로가기로 등록됩니다. 체크를 해제하면 제거됩니다. 등록된 목록의 끌기 손잡이를 드래그하면 순서를 바꿀 수 있고 변경한 순서도 저장됩니다. 키보드로는 등록 항목에서 Alt+위/아래를 사용할 수 있습니다.

![즐겨찾기 추가·제거와 순서 편집](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/17-favorites.png)

## 화면을 오가는 방법

사이드바 접기 버튼 옆 **뒤로·앞으로**에서 방문한 화면을 오갑니다. 현재 장부를 바꾸면 방문 기록이 초기화됩니다. 즐겨찾기가 모두 들어가면 **더보기**가 숨겨지며, 좁은 창에서는 넘친 항목을 기존 순서대로 표시합니다. 상단 버튼은 장부 입력의 키보드 포커스를 가져가지 않습니다.

이자·지출 반환·현금함·통장 관리는 [재정 기능 안내](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/08-Church-Finance)를 참고하세요.
