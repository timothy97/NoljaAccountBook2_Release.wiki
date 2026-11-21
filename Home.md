# 놀자장부 2026 v1.6.0 사용자 매뉴얼

헌금과 지출을 기록하고 보고서·영수증을 만드는 순서대로 설명합니다. **처음 사용하는 분은 1장부터**, 이미 장부를 사용하는 분은 원하는 업무로 바로 이동하세요.

**[v1.6.0 설치 파일](https://github.com/timothy97/NoljaAccountBook2_Release/releases/tag/v1.6.0)** · **[기능 소개](https://github.com/timothy97/NoljaAccountBook2_Release)**

![헌금 입력·조회 전체 화면](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/02-income.png)

모든 캡처는 v1.6.0의 실제 WPF 화면입니다. 설명용 장부의 인물·기관·금액·발행 이력은 가상이며, 실제 사용자 자료를 포함하지 않습니다.

## 차례

**사용권:** 등록 인원과 후원 여부에 관계없이 무료입니다. 자발적인 후원은 기능 개선과 유지보수에 사용됩니다. [사용권 전문](https://github.com/timothy97/NoljaAccountBook2_Release/blob/main/LICENSE)을 확인하세요.

| 순서 | 안내 | 이런 때 읽으세요 |
|---|---|---|
| 1 | [설치와 첫 장부](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/01-Getting-Started) | 설치·첫 실행·기본 화면이 궁금할 때 |
| 2 | [장부·백업·복원·자료 교환](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/02-Books-and-Backup) | 장부를 바꾸거나 자료를 보관·옮길 때 |
| 3 | [헌금과 지출](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/03-Income-and-Expense) | 거래를 입력·수정하고 합계를 확인할 때 |
| 4 | [집계와 보고서](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/04-Reports) | 주간·월간·분기 집계나 PDF가 필요할 때 |
| 5 | [기부금 영수증](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/05-Donation-Receipts) | 연간 기부금 확인·가족 합산·발행·재발행 준비 |
| 6 | [명단과 기초정보](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/06-Members-and-Categories) | 성도·헌금 종류·지출 관항목·기관 정보를 정리할 때 |
| 7 | [설정과 문제 해결](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/07-Settings-and-Troubleshooting) | 테마·암호·단축키·실행/저장 문제를 확인할 때 |
| 8 | [일반 수입·지출 반환·자금 현황](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/08-Church-Finance) | 장부별 재정 기능을 켜고 거래·이체를 관리할 때 |
| 9 | [테마 파일 작성](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/09-Theme-Files) | 밝은·어두운 색상을 한 파일로 추가할 때 |

## 추천하는 첫 작업 순서

1. 새 `.nabdb` 장부를 만들거나 기존 운영 장부를 등록합니다.
2. **기초정보 → 기관·장부 정보**에서 기관 정보를 입력하고 적용합니다.
3. 성도 명단, 헌금 종류, 지출 항목을 정리합니다.
4. **헌금 입력·조회 / 지출 입력·조회**에서 거래를 저장합니다.
5. 집계·보고서를 검토하고 필요하면 PDF로 저장합니다.
6. **자료 → 장부 전체 백업 만들기…**로 별도 백업을 보관합니다.

## 먼저 알아둘 파일 구분

- **`.nabdb`**: 평소 여는 운영 장부. 여러 해의 자료를 계속 보관합니다.
- **`.nabbackup`**: 장부 전체 백업. 복원하면 대상 자료를 백업 시점으로 교체합니다.
- **`.nabx`**: 기간 자료 교환 파일. 가져오면 대상 장부에 자료를 추가합니다.

화면 이동만으로 보고서나 영수증이 출력되지는 않습니다. 각 화면에서 조건을 확인하고 생성·저장·발행 명령을 실행하세요.

## v1.6.0의 새 기능

재정 기능은 장부별로 선택합니다. 테마 종류와 밝기 모드를 따로 지정하고, 창 너비에 따라 즐겨찾기 더보기를 사용합니다. [릴리스 변경 사항](https://github.com/timothy97/NoljaAccountBook2_Release/releases/tag/v1.6.0)
