<picture>
  <source media="(max-width: 600px)" srcset="assets/factory-line-mobile.svg">
  <img src="assets/factory-line.svg" width="100%" alt="들꽃 핀 언덕에 선 톱니 지붕 벽돌 공장을 손그림처럼 그린 풍경. 간판에 박종우라고 적혀 있다. 처마에서 이어진 줄이 전깃줄 사이를 지나며 부품 81개의 전체 길이를 찍은 관리도가 되고, 관리하한 232.41 mm 아래로 벗어난 1번과 64~66번은 붉은 양귀비로 표시되어 있다.">
</picture>

# 공정 품질관리 직무를 준비하는 박종우입니다

공정이 언제, 어느 쪽으로 벗어났는지 데이터로 찾는 일에 관심이 있습니다.<br>
아래는 로트를 역추적하듯 완성품에서 원자재 순서로, 출하부터 입고까지 거꾸로 적었습니다.

## 출하: 프로젝트

### [엑셀 공정능력 시트](https://github.com/parkjongwoo0831/Google_data_analytics_certificate/tree/main/excel-process-capability)

방사단조 부품 81개의 실측 치수로 I-MR 관리도, 공정능력지수, 런 규칙 판정을 엑셀 수식만으로 만들었습니다.

전체 길이(규격 222 +15/−5 mm)는 **Cp 4.74인데 Ppk는 0.76**입니다. 산포는 좁지만 평균이 상한 쪽으로 치우쳤습니다.

<img src="assets/spec-position.svg" width="560" alt="들판에 놓인 나무판 위에 부품 81개를 점으로 쌓은 그림. 판에는 규격 하한 217, 중앙 227, 상한 237 mm가 적혀 있다. 평균 234.52 mm는 중앙보다 7.5 mm 크고, 점이 모두 상한 쪽에 몰려 있다.">

### [밀링 공구 마모 예측](https://github.com/parkjongwoo0831/smart_manufacturing_bootcamp/tree/main/project_milling_fault_detection)

모터 전류·진동·음향 센서로 공구 마모량(VB)을 예측했습니다. 실험(case) 16개, 가공(run) 167회 데이터입니다.<br>
튜닝한 Random Forest는 무작위 분할 기준 R² 0.900, RMSE 0.0648입니다.

## 검사: 아직 남은 문제

- **공정능력 시트**: 평균이 왜 치우쳤는지는 이 데이터만으로 확정하지 못했습니다.
- **공구 마모 예측**: 같은 실험이 학습과 평가에 섞여 있어, 새 실험에서는 성능이 더 낮을 수 있습니다.

## 가공: 도구

- **프로젝트에 쓴 것**: Excel, Python(pandas, NumPy, Matplotlib, Seaborn, scikit-learn)
- **교육에서 다룬 것**: SQL, Tableau, PLC, MES

## 입고: 교육과 실습

- **[스마트제조 전문인력 육성사업](https://github.com/parkjongwoo0831/smart_manufacturing_bootcamp)** (2026)<br>
  생산 기술 기초 10h, 스마트팩토리 & DX 18h, PLC 설비 제어 12h, 제조 공정 데이터 분석 24h, 생산 자동화/MES 18h
- **[포스코 부트캠프](https://github.com/parkjongwoo0831/posco_bootcamp)**<br>
  다이캐스팅·사출성형·용접·열처리 데이터로 결측치와 이상치 처리, 시계열, 이상탐지, 잔여수명(RUL) 예측 실습
- **[Google Data Analytics 과정](https://github.com/parkjongwoo0831/Google_data_analytics_certificate)**<br>
  스프레드시트, SQL, Tableau, Python 8개 코스. 공정능력 시트가 마지막 캡스톤입니다.

---

<sub>그림 데이터: Tachtatzis 외(2019), <a href="https://doi.org/10.5281/zenodo.3405265">Sensor data set, radial forging at AFRC testbed v2</a>, Zenodo, CC BY 4.0. 전체 길이(Top1) 실측값 81개를 부품 번호 순서로 그렸고, 분포 그림은 0.25 mm 간격으로 묶어 쌓았습니다. 관리한계는 평균 ± 2.660 × 평균 이동범위이며, 측정 간격이 12시간을 넘는 이동범위 4개는 뺐습니다.</sub>
