---
layout: post
title: "[반도체 장비 AI 비전 실무] 10강-2. Anomalib PatchCore 기반 MVTec AD (Bottle) 이상탐지 실습"
date: 2026-11-27
categories: [반도체장비AI비전실무]
tags: [반도체, AI비전, MVTecAD, 이상탐지, Anomalib, PatchCore]
math: true
---

# Anomalib PatchCore 기반 MVTec AD (Bottle) 이상탐지 실습 (2026-11-27)

> **실습 개요**: `anomalib` 2.7.1의 `Patchcore` 모델을 사용하여 MVTec AD `bottle` 데이터셋에 대해 정상 데이터 Coreset Memory Bank를 학습하고, 테스트셋의 Image/Pixel 단위 AUROC·F1 성능 평가 및 히트맵 결과를 시각화한 실습입니다.

## 목차

- [1. GPU 및 개발 환경 확인·패키지 설치](#1-gpu-및-개발-환경-확인패키지-설치)
- [2. Anomalib 및 PatchCore 모델 로드 테스트](#2-anomalib-및-patchcore-모델-로드-테스트)
- [3. 라이브러리 임포트 및 데이터셋 확인](#3-라이브러리-임포트-및-데이터셋-확인)
- [4. PatchCore 전처리기·모델·엔진 설정](#4-patchcore-전처리기모델엔진-설정)
- [5. 모델 학습 및 Memory Bank 확인](#5-모델-학습-및-memory-bank-확인)
- [6. 테스트 데이터 성능 평가](#6-테스트-데이터-성능-평가)
- [7. 이상탐지 결과 이미지 시각화](#7-이상탐지-결과-이미지-시각화)

---

## 1. GPU 및 개발 환경 확인·패키지 설치

```python
!nvidia-smi
# CUDA 엔비디아 사용할 수 있는 도구 
```

**실행 결과**

<details>
<summary>출력 로그 펼치기 (59줄)</summary>

```text
Fri Nov 27 15:36:09 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 597.06                 Driver Version: 597.06         CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                  Driver-Model | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA RTX A4000             WDDM  |   00000000:55:00.0  On |                  Off |
| 41%   36C    P8              9W /  140W |    2126MiB /  16376MiB |      7%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            5256    C+G   ...wekyb3d8bbwe\WinStore.App.exe      N/A      |
|    0   N/A  N/A            5304    C+G   ... 2018\HOffice100\Bin\Hpdf.exe      N/A      |
|    0   N/A  N/A            6360    C+G   ...ntrolPanel\SystemSettings.exe      N/A      |
|    0   N/A  N/A            8204    C+G   ...yb3d8bbwe\WindowsTerminal.exe      N/A      |
|    0   N/A  N/A           10576    C+G   ...lus\logioptionsplus_agent.exe      N/A      |
|    0   N/A  N/A           34900    C+G   ...s\antigravity\Antigravity.exe      N/A      |
|    0   N/A  N/A           34996    C+G   ...fice100\Bin\HNetCom.Agent.exe      N/A      |
|    0   N/A  N/A           35356    C+G   C:\Windows\explorer.exe               N/A      |
|    0   N/A  N/A           35376    C+G   ...\codex-computer-use-swift.exe      N/A      |
|    0   N/A  N/A           35684    C+G   ...2txyewy\CrossDeviceResume.exe      N/A      |
|    0   N/A  N/A           35868    C+G   ...xyewy\ShellExperienceHost.exe      N/A      |
|    0   N/A  N/A           36844    C+G   ...m Files (x86)\Steam\steam.exe      N/A      |
|    0   N/A  N/A           38808    C+G   ...App_cw5n1h2txyewy\LockApp.exe      N/A      |
|    0   N/A  N/A           38932    C+G   ..._cw5n1h2txyewy\SearchHost.exe      N/A      |
|    0   N/A  N/A           38964    C+G   ...y\StartMenuExperienceHost.exe      N/A      |
|    0   N/A  N/A           41520    C+G   ....0.4341.42\msedgewebview2.exe      N/A      |
|    0   N/A  N/A           41868    C+G   ...5n1h2txyewy\TextInputHost.exe      N/A      |
|    0   N/A  N/A           42212    C+G   ...t\Edge\Application\msedge.exe      N/A      |
|    0   N/A  N/A           43500    C+G   ...gram Files\Parsec\parsecd.exe      N/A      |
|    0   N/A  N/A           44332    C+G   ...em32\ApplicationFrameHost.exe      N/A      |
|    0   N/A  N/A           44616    C+G   C:\Nexon\NexonPlug\NexonPlug.exe      N/A      |
|    0   N/A  N/A           44812    C+G   ...8bbwe\PhoneExperienceHost.exe      N/A      |
|    0   N/A  N/A           44828    C+G   ...2p2nqsd0c76g0\app\ChatGPT.exe      N/A      |
|    0   N/A  N/A           45796    C+G   ...em_tray\lghub_system_tray.exe      N/A      |
|    0   N/A  N/A           46204    C+G   ...ms\Microsoft VS Code\Code.exe      N/A      |
|    0   N/A  N/A           46504    C+G   ...t Office\Office16\WINWORD.EXE      N/A      |
|    0   N/A  N/A           47008    C+G   ...s\Mozilla Firefox\firefox.exe      N/A      |
|    0   N/A  N/A           47064    C+G   ...Chrome\Application\chrome.exe      N/A      |
|    0   N/A  N/A           47288    C+G   ...\cef.win64\steamwebhelper.exe      N/A      |
|    0   N/A  N/A           48280    C+G   ... 2018\HOffice100\Bin\Hpdf.exe      N/A      |
|    0   N/A  N/A           52552    C+G   ...t Office\Office16\WINWORD.EXE      N/A      |
|    0   N/A  N/A           54984    C+G   ...yb3d8bbwe\Notepad\Notepad.exe      N/A      |
|    0   N/A  N/A           61300    C+G   ...indows\System32\ShellHost.exe      N/A      |
|    0   N/A  N/A           63376    C+G   ...s\Mozilla Firefox\firefox.exe      N/A      |
|    0   N/A  N/A           63472    C+G   C:\Windows\explorer.exe               N/A      |
|    0   N/A  N/A           63548    C+G   ... 2018\HOffice100\Bin\Hpdf.exe      N/A      |
|    0   N/A  N/A           70608    C+G   ...SnippingTool\SnippingTool.exe      N/A      |
|    0   N/A  N/A           70692    C+G   ...SnippingTool\SnippingTool.exe      N/A      |
|    0   N/A  N/A           73484    C+G   ...Chrome\Application\chrome.exe      N/A      |
|    0   N/A  N/A           73620    C+G   ...s\antigravity\Antigravity.exe      N/A      |
+-----------------------------------------------------------------------------------------+
```

</details>

```python
%pip install torch torchvision --index-url https://download.pytorch.org/whl/cu130
```

**실행 결과**

```text
Looking in indexes: https://download.pytorch.org/whl/cu130
Requirement already satisfied: torch in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (2.9.0)
Requirement already satisfied: torchvision in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (0.24.0)
Requirement already satisfied: filelock in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (3.20.0)
Requirement already satisfied: typing-extensions>=4.10.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (4.16.0)
Requirement already satisfied: sympy>=1.13.3 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (1.14.0)
Requirement already satisfied: networkx>=2.5.1 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (3.5)
Requirement already satisfied: jinja2 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (3.1.6)
Requirement already satisfied: fsspec>=0.8.5 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (2025.9.0)
Requirement already satisfied: setuptools in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch) (80.9.0)
Requirement already satisfied: numpy in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torchvision) (2.4.6)
Requirement already satisfied: pillow!=8.3.*,>=5.3.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torchvision) (12.0.0)
Requirement already satisfied: mpmath<1.4,>=1.1.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from sympy>=1.13.3->torch) (1.3.0)
Requirement already satisfied: MarkupSafe>=2.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from jinja2->torch) (3.0.3)
Note: you may need to restart the kernel to use updated packages.
```

<details>
<summary>경고 / 로그 펼치기 (stderr, 6줄)</summary>

```text
WARNING: Ignoring invalid distribution ~aleido (c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages)
WARNING: Ignoring invalid distribution ~aleido (c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages)
WARNING: Ignoring invalid distribution ~aleido (c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages)

[notice] A new release of pip is available: 25.2 -> 26.3
[notice] To update, run: python.exe -m pip install --upgrade pip
```

</details>

```python
%pip install "anomalib[cu130]==2.7.1"
```

**실행 결과**

<details>
<summary>출력 로그 펼치기 (730줄)</summary>

```text
Collecting anomalib==2.7.1 (from anomalib[cu130]==2.7.1)
  Using cached anomalib-2.7.1-py3-none-any.whl.metadata (36 kB)
Collecting docstring-parser (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached docstring_parser-0.18.0-py3-none-any.whl.metadata (3.5 kB)
Collecting einops>=0.3.2 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached einops-0.8.2-py3-none-any.whl.metadata (13 kB)
Collecting freia>=0.2 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached freia-0.2-py3-none-any.whl
Collecting imagecodecs (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached imagecodecs-2026.11.11-cp312-abi3-win_amd64.whl.metadata (32 kB)
Collecting jsonargparse<4.47.0,>=4.27.7 (from jsonargparse[signatures]<4.47.0,>=4.27.7->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached jsonargparse-4.46.0-py3-none-any.whl.metadata (12 kB)
Collecting kornia>=0.6.6 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached kornia-0.9.2-py3-none-any.whl.metadata (25 kB)
Collecting lightning!=2.6.2,!=2.6.3,>=2.6 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached lightning-2.6.6-py3-none-any.whl.metadata (45 kB)
Collecting lightning-utilities (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached lightning_utilities-0.15.3-py3-none-any.whl.metadata (5.5 kB)
Requirement already satisfied: matplotlib>=3.4.3 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (3.10.9)
Collecting omegaconf>=2.1.1 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached omegaconf-2.4.0-py3-none-any.whl.metadata (4.9 kB)
Collecting opencv-python-headless>=4.5.3.56 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached opencv_python_headless-5.1.0.95-cp37-abi3-win_amd64.whl.metadata (21 kB)
Requirement already satisfied: pandas>=1.1.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (3.0.1)
Requirement already satisfied: pillow>=10.1.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (12.0.0)
Requirement already satisfied: platformdirs>=4.9.4 in c:\users\user\appdata\roaming\python\python313\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (4.9.6)
Collecting rich-argparse (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached rich_argparse-1.8.0-py3-none-any.whl.metadata (15 kB)
Collecting rich>=13.5.2 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached rich-15.0.0-py3-none-any.whl.metadata (18 kB)
Requirement already satisfied: scikit-image in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.25.2)
Requirement already satisfied: scikit-learn in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (1.8.0)
Requirement already satisfied: tifffile in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib==2.7.1->anomalib[cu130]==2.7.1) (2025.9.30)
Collecting timm (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached timm-1.0.31-py3-none-any.whl.metadata (42 kB)
Collecting torchmetrics>=1.8.2 (from anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached torchmetrics-1.9.0-py3-none-any.whl.metadata (23 kB)
Collecting torch>=2.10.0 (from anomalib[cu130]==2.7.1)
  Using cached torch-2.15.0-cp313-cp313-win_amd64.whl.metadata (36 kB)
Requirement already satisfied: torchcodec>=0.9.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from anomalib[cu130]==2.7.1) (0.17.0)
Collecting torchvision>=0.25.0 (from anomalib[cu130]==2.7.1)
  Using cached torchvision-0.29.2-py3-none-win_amd64.whl.metadata (5.7 kB)
Requirement already satisfied: PyYAML>=3.13 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from jsonargparse<4.47.0,>=4.27.7->jsonargparse[signatures]<4.47.0,>=4.27.7->anomalib==2.7.1->anomalib[cu130]==2.7.1) (6.0.2)
Collecting typeshed-client>=2.8.2 (from jsonargparse[signatures]<4.47.0,>=4.27.7->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached typeshed_client-2.15.0-py3-none-any.whl.metadata (11 kB)
Requirement already satisfied: numpy>=1.15.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from freia>=0.2->anomalib==2.7.1->anomalib[cu130]==2.7.1) (2.4.6)
Requirement already satisfied: scipy>=1.5 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from freia>=0.2->anomalib==2.7.1->anomalib[cu130]==2.7.1) (1.17.1)
Collecting kornia-rs>=0.2.0 (from kornia>=0.6.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached kornia_rs-0.2.0-cp313-cp313-win_amd64.whl.metadata (19 kB)
Requirement already satisfied: fsspec<2028.0,>=2022.5.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (2025.9.0)
Requirement already satisfied: packaging<27.0,>=23.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (26.2)
Requirement already satisfied: tqdm<6.0,>=4.57.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (4.67.1)
Requirement already satisfied: typing-extensions<6.0,>4.5.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (4.16.0)
Collecting pytorch-lightning (from lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached pytorch_lightning-2.6.6-py3-none-any.whl.metadata (21 kB)
Collecting aiohttp!=4.0.0a0,!=4.0.0a1 (from fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached aiohttp-3.14.5-cp313-cp313-win_amd64.whl.metadata (8.5 kB)
Requirement already satisfied: filelock in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch>=2.10.0->anomalib[cu130]==2.7.1) (3.20.0)
Requirement already satisfied: setuptools>=77.0.3 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch>=2.10.0->anomalib[cu130]==2.7.1) (80.9.0)
Requirement already satisfied: sympy>=1.13.3 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch>=2.10.0->anomalib[cu130]==2.7.1) (1.14.0)
Requirement already satisfied: networkx>=2.5.1 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch>=2.10.0->anomalib[cu130]==2.7.1) (3.5)
Requirement already satisfied: jinja2 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from torch>=2.10.0->anomalib[cu130]==2.7.1) (3.1.6)
Requirement already satisfied: colorama in c:\users\user\appdata\roaming\python\python313\site-packages (from tqdm<6.0,>=4.57.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.4.6)
Collecting aiohappyeyeballs>=2.5.0 (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached aiohappyeyeballs-2.7.1-py3-none-any.whl.metadata (5.9 kB)
Collecting aiosignal>=1.4.0 (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached aiosignal-1.4.0-py3-none-any.whl.metadata (3.7 kB)
Requirement already satisfied: attrs>=17.3.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (26.1.0)
Collecting frozenlist>=1.1.1 (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached frozenlist-1.8.0-cp313-cp313-win_amd64.whl.metadata (21 kB)
Collecting multidict<8.0,>=4.5 (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached multidict-7.2.1-cp313-cp313-win_amd64.whl.metadata (6.3 kB)
Requirement already satisfied: propcache>=0.2.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.5.4)
Collecting yarl<2.0,>=1.25.1 (from aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached yarl-1.25.1-cp313-cp313-win_amd64.whl.metadata (115 kB)
Requirement already satisfied: idna>=2.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from yarl<2.0,>=1.25.1->aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1) (3.10)
Requirement already satisfied: contourpy>=1.0.1 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (1.3.3)
Requirement already satisfied: cycler>=0.10 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.12.1)
Requirement already satisfied: fonttools>=4.22.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (4.59.2)
Requirement already satisfied: kiwisolver>=1.3.1 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (1.4.9)
Requirement already satisfied: pyparsing>=3 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (3.2.4)
Requirement already satisfied: python-dateutil>=2.7 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (2.9.0.post0)
Requirement already satisfied: tzdata in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from pandas>=1.1.0->anomalib==2.7.1->anomalib[cu130]==2.7.1) (2025.3)
Requirement already satisfied: six>=1.5 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from python-dateutil>=2.7->matplotlib>=3.4.3->anomalib==2.7.1->anomalib[cu130]==2.7.1) (1.17.0)
Collecting markdown-it-py>=2.2.0 (from rich>=13.5.2->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached markdown_it_py-4.3.0-py3-none-any.whl.metadata (7.9 kB)
Requirement already satisfied: pygments<3.0.0,>=2.13.0 in c:\users\user\appdata\roaming\python\python313\site-packages (from rich>=13.5.2->anomalib==2.7.1->anomalib[cu130]==2.7.1) (2.20.0)
Collecting mdurl~=0.1 (from markdown-it-py>=2.2.0->rich>=13.5.2->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached mdurl-0.1.2-py3-none-any.whl.metadata (1.6 kB)
Requirement already satisfied: mpmath<1.4,>=1.1.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from sympy>=1.13.3->torch>=2.10.0->anomalib[cu130]==2.7.1) (1.3.0)
Requirement already satisfied: MarkupSafe>=2.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from jinja2->torch>=2.10.0->anomalib[cu130]==2.7.1) (3.0.3)
Requirement already satisfied: imageio!=2.35.0,>=2.33 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from scikit-image->anomalib==2.7.1->anomalib[cu130]==2.7.1) (2.37.0)
Requirement already satisfied: lazy-loader>=0.4 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from scikit-image->anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.4)
Requirement already satisfied: joblib>=1.3.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from scikit-learn->anomalib==2.7.1->anomalib[cu130]==2.7.1) (1.5.3)
Requirement already satisfied: threadpoolctl>=3.2.0 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from scikit-learn->anomalib==2.7.1->anomalib[cu130]==2.7.1) (3.6.0)
Collecting huggingface_hub (from timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached huggingface_hub-2.5.0-py3-none-any.whl.metadata (16 kB)
Requirement already satisfied: safetensors in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from timm->anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.8.0)
Collecting click<9.0.0,>=8.4.2 (from huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached click-8.5.1-py3-none-any.whl.metadata (2.6 kB)
Collecting hf-xet<2.0.0,>=1.6.0 (from huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached hf_xet-1.8.0-cp38-abi3-win_amd64.whl.metadata (4.9 kB)
Collecting httpx2<3,>=2.0.0 (from huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached httpx2-2.16.2-py3-none-any.whl.metadata (10.0 kB)
Collecting anyio>=4.10 (from httpx2<3,>=2.0.0->huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached anyio-4.16.0-py3-none-any.whl.metadata (4.7 kB)
Collecting httpcore2==2.16.2 (from httpx2<3,>=2.0.0->huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached httpcore2-2.16.2-py3-none-any.whl.metadata (28 kB)
Collecting idna>=2.0 (from yarl<2.0,>=1.25.1->aiohttp!=4.0.0a0,!=4.0.0a1->fsspec[http]<2028.0,>=2022.5.0->lightning!=2.6.2,!=2.6.3,>=2.6->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached idna-3.20-py3-none-any.whl.metadata (7.2 kB)
Requirement already satisfied: truststore>=0.10 in c:\users\user\appdata\local\programs\python\python313\lib\site-packages (from httpx2<3,>=2.0.0->huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1) (0.10.5)
Collecting h11>=0.16 (from httpcore2==2.16.2->httpx2<3,>=2.0.0->huggingface_hub->timm->anomalib==2.7.1->anomalib[cu130]==2.7.1)
  Using cached h11-0.16.0-py3-none-any.whl.metadata (8.3 kB)
Using cached anomalib-2.7.1-py3-none-any.whl (1.1 MB)
Using cached jsonargparse-4.46.0-py3-none-any.whl (246 kB)
Using cached docstring_parser-0.18.0-py3-none-any.whl (22 kB)
Using cached einops-0.8.2-py3-none-any.whl (65 kB)
Using cached kornia-0.9.2-py3-none-any.whl (2.2 MB)
Using cached kornia_rs-0.2.0-cp313-cp313-win_amd64.whl (4.3 MB)
Using cached lightning-2.6.6-py3-none-any.whl (849 kB)
Using cached lightning_utilities-0.15.3-py3-none-any.whl (31 kB)
Using cached torch-2.15.0-cp313-cp313-win_amd64.whl (126.7 MB)
Using cached torchmetrics-1.9.0-py3-none-any.whl (983 kB)
Using cached aiohttp-3.14.5-cp313-cp313-win_amd64.whl (505 kB)
Using cached multidict-7.2.1-cp313-cp313-win_amd64.whl (95 kB)
Using cached yarl-1.25.1-cp313-cp313-win_amd64.whl (101 kB)
Using cached aiohappyeyeballs-2.7.1-py3-none-any.whl (15 kB)
Using cached aiosignal-1.4.0-py3-none-any.whl (7.5 kB)
Using cached frozenlist-1.8.0-cp313-cp313-win_amd64.whl (43 kB)
Using cached omegaconf-2.4.0-py3-none-any.whl (254 kB)
Using cached opencv_python_headless-5.1.0.95-cp37-abi3-win_amd64.whl (47.8 MB)
Using cached rich-15.0.0-py3-none-any.whl (310 kB)
Using cached markdown_it_py-4.3.0-py3-none-any.whl (96 kB)
Using cached mdurl-0.1.2-py3-none-any.whl (10.0 kB)
Using cached torchvision-0.29.2-py3-none-win_amd64.whl (1.4 MB)
Using cached typeshed_client-2.15.0-py3-none-any.whl (808 kB)
Using cached imagecodecs-2026.11.11-cp312-abi3-win_amd64.whl (19.3 MB)
Using cached pytorch_lightning-2.6.6-py3-none-any.whl (853 kB)
Using cached rich_argparse-1.8.0-py3-none-any.whl (25 kB)
Using cached timm-1.0.31-py3-none-any.whl (2.8 MB)
Using cached huggingface_hub-2.5.0-py3-none-any.whl (863 kB)
Using cached click-8.5.1-py3-none-any.whl (126 kB)
Using cached hf_xet-1.8.0-cp38-abi3-win_amd64.whl (3.9 MB)
Using cached httpx2-2.16.2-py3-none-any.whl (97 kB)
Using cached httpcore2-2.16.2-py3-none-any.whl (85 kB)
Using cached anyio-4.16.0-py3-none-any.whl (134 kB)
Using cached h11-0.16.0-py3-none-any.whl (37 kB)
Using cached idna-3.20-py3-none-any.whl (69 kB)
Installing collected packages: typeshed-client, opencv-python-headless, omegaconf, multidict, mdurl, lightning-utilities, kornia-rs, jsonargparse, imagecodecs, idna, hf-xet, h11, frozenlist, einops, docstring-parser, click, aiohappyeyeballs, yarl, torch, markdown-it-py, httpcore2, anyio, aiosignal, torchvision, torchmetrics, rich, kornia, httpx2, freia, aiohttp, rich-argparse, huggingface_hub, timm, pytorch-lightning, lightning, anomalib

   ----------------------------------------  0/36 [typeshed-client]
   ----------------------------------------  0/36 [typeshed-client]
   ----------------------------------------  0/36 [typeshed-client]
   - --------------------------------------  1/36 [opencv-python-headless]
   - --------------------------------------  1/36 [opencv-python-headless]
   - --------------------------------------  1/36 [opencv-python-headless]
   - --------------------------------------  1/36 [opencv-python-headless]
   - --------------------------------------  1/36 [opencv-python-headless]
   -- -------------------------------------  2/36 [omegaconf]
   -- -------------------------------------  2/36 [omegaconf]
   -- -------------------------------------  2/36 [omegaconf]
   -- -------------------------------------  2/36 [omegaconf]
   -- -------------------------------------  2/36 [omegaconf]
   -- -------------------------------------  2/36 [omegaconf]
   -- -------------------------------------  2/36 [omegaconf]
   ----- ----------------------------------  5/36 [lightning-utilities]
   ----- ----------------------------------  5/36 [lightning-utilities]
   ------- --------------------------------  7/36 [jsonargparse]
   ------- --------------------------------  7/36 [jsonargparse]
   ------- --------------------------------  7/36 [jsonargparse]
   ------- --------------------------------  7/36 [jsonargparse]
   ------- --------------------------------  7/36 [jsonargparse]
   ------- --------------------------------  7/36 [jsonargparse]
   -------- -------------------------------  8/36 [imagecodecs]
   -------- -------------------------------  8/36 [imagecodecs]
   -------- -------------------------------  8/36 [imagecodecs]
   -------- -------------------------------  8/36 [imagecodecs]
  Attempting uninstall: idna
   -------- -------------------------------  8/36 [imagecodecs]
    Found existing installation: idna 3.10
   -------- -------------------------------  8/36 [imagecodecs]
    Uninstalling idna-3.10:
   -------- -------------------------------  8/36 [imagecodecs]
      Successfully uninstalled idna-3.10
   -------- -------------------------------  8/36 [imagecodecs]
   ---------- -----------------------------  9/36 [idna]
   ---------- -----------------------------  9/36 [idna]
   ------------ --------------------------- 11/36 [h11]
   -------------- ------------------------- 13/36 [einops]
   -------------- ------------------------- 13/36 [einops]
   --------------- ------------------------ 14/36 [docstring-parser]
  Attempting uninstall: click
   --------------- ------------------------ 14/36 [docstring-parser]
    Found existing installation: click 8.3.0
   --------------- ------------------------ 14/36 [docstring-parser]
    Uninstalling click-8.3.0:
   --------------- ------------------------ 14/36 [docstring-parser]
      Successfully uninstalled click-8.3.0
   --------------- ------------------------ 14/36 [docstring-parser]
   ---------------- ----------------------- 15/36 [click]
   ---------------- ----------------------- 15/36 [click]
   ----------------- ---------------------- 16/36 [aiohappyeyeballs]
  Attempting uninstall: torch
   ----------------- ---------------------- 16/36 [aiohappyeyeballs]
    Found existing installation: torch 2.9.0
   ----------------- ---------------------- 16/36 [aiohappyeyeballs]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
    Uninstalling torch-2.9.0:
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
      Successfully uninstalled torch-2.9.0
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   -------------------- ------------------- 18/36 [torch]
   --------------------- ------------------ 19/36 [markdown-it-py]
   --------------------- ------------------ 19/36 [markdown-it-py]
   --------------------- ------------------ 19/36 [markdown-it-py]
   --------------------- ------------------ 19/36 [markdown-it-py]
   ---------------------- ----------------- 20/36 [httpcore2]
   ---------------------- ----------------- 20/36 [httpcore2]
   ---------------------- ----------------- 20/36 [httpcore2]
   ----------------------- ---------------- 21/36 [anyio]
   ----------------------- ---------------- 21/36 [anyio]
   ----------------------- ---------------- 21/36 [anyio]
   ----------------------- ---------------- 21/36 [anyio]
  Attempting uninstall: torchvision
   ----------------------- ---------------- 21/36 [anyio]
    Found existing installation: torchvision 0.24.0
   ----------------------- ---------------- 21/36 [anyio]
   ------------------------- -------------- 23/36 [torchvision]
    Uninstalling torchvision-0.24.0:
   ------------------------- -------------- 23/36 [torchvision]
      Successfully uninstalled torchvision-0.24.0
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   ------------------------- -------------- 23/36 [torchvision]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   -------------------------- ------------- 24/36 [torchmetrics]
   --------------------------- ------------ 25/36 [rich]
   --------------------------- ------------ 25/36 [rich]
   --------------------------- ------------ 25/36 [rich]
   --------------------------- ------------ 25/36 [rich]
   --------------------------- ------------ 25/36 [rich]
   --------------------------- ------------ 25/36 [rich]
   --------------------------- ------------ 25/36 [rich]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ---------------------------- ----------- 26/36 [kornia]
   ------------------------------ --------- 27/36 [httpx2]
   ------------------------------ --------- 27/36 [httpx2]
   ------------------------------ --------- 27/36 [httpx2]
   ------------------------------- -------- 28/36 [freia]
   -------------------------------- ------- 29/36 [aiohttp]
   -------------------------------- ------- 29/36 [aiohttp]
   -------------------------------- ------- 29/36 [aiohttp]
   -------------------------------- ------- 29/36 [aiohttp]
   -------------------------------- ------- 29/36 [aiohttp]
   --------------------------------- ------ 30/36 [rich-argparse]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ---------------------------------- ----- 31/36 [huggingface_hub]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ----------------------------------- ---- 32/36 [timm]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------ --- 33/36 [pytorch-lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   ------------------------------------- -- 34/36 [lightning]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   -------------------------------------- - 35/36 [anomalib]
   ---------------------------------------- 36/36 [anomalib]

Successfully installed aiohappyeyeballs-2.7.1 aiohttp-3.14.5 aiosignal-1.4.0 anomalib-2.7.1 anyio-4.16.0 click-8.5.1 docstring-parser-0.18.0 einops-0.8.2 freia-0.2 frozenlist-1.8.0 h11-0.16.0 hf-xet-1.8.0 httpcore2-2.16.2 httpx2-2.16.2 huggingface_hub-2.5.0 idna-3.20 imagecodecs-2026.11.11 jsonargparse-4.46.0 kornia-0.9.2 kornia-rs-0.2.0 lightning-2.6.6 lightning-utilities-0.15.3 markdown-it-py-4.3.0 mdurl-0.1.2 multidict-7.2.1 omegaconf-2.4.0 opencv-python-headless-5.1.0.95 pytorch-lightning-2.6.6 rich-15.0.0 rich-argparse-1.8.0 timm-1.0.31 torch-2.15.0 torchmetrics-1.9.0 torchvision-0.29.2 typeshed-client-2.15.0 yarl-1.25.1
Note: you may need to restart the kernel to use updated packages.
```

</details>

<details>
<summary>경고 / 로그 펼치기 (stderr, 8줄)</summary>

```text
WARNING: Ignoring invalid distribution ~aleido (c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages)
WARNING: Ignoring invalid distribution ~aleido (c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages)
WARNING: Ignoring invalid distribution ~aleido (c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages)
ERROR: pip's dependency resolver does not currently take into account all the packages that are installed. This behaviour is the source of the following dependency conflicts.
torchaudio 2.9.0 requires torch==2.9.0, but you have torch 2.15.0 which is incompatible.

[notice] A new release of pip is available: 25.2 -> 26.3
[notice] To update, run: python.exe -m pip install --upgrade pip
```

</details>

```python
import torch
import torchvision
import anomalib

print("PyTorch:", torch.__version__)
print("TorchVision:", torchvision.__version__)
print("Anomalib:", anomalib.__version__)

print("CUDA:", torch.version.cuda)
print("CUDA Available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
```

**실행 결과**

```text
PyTorch: 2.15.0+cpu
TorchVision: 0.29.2+cpu
Anomalib: 2.7.1
CUDA: None
CUDA Available: False
```

---

## 2. Anomalib 및 PatchCore 모델 로드 테스트

```python
from anomalib.data import MVTecAD
from anomalib.models import Patchcore
from anomalib.engine import Engine
```

**실행 결과**

<details>
<summary>경고 / 로그 펼치기 (stderr, 6줄)</summary>

```text
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\tqdm\auto.py:21: TqdmWarning: IProgress not found. Please update jupyter and ipywidgets. See https://ipywidgets.readthedocs.io/en/stable/user_install.html
  from .autonotebook import tqdm as notebook_tqdm
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\timm\models\layers\__init__.py:49: FutureWarning: Importing from timm.models.layers is deprecated, please import via timm.layers
  warnings.warn(f"Importing from {__name__} is deprecated, please import via timm.layers", FutureWarning)
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\anomalib\models\image\dinomaly\components\layers.py:22: FutureWarning: The anomalib.models.components.dinov2 package is deprecated and will be removed in a future release. Please use the timm-based feature extractor instead: anomalib.models.components.feature_extractors.TimmFeatureExtractor
  from anomalib.models.components.dinov2.layers import Attention, DropPath, LayerScale, MemEffAttention
```

</details>

```python
model = Patchcore()

print("Model loaded successfully")
```

**실행 결과**

<details>
<summary>경고 / 로그 펼치기 (stderr, 4줄)</summary>

```text
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\huggingface_hub\file_download.py:150: UserWarning: `huggingface_hub` cache-system uses symlinks by default to efficiently store duplicated files but your machine does not support them in C:\Users\user\.cache\huggingface\hub. Caching files will still work but in a degraded version that might require more space on your disk. This warning can be disabled by setting the `HF_HUB_DISABLE_SYMLINKS_WARNING` environment variable. For more details, see https://huggingface.co/docs/huggingface_hub/how-to-cache#limitations.
To support symlinks on Windows, you either need to activate Developer Mode or to run Python as an administrator. In order to activate developer mode, see this article: https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development
  warnings.warn(message)
```

</details>

```text
Model loaded successfully
```

<details>
<summary>경고 / 로그 펼치기 (stderr, 3줄)</summary>

```text
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\huggingface_hub\file_download.py:150: UserWarning: `huggingface_hub` cache-system uses symlinks by default to efficiently store duplicated files but your machine does not support them in C:\Users\user\.cache\huggingface\hub\models--timm--wide_resnet50_2.racm_in1k. Caching files will still work but in a degraded version that might require more space on your disk. This warning can be disabled by setting the `HF_HUB_DISABLE_SYMLINKS_WARNING` environment variable. For more details, see https://huggingface.co/docs/huggingface_hub/how-to-cache#limitations.
To support symlinks on Windows, you either need to activate Developer Mode or to run Python as an administrator. In order to activate developer mode, see this article: https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development
  warnings.warn(message)
```

</details>

---

## 3. 라이브러리 임포트 및 데이터셋 확인

```python
import time
import torch
import anomalib
import matplotlib.pyplot as plt

from pathlib import Path
from PIL import Image

from anomalib.data import MVTecAD
from anomalib.models import Patchcore
from anomalib.engine import Engine

print("PyTorch:", torch.__version__)
print("Anomalib:", anomalib.__version__)
print("CUDA Available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
```

**실행 결과**

```text
PyTorch: 2.15.0+cpu
Anomalib: 2.7.1
CUDA Available: False
```

```python
#DATA_ROOT = Path(".").resolve()
DATA_ROOT = Path("C:/Users/user/Desktop").resolve()
CATEGORY = "bottle"

# 검사 이미지와 실제 결함 영역 이미지 선택
image_path = sorted(
    (DATA_ROOT / CATEGORY / "test" / "broken_large").glob("*.png")
)[0]

mask_path = (
    DATA_ROOT / CATEGORY / "ground_truth" /
    "broken_large" / f"{image_path.stem}_mask.png"
)

# 원본 이미지와 Ground Truth Mask 출력
plt.figure(figsize=(10, 4))

plt.subplot(1, 2, 1)
plt.imshow(Image.open(image_path))
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(Image.open(mask_path), cmap="gray")
plt.title("Ground Truth Mask")
plt.axis("off")

plt.show()
```

**실행 결과**

![Original Image and Ground Truth Mask]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_07_00.png' | relative_url }})

```python
datamodule = MVTecAD(
    root=DATA_ROOT,        # 데이터셋이 위치한 상위 경로
    category=CATEGORY,     # 검사 대상
    train_batch_size=8,    # 학습 시 한 번에 처리할 이미지 수
    eval_batch_size=8,     # 평가 시 한 번에 처리할 이미지 수
    num_workers=0          # 데이터 로딩용 추가 작업 프로세스 수
)

# 데이터셋 구성
datamodule.setup()

print("Train:", len(datamodule.train_data))
print("Validation:", len(datamodule.val_data))
print("Test:", len(datamodule.test_data))
```

**실행 결과**

```text
Train: 209
Validation: 83
Test: 83
```

---

## 4. PatchCore 전처리기·모델·엔진 설정

```python
pre_processor = Patchcore.configure_pre_processor(
    image_size=(256, 256)
)
```

```python
model = Patchcore(
    pre_processor=pre_processor,  # 이미지 전처리 설정
    coreset_sampling_ratio=0.01   # 대표 특징 선별 비율
)
```

```python
engine = Engine(
    max_epochs=1,         # 전체 학습 데이터 처리 횟수
    accelerator="gpu" if torch.cuda.is_available() else "cpu",
    devices=1,            # 사용할 연산 장치 수
    default_root_dir="./results",  # 결과 저장 경로

    enable_progress_bar=False,   # 진행률 표시 비활성화
    enable_model_summary=False   # 모델 요약 출력 비활성화
)
```

---

## 5. 모델 학습 및 Memory Bank 확인

```python
# 학습 시작 시간 기록
start = time.perf_counter()

# 모델 학습
engine.fit(
    model=model,
    datamodule=datamodule
)

# 학습 소요 시간 계산
training_time = time.perf_counter() - start

print(f"Training time: {training_time:.2f} seconds")
```

**실행 결과**

<details>
<summary>경고 / 로그 펼치기 (stderr, 10줄)</summary>

```text
GPU available: False, used: False
TPU available: False, using: 0 TPU cores
💡 Tip: For seamless cloud logging and experiment tracking, try installing [litlogger](https://pypi.org/project/litlogger/) to enable LitLogger, which logs metrics and artifacts automatically to the Lightning Experiments platform.
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\lightning\pytorch\core\optimizer.py:183: `LightningModule.configure_optimizers` returned `None`, this fit will run with no optimizer
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\lightning\pytorch\utilities\_pytree.py:21: `isinstance(treespec, LeafSpec)` is deprecated, use `isinstance(treespec, TreeSpec) and treespec.is_leaf()` instead.
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\lightning\pytorch\trainer\connectors\data_connector.py:434: The 'train_dataloader' does not have many workers which may be a bottleneck. Consider increasing the value of the `num_workers` argument` to `num_workers=15` in the `DataLoader` to improve performance.
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\lightning\pytorch\trainer\connectors\data_connector.py:434: The 'val_dataloader' does not have many workers which may be a bottleneck. Consider increasing the value of the `num_workers` argument` to `num_workers=15` in the `DataLoader` to improve performance.
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\lightning\pytorch\loops\fit_loop.py:538: Found 174 module(s) in eval mode at the start of training. This may lead to unexpected behavior during training. If this is intentional, you can ignore this warning.
Selecting Coreset Indices.: 100%|██████████| 2139/2139 [00:36<00:00, 58.83it/s]
`Trainer.fit` stopped: `max_epochs=1` reached.
```

</details>

```text
Training time: 61.79 seconds
```

```python
memory_bank = model.model.memory_bank

print("Memory Bank Shape:", memory_bank.shape)
print("Number of Features:", memory_bank.shape[0])
print("Feature Dimension:", memory_bank.shape[1])
```

**실행 결과**

```text
Memory Bank Shape: torch.Size([2140, 1536])
Number of Features: 2140
Feature Dimension: 1536
```

---

## 6. 테스트 데이터 성능 평가

```python
# 성능 평가 시작 시간 기록
start = time.perf_counter()

# 테스트 데이터에 대한 성능 평가
test_results = engine.test(
    model=model,
    datamodule=datamodule
)

# 평가 소요 시간 계산
test_time = time.perf_counter() - start

print(f"Test time: {test_time:.2f} seconds")
```

**실행 결과**

<details>
<summary>경고 / 로그 펼치기 (stderr, 2줄)</summary>

```text
The following callbacks returned in `LightningModule.configure_callbacks` will override existing callbacks passed to Trainer: Evaluator, ImageVisualizer, PostProcessor, PreProcessor
c:\Users\user\AppData\Local\Programs\Python\Python313\Lib\site-packages\lightning\pytorch\trainer\connectors\data_connector.py:434: The 'test_dataloader' does not have many workers which may be a bottleneck. Consider increasing the value of the `num_workers` argument` to `num_workers=15` in the `DataLoader` to improve performance.
```

</details>

```text
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃        Test metric        ┃       DataLoader 0        ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│        image_AUROC        │            1.0            │
│       image_F1Score       │    0.9919999837875366     │
│        pixel_AUROC        │    0.9853540658950806     │
│       pixel_F1Score       │    0.7242637872695923     │
└───────────────────────────┴───────────────────────────┘
```

```text
Test time: 12.35 seconds
```

---

## 7. 이상탐지 결과 이미지 시각화

```python
# 저장된 이상탐지 결과 이미지 검색
result_paths = sorted(
    Path("./results").rglob("*.png")
)

print("Result images:", len(result_paths))
```

**실행 결과**

```text
Result images: 166
```

```python
DEFECT_TYPES = [
    "good",
    "broken_large",
    "broken_small",
    "contamination"
]

for defect_type in DEFECT_TYPES:

    # 해당 결함 유형의 결과 이미지 선택
    selected_paths = [
        path for path in result_paths
        if defect_type in path.parts
    ]

    print(defect_type)

    # 결과 이미지 출력
    for path in selected_paths[:3]:
        plt.figure(figsize=(16, 4))
        plt.imshow(Image.open(path))
        plt.title(f"{defect_type} / {path.name}")
        plt.axis("off")
        plt.show()
```

**실행 결과**

#### `good`

![PatchCore Result - good (1)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_00.png' | relative_url }})

![PatchCore Result - good (2)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_01.png' | relative_url }})

![PatchCore Result - good (3)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_02.png' | relative_url }})

#### `broken_large`

![PatchCore Result - broken_large (1)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_03.png' | relative_url }})

![PatchCore Result - broken_large (2)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_04.png' | relative_url }})

![PatchCore Result - broken_large (3)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_05.png' | relative_url }})

#### `broken_small`

![PatchCore Result - broken_small (1)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_06.png' | relative_url }})

![PatchCore Result - broken_small (2)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_07.png' | relative_url }})

![PatchCore Result - broken_small (3)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_08.png' | relative_url }})

#### `contamination`

![PatchCore Result - contamination (1)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_09.png' | relative_url }})

![PatchCore Result - contamination (2)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_10.png' | relative_url }})

![PatchCore Result - contamination (3)]({{ '/images/images_반도체장비AI비전실무/20261127_2/cell_16_11.png' | relative_url }})
