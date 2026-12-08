---
layout: post
title: "[반도체 장비 AI 비전 실무] 10강-1. MVTec AD (Bottle) 특징 추출 및 Z-score 기반 이상탐지 실습"
date: 2026-11-27
categories: [반도체장비AI비전실무]
tags: [반도체, AI비전, MVTecAD, 이상탐지, OpenCV, Zscore]
math: true
---

# MVTec AD (Bottle) 특징 추출 및 Z-score 기반 이상탐지 실습 (2026-11-27)

> **실습 개요**: MVTec AD `bottle` 데이터셋을 대상으로 OpenCV 기반 밝기·영역(윤곽선) 특징을 추출하고, 정상 학습 이미지(209장)의 평균·표준편차로 계산한 Z-score를 이용해 테스트 이미지(83장)의 이상탐지 및 성능을 평가한 실습입니다.

## 목차

- [1. 실습 준비 및 이미지 로드](#1-실습-준비-및-이미지-로드)
- [2. 밝기 및 영역(윤곽선) 특징 추출](#2-밝기-및-영역윤곽선-특징-추출)
- [3. 특징 추출 함수 및 정상 학습 데이터셋 구축](#3-특징-추출-함수-및-정상-학습-데이터셋-구축)
- [4. 정상 데이터 통계량(평균·표준편차) 계산](#4-정상-데이터-통계량평균표준편차-계산)
- [5. 테스트 데이터 로드 및 특징 추출](#5-테스트-데이터-로드-및-특징-추출)
- [6. Z-score 기반 이상 점수(Anomaly Score) 계산](#6-z-score-기반-이상-점수anomaly-score-계산)
- [7. 임계값(Threshold) 기반 이상 판정 및 성능 평가](#7-임계값threshold-기반-이상-판정-및-성능-평가)
- [8. 개별 검사 이미지 이상 원인 분석](#8-개별-검사-이미지-이상-원인-분석)

---

## 1. 실습 준비 및 이미지 로드

```python
#실습 준비

from pathlib import Path

import cv2
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.metrics import confusion_matrix
from sklearn.metrics import classification_report

# 데이터셋이 저장된 경로
DATA_DIR = Path("mvtec_anomaly_detection/bottle")

# 분석에 사용할 이미지의 가로·세로 크기
IMG_SIZE = 256

# 정상 학습 이미지의 파일 경로 목록
train_paths = sorted(
    (DATA_DIR / "train" / "good").glob("*.png")
)

# 정상 학습 이미지의 수 확인
print("Train images:", len(train_paths))
```

**실행 결과**

```text
Train images: 209
```

```python
# 첫 번째 정상 학습 이미지의 파일 경로
print(train_paths[0])
```

**실행 결과**

```text
mvtec_anomaly_detection\bottle\train\good\000.png
```

```python
def load_image(path):

    # path: 불러올 이미지 파일의 경로

    # gray: 흑백 이미지 데이터
    gray = cv2.imread(
        str(path), cv2.IMREAD_GRAYSCALE
    )

    if gray is None:
        raise ValueError(f"Cannot load image:{path}")

    # 흑백 이미지의 크기를 256×256으로 통일
    gray = cv2.resize(
        gray, (IMG_SIZE, IMG_SIZE),
        interpolation=cv2.INTER_AREA
    )

    return gray
```

```python
# train_paths[0]: 첫 번째 정상 학습 이미지의 경로
# gray: 첫 번째 정상 학습 이미지의 픽셀 데이터
gray = load_image(train_paths[0])

# 흑백 이미지 출력
plt.imshow(gray, cmap="gray", vmin=0, vmax=255)
plt.title("Normal Training Image")
plt.axis("off")
plt.show()
```

**실행 결과**

![Normal Training Image]({{ '/images/images_반도체장비AI비전실무/20261127/cell_03_00.png' | relative_url }})

---

## 2. 밝기 및 영역(윤곽선) 특징 추출

***[코드 작성] 밝기 특징 추출***

첫 번째 정상 학습 이미지에서 평균 밝기와 밝기 표준편차를 구하는 코드를 작성한다.

- **구현 절차 및 힌트**
    1. 정상 학습 이미지의 경로는 `train_paths`에 저장되어 있다. 인덱싱을 이용하여 첫 번째 이미지의 파일 경로를 얻는다.
    2. 이미지 파일의 경로를 `load_image()`에 전달하면 흑백 이미지 데이터를 얻을 수 있다. 반환된 이미지를 `gray`에 저장한다.
    3. `gray`는 NumPy 배열이므로 배열의 원소에 대한 평균과 표준편차를 계산할 수 있다.
    4. NumPy에서 제공하는 `np.mean()`과 `np.std()`를 이용하여 이미지의 밝기 특징을 구한다.

```python
# 첫 번째 정상 학습 이미지 불러오기
gray = load_image(train_paths[0])

# 밝기 특징 추출
mean_brightness = np.mean(gray)
std_brightness = np.std(gray)
```

```python
# mean_brightness: gray의 평균 밝기
# std_brightness: gray의 밝기 표준편차
print("Mean brightness:", mean_brightness)
print("Std brightness:", std_brightness)
```

**실행 결과**

```text
Mean brightness: 135.84950256347656
Std brightness: 92.640369258845
```

```python
# 반전 이진화
_, binary = cv2.threshold(gray, 60, 255, cv2.THRESH_BINARY_INV)

# 외곽 윤곽선 검출
contours, _ = cv2.findContours(
    binary,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

# 면적이 5 이상인 영역만 유지
contours = [cnt for cnt in contours if cv2.contourArea(cnt) >= 5]

# 영역 특징 계산
region_count = len(contours)
total_area = sum(cv2.contourArea(cnt) for cnt in contours)
total_perimeter = sum(cv2.arcLength(cnt, True) for cnt in contours)
```

```python
# 영역 검출 결과 확인

# gray: 첫 번째 정상 학습 이미지의 흑백 픽셀 데이터
# 윤곽선을 컬러로 표시하기 위해 RGB 이미지로 변환
result = cv2.cvtColor(gray, cv2.COLOR_GRAY2RGB)

# contours: 작은 영역을 제외한 윤곽선 목록
# 검출된 모든 윤곽선을 빨간색으로 표시
cv2.drawContours(
    result, contours, -1, (255, 0, 0), 2
)

fig, axes = plt.subplots(1, 3, figsize=(10, 4))

# gray: 원본 흑백 이미지
axes[0].imshow(gray, cmap="gray", vmin=0, vmax=255)
axes[0].set_title("Original")

# binary: gray를 이진화한 이미지
axes[1].imshow(binary, cmap="gray")
axes[1].set_title("Binary")

# result: 윤곽선을 표시한 RGB 이미지
axes[2].imshow(result)
axes[2].set_title("Contours")

for ax in axes:
    ax.axis("off")

plt.tight_layout()
plt.show()

# 검출된 영역에서 추출한 특징값
print("Region count:", region_count)
print("Total area:", total_area)
print("Total perimeter:", total_perimeter)
```

**실행 결과**

![Original / Binary / Contours]({{ '/images/images_반도체장비AI비전실무/20261127/cell_08_00.png' | relative_url }})

```text
Region count: 11
Total area: 17632.5
Total perimeter: 2423.755605697632
```

---

## 3. 특징 추출 함수 및 정상 학습 데이터셋 구축

```python
def extract_features(gray):

    # gray: 특징을 추출할 흑백 이미지
    
    

    # 여기에 밝기 특징 추출 코드 작성
    mean_brightness = np.mean(gray)
    std_brightness = np.std(gray)


    # 여기에 영역 검출 및 영역 특징 추출 코드 작성
        # 반전 이진화
    _, binary = cv2.threshold(gray, 60, 255, cv2.THRESH_BINARY_INV)

    # 외곽 윤곽선 검출
    contours, _ = cv2.findContours(
        binary,
        cv2.RETR_EXTERNAL,
        cv2.CHAIN_APPROX_SIMPLE
    )

    # 면적이 5 이상인 영역만 유지
    contours = [cnt for cnt in contours if cv2.contourArea(cnt) >= 5]

    # 영역 특징 계산
    region_count = len(contours)
    total_area = sum(cv2.contourArea(cnt) for cnt in contours)
    total_perimeter = sum(cv2.arcLength(cnt, True) for cnt in contours)

    


    # 추출한 다섯 가지 특징값 반환
    return {
        "mean_brightness": mean_brightness,
        "std_brightness": std_brightness,
        "region_count": region_count,
        "total_area": total_area,
        "total_perimeter": total_perimeter
    }
```

```python
# gray: 첫 번째 정상 학습 이미지
gray = load_image(train_paths[0])

# features: 다섯 가지 특징값이 저장된 딕셔너리
features = extract_features(gray)

print(features)
```

**실행 결과**

```text
{'mean_brightness': np.float64(135.84950256347656), 'std_brightness': np.float64(92.640369258845), 'region_count': 11, 'total_area': 17632.5, 'total_perimeter': 2423.755605697632}
```

```python
def create_feature_dataframe(paths):
    # paths: 특징을 추출할 이미지 파일 경로 목록

    # 이미지별 특징 추출 결과를 저장할 리스트
    rows = []

    # 이미지 경로를 하나씩 반복
    for path in paths:

        # path: 현재 처리 중인 이미지의 파일 경로

        # 이미지 파일을 흑백 이미지로 불러오기
        gray = load_image(path)

        # 흑백 이미지에서 다섯 가지 특징값 추출하기
        # features: 다섯 가지 특징값이 저장된 딕셔너리
        features = extract_features(gray)

        # 이미지 정보 추가
        # 파일명 예: image_001.png
        features["filename"] = path.name

        # 상위 폴더명으로 정상/불량 유형 저장
        # 예: normal, defect
        features["defect_type"] = path.parent.name

        # 완성된 특징 딕셔너리를 리스트에 추가
        rows.append(features)

    # 전체 이미지의 특징 데이터를 표(DataFrame) 형태로 반환
    return pd.DataFrame(rows)
```

```python
# path: 정상 학습 이미지 한 장의 파일 경로
path = train_paths[0]

# 이미지 파일명
print(path.name)

# 이미지가 저장된 폴더의 이름
print(path.parent.name)
```

**실행 결과**

```text
000.png
good
```

```python
train_df = create_feature_dataframe(train_paths)

# train_df: 전체 정상 학습 이미지의 특징 데이터셋
print(train_df.shape)

train_df.head()
```

**실행 결과**

```text
(209, 7)
```

|  | mean_brightness | std_brightness | region_count | total_area | total_perimeter | filename | defect_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 135.849503 | 92.640369 | 11 | 17632.5 | 2423.755606 | 000.png | good |
| **1** | 137.622131 | 92.724565 | 10 | 16547.5 | 2219.329200 | 001.png | good |
| **2** | 135.736664 | 92.299730 | 17 | 16356.5 | 2708.230784 | 002.png | good |
| **3** | 135.390167 | 93.002377 | 14 | 17298.5 | 2668.431793 | 003.png | good |
| **4** | 138.005066 | 92.799026 | 10 | 16496.0 | 2337.655101 | 004.png | good |

```python
# 모델의 학습 및 검사에 사용할 다섯 가지 특징의 이름
FEATURES = [
    "mean_brightness",
    "std_brightness",
    "region_count",
    "total_area",
    "total_perimeter"
]

fig, axes = plt.subplots(2, 3, figsize=(12, 7))

# train_df: 정상 학습 이미지의 특징 데이터셋
# feature: 현재 그래프로 출력할 특징의 열 이름
for ax, feature in zip(axes.flat, FEATURES):

    # 해당 특징의 전체 정상 학습 데이터 분포
    ax.hist(train_df[feature], bins=15)

    ax.set_title(feature)
    ax.set_xlabel("Feature Value")
    ax.set_ylabel("Count")

# 사용하지 않는 그래프 영역 숨기기
axes.flat[-1].axis("off")

plt.tight_layout()
plt.show()
```

**실행 결과**

![Normal Training Feature Histograms]({{ '/images/images_반도체장비AI비전실무/20261127/cell_14_00.png' | relative_url }})

---

## 4. 정상 데이터 통계량(평균·표준편차) 계산

```python
# 정상 학습 데이터의 다섯 가지 특징별 평균 계산
normal_mean = train_df[FEATURES].mean()

# 정상 학습 데이터의 다섯 가지 특징별 표준편차 계산
# ddof=0은 모집단 표준편차를 의미함
normal_std = train_df[FEATURES].std(ddof=0)
```

```python
# normal_mean: 정상 데이터의 특징별 평균
# normal_std: 정상 데이터의 특징별 표준편차

normal_stats = pd.DataFrame({
    "Mean": normal_mean,
    "Std": normal_std
})

normal_stats
```

**실행 결과**

|  | Mean | Std |
| --- | --- | --- |
| **mean_brightness** | 136.367359 | 1.387195 |
| **std_brightness** | 92.826078 | 0.522608 |
| **region_count** | 10.478469 | 1.954204 |
| **total_area** | 17152.794258 | 1038.483307 |
| **total_perimeter** | 2430.077378 | 263.523788 |

---

## 5. 테스트 데이터 로드 및 특징 추출

```python
# test_paths: 정상 및 불량 테스트 이미지의 파일 경로 목록
test_paths = sorted(
    (DATA_DIR / "test").glob("*/*.png")
)

# 테스트 데이터에 포함된 정상·불량 유형
defect_types = [
    "good",
    "broken_large",
    "broken_small",
    "contamination"
]

# 전체 검사 이미지의 수 확인
print("Test images:", len(test_paths))
```

**실행 결과**

```text
Test images: 83
```

```python
fig, axes = plt.subplots(1, 4, figsize=(12, 3))

# defect_type: 현재 출력할 이미지의 정상·불량 유형
for ax, defect_type in zip(axes, defect_types):

    # path: 해당 유형의 첫 번째 이미지 파일 경로
    path = next(
        p for p in test_paths
        if p.parent.name == defect_type
    )

    # gray: 선택한 검사 이미지의 흑백 픽셀 데이터
    gray = load_image(path)

    ax.imshow(gray, cmap="gray", vmin=0, vmax=255)
    ax.set_title(defect_type)
    ax.axis("off")

plt.tight_layout()
plt.show()
```

**실행 결과**

![Test Images by Defect Type]({{ '/images/images_반도체장비AI비전실무/20261127/cell_18_00.png' | relative_url }})

```python
test_df = create_feature_dataframe(test_paths)

# test_df: 전체 검사 이미지의 특징 데이터셋
print(test_df.shape)

test_df.head()
```

**실행 결과**

```text
(83, 7)
```

|  | mean_brightness | std_brightness | region_count | total_area | total_perimeter | filename | defect_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 138.372162 | 92.047826 | 12 | 14807.5 | 2153.981000 | 000.png | broken_large |
| **1** | 134.709763 | 93.203704 | 8 | 18974.5 | 2324.240886 | 001.png | broken_large |
| **2** | 135.786575 | 92.156588 | 16 | 15276.0 | 3098.889724 | 002.png | broken_large |
| **3** | 133.188599 | 94.936447 | 5 | 21959.0 | 2023.322057 | 003.png | broken_large |
| **4** | 138.037674 | 91.853570 | 13 | 15819.5 | 2261.044928 | 004.png | broken_large |

---

## 6. Z-score 기반 이상 점수(Anomaly Score) 계산

```python
# 검사 이미지별 평균 밝기 특징값에서
# 정상 학습 이미지의 평균 밝기 평균을 뺀 뒤,
# 정상 학습 이미지의 평균 밝기 표준편차로 나누어 Z-score 계산
brightness_zscore = (
    test_df["mean_brightness"]
    - normal_mean["mean_brightness"]
) / normal_std["mean_brightness"]

# Z-score의 절댓값을 평균 밝기에 대한 이상 점수로 사용
# 값이 클수록 정상 평균 밝기와 차이가 큰 이미지임
brightness_scores = brightness_zscore.abs()

# 검사 이미지별 평균 밝기 이상 점수 확인
brightness_scores.head()
```

**실행 결과**

```text
0    1.445221
1    1.194926
2    0.418675
3    2.291502
4    1.204095
Name: mean_brightness, dtype: float64
```

```python
# brightness_scores:
# 검사 이미지 83장의 평균 밝기 특징에 대한 이상 점수
print(brightness_scores.head())
```

**실행 결과**

```text
0    1.445221
1    1.194926
2    0.418675
3    2.291502
4    1.204095
Name: mean_brightness, dtype: float64
```

```python
# normal_std: 정상 학습 데이터의 특징별 표준편차
# valid_features: 표준편차가 0보다 큰 특징의 이름 목록
valid_features = normal_std[
    normal_std > 0
].index.tolist()

print("Available features:", valid_features)

if not valid_features:
    raise ValueError("No valid features")
```

**실행 결과**

```text
Available features: ['mean_brightness', 'std_brightness', 'region_count', 'total_area', 'total_perimeter']
```

```python
# 이상 점수를 계산할 수치형 특징 열만 선택
# filename, defect_type 같은 문자열 정보 열은 제외
valid_features = FEATURES

# 검사 이미지의 각 특징값에서 정상 학습 데이터의 평균을 뺌
feature_difference = (
    test_df[valid_features]
    - normal_mean[valid_features]
)

# 정상 표준편차로 나누어 특징별 Z-score 계산
feature_zscore = (
    feature_difference
    / normal_std[valid_features]
)

# Z-score의 절댓값을 이미지별·특징별 이상 점수로 사용
# 값이 클수록 해당 특징이 정상 범위에서 더 멀리 떨어져 있음
feature_scores = feature_zscore.abs()

# 검사 이미지별 다섯 가지 특징 이상 점수 확인
feature_scores.head()
```

**실행 결과**

|  | mean_brightness | std_brightness | region_count | total_area | total_perimeter |
| --- | --- | --- | --- | --- | --- |
| **0** | 1.445221 | 1.489167 | 0.778594 | 2.258384 | 1.047710 |
| **1** | 1.194926 | 0.722581 | 1.268275 | 1.754198 | 0.401620 |
| **2** | 0.418675 | 1.281054 | 2.825463 | 1.807245 | 2.537958 |
| **3** | 2.291502 | 4.038146 | 2.803427 | 4.628101 | 1.543524 |
| **4** | 1.204095 | 1.860872 | 1.290311 | 1.283886 | 0.641431 |

```python
# feature_scores: 검사 이미지의 특징별 이상 점수
print(feature_scores.shape)

feature_scores.head()
```

**실행 결과**

```text
(83, 5)
```

|  | mean_brightness | std_brightness | region_count | total_area | total_perimeter |
| --- | --- | --- | --- | --- | --- |
| **0** | 1.445221 | 1.489167 | 0.778594 | 2.258384 | 1.047710 |
| **1** | 1.194926 | 0.722581 | 1.268275 | 1.754198 | 0.401620 |
| **2** | 0.418675 | 1.281054 | 2.825463 | 1.807245 | 2.537958 |
| **3** | 2.291502 | 4.038146 | 2.803427 | 4.628101 | 1.543524 |
| **4** | 1.204095 | 1.860872 | 1.290311 | 1.283886 | 0.641431 |

```python
# 각 검사 이미지에서 다섯 가지 특징 이상 점수 중 최댓값 계산
# axis=1: 이미지별(행별)로 계산
test_df["anomaly_score"] = feature_scores.max(axis=1)

# 각 검사 이미지에서 가장 큰 이상 점수를 만든 특징 이름 계산
# axis=1: 이미지별(행별)로 계산
test_df["main_feature"] = feature_scores.idxmax(axis=1)

# 최종 이상 점수와 이를 결정한 주요 특징 확인
test_df[["filename", "anomaly_score", "main_feature"]].head()
```

**실행 결과**

|  | filename | anomaly_score | main_feature |
| --- | --- | --- | --- |
| **0** | 000.png | 2.258384 | total_area |
| **1** | 001.png | 1.754198 | total_area |
| **2** | 002.png | 2.825463 | region_count |
| **3** | 003.png | 4.628101 | total_area |
| **4** | 004.png | 1.860872 | std_brightness |

```python
# test_df: 검사 이미지의 특징 및 이상 점수 데이터셋
# anomaly_score: 이미지별 최종 이상 점수
# main_feature: 가장 높은 이상 점수를 가진 특징

test_df[[
    "filename",
    "defect_type",
    "anomaly_score",
    "main_feature"
]].head(10)
```

**실행 결과**

|  | filename | defect_type | anomaly_score | main_feature |
| --- | --- | --- | --- | --- |
| **0** | 000.png | broken_large | 2.258384 | total_area |
| **1** | 001.png | broken_large | 1.754198 | total_area |
| **2** | 002.png | broken_large | 2.825463 | region_count |
| **3** | 003.png | broken_large | 4.628101 | total_area |
| **4** | 004.png | broken_large | 1.860872 | std_brightness |
| **5** | 005.png | broken_large | 2.835187 | total_area |
| **6** | 006.png | broken_large | 2.180649 | total_perimeter |
| **7** | 007.png | broken_large | 2.304087 | total_perimeter |
| **8** | 008.png | broken_large | 1.268275 | region_count |
| **9** | 009.png | broken_large | 1.802028 | region_count |

```python
# test_df: 검사 이미지의 특징 및 이상 점수 데이터셋
# defect_types: 정상·불량 유형의 이름 목록

# values: 정상·불량 유형별로 구분한 최종 이상 점수
values = [
    test_df.loc[
        test_df["defect_type"] == t,
        "anomaly_score"
    ]
    for t in defect_types
]

# 정상·불량 유형별 이상 점수 분포 시각화
plt.figure(figsize=(9, 4))

plt.boxplot(values, tick_labels=defect_types)

plt.xlabel("Defect Type")
plt.ylabel("Anomaly Score")
plt.title("Anomaly Score by Defect Type")

plt.show()
```

**실행 결과**

![Anomaly Score by Defect Type]({{ '/images/images_반도체장비AI비전실무/20261127/cell_27_00.png' | relative_url }})

---

## 7. 임계값(Threshold) 기반 이상 판정 및 성능 평가

```python
# 이상 여부를 판정할 임계값 설정
# 이상 점수가 3.0 이상이면 이상 이미지로 판단
SCORE_THRESHOLD = 3.0

# 최종 이상 점수와 임계값을 비교하여 이상 여부 판정
# True(이상)는 1, False(정상)는 0으로 변환하여 prediction 열에 저장
test_df["prediction"] = (
    test_df["anomaly_score"] >= SCORE_THRESHOLD
).astype(int)

# 이미지별 이상 점수와 최종 판정 결과 확인
test_df[["filename", "anomaly_score", "main_feature", "prediction"]].head()
```

**실행 결과**

|  | filename | anomaly_score | main_feature | prediction |
| --- | --- | --- | --- | --- |
| **0** | 000.png | 2.258384 | total_area | 0 |
| **1** | 001.png | 1.754198 | total_area | 0 |
| **2** | 002.png | 2.825463 | region_count | 0 |
| **3** | 003.png | 4.628101 | total_area | 1 |
| **4** | 004.png | 1.860872 | std_brightness | 0 |

```python
# test_df: 검사 이미지의 특징과 이상탐지 결과
# prediction: 정상(0), 이상(1) 판정 결과

test_df[[
    "filename",
    "defect_type",
    "anomaly_score",
    "main_feature",
    "prediction"
]].head(10)
```

**실행 결과**

|  | filename | defect_type | anomaly_score | main_feature | prediction |
| --- | --- | --- | --- | --- | --- |
| **0** | 000.png | broken_large | 2.258384 | total_area | 0 |
| **1** | 001.png | broken_large | 1.754198 | total_area | 0 |
| **2** | 002.png | broken_large | 2.825463 | region_count | 0 |
| **3** | 003.png | broken_large | 4.628101 | total_area | 1 |
| **4** | 004.png | broken_large | 1.860872 | std_brightness | 0 |
| **5** | 005.png | broken_large | 2.835187 | total_area | 0 |
| **6** | 006.png | broken_large | 2.180649 | total_perimeter | 0 |
| **7** | 007.png | broken_large | 2.304087 | total_perimeter | 0 |
| **8** | 008.png | broken_large | 1.268275 | region_count | 0 |
| **9** | 009.png | broken_large | 1.802028 | region_count | 0 |

```python
# 실제 불량 유형을 정상(0) 또는 이상(1)으로 변환
# defect_type이 "good"이면 정상(0), 그 외 모든 유형은 이상(1)
y_test = (test_df["defect_type"] != "good").astype(int)

# 앞에서 계산한 모델의 정상(0)·이상(1) 판정 결과
y_pred = test_df["prediction"]

# 실제 상태와 모델 예측 결과 일부 확인
print("실제 상태:", y_test.head().tolist())
print("예측 결과:", y_pred.head().tolist())
```

**실행 결과**

```text
실제 상태: [1, 1, 1, 1, 1]
예측 결과: [0, 0, 0, 1, 0]
```

```python
# y_test: 검사 이미지의 실제 정상·이상 여부
# y_pred: 모델이 판정한 정상·이상 여부

# 혼동 행렬 출력
print(confusion_matrix(
    y_test, y_pred,
    labels=[0, 1]
))

# 이상탐지 성능 평가
print(classification_report(
    y_test, y_pred,
    labels=[0, 1],
    target_names=["Normal", "Anomaly"],
    zero_division=0
))
```

**실행 결과**

```text
[[17  3]
 [44 19]]
              precision    recall  f1-score   support

      Normal       0.28      0.85      0.42        20
     Anomaly       0.86      0.30      0.45        63

    accuracy                           0.43        83
   macro avg       0.57      0.58      0.43        83
weighted avg       0.72      0.43      0.44        83
```

```python
# scores: 검사 이미지 전체의 최종 이상 점수
scores = test_df["anomaly_score"]

# 정상·불량 이미지에 공통으로 사용할 히스토그램 구간
bins = np.histogram_bin_edges(scores, bins=15)

plt.figure(figsize=(9, 4))

# y_test == 0: 실제 정상 이미지에 해당하는 위치
# 실제 정상 이미지의 이상 점수 분포
plt.hist(
    scores[y_test == 0],
    bins=bins, alpha=0.6,
    label="Normal"
)

# y_test == 1: 실제 불량 이미지에 해당하는 위치
# 실제 불량 이미지의 이상 점수 분포
plt.hist(
    scores[y_test == 1],
    bins=bins, alpha=0.6,
    label="Anomaly"
)

# SCORE_THRESHOLD: 이상 판정에 사용한 임계값
plt.axvline(
    SCORE_THRESHOLD,
    color="red",
    linestyle="--",
    label="Threshold"
)

plt.xlabel("Anomaly Score")
plt.ylabel("Count")
plt.legend()
plt.show()
```

**실행 결과**

![Anomaly Score Distribution]({{ '/images/images_반도체장비AI비전실무/20261127/cell_32_00.png' | relative_url }})

---

## 8. 개별 검사 이미지 이상 원인 분석

```python
# idx: 분석할 검사 이미지의 인덱스
idx = 0

# test_paths[idx]: 분석할 이미지의 파일 경로
# gray: 해당 검사 이미지의 흑백 픽셀 데이터
gray = load_image(test_paths[idx])

fig, axes = plt.subplots(1, 2, figsize=(10, 4))

# 검사 이미지 출력
axes[0].imshow(
    gray, cmap="gray", vmin=0, vmax=255
)

# 해당 이미지의 실제 정상·불량 유형
defect_type = test_df.iloc[idx]["defect_type"]

axes[0].set_title(defect_type)
axes[0].axis("off")

# feature_scores.iloc[idx]:
# 해당 검사 이미지의 특징별 이상 점수
axes[1].barh(
    valid_features,
    feature_scores.iloc[idx]
)

# SCORE_THRESHOLD: 이상 판정에 사용한 임계값
axes[1].axvline(
    SCORE_THRESHOLD,
    color="red",
    linestyle="--"
)

axes[1].set_xlabel("Anomaly Score")
axes[1].set_title("Feature Scores")

plt.tight_layout()
plt.show()

# 해당 이미지의 최종 이상탐지 결과 출력
print("Score:", test_df.iloc[idx]["anomaly_score"])
print("Feature:", test_df.iloc[idx]["main_feature"])
print("Prediction:", test_df.iloc[idx]["prediction"])
```

**실행 결과**

![Inspection Image and Feature Scores (idx=0)]({{ '/images/images_반도체장비AI비전실무/20261127/cell_33_00.png' | relative_url }})

```text
Score: 2.2583841663468616
Feature: total_area
Prediction: 0
```
