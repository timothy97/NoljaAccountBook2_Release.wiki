# 8. 일반 수입·지출 반환·자금 현황

[매뉴얼 처음](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/Home) · [헌금·지출 사용법](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/03-Income-and-Expense) · [테마 파일](https://github.com/timothy97/NoljaAccountBook2_Release/wiki/09-Theme-Files)

## 현재 장부에서 기능 켜기

운영 장부를 연 뒤 **설정 → 사용할 재정 기능…**을 선택합니다. **일반 수입과 지출 반환**, **자금 현황**을 업무에 맞게 각각 켭니다. 설정은 현재 장부에 적용됩니다.

![장부별 재정 기능 설정](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/19-finance-settings.png)

## 일반 수입 기록과 수정

1. **입력·조회 → 일반 수입**을 엽니다.
2. **새로 입력**에서 날짜, 금액, 내용을 작성합니다. 필요하면 관련 성도와 자금 위치를 선택합니다.
3. **저장**이나 **저장 후 계속**을 누릅니다. 금액 입력에는 천 단위 표시가 붙습니다.
4. 빠른 검색과 조회 기간으로 찾습니다. 목록을 더블클릭하거나 **선택 내역 수정**을 누르면 오른쪽에 편집 영역이 열립니다.

이자·참가비·지원금 등 헌금에 해당하지 않는 입금에 사용합니다. 일반 수입은 기부금 영수증 계산에서 제외됩니다.

![일반 수입 기간 조회와 수정](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/20-general-income-edit.png)

## 지출 반환 기록

지출 목록에서 원래 지출을 선택한 뒤 **돌려받은 금액 기록**을 엽니다. 반환일과 금액, 필요한 메모 및 자금 위치를 지정합니다. 반환일은 원지출일 당일 또는 이후이며, 반환 합계는 원지출액 이내입니다.

![원래 지출의 반환 기록과 내역](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/22-expense-refund.png)

## 현금함·통장 잔액

1. **설정 → 자금 위치 등록…**에서 현금함 또는 통장을 추가합니다. 시작 기준일에는 그날 거래가 시작되기 전의 시작 잔액을 입력합니다.
2. 헌금·지출·일반 수입·지출 반환을 기록할 때 해당 자금 위치를 선택해 저장합니다.
3. **자금 현황**에서 잔액 기준일을 고르고 조회합니다. 위치별 시작 기준일부터 조회일까지의 거래가 잔액에 반영됩니다. 기준일보다 이른 지출은 저장되지만 그 위치의 잔액에서 차감되지 않습니다.

![현금·통장 위치별 잔액과 이체 조회](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/21-fund-overview.png)

## 내부 이체와 미지정 거래

**새 이체**에서 출발 위치와 도착 위치, 거래일, 금액을 지정합니다. 출발 위치에서는 차감되고 도착 위치에서는 증가합니다. 이체 내역은 잔액 기준일과 별도로 조회합니다. 기본 기간은 1개월이며 목록은 50건씩 표시합니다.

**미지정 거래**를 더블클릭하거나 **선택 내역 수정**을 누르면 원거래의 편집 화면이 열립니다. 현금이나 통장을 선택한 뒤 저장합니다. 위치를 모르는 거래는 미지정 상태로 둘 수 있습니다.

![미지정 거래에서 원본 수정 열기](https://raw.githubusercontent.com/timothy97/NoljaAccountBook2_Release/main/assets/v1.6.0/21-unassigned-movements.png)
