# 차종과 번호판 인식 (Team MLD)

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

카메라 두 대로 들어오는 차의 **차종과 번호판을 알아보고** 웹에서 기록을 보여 주는 시스템입니다. 2019년에 세 명이 함께 만들었습니다. 이 저장소는 [팀 저장소](https://github.com/HyeonMooJeon/Team_MLD)의 포크입니다.

```mermaid
flowchart LR
    A[카메라 1 차종] --> C[YOLO v3 / Darknet]
    B[카메라 2 번호판] --> C --> D[(MySQL)] --> E[Flask 웹 화면]
```

## 구조

| 폴더 | 내용 |
|---|---|
| `darknet` | YOLO v3를 돌리는 Darknet. 카메라 두 대를 다루도록 `demo.c` 수정 |
| `Web Server` | 기록을 보여 주는 Flask 웹 서버 |
| `carnumberDataSet`, `가중치 데이터파일` | 학습 자료와 학습한 가중치 |
| `Openc_Tesseract` | OpenCV와 Tesseract로 번호를 읽어 본 초기 실험 |
| `fileSearch&Change&inChange` | 학습 자료를 정리하는 Python 스크립트 |
| `DB 샘플` | 시험용 DB |

## 실행하려면
Windows 10, NVIDIA GPU(GTX 1060 6GB 이상)와 CUDA 10.0, OpenCV, MySQL 8, Python 3.6, 카메라 두 대가 필요합니다. 빌드와 실행 순서는 [README.txt](README.txt)에 있습니다.

> Windows에서는 긴 경로나 폴더 이름 때문에(추정) `git clone`이 파일을 다 풀지 못할 수 있습니다. 제가 해 봤을 때도 도중에 멈췄습니다.

## 라이선스
[Apache-2.0](LICENSE). `darknet` 등 함께 들어 있는 것은 각자의 라이선스를 따릅니다. `README.txt`에는 GPL로 적혀 있어 원본 팀의 확인이 필요합니다.
