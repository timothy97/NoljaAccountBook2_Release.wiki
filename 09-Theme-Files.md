# 9. 화면 테마 파일 만들기

[매뉴얼 처음](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/Home) · [테마 선택과 문제 해결](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/07-Settings-and-Troubleshooting)

**설정 → 화면 테마**에서 밝기 모드와 테마 종류를 각각 고른다. **시스템**은 Windows의 앱 모드를 따른다. 테마 종류를 바꿔도 밝기 모드는 유지된다.

1. 놀자장부에서 **설정 → 화면 테마 → 테마 폴더 열기…**를 선택한다. 기본 폴더는 `%APPDATA%\NoljaAccountBook2\Themes`다.
2. 아래 예시를 UTF-8로 저장한다. 확장자는 `.theme.json`을 사용한다.
3. **화면 테마 → 테마 종류**를 다시 열고 `name`에 입력한 이름을 선택한다. 이미 선택한 테마 파일의 색을 바꿨다면 메뉴에서 다시 선택한다.

```json
{
  "version": 2,
  "id": "my-inked",
  "name": "내 잉크드",
  "light": {
    "background": "#DFDEDC",
    "surface": "#FFFFFF",
    "text": "#000000",
    "mutedText": "#464545",
    "accent": "#00ACAC",
    "accentText": "#000000",
    "focus": "#005D5E"
  },
  "dark": {
    "background": "#161616",
    "surface": "#242424",
    "text": "#F4F3F2",
    "mutedText": "#C6C5C1",
    "accent": "#00ACAC",
    "accentText": "#000000",
    "focus": "#63DED9"
  }
}
```

## 색상 지정

Figma 등의 색상 견본에서 가장 넓게 쓸 중성색을 `background`에, 입력 칸과 표에 쓸 색을 `surface`에 넣는다. 강조색은 `accent`에 넣고, 그 위의 버튼 글자는 충분한 대비가 나도록 `accentText`로 지정한다. 테두리나 링크에는 같은 계열에서 배경과 구분되는 명도의 `focus`를 고른다.

| 필수 색상 | 적용되는 곳 | 슬레이트 밝게 | 잉크드 밝게 |
| --- | --- | --- | --- |
| `background` | 작업 영역 배경 | `#F1F1F1` | `#DFDEDC` |
| `surface` | 카드·입력 칸·표 바탕 | `#FFFFFF` | `#FFFFFF` |
| `text` | 제목과 본문 | `#202522` | `#000000` |
| `mutedText` | 보조 글자와 입력 힌트 | `#566054` | `#464545` |
| `accent` | 새로 입력·저장 등 주요 버튼 | `#79ED91` | `#00ACAC` |
| `accentText` | 강조색 위 글자와 아이콘 | `#17251B` | `#000000` |
| `focus` | 포커스 테두리, 링크, 선택 아이콘 | `#346D3C` | `#005D5E` |

`sidebar`, `border`, `selection`, `accentHover`, `accentPressed`를 선택적으로 지정할 수 있다. 생략하면 각각 왼쪽 메뉴, 구분선, 선택된 행, 강조 버튼의 마우스 오버·누름 상태 색상을 기본 색상에서 계산한다. [슬레이트 예시](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/Slate.theme.json), [잉크드 예시](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/Inked.theme.json), [Figma Slate](https://www.figma.com/resource-library/website-color-schemes/#color-scheme-49-slate), [Figma Inked](https://www.figma.com/resource-library/website-color-schemes/#color-scheme-51-inked)

## 파일 규칙

- 버전 2는 `light`와 `dark` 색상 묶음을 모두 지정한다. 기존 버전 1의 `base`와 `colors`도 읽는다. 이 경우 앱은 지정한 강조색을 사용해 반대 밝기용 색을 구성한다.
- `id`는 1~40자의 영문자·숫자·하이픈·밑줄을 사용하고 영문자나 숫자로 시작한다. 설정에는 이 값을 저장하므로 표시 이름을 바꿔도 `id`를 유지한다. 대소문자를 무시하고 ID의 중복을 검사한다. `Default`, `Light`, `Dark` 및 앱에 포함된 테마의 ID는 예약되어 있다.
- `name`은 메뉴에 표시할 1~50자의 이름이다. 색상 값은 모두 불투명 `#RRGGBB` 형식이며, 파일 크기는 16KB 이하다.
- 본문·보조 글자·강조 버튼 글자와 포커스 색의 주요 조합은 4.5:1 이상의 대비가 필요하다. 파일에 문제가 있으면 화면 테마 메뉴의 **테마 파일 확인 필요**에 마우스를 올려 사유를 확인한다. 시작할 때 저장된 테마 ID를 찾을 수 없으면 같은 밝기의 기본 테마를 표시한다.
- 테마 파일은 색상 데이터로 읽는다. Windows 고대비 모드에서는 시스템 색상이 적용된다.
