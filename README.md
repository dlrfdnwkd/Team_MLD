<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="차종과 번호판 인식. 카메라 두 대로 차를 알아보고 기록. C · YOLO · MySQL · Flask" width="100%">
</picture>

# 차종과 번호판 인식 (Team MLD)

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

카메라 두 대로 들어오는 차의 **차종과 번호판을 알아보고** 웹에서 기록을 보여 주는 시스템입니다. 2019년에 세 명이 함께 만들었습니다. 이 저장소는 [팀 저장소](https://github.com/HyeonMooJeon/Team_MLD)의 포크입니다.

```mermaid
flowchart LR
    A[카메라 1 차종] --> C[YOLO v3 / Darknet]
    B[카메라 2 번호판] --> C --> D[(MySQL)] --> E[Flask 웹 화면]
```

## 내가 한 부분
**카메라 영상을 받아 차 한 대의 기록으로 만드는 부분**을 맡았습니다. YOLO가 프레임마다 내놓는 결과를 모아 번호와 차종을 정하고 DB에 넣는 C 코드입니다. 2019년 4월부터 6월까지 [커밋 25개](https://github.com/HyeonMooJeon/Team_MLD/commits?author=dlrfdnwkd)를 남겼고, `darknet/src`를 고친 커밋은 모두 제가 한 것입니다. 바탕은 공개된 Darknet 코드입니다.

```mermaid
flowchart LR
    A[카메라 2대<br>동시에 인식] --> B[숫자 6개를<br>왼쪽부터 정렬] --> C[프레임을<br>연결 리스트에 모으기] --> D[자리마다<br>다수결] --> E[등록 정보와<br>비교해 저장]
```

| 풀어야 했던 문제 | 한 일 | 코드 |
|---|---|---|
| Darknet은 카메라 한 대, 모델 하나로 동작한다 | 번호판용과 차종용 모델을 따로 불러, 카메라 두 대를 스레드 4개로 함께 읽고 인식 | `demo.c`의 `mld_last` |
| 숫자가 찾은 순서대로 나와 뒤섞인다 | 찾은 위치의 x좌표로 정렬 | `test.c`의 `sort_number` |
| 프레임마다 결과가 조금씩 다르다 | 차가 지나가는 동안의 결과를 모아 자리마다 가장 많이 나온 숫자와 차종으로 결정 | `get_car_info`, `get_car_model` |
| 차가 지나갔는지 알아야 한다 | 숫자 6개가 다 보이지 않는 프레임이 4번 이어지면 끝난 것으로 보고 저장(모은 프레임이 2개 이상일 때) | `demo.c`의 `mld_last` |
| 번호와 차종이 맞는 차인지 확인해야 한다 | 등록된 차량 정보와 비교해 상태를 함께 저장. 번호가 없거나 차종이 다르면 따로 표시. 번호판과 차량 사진도 함께 저장 | `insert_car_infomation` |

다수결은 이렇게 동작합니다. 아래처럼 한 프레임이 틀려도 나머지가 맞으면 바로잡습니다.

| 프레임 | 읽은 번호 |
|---|---|
| 1 | 12 3456 |
| 2 | 12 3**9**56 |
| 3 | 12 3456 |
| **결과** | **12 3456** |

### 지금 다시 만든다면
코드를 다시 읽으며 찾은 점입니다. 아직 고치지 않았습니다.
- DB 주소와 사용자를 코드에 적었습니다. 비밀번호는 환경 변수로 옮겼고, 나머지도 설정 파일로 빼야 합니다.
- 다수결 결과와 번호·차종이 모두 같은 프레임이 없으면 프로그램이 멈출 수 있습니다. 결과가 없을 때를 따로 처리해야 합니다.
- 숫자 6개를 담을 곳을 6바이트만 잡았습니다(`malloc(6)`). `int` 6개이므로 24바이트가 필요하고, 지금은 옆 메모리를 침범합니다.
- SQL을 글자로 이어 붙입니다. 값을 따로 넘기는 방식(prepared statement)으로 바꿔야 합니다.
- 프레임마다 스레드를 새로 만듭니다. 한 번 만든 스레드에 일을 넘기는 편이 가볍습니다.

## 구조

| 폴더 | 내용 |
|---|---|
| `darknet` | YOLO v3를 돌리는 Darknet. 카메라 두 대를 다루도록 `demo.c` 수정 |
| `Web Server` | 기록을 보여 주는 Flask 웹 서버 |
| `carnumberDataSet`, `가중치 데이터파일` | 학습 자료와 학습한 가중치 |
| `Openc_Tesseract` | OpenCV와 Tesseract로 번호를 읽어 본 초기 실험 |
| `fileSearch&Change&inChange` | 학습 자료를 정리하는 Python 스크립트 |
| `DB 샘플` | 시험용 DB. 개인정보가 있을 수 있어 저장소에서 뺐습니다 |

## 실행하려면
Windows 10, NVIDIA GPU(GTX 1060 6GB 이상)와 CUDA 10.0, OpenCV, MySQL 8, Python 3.6, 카메라 두 대가 필요합니다. 빌드와 실행 순서는 [README.txt](README.txt)에 있습니다.

실행하기 전에 환경 변수를 넣습니다. `DB_PASSWORD`는 MySQL `root`의 비밀번호, `FLASK_SECRET_KEY`는 웹 로그인 세션을 지키는 임의의 긴 값입니다. 카메라 비밀번호는 `real_time.html`의 주소에 있는 `PASSWORD`를 바꿔 넣습니다.

> Windows에서는 긴 경로나 폴더 이름 때문에(추정) `git clone`이 파일을 다 풀지 못할 수 있습니다. 제가 해 봤을 때도 도중에 멈췄습니다.

## 라이선스
[Apache-2.0](LICENSE). `darknet` 등 함께 들어 있는 것은 각자의 라이선스를 따릅니다. `README.txt`에는 GPL로 적혀 있어 원본 팀의 확인이 필요합니다.
