# 무게에 따른 균형점 변화 — 곡선 피팅 (물리 동아리 과제)

막대 한쪽에 추를 0g부터 200g까지 20g씩 늘려 가며 균형점 위치를 측정하고,
그 관계를 **제곱근 모델 `y = a√x + b`** 로 피팅해 새로운 무게의 균형점을 예측했습니다.

- 언어/라이브러리: Python, NumPy, SciPy(`curve_fit`), Matplotlib
- Claude AI는 github 정리에만 사용, 코드 작성에는 미사용함.

```
src/
  weight_balance_curve_fitting.py   # 실험 데이터 시각화, 모델 피팅, 300g 예측
results/                            # 산점도, 피팅 그래프
docs/                               # 지레 원리·미분 등 개념 설명 이미지
```

## 이론 배경

| 지레의 원리 | 제곱근 모델 |
|---|---|
| ![](docs/lever_principle.png) | ![](docs/square_root_model.png) |

| 거듭제곱 함수의 미분 | 제곱근 함수의 미분 |
|---|---|
| ![](docs/power_rule_derivative.png) | ![](docs/square_root_derivative.png) |

## 결과

| 실험 데이터 | 피팅 결과 |
|---|---|
| ![](results/weight_vs_balance_point.png) | ![](results/weight_vs_balance_point_fitted.png) |

- 피팅된 모델: **y = 0.79√x + 15.29**
- 300g일 때 예측 균형점: **29.03 cm**

## 돌아보며

- 무게가 늘어날수록 균형점 이동은 비선형적인 관계를 보였습니다.
- 무게와 균형점의 관계를 수학적으로 모델링하고 시각화했습니다.
- 산점도로 비선형 경향을 관찰한 뒤, 제곱근 형태의 모델을 세우고 `curve_fit`으로 파라미터 a, b를 계산했습니다.
- 이를 통해 비선형 관계를 찾고, 새로운 무게에 대한 예측 알고리즘을 만들 수 있었습니다.

## 실행 방법

```bash
pip install -r requirements.txt
python src/weight_balance_curve_fitting.py
```
