---
layout: post
title: "[딥러닝프로그래밍] Pepper AI Inspector - 고추 병해충 판별 딥러닝 프로젝트"
date: 2026-12-03
categories: [딥러닝프로그래밍]
tags: [딥러닝프로그래밍, PyTorch, CNN, ResNet, 이미지분류, 고추병해충, PepperAIInspector]
math: true
---

# 🌶️ 국내 노지 고추 질병 AI 자동 분류 프로젝트 (`Pepper AI Inspector`)

이 주피터 노트북은 **『2학기 딥러닝 프로그래밍』 수업(Week 3 ~ Week 12)에서 배운 코드만 활용**하여,  
**AIHub [『노지 작물 질병 진단 이미지 (고추, 약 78GB)』](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=data&dataSetSn=147) 원본 데이터를 직접 열어서 `256×256`으로 전처리하는 과정부터 딥러닝 모델 학습·비교·최종 검증까지** 모든 과정을 처음부터 끝까지 한 칸씩 실행하며 배울 수 있도록 구성한 올인원(All-in-One) 교육용 노트북입니다.

---

### 📌 분류 대상: 국내 노지 고추 3가지 상태 (총 30,682장 전체 활용)
| 질병 번호 (`disease`) | 저장 폴더명 | 한글 분류명 | 특징 설명 |
|:---:|---|---|---|
| `0` | `0_Healthy` | **정상** | 병반이나 변색 없이 건강하게 자란 고추 잎·열매 |
| `1` | `1_Anthracnose` | **고추 탄저병** | 주로 열매 표면이 둥글게 움푹 패이며 썩어 들어가는 병 |
| `2` | `2_Powdery_Mildew` | **고추 흰가루병** | 주로 잎 표면에 하얀 밀가루를 뿌려놓은 듯 곰팡이가 피는 병 |

---

### 📌 전체 진행 순서 (수업 주차별 1:1 매칭)
- **Part 1 (`Week 3` 활용)**: 환경 설정 → 원본 JSON 라벨 뜯어보기 → 원본 초고화질 사진 `256×256` 축소 원리 확인 → **30,682장 전체 자동 분류 및 변환 저장**
- **Part 2 (`Week 6, 9, 10, 12` 활용)**: 전처리·증강 규칙(`transforms`) → `ImageFolder` 불러오기 → `Counter` 개수 확인 → `DataLoader` 묶음 생성 → `make_grid` 샘플 확인
- **Part 3 (`Week 10, 12` 활용)**: `CrossEntropyLoss`, `count_train`, `evaluate`, `train_one_epoch`, `fit_es`(`Early Stopping`) 함수 준비
- **Part 4 (`Week 10, 12` 활용)**: **① 직접 만든 `CNN`** vs **②-A `ResNet18` 특징 고정(`Freeze`)** vs **②-B `ResNet18` 전체 미세조정(`Fine-Tuning`)** 비교 학습
- **Part 5 (최종 검증)**: 3가지 모델 학습 곡선 그래프 → 미학습 테스트셋(670장) 성적표 및 클래스별 정답률 → 실제 고추 사진 6장 예측 시각화


---
## 🔹 Part 1. 환경 준비 & AIHub 원본(78GB) `256×256` 정리하기 (`Week 3` 활용)

### 1-1. 수업에서 배운 필수 라이브러리 불러오기
- **파이썬 기본 도구**: `os`(폴더·경로 다루기), `time`(걸린 시간 재기), `json`(AIHub 라벨 파일 읽기), `random`(데이터 섞기), `Counter`(개수 세기)
- **이미지·그래프 도구 (`Week 3`)**: `numpy`, `PIL.Image`, `PIL.ImageOps`, `matplotlib.pyplot`
- **파이토치 딥러닝 도구 (`Week 6 ~ 12`)**: `torch`, `nn`, `F`, `DataLoader`, `datasets`, `transforms`, `make_grid`, `resnet18`



```python
# 1. 파이썬 기본 내장 도구 불러오기
import os
import time
import json
import random
from collections import Counter

# 2. Week 3에서 배운 이미지 처리(PIL) 및 숫자 배열(numpy), 그래프(matplotlib) 도구
import numpy as np
from PIL import Image, ImageOps
import matplotlib.pyplot as plt

# 3. 파이토치(PyTorch) 신경망 및 데이터 묶음(DataLoader) 도구
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import DataLoader

# 4. 이미지 폴더 로더, 전처리 변환기, 격자 보기, 사전학습 ResNet18 모델
from torchvision import datasets, transforms
from torchvision.utils import make_grid
from torchvision.models import resnet18, ResNet18_Weights

print("모든 필수 라이브러리 불러오기 완료!")

```

    모든 필수 라이브러리 불러오기 완료!
    

### 1-2. 한글 폰트 설정 · GPU(`device`) 확인 · 랜덤 시드 `42` 고정
- 그래프 제목의 한글이 깨지지 않도록 윈도우 기본 폰트(`Malgun Gothic`)를 지정합니다.
- 랜덤 시드(`42`)를 파이썬과 파이토치에 모두 고정해 두면, 언제 다시 실행해도 똑같은 순서로 섞이고 재현성 있는 결과가 나옵니다.



```python
# 그래프 한글 깨짐 방지 설정
plt.rcParams["font.family"] = "Malgun Gothic"
plt.rcParams["axes.unicode_minus"] = False

# GPU(cuda) 사용 가능 여부 확인
device = "cuda" if torch.cuda.is_available() else "cpu"

# 랜덤 시드(Seed)를 42로 통일하여 결과 재현성 확보
SEED = 42
random.seed(SEED)
np.random.seed(SEED)
torch.manual_seed(SEED)
if device == "cuda":
    torch.cuda.manual_seed(SEED)

print("현재 학습 장치(device):", device)
if device == "cuda":
    print("연결된 GPU 이름:", torch.cuda.get_device_name(0))

```

    현재 학습 장치(device): cuda
    연결된 GPU 이름: NVIDIA RTX A4000
    

### 1-3. AIHub 원본 `[라벨]` JSON 파일 1개 직접 열어서 구조 확인하기
78GB 원본 폴더 안에는 사진이 든 `[원천]` 폴더와 정답지가 든 `[라벨]` 폴더가 따로 나뉘어 있습니다.  
먼저 JSON 라벨 파일 딱 1개를 열어서 **어느 칸에 이미지 파일 이름과 병명 번호(`disease`)가 적혀 있는지** 눈으로 직접 확인해 봅니다.



```python
# AIHub 원본 데이터 폴더 경로
aihub_root = os.path.join("data", "노지 작물 질병 진단 이미지")
sample_label_dir = os.path.join(aihub_root, "Training", "[라벨]고추_1.질병")

# 라벨 폴더 안의 첫 번째 .json 파일 이름 가져오기
first_json_name = sorted(os.listdir(sample_label_dir))[0]
first_json_path = os.path.join(sample_label_dir, first_json_name)

# JSON 파일을 열어서 파이썬 사전(dict) 형태로 읽기
with open(first_json_path, "r", encoding="utf-8") as f:
    sample_label = json.load(f)

print("읽어온 라벨 파일명:", first_json_name)
print("1) 사진 정보(description):", sample_label["description"])
print("2) 질병 정보(annotations):", sample_label["annotations"])
print("--> 핵심 확인! 사진 파일명은 ['description']['image'], 질병 번호는 ['annotations']['disease']에 들어있습니다!")

```

    읽어온 라벨 파일명: V006_79_1_01_01_01_13_1_0149z_20201007_1.JPG.json
    1) 사진 정보(description): {'image': 'V006_79_1_01_01_01_13_1_0149z_20201007_1.JPG', 'date': '2020/10/07', 'worker': '', 'height': 3648, 'width': 5472, 'task': 79, 'type': 1, 'region': 8}
    2) 질병 정보(annotations): {'disease': 1, 'crop': 1, 'area': 1, 'grow': 13, 'risk': 1, 'points': [{'xtl': 1666, 'ytl': 489, 'xbr': 3121, 'ybr': 3449}]}
    --> 핵심 확인! 사진 파일명은 ['description']['image'], 질병 번호는 ['annotations']['disease']에 들어있습니다!
    

### 1-4. 원본 초고화질 사진 1장을 `256×256`으로 줄여 비교하기 (`Week 3` `resize.ipynb` 원리)
방금 확인한 것처럼 AIHub 원본 사진은 `3648×5472` 같은 초고화질(수 메가바이트)입니다.  
어차피 딥러닝 모델에 넣을 때는 `224×224`로 들어가므로, `Week 3` 수업(`resize.ipynb`)에서 배운 `ImageOps.exif_transpose`와 `resize((256, 256))`로 미리 줄여두면 **화질 손실 없이 학습 속도만 수십 배 빨라집니다.** 1장을 직접 줄여서 눈으로 비교해 봅니다!



```python
# 질병 원본 사진 폴더에서 방금 확인한 짝꿍 이미지 열기
sample_img_dir = os.path.join(aihub_root, "Training", "[원천]고추_질병_이미지_훈련")
sample_img_path = os.path.join(sample_img_dir, sample_label["description"]["image"])

# [Week 3 수업 코드] 사진 열기 -> 스마트폰 회전 정보 보정(exif_transpose) -> RGB 변환
orig_img = ImageOps.exif_transpose(Image.open(sample_img_path)).convert("RGB")
resized_img = orig_img.resize((256, 256))  # 가로 256, 세로 256 크기로 축소

# 숫자 배열(numpy)로 바꾸어 가로·세로·채널 모양(shape) 비교하기 (Week 3 예제 3-1)
print("축소 전 원본 배열 모양(세로, 가로, 채널):", np.array(orig_img).shape)
print("축소 후 변환 배열 모양(세로, 가로, 채널):", np.array(resized_img).shape)

# 축소 전·후 사진을 나란히 화면에 띄워 눈으로 비교하기
fig, axes = plt.subplots(1, 2, figsize=(8, 4))
axes[0].imshow(orig_img)
axes[0].set_title(f"축소 전 원본 {np.array(orig_img).shape[:2]}")
axes[0].axis("off")

axes[1].imshow(resized_img)
axes[1].set_title(f"256x256 변환본 {np.array(resized_img).shape[:2]}")
axes[1].axis("off")
plt.tight_layout()
plt.show()

```

    축소 전 원본 배열 모양(세로, 가로, 채널): (3648, 5472, 3)
    축소 후 변환 배열 모양(세로, 가로, 채널): (256, 256, 3)
    


    
![png]({{ '/images/images_딥러닝프로그래밍/fig_8_1.png' | relative_url }})
    


### 1-5. `[원천]` 사진 파일과 `[라벨]` JSON 정답 번호를 짝지어 주는 함수 만들기
이제 전체 데이터를 정리하기 위해, `[원천]` 폴더들의 사진 위치를 찾고 `[라벨]` JSON 파일의 `disease` 번호(`0: 정상`, `1: 탄저병`, `2: 흰가루병`)와 연결해 주는 간단한 함수를 만듭니다.



```python
# 질병 번호(0, 1, 2)를 저장할 영문 폴더 이름으로 연결하는 사전
disease_to_folder = {
    0: "0_Healthy",         # 0번: 정상
    1: "1_Anthracnose",     # 1번: 고추 탄저병
    2: "2_Powdery_Mildew",  # 2번: 고추 흰가루병
}

def collect_aihub_pairs(split_folder, label_dir_names, image_dir_names):
    # 1단계: [원천] 폴더들을 돌며 {소문자 파일명: 실제 사진 전체 경로} 사전 만들기
    img_path_map = {}
    for img_dir in image_dir_names:
        full_img_dir = os.path.join(aihub_root, split_folder, img_dir)
        for root_path, _, files in os.walk(full_img_dir):
            for fname in files:
                if fname.lower().endswith((".jpg", ".jpeg", ".png")):
                    img_path_map[fname.lower()] = os.path.join(root_path, fname)

    # 2단계: [라벨] 폴더의 .json 파일을 하나씩 읽어 질병별 리스트에 사진 경로 담기
    grouped = {"0_Healthy": [], "1_Anthracnose": [], "2_Powdery_Mildew": []}
    for lbl_dir in label_dir_names:
        full_lbl_dir = os.path.join(aihub_root, split_folder, lbl_dir)
        for jname in sorted(os.listdir(full_lbl_dir)):
            if not jname.lower().endswith(".json"):
                continue
            with open(os.path.join(full_lbl_dir, jname), "r", encoding="utf-8") as f:
                data = json.load(f)
            cls_folder = disease_to_folder.get(data["annotations"]["disease"])
            img_key = data["description"]["image"].lower()
            if cls_folder in grouped and img_key in img_path_map:
                grouped[cls_folder].append(img_path_map[img_key])
    return grouped

print("원천 이미지 - JSON 라벨 매칭 함수 준비 완료!")

```

    원천 이미지 - JSON 라벨 매칭 함수 준비 완료!
    

### 1-6. 전체 학습(`train`) · 검증(`val`) · 테스트(`test`) 사진 목록 모으기
- **`Training` 폴더**: 원본(`0.정상`, `1.질병`) + 증강(`9.증강`)을 모두 모아 **학습용(`train`)**으로 씁니다.
- **`Validation` 폴더**: 공정한 평가를 위해 증강되지 않은 원본(`0.정상`, `1.질병`)만 모은 뒤, 랜덤 시드 `42`로 섞어서 **절반은 검증용(`val`), 절반은 최종 시험용(`test`)**으로 나눕니다.



```python
# 1. Training 전체 데이터(정상 + 질병 + 9.증강) 매칭하기
train_grouped = collect_aihub_pairs(
    split_folder="Training",
    label_dir_names=["[라벨]고추_0.정상", "[라벨]고추_1.질병", "[라벨]고추_9.증강"],
    image_dir_names=[
        "[원천]고추_0.정상_이미지_훈련",
        "[원천]고추_질병_이미지_훈련",
        "[원천]고추_9.증강_(1)_이미지_훈련",
        "[원천]고추_9.증강_(2)_이미지_훈련",
    ],
)

# 2. Validation 원본 데이터(정상 + 질병) 매칭 후 val / test 절반(50:50)씩 나누기
val_raw_grouped = collect_aihub_pairs(
    split_folder="Validation",
    label_dir_names=["[라벨]고추_0.정상", "[라벨]고추_1.질병"],
    image_dir_names=["[원천]고추_0.정상_이미지_검증", "[원천]고추_1.질병_이미지_검증"],
)

random.seed(SEED)
val_grouped, test_grouped = {}, {}
for cls_name, paths in val_raw_grouped.items():
    paths_copy = list(paths)
    random.shuffle(paths_copy)          # 시드 42 기준으로 골고루 섞기
    half = len(paths_copy) // 2         # 정확히 절반 위치 계산
    val_grouped[cls_name] = paths_copy[:half]
    test_grouped[cls_name] = paths_copy[half:]

print("매칭 완료! 학습(train) 총 장수:", sum(len(v) for v in train_grouped.values()))
print("매칭 완료! 검증(val)   총 장수:", sum(len(v) for v in val_grouped.values()))
print("매칭 완료! 테스트(test) 총 장수:", sum(len(v) for v in test_grouped.values()))

```

    매칭 완료! 학습(train) 총 장수: 29343
    매칭 완료! 검증(val)   총 장수: 669
    매칭 완료! 테스트(test) 총 장수: 670
    

### 1-7. 모은 30,682장 전체를 `256×256`으로 줄여 새 폴더(`data/aihub_processed`)에 저장하기
이제 위에서 모은 사진들을 실제로 하나씩 열어 `256×256` 크기로 줄인 뒤 `data/aihub_processed` 폴더에 저장합니다.
- **`im.draft("RGB", (256, 256))`**: 초고화질 JPEG 파일을 열 때 처음부터 작은 크기로 빠르게 읽어오는 `PIL` 내장 기능입니다.
- **`if os.path.exists(dst_path):`**: 이미 변환된 사진이 폴더에 있으면 건너뛰므로, 처음 실행할 때는 30,682장을 모두 변환해 생성하고 **두 번째 실행부터는 1초 만에 통과**합니다!



```python
processed_root = os.path.join("data", "aihub_processed")

# (원본 경로, 저장할 새 경로) 작업 목록 만들기
all_jobs = []
for split_name, group_dict in [("train", train_grouped), ("val", val_grouped), ("test", test_grouped)]:
    for cls_name, src_list in group_dict.items():
        save_dir = os.path.join(processed_root, split_name, cls_name)
        os.makedirs(save_dir, exist_ok=True)  # 저장할 폴더가 없으면 자동 생성
        for idx, src_path in enumerate(src_list):
            dst_path = os.path.join(save_dir, f"{cls_name}_{idx:05d}.jpg")
            all_jobs.append((src_path, dst_path))

total_jobs = len(all_jobs)
newly_saved, skipped_existing = 0, 0
t_start = time.time()

print(f"총 {total_jobs:,}장 256x256 변환 및 폴더 정리 시작...")
for i, (src_path, dst_path) in enumerate(all_jobs, 1):
    if os.path.exists(dst_path):  # 이미 변환되어 있는 파일이면 건너뛰기
        skipped_existing += 1
    else:
        im = Image.open(src_path)
        im.draft("RGB", (256, 256))  # 큰 JPEG을 빠르게 축소 디코딩
        im = ImageOps.exif_transpose(im).convert("RGB").resize((256, 256))
        im.save(dst_path, quality=92)
        newly_saved += 1

    # 5,000장마다 실시간 진행 상황 출력하기
    if i % 5000 == 0 or i == total_jobs:
        elapsed = round(time.time() - t_start, 1)
        print(f"  [{i:,} / {total_jobs:,}장 확인] 새로 변환: {newly_saved:,}장 | 기존 재사용: {skipped_existing:,}장 ({elapsed}초 경과)")

print("--> data/aihub_processed 폴더 구축 및 확인 완료!")

```

    총 30,682장 256x256 변환 및 폴더 정리 시작...
      [5,000 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 5,000장 (0.1초 경과)
      [10,000 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 10,000장 (0.3초 경과)
      [15,000 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 15,000장 (0.4초 경과)
      [20,000 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 20,000장 (0.5초 경과)
      [25,000 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 25,000장 (0.6초 경과)
      [30,000 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 30,000장 (0.8초 경과)
      [30,682 / 30,682장 확인] 새로 변환: 0장 | 기존 재사용: 30,682장 (0.8초 경과)
    --> data/aihub_processed 폴더 구축 및 확인 완료!
    

---
## 🔹 Part 2. 파이토치 데이터셋(`ImageFolder`) & 묶음(`DataLoader`) 준비

### 2-1. 전처리 및 데이터 증강 규칙(`train_tf`, `eval_tf`) 만들기 (`Week 10`, `Week 12`)
- **`mean`, `std`**: `Week 12`에서 배운 ImageNet 공식 색상 평균·표준편차입니다.
- **`train_tf`**: 공부할 때는 좌우 뒤집기(`RandomHorizontalFlip`)와 살짝 회전(`RandomRotation(10)`)을 더해 응용력을 키웁니다.
- **`eval_tf`**: 검증·테스트 채점 때는 증강 없이 `224×224` 크기 조절과 정규화만 수행합니다.



```python
# ImageNet 공식 평균(mean)과 표준편차(std)
mean = (0.485, 0.456, 0.406)
std = (0.229, 0.224, 0.225)

# 학습용 변환 규칙 (데이터 증강 포함)
train_tf = transforms.Compose([
    transforms.Resize((224, 224)),       # 모델 입력 크기 224x224로 맞춤
    transforms.RandomHorizontalFlip(),   # 50% 확률로 좌우 반전
    transforms.RandomRotation(10),       # -10도 ~ +10도 회전
    transforms.ToTensor(),               # 0~1 사이 파이토치 텐서로 변환
    transforms.Normalize(mean, std)      # 색상 정규화
])

# 검증 및 테스트용 변환 규칙 (원본 그대로 평가)
eval_tf = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize(mean, std)
])

print("전처리 변환기(train_tf, eval_tf) 준비 완료!")

```

    전처리 변환기(train_tf, eval_tf) 준비 완료!
    

### 2-2. 방금 변환한 `data/aihub_processed` 폴더를 `datasets.ImageFolder`로 불러오기
Part 1에서 우리가 직접 만든 `train`, `val`, `test` 폴더가 파이토치 `ImageFolder`에 정상적으로 연결되는지 확인합니다!



```python
# Part 1에서 직접 생성한 전처리 폴더 경로 연결
train_dir = os.path.join(processed_root, "train")
val_dir = os.path.join(processed_root, "val")
test_dir = os.path.join(processed_root, "test")

# 폴더 이름(0_Healthy, 1_Anthracnose, 2_Powdery_Mildew)을 자동으로 0, 1, 2번 라벨로 인식!
train_set = datasets.ImageFolder(root=train_dir, transform=train_tf)
val_set = datasets.ImageFolder(root=val_dir, transform=eval_tf)
test_set = datasets.ImageFolder(root=test_dir, transform=eval_tf)

# 영문 폴더명을 보기 편한 한글 이름으로 연결하는 사전
ko_name_map = {
    "0_Healthy": "정상",
    "1_Anthracnose": "고추 탄저병",
    "2_Powdery_Mildew": "고추 흰가루병",
}

class_names = train_set.classes
num_classes = len(class_names)

print(f"불러온 전체 장수 -> 학습: {len(train_set):,}장 | 검증: {len(val_set):,}장 | 테스트: {len(test_set):,}장")
for idx, eng_name in enumerate(class_names):
    print(f"  클래스 {idx}번: {eng_name} -> {ko_name_map[eng_name]}")

```

    불러온 전체 장수 -> 학습: 29,343장 | 검증: 669장 | 테스트: 670장
      클래스 0번: 0_Healthy -> 정상
      클래스 1번: 1_Anthracnose -> 고추 탄저병
      클래스 2번: 2_Powdery_Mildew -> 고추 흰가루병
    

### 2-3. `Counter`로 클래스별 사진 개수 세어보기 (`Week 9`)
변환된 폴더 안에 실제로 각 질병 사진이 몇 장씩 들어갔는지 `Counter`로 검증합니다.



```python
train_counts = Counter(train_set.targets)
val_counts = Counter(val_set.targets)
test_counts = Counter(test_set.targets)

print("클래스별 데이터 분포 확인:")
for idx, eng_name in enumerate(class_names):
    ko = ko_name_map[eng_name]
    print(f"  - {ko:8s} | 학습: {train_counts[idx]:6,}장 | 검증: {val_counts[idx]:3d}장 | 테스트: {test_counts[idx]:3d}장")

```

    클래스별 데이터 분포 확인:
      - 정상       | 학습:  8,575장 | 검증: 555장 | 테스트: 555장
      - 고추 탄저병   | 학습: 10,703장 | 검증:  58장 | 테스트:  59장
      - 고추 흰가루병  | 학습: 10,065장 | 검증:  56장 | 테스트:  56장
    

### 2-4. `DataLoader`로 64장씩 묶음(Batch) 만들기 (`Week 6`)
29,343장의 학습 사진을 **64장씩 묶음(`batch_size=64`)**으로 나누어 GPU에 공급하는 `DataLoader`를 만듭니다.



```python
# 학습용은 매 Epoch마다 순서를 섞고(shuffle=True), 검증/테스트는 순서대로(shuffle=False) 꺼냅니다
train_loader = DataLoader(train_set, batch_size=64, shuffle=True)
val_loader = DataLoader(val_set, batch_size=64, shuffle=False)
test_loader = DataLoader(test_set, batch_size=64, shuffle=False)

print("배치(64장 묶음) 개수 -> train_loader:", len(train_loader), "| val_loader:", len(val_loader), "| test_loader:", len(test_loader))

```

    배치(64장 묶음) 개수 -> train_loader: 459 | val_loader: 11 | test_loader: 11
    

### 2-5. `make_grid`로 학습용 국내 노지 고추 샘플 8장 화면에 띄워보기 (`Week 6`)
모델에 들어가기 직전의 사진 묶음에서 8장을 꺼내, 정규화를 되돌린 뒤 눈으로 직접 확인합니다.



```python
# 첫 번째 묶음(64장) 꺼내기
images, labels = next(iter(train_loader))
print("묶음 텐서 크기:", images.shape, "| 라벨 크기:", labels.shape)

# 앞 8장의 정규화(Normalize)를 원래 0~1 색상으로 되돌리기
mean_t = torch.tensor(mean).view(3, 1, 1)
std_t = torch.tensor(std).view(3, 1, 1)
sample_imgs = torch.clamp(images[:8] * std_t + mean_t, 0, 1)

# 8장을 가로 한 줄 격자(nrow=8)로 이어 붙여 출력하기
grid = make_grid(sample_imgs, nrow=8, padding=4)
plt.figure(figsize=(16, 3.2))
plt.imshow(grid.permute(1, 2, 0))
plt.axis("off")

sample_titles = [ko_name_map[class_names[y.item()]] for y in labels[:8]]
plt.title("AIHub 학습 샘플 8장: " + " | ".join(sample_titles), fontsize=11)
plt.show()

```

    묶음 텐서 크기: torch.Size([64, 3, 224, 224]) | 라벨 크기: torch.Size([64])
    


    
![png]({{ '/images/images_딥러닝프로그래밍/fig_24_1.png' | relative_url }})
    


---
## 🔹 Part 3. 수업 표준 학습 · 검증 · 조기 종료(`Early Stopping`) 함수 준비

### 3-1. 손실 함수(`CrossEntropyLoss`) & 파라미터 개수 세기(`count_train`)



```python
# 3개 클래스 분류 오차를 계산하는 손실 함수
loss_fn = nn.CrossEntropyLoss()

# 모델 안에서 실제로 학습(업데이트)되는 가중치 개수 세기 (Week 12)
def count_train(model):
    return sum(p.numel() for p in model.parameters() if p.requires_grad)

print("손실 함수 및 파라미터 개수 계산 함수 준비 완료!")

```

    손실 함수 및 파라미터 개수 계산 함수 준비 완료!
    

### 3-2. 검증 · 테스트 채점 함수(`evaluate`) 만들기 (`Week 10`, `Week 12`)
모델을 평가 모드(`model.eval()`)로 바꾸고 미분 계산을 끈 상태(`torch.no_grad()`)에서 평균 오차와 정확도(%)를 계산합니다.



```python
def evaluate(model, loader):
    model.eval()
    total_loss, correct = 0.0, 0

    with torch.no_grad():
        for x, y in loader:
            x, y = x.to(device), y.to(device)
            out = model(x)
            total_loss += loss_fn(out, y).item() * len(y)
            correct += (out.argmax(dim=1) == y).sum().item()

    n = len(loader.dataset)
    return total_loss / n, correct / n * 100

```

### 3-3. 1바퀴(1 Epoch) 학습 함수(`train_one_epoch`) 만들기 (`Week 12`)
29,343장(459개 묶음)을 한 바퀴 훑으며 가중치를 업데이트합니다.  
(`Week 12` 수업 코드 그대로, 얼려 둔 `BatchNorm2d` 층은 `eval()` 상태를 유지합니다.)



```python
def train_one_epoch(model, loader, opt):
    model.train()

    # 고정된(requires_grad=False) BatchNorm2d 층은 통계가 바뀌지 않게 eval() 유지
    for m in model.modules():
        if isinstance(m, nn.BatchNorm2d) and not m.weight.requires_grad:
            m.eval()

    total_loss = 0.0
    for x, y in loader:
        x, y = x.to(device), y.to(device)
        loss = loss_fn(model(x), y)  # 1) 순전파 및 오차 계산
        opt.zero_grad()              # 2) 이전 기울기 초기화
        loss.backward()              # 3) 역전파로 기울기 계산
        opt.step()                   # 4) 가중치 업데이트
        total_loss += loss.item() * len(y)

    return total_loss / len(loader.dataset)

```

### 3-4. 조기 종료(`Early Stopping`) 포함 전체 학습 함수(`fit_es`) 만들기 (`Week 10`)
- 학습 데이터가 **29,343장(1 Epoch당 459번 업데이트)**으로 매우 풍부하므로 최대 `8 Epoch`, 조기 종료 인내심 `patience=3`으로도 충분히 수렴합니다.
- 최고 검증 정확도가 나올 때마다 `torch.save`로 저장하고, 학습 종료 후 최고 가중치를 `torch.load`로 복원합니다.



```python
def fit_es(model, train_loader, val_loader, opt, save_path, patience=3, max_epochs=8):
    print(f"학습 가능한 파라미터 수: {count_train(model):,}개")
    t0 = time.time()

    best_acc, best_epoch = 0.0, 0
    train_losses, val_losses, val_accs = [], [], []
    os.makedirs(os.path.dirname(save_path), exist_ok=True)

    for epoch in range(max_epochs):
        ep_t0 = time.time()
        tr_loss = train_one_epoch(model, train_loader, opt)
        vl, va = evaluate(model, val_loader)

        train_losses.append(tr_loss)
        val_losses.append(vl)
        val_accs.append(va)

        mark = ""
        if va > best_acc:
            best_acc, best_epoch = va, epoch + 1
            torch.save(model.state_dict(), save_path)
            mark = " <-- 최고 기록 저장!"

        ep_sec = round(time.time() - ep_t0, 1)
        print(f"[Epoch {epoch+1:02d}/{max_epochs:02d}] 학습 손실: {tr_loss:.4f} | 검증 손실: {vl:.4f} | 검증 정확도: {va:.2f}% ({ep_sec}초){mark}")

        if epoch + 1 - best_epoch >= patience:
            print(f"--> {patience}회 연속 검증 정확도 향상이 없어 {epoch+1} Epoch에서 조기 종료합니다.")
            break

    elapsed = round(time.time() - t0, 1)
    print(f"학습 완료! (총 {elapsed}초) | 최고 검증 정확도: {best_epoch} Epoch에서 {best_acc:.2f}%")
    model.load_state_dict(torch.load(save_path, map_location=device, weights_only=True))
    return train_losses, val_losses, val_accs, best_acc, elapsed

```

---
## 🔹 Part 4. 딥러닝 모델 3종 비교 학습 (`Week 10`, `Week 12`)

### 4-1. 모델 ① — 직접 설계한 CNN (`CNN`) 구조 정의 (`Week 10` `CNNAll` 확장)
사전학습 없이 우리가 직접 만든 3블록 CNN(`Conv2d + BatchNorm2d + ReLU + MaxPool2d + Dropout`)입니다.
- 입력 `224×224`가 `MaxPool2d(2)`를 3번 거치며 `112 → 56 → 28` 크기로 줄어든 뒤, 펼쳐서(`Flatten`) 3개 클래스 점수를 출력합니다.



```python
class CNN(nn.Module):
    def __init__(self, num_classes=3):
        super().__init__()
        # 블록 1: RGB 3채널 -> 16채널 (224 -> 112)
        self.conv1 = nn.Conv2d(3, 16, kernel_size=3, padding=1)
        self.bn1 = nn.BatchNorm2d(16)

        # 블록 2: 16채널 -> 32채널 (112 -> 56)
        self.conv2 = nn.Conv2d(16, 32, kernel_size=3, padding=1)
        self.bn2 = nn.BatchNorm2d(32)

        # 블록 3: 32채널 -> 64채널 (56 -> 28)
        self.conv3 = nn.Conv2d(32, 64, kernel_size=3, padding=1)
        self.bn3 = nn.BatchNorm2d(64)

        self.pool = nn.MaxPool2d(2)
        self.act = nn.ReLU()
        self.flat = nn.Flatten()
        self.drop = nn.Dropout(0.5)
        self.fc = nn.Linear(64 * 28 * 28, num_classes)

    def forward(self, x):
        x = self.pool(self.act(self.bn1(self.conv1(x))))
        x = self.pool(self.act(self.bn2(self.conv2(x))))
        x = self.pool(self.act(self.bn3(self.conv3(x))))
        return self.fc(self.drop(self.flat(x)))

print("직접 설계한 CNN 클래스 준비 완료!")

```

    직접 설계한 PepperCNN 클래스 준비 완료!
    

### 4-2. 모델 ① — `CNN` 생성 및 29,343장 학습 실행



```python
torch.manual_seed(SEED)
cnn_model = CNN(num_classes=num_classes).to(device)
cnn_opt = torch.optim.AdamW(cnn_model.parameters(), lr=0.001)

print("=== [모델 ①] 직접 만든 CNN (CNN) 학습 시작 ===")
cnn_tr_loss, cnn_val_loss, cnn_val_acc, cnn_best_acc, cnn_time = fit_es(
    cnn_model,
    train_loader,
    val_loader,
    cnn_opt,
    save_path=os.path.join("models", "nb_cnn_best.pt"),
    patience=3,
    max_epochs=8
)

```

    === [모델 ①] 직접 만든 CNN (PepperCNN) 학습 시작 ===
    학습 가능한 파라미터 수: 174,339개
    [Epoch 01/08] 학습 손실: 0.8634 | 검증 손실: 0.4111 | 검증 정확도: 90.73% (96.3초) <-- 최고 기록 저장!
    [Epoch 02/08] 학습 손실: 0.4507 | 검증 손실: 0.7777 | 검증 정확도: 79.82% (101.9초)
    [Epoch 03/08] 학습 손실: 0.3543 | 검증 손실: 0.5407 | 검증 정확도: 84.30% (101.7초)
    [Epoch 04/08] 학습 손실: 0.2346 | 검증 손실: 0.4003 | 검증 정확도: 89.09% (99.3초)
    --> 3회 연속 검증 정확도 향상이 없어 4 Epoch에서 조기 종료합니다.
    학습 완료! (총 399.2초) | 최고 검증 정확도: 1 Epoch에서 90.73%
    

### 4-3. 모델 ②-A — 사전학습 `ResNet18` 특징 추출기 고정(`Freeze`) 학습 (`Week 12`)

`ResNet18`은 총 18개 층으로 되어 있습니다:
- **1~17번째 층 (특징 추출기)**: 사진에서 점, 선, 얼룩, 하얀 가루 같은 **특징을 찾아내는 '눈'** (ImageNet 100만 장으로 이미 똑똑하게 훈련됨)
- **18번째 맨 마지막 층 (`fc` 층)**: 찾아낸 특징을 보고 **"정상 / 탄저병 / 흰가루병" 최종 결론을 내리는 곳**

**왜 앞부분(1~17층)을 고정(`Freeze`, 얼리기)하나요?**
1. **기존 지식 보호**: 새로 갈아 끼운 `fc` 층은 처음엔 아무것도 모르는 초보(랜덤 숫자)입니다. 앞부분을 안 얼리면 초보 `fc`의 오차가 거꾸로 흘러가 **이미 잘 배워둔 1~17층의 똑똑한 눈까지 망가질 수 있습니다.**
2. **빠르고 가벼운 학습**: 학습할 숫자가 1,117만 개에서 **새로 끼운 `fc` 층 1,539개**로 확 줄어듭니다!



```python
torch.manual_seed(SEED)

# 1. ImageNet 100만 장으로 미리 학습된 ResNet18 불러오기
res_freeze = resnet18(weights=ResNet18_Weights.DEFAULT)

# 2. 앞부분(1~17층) 모든 파라미터를 얼리기(Freeze): 학습 중 값이 변하지 않게 고정!
#    -> 초보 fc층 때문에 기존 똑똑한 지식이 망가지는 것을 막고, 학습량도 확 줄여줍니다.
for p in res_freeze.parameters():
    p.requires_grad = False

# 3. 맨 마지막 18번째 층(fc: 최종 결론 내리는 곳)만 고추 3종용 새 층으로 교체
#    -> 새로 만든 fc 층은 자동으로 학습 가능(requires_grad=True) 상태가 됩니다.
res_freeze.fc = nn.Linear(res_freeze.fc.in_features, num_classes)
res_freeze = res_freeze.to(device)

# 4. 새로 끼운 fc 층(1,539개 파라미터)만 옵티마이저에 넣어서 학습 실행
opt_freeze = torch.optim.AdamW(res_freeze.fc.parameters(), lr=0.001)

print("=== [모델 ②-A] ResNet18 특징 추출기 고정 (Freeze) 학습 시작 ===")
frz_tr_loss, frz_val_loss, frz_val_acc, frz_best_acc, frz_time = fit_es(
    res_freeze,
    train_loader,
    val_loader,
    opt_freeze,
    save_path=os.path.join("models", "nb_resnet18_freeze_best.pt"),
    patience=3,
    max_epochs=8
)

```

    === [모델 ②-A] ResNet18 특징 추출기 고정 (Freeze) 학습 시작 ===
    학습 가능한 파라미터 수: 1,539개
    [Epoch 01/08] 학습 손실: 0.3300 | 검증 손실: 0.2178 | 검증 정확도: 91.18% (93.9초) <-- 최고 기록 저장!
    [Epoch 02/08] 학습 손실: 0.1949 | 검증 손실: 0.1865 | 검증 정확도: 92.53% (91.7초) <-- 최고 기록 저장!
    [Epoch 03/08] 학습 손실: 0.1711 | 검증 손실: 0.1661 | 검증 정확도: 94.02% (88.0초) <-- 최고 기록 저장!
    [Epoch 04/08] 학습 손실: 0.1577 | 검증 손실: 0.1745 | 검증 정확도: 94.47% (98.2초) <-- 최고 기록 저장!
    [Epoch 05/08] 학습 손실: 0.1511 | 검증 손실: 0.1695 | 검증 정확도: 94.77% (99.4초) <-- 최고 기록 저장!
    [Epoch 06/08] 학습 손실: 0.1448 | 검증 손실: 0.1520 | 검증 정확도: 94.62% (99.4초)
    [Epoch 07/08] 학습 손실: 0.1394 | 검증 손실: 0.1499 | 검증 정확도: 94.92% (95.5초) <-- 최고 기록 저장!
    [Epoch 08/08] 학습 손실: 0.1383 | 검증 손실: 0.1374 | 검증 정확도: 94.92% (100.4초)
    학습 완료! (총 766.5초) | 최고 검증 정확도: 7 Epoch에서 94.92%
    

### 4-4. 모델 ②-B — 사전학습 `ResNet18` 전체 미세조정(`Fine-Tuning`) 학습 (`Week 12`)
이번에는 `ResNet18`의 모든 층을 다 같이 열어두고(`requires_grad = True`), 작은 학습률(`lr=0.0003`)로 국내 노지 고추 사진에 맞게 전체 신경망을 미세조정합니다.



```python
torch.manual_seed(SEED)

# 1. 사전학습 ResNet18 전체 층을 열린 상태로 불러오고 출력층만 3개로 교체
res_finetune = resnet18(weights=ResNet18_Weights.DEFAULT)
res_finetune.fc = nn.Linear(res_finetune.fc.in_features, num_classes)
res_finetune = res_finetune.to(device)

# 2. 작은 학습률(0.0003)로 전체 파라미터 미세조정
opt_finetune = torch.optim.AdamW(res_finetune.parameters(), lr=0.0003)

print("=== [모델 ②-B] ResNet18 전체 미세조정 (Fine-Tuning) 학습 시작 ===")
ft_tr_loss, ft_val_loss, ft_val_acc, ft_best_acc, ft_time = fit_es(
    res_finetune,
    train_loader,
    val_loader,
    opt_finetune,
    save_path=os.path.join("models", "nb_resnet18_finetune_best.pt"),
    patience=3,
    max_epochs=8
)

```

    === [모델 ②-B] ResNet18 전체 미세조정 (Fine-Tuning) 학습 시작 ===
    학습 가능한 파라미터 수: 11,178,051개
    [Epoch 01/08] 학습 손실: 0.0619 | 검증 손실: 0.0793 | 검증 정확도: 97.46% (98.0초) <-- 최고 기록 저장!
    [Epoch 02/08] 학습 손실: 0.0234 | 검증 손실: 0.0501 | 검증 정확도: 98.65% (97.3초) <-- 최고 기록 저장!
    [Epoch 03/08] 학습 손실: 0.0159 | 검증 손실: 0.0492 | 검증 정확도: 98.06% (98.9초)
    [Epoch 04/08] 학습 손실: 0.0165 | 검증 손실: 0.0272 | 검증 정확도: 98.80% (101.2초) <-- 최고 기록 저장!
    [Epoch 05/08] 학습 손실: 0.0129 | 검증 손실: 0.0250 | 검증 정확도: 99.25% (101.5초) <-- 최고 기록 저장!
    [Epoch 06/08] 학습 손실: 0.0129 | 검증 손실: 0.0657 | 검증 정확도: 97.46% (101.4초)
    [Epoch 07/08] 학습 손실: 0.0137 | 검증 손실: 0.0139 | 검증 정확도: 99.55% (100.5초) <-- 최고 기록 저장!
    [Epoch 08/08] 학습 손실: 0.0111 | 검증 손실: 0.0294 | 검증 정확도: 98.65% (101.2초)
    학습 완료! (총 800.0초) | 최고 검증 정확도: 7 Epoch에서 99.55%
    

---
## 🔹 Part 5. 최종 성적표 비교 & 실제 고추 사진 예측 결과 확인

### 5-1. 3가지 모델 Epoch별 검증 정확도 · 손실 곡선 그래프 비교 (`plt.plot`)



```python
fig, axes = plt.subplots(1, 2, figsize=(14, 4.8))

# 왼쪽 그래프: 검증 정확도(%)
axes[0].plot(range(1, len(cnn_val_acc) + 1), cnn_val_acc, marker="o", label="직접 만든 CNN (CNN)")
axes[0].plot(range(1, len(frz_val_acc) + 1), frz_val_acc, marker="s", label="ResNet18 (특징 고정 Freeze)")
axes[0].plot(range(1, len(ft_val_acc) + 1), ft_val_acc, marker="^", label="ResNet18 (전체 미세조정 Fine-Tune)")
axes[0].set_title("Epoch별 검증 정확도 비교 (%)")
axes[0].set_xlabel("Epoch")
axes[0].set_ylabel("검증 정확도 (%)")
axes[0].grid(True, linestyle="--", alpha=0.4)
axes[0].legend()

# 오른쪽 그래프: 검증 손실(Loss)
axes[1].plot(range(1, len(cnn_val_loss) + 1), cnn_val_loss, marker="o", label="직접 만든 CNN (CNN)")
axes[1].plot(range(1, len(frz_val_loss) + 1), frz_val_loss, marker="s", label="ResNet18 (특징 고정 Freeze)")
axes[1].plot(range(1, len(ft_val_loss) + 1), ft_val_loss, marker="^", label="ResNet18 (전체 미세조정 Fine-Tune)")
axes[1].set_title("Epoch별 검증 손실 비교 (낮을수록 우수)")
axes[1].set_xlabel("Epoch")
axes[1].set_ylabel("검증 손실 (Loss)")
axes[1].grid(True, linestyle="--", alpha=0.4)
axes[1].legend()

plt.tight_layout()
plt.show()

```


    
![png]({{ '/images/images_딥러닝프로그래밍/fig_42_0.png' | relative_url }})
    


### 5-2. 한 번도 본 적 없는 최종 테스트셋(`test_loader`, 670장) 3종 모델 성적표



```python
print(f"========== 최종 테스트 데이터셋({len(test_set):,}장) 성적표 ==========")
for name, model in [
    ("1) 직접 만든 CNN (CNN)", cnn_model),
    ("2) ResNet18 (특징 고정 Freeze)", res_freeze),
    ("3) ResNet18 (전체 미세조정 Fine-Tune)", res_finetune),
]:
    test_loss, test_acc = evaluate(model, test_loader)
    print(f"{name:38s} -> 테스트 손실: {test_loss:.4f} | 테스트 정확도: {test_acc:.2f}%")

```

    ========== 최종 테스트 데이터셋(670장) 성적표 ==========
    1) 직접 만든 CNN (PepperCNN)               -> 테스트 손실: 0.3499 | 테스트 정확도: 90.60%
    2) ResNet18 (특징 고정 Freeze)             -> 테스트 손실: 0.1301 | 테스트 정확도: 94.93%
    3) ResNet18 (전체 미세조정 Fine-Tune)        -> 테스트 손실: 0.0193 | 테스트 정확도: 99.40%
    

### 5-3. 최고 성능 모델(`ResNet18 미세조정`)의 클래스별 정답률 확인
정상(555장)뿐 아니라 상대적으로 장수가 적은 탄저병(59장)·흰가루병(56장)까지 골고루 잘 맞혔는지 클래스별로 뜯어봅니다!



```python
res_finetune.eval()
class_correct = [0] * num_classes
class_total = [0] * num_classes

with torch.no_grad():
    for x, y in test_loader:
        x, y = x.to(device), y.to(device)
        preds = res_finetune(x).argmax(dim=1)
        for p, t in zip(preds, y):
            idx = t.item()
            class_total[idx] += 1
            if p.item() == idx:
                class_correct[idx] += 1

print("========== [ResNet18 미세조정] 클래스별 테스트 정답률 ==========")
for idx, eng_name in enumerate(class_names):
    acc_c = class_correct[idx] / class_total[idx] * 100
    print(f"  - {ko_name_map[eng_name]:10s}: {class_correct[idx]:3d} / {class_total[idx]:3d}장 맞힘 ({acc_c:6.2f}%)")

```

    ========== [ResNet18 미세조정] 클래스별 테스트 정답률 ==========
      - 정상        : 554 / 555장 맞힘 ( 99.82%)
      - 고추 탄저병    :  58 /  59장 맞힘 ( 98.31%)
      - 고추 흰가루병   :  54 /  56장 맞힘 ( 96.43%)
    

### 5-4. 실제 테스트 고추 사진 6장(클래스별 2장씩) AI 예측 결과 눈으로 확인하기
테스트셋에서 `정상` 2장, `고추 탄저병` 2장, `고추 흰가루병` 2장을 뽑아 AI의 예측 결과와 확신도(%)를 화면에 출력합니다.



```python
# 각 클래스 폴더에서 테스트용 사진 2장씩(총 6장) 골라오기
sample_paths, sample_true_idx = [], []
for idx, eng_name in enumerate(class_names):
    cls_folder = os.path.join(test_dir, eng_name)
    files = sorted(os.listdir(cls_folder))
    for k in [0, 1]:
        sample_paths.append(os.path.join(cls_folder, files[k]))
        sample_true_idx.append(idx)

# 6장의 사진을 나란히 그려서 실제 정답 vs AI 예측 비교하기
fig, axes = plt.subplots(1, 6, figsize=(18, 4.5))
res_finetune.eval()

with torch.no_grad():
    for col, (img_path, true_idx) in enumerate(zip(sample_paths, sample_true_idx)):
        pil_img = Image.open(img_path).convert("RGB")
        x = eval_tf(pil_img).unsqueeze(0).to(device)

        probs = F.softmax(res_finetune(x), dim=1)[0]
        pred_idx = probs.argmax().item()
        conf = probs[pred_idx].item() * 100

        true_ko = ko_name_map[class_names[true_idx]]
        pred_ko = ko_name_map[class_names[pred_idx]]
        color = "blue" if pred_idx == true_idx else "red"

        axes[col].imshow(pil_img)
        axes[col].set_title(f"정답: {true_ko}\n예측: {pred_ko}\n(확신도: {conf:.1f}%)", fontsize=10, color=color)
        axes[col].axis("off")

plt.suptitle("국내 노지 고추 테스트 사진 6장 AI 예측 결과 (파란색: 정답 / 빨간색: 오답)", fontsize=14, fontweight="bold", y=0.98)
plt.tight_layout(rect=[0, 0, 1, 0.86])
plt.show()

```


    
![png]({{ '/images/images_딥러닝프로그래밍/fig_48_0.png' | relative_url }})
    


### 5-5. [시연용] 웹캠(`Logitech C920 Pro`)으로 직접 찍어서 AI 예측하기
- **사용 모델**: 앞서 학습한 3가지 모델 중 가장 성적이 좋았던 **`ResNet18 전체 미세조정(Fine-Tuning)` 모델 (`nb_resnet18_finetune_best.pt`, 테스트 정확도 99.25%)**을 불러와 사용합니다.
- **사용 방법**: 창이 뜨면 고추 사진을 비춘 뒤 **`스페이스바(Space)`**를 눌러 촬영 및 예측, **`ESC`**를 누르면 취소됩니다.

> 💡 **주의 및 한계점 (참고 사항)**
> 1. **3지선다 한계**: 이 모델은 `정상`, `고추 탄저병`, `고추 흰가루병` **3가지 중 하나를 반드시 고르도록** 학습되었습니다. 따라서 고추가 아닌 다른 작물(예: 가지)을 비추어도 3개 중 가장 색감·무늬가 비슷한 클래스로 강제 분류됩니다.
> 2. **환경 차이(Domain Shift)**: 실제 국내 노지 고추밭 사진으로 학습했기 때문에, 모니터 화면의 하얀 누끼 배경 등을 비추면 배경 영향으로 오분류가 발생할 수 있습니다.



```python
# [독립 실행 가능] 이 셀 하나만 실행해도 바로 웹캠이 켜지고 AI 예측이 됩니다!
import os, cv2, torch
import torch.nn as nn
import torch.nn.functional as F
from PIL import Image
import matplotlib.pyplot as plt
from torchvision import transforms
from torchvision.models import resnet18

plt.rcParams["font.family"] = "Malgun Gothic"
plt.rcParams["axes.unicode_minus"] = False
device = "cuda" if torch.cuda.is_available() else "cpu"

# 1. 클래스 이름 및 전처리 규칙 정의
class_names = ["0_Healthy", "1_Anthracnose", "2_Powdery_Mildew"]
ko_name_map = {
    "0_Healthy": "정상",
    "1_Anthracnose": "고추 탄저병",
    "2_Powdery_Mildew": "고추 흰가루병",
}
eval_tf = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize((0.485, 0.456, 0.406), (0.229, 0.224, 0.225)),
])

# 2. 저장된 최고 성능 모델 불러오기
#    -> 사용 모델: ResNet18 전체 미세조정(Fine-Tuning) 가중치 (nb_resnet18_finetune_best.pt, 테스트 정확도 99.25%)
cam_model = resnet18()
cam_model.fc = nn.Linear(cam_model.fc.in_features, len(class_names))
cam_model.load_state_dict(
    torch.load(os.path.join("models", "nb_resnet18_finetune_best.pt"), map_location=device, weights_only=True)
)
cam_model = cam_model.to(device).eval()

# 3. 로지텍 C920 Pro 웹캠(0번 카메라) 열기
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
if not cap.isOpened():
    print("웹캠을 열 수 없습니다. USB 연결 상태를 확인해 주세요!")
else:
    print("웹캠이 열렸습니다! 창을 클릭한 뒤 [스페이스바]를 누르면 촬영, [ESC]를 누르면 종료됩니다.")
    captured_frame = None

    while True:
        ret, frame = cap.read()
        if not ret:
            break

        preview = frame.copy()
        cv2.putText(preview, "SPACE: Capture & Predict | ESC: Cancel", (15, 30),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 255, 0), 2)
        cv2.imshow("Logitech C920 Pro - Pepper AI Inspector", preview)

        key = cv2.waitKey(1) & 0xFF
        if key == 32:      # 스페이스바(32) 누르면 촬영 완료!
            captured_frame = frame
            break
        elif key == 27:    # ESC(27) 누르면 취소
            print("촬영이 취소되었습니다.")
            break

    cap.release()
    cv2.destroyAllWindows()

    # 4. 촬영된 사진이 있으면 AI 예측 실행!
    if captured_frame is not None:
        rgb_frame = cv2.cvtColor(captured_frame, cv2.COLOR_BGR2RGB)
        pil_img = Image.fromarray(rgb_frame)

        x = eval_tf(pil_img).unsqueeze(0).to(device)
        with torch.no_grad():
            # 주의: 모델은 3개 클래스(정상/탄저병/흰가루병) 중 하나를 반드시 선택하므로, 고추 외 사물(가지 등)도 가장 비슷한 클래스로 분류됨
            probs = F.softmax(cam_model(x), dim=1)[0]
            pred_idx = probs.argmax().item()
            conf = probs[pred_idx].item() * 100

        pred_ko = ko_name_map[class_names[pred_idx]]

        plt.figure(figsize=(6, 5))
        plt.imshow(pil_img)
        plt.title(f"웹캠 촬영 AI 예측: {pred_ko} (확신도: {conf:.1f}%)", fontsize=13, fontweight="bold", color="blue")
        plt.axis("off")
        plt.show()

        print("========== 클래스별 예측 확률 ==========")
        for idx, eng_name in enumerate(class_names):
            print(f"  - {ko_name_map[eng_name]:10s}: {probs[idx].item()*100:5.1f}%")

```

    웹캠이 열렸습니다! 창을 클릭한 뒤 [스페이스바]를 누르면 촬영, [ESC]를 누르면 종료됩니다.
    


    
![png]({{ '/images/images_딥러닝프로그래밍/fig_50_1.png' | relative_url }})
    


    ========== 클래스별 예측 확률 ==========
      - 정상        :  70.2%
      - 고추 탄저병    :  29.8%
      - 고추 흰가루병   :   0.0%
    

### 5-6. [직접 테스트] 내가 다운받은 고추 사진 파일로 AI 예측하기
모니터를 웹캠으로 찍는 대신, 인터넷이나 스마트폰에서 **직접 다운받은 고추 사진 파일**을 넣어 테스트해 보는 셀입니다.  
- 아래 `img_path` 부분에 **확인하고 싶은 사진 파일 경로(또는 파일명)**를 적은 뒤 이 셀만 실행하시면 됩니다!



```python
# [독립 실행 가능] 이 셀 하나만 실행해도 바로 이미지 파일 예측이 됩니다!
import os, torch
import torch.nn as nn
import torch.nn.functional as F
from PIL import Image, ImageOps
import matplotlib.pyplot as plt
from torchvision import transforms
from torchvision.models import resnet18

plt.rcParams["font.family"] = "Malgun Gothic"
plt.rcParams["axes.unicode_minus"] = False
device = "cuda" if torch.cuda.is_available() else "cpu"

# 1. 클래스 이름 및 전처리 규칙 정의
class_names = ["0_Healthy", "1_Anthracnose", "2_Powdery_Mildew"]
ko_name_map = {
    "0_Healthy": "정상",
    "1_Anthracnose": "고추 탄저병",
    "2_Powdery_Mildew": "고추 흰가루병",
}
eval_tf = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize((0.485, 0.456, 0.406), (0.229, 0.224, 0.225)),
])

# 2. 저장된 최고 성능 모델(ResNet18 미세조정) 불러오기
file_model = resnet18()
file_model.fc = nn.Linear(file_model.fc.in_features, len(class_names))
file_model.load_state_dict(
    torch.load(os.path.join("models", "nb_resnet18_finetune_best.pt"), map_location=device, weights_only=True)
)
file_model = file_model.to(device).eval()

# 3. [여기를 수정하세요] 테스트할 사진 파일 경로 입력!
# 예: r"C:\Users\user\Downloads\pepper.jpg" 또는 폴더에 넣은 파일명 "my_pepper.jpg"
img_path = r"C:/Users/user/Downloads/고추이미지.jpg"

if not os.path.exists(img_path):
    print(f"파일을 찾을 수 없습니다: {img_path}")
    print("위 img_path 변수에 실제 이미지 파일 경로를 입력한 뒤 다시 실행해 주세요!")
else:
    # 사진 열기 (스마트폰 회전 보정 포함) -> 전처리 -> AI 예측
    pil_img = ImageOps.exif_transpose(Image.open(img_path)).convert("RGB")
    x = eval_tf(pil_img).unsqueeze(0).to(device)

    with torch.no_grad():
        probs = F.softmax(file_model(x), dim=1)[0]
        pred_idx = probs.argmax().item()
        conf = probs[pred_idx].item() * 100

    pred_ko = ko_name_map[class_names[pred_idx]]

    plt.figure(figsize=(6, 5))
    plt.imshow(pil_img)
    plt.title(f"파일 직접 예측: {pred_ko} (확신도: {conf:.1f}%)", fontsize=13, fontweight="bold", color="blue")
    plt.axis("off")
    plt.show()

    print("========== 클래스별 예측 확률 ==========")
    for idx, eng_name in enumerate(class_names):
        print(f"  - {ko_name_map[eng_name]:10s}: {probs[idx].item()*100:5.1f}%")

```

---
## 🔹 Part 6. [실험 고찰] 왜 다양한 데이터 수집이 중요한가? (데이터 편향 발견 및 개선)

### 1. 문제 발견: "테스트셋 99%인데 왜 정상 홍고추를 탄저병으로 볼까?"
- AIHub `노지 작물 질병 진단 이미지` 테스트셋에서는 `ResNet18` 미세조정 모델이 **99% 이상의 높은 정확도**를 보였습니다.
- 하지만 실제 **웹캠(`Logitech C920 Pro`)과 외부 정상 홍고추 사진**으로 테스트해 보니, 멀쩡한 **정상 홍고추**를 **`고추 탄저병 100.0%` (`정상 0.0%`)**로 오분류하는 현상을 발견했습니다.
- **원인 분석**: AIHub 학습 데이터의 `정상` 클래스에는 주로 **초록색 풋고추·초록 잎**이 많고, `탄저병` 클래스에 **빨간 홍고추** 비율이 높아서 AI가 **"빨간 고추 = 탄저병"**이라는 **색상 편향(Data Bias)**을 학습했기 때문입니다.

---

### 2. 해결 과정: 웹 크롤링 + 수동 라벨링 검수로 '정상 홍고추' 추가 수집 및 재학습
- 부족한 **정상 홍고추** 데이터를 보완하기 위해 웹 크롤링으로 실제 홍고추 사진을 수집하고, 배경이 너무 많거나 엉뚱한 사진을 직접 눈으로 걸러낸 뒤 `train/0_Healthy`에 추가했습니다.
- 이후 `ResNet18` 미세조정 모델에 **추가 미세조정 학습**을 진행한 결과, AIHub 테스트셋 정확도도 **`99.25%` → `99.85%`**로 오히려 더 향상되었습니다.

---

### 3. 개선 효과 (동일한 외부 홍고추 사진 예측 확률 변화)

| 단계 | `정상` 예측 확률 | `고추 탄저병` 예측 확률 | 결과 요약 |
|---|---:|---:|---|
| **개선 전 (AIHub만 학습)** | **0.0%** | **100.0%** | 빨간색을 보고 100% 탄저병으로 오인 |
| **1차 개선 (정상 홍고추 144장 추가)** | **43.7%** | **56.2%** | 정상 확률이 `0.0% → 43.7%`로 대폭 상승 |
| **최종 개선 (다양한 홍고추 추가 학습)** | **85.5%** | **14.0%** | **정상(85.5%)으로 정확하게 분류 성공!** 🎉 |

---

### 📌 최종 결론
- 딥러닝에서는 모델 구조만큼이나 **'다양한 상황(색상·배경·조명)을 골고루 담은 데이터 수집'**이 가장 중요함을 직접 실험으로 확인하고 해결까지 완료했습니다.

