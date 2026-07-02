# IMEN427 Final Project  
## Univariate Time Series Forecasting Benchmark

본 프로젝트는 IMEN427 시계열 데이터 모델링 기말 프로젝트로, Weather Dataset의 단변량 시계열인 `WetBulbCelsius`를 대상으로 여러 예측 모델의 성능을 비교한 프로젝트이다.  
동일한 데이터 분할과 예측 horizon 조건에서 통계 모형, 머신러닝 모형, 딥러닝 모형을 각각 구현하고, 예측 성능과 모델 특성을 비교하는 것을 목표로 하였다.

---

## 1. Project Overview

### Objective

본 프로젝트의 목적은 다음과 같다.

- 통계 기반 모델, 머신러닝 모델, 딥러닝 모델을 동일한 시계열 예측 문제에 적용
- 예측 horizon이 길어질수록 모델별 성능이 어떻게 달라지는지 비교
- 단기 예측과 장기 예측에서 각 모델의 장단점 분석
- Informer 구조의 핵심 구성 요소인 ProbSparse Attention, Self-Attention Distilling, Generative Decoder를 코드 수준에서 이해

### Forecasting Task

- Dataset: Weather Dataset
- Target variable: `WetBulbCelsius`
- Forecasting type: Univariate Time Series Forecasting
- Prediction horizons:
  - 24 hours
  - 48 hours
  - 168 hours

---

## 2. Dataset

본 프로젝트에서는 시간 단위 기상 관측 데이터인 Weather Dataset을 사용하였다.  
전체 변수 중 `WetBulbCelsius` 하나만을 예측 대상으로 사용하여 단변량 시계열 예측 문제로 구성하였다.

### Data Split

공식 Informer 설정을 기준으로 다음과 같이 데이터를 분할하였다.

| Split | Period |
|---|---|
| Train | 2010-01-01 00:00 ~ 2012-10-19 15:00 |
| Validation | 2012-10-03 16:00 ~ 2013-03-14 19:00 |
| Test | 2013-02-26 20:00 ~ 2013-12-31 23:00 |

통계 모형과 머신러닝 모형의 경우 최종 평가에서는 `Train + Validation` 구간을 함께 사용하여 학습한 뒤 Test 구간에 적용하였다.

---

## 3. Models

본 프로젝트에서는 총 5개의 모델을 구현하였다.

| Model | Type | Description |
|---|---|---|
| ARIMA / SARIMA | Statistical Model | ADF, ACF/PACF, AIC/BIC, 잔차 진단을 바탕으로 최종 모델 선택 |
| LightGBM | Machine Learning | Lag feature, rolling statistics, calendar feature 기반 GBDT 모델 |
| RNN | Deep Learning | Sliding window 기반 Vanilla RNN 모델 |
| Transformer | Deep Learning | Encoder-Decoder 구조와 positional encoding을 활용한 sequence forecasting 모델 |
| Informer | Deep Learning | ProbSparse Attention과 Self-Attention Distilling을 활용한 long sequence forecasting 모델 |

---

## 4. Repository Structure

```text
.
├── ARIMA.ipynb
├── LightGBM(2).ipynb
├── RNN.ipynb
├── Transformer.ipynb
├── informer_trans_ver.ipynb
├── README.md
└── data/
    └── WTH.csv
