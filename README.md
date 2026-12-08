# Hybrid Music Recommendation Pipeline

음원 재생 이력과 오디오 특성을 이용해 개인화 음악 추천을 생성하는 Python 프로젝트입니다. 사용자–트랙 재생 횟수에 기반한 **Implicit ALS 협업 필터링**과 트랙 오디오 특성의 **콘텐츠 기반 유사도**를 각각 계산한 뒤, 두 점수를 결합해 사용자별 Top-10 추천을 생성합니다.

> **데이터 안내:** 저장소의 `context_content_features.csv`는 파이프라인 동작 점검을 위해 생성한 합성 테스트 데이터입니다. 실제 서비스 음원 데이터나 실제 이용자의 재생 기록이 아닙니다. 따라서 현재 저장소에서 실행되는 결과는 추천 파이프라인의 동작 예시이며, 실제 사용자 취향에 대한 성능 검증 결과로 해석하면 안 됩니다.

## 프로젝트 흐름

1. 원본 CSV의 구조·결측치·분포·이상치·시간대별 이벤트를 탐색합니다.
2. 타임스탬프 기준으로 데이터를 분리하고 학습 세트에서 전처리 기준을 계산합니다.
3. 재생 이력으로 사용자별 ALS 추천을 생성합니다.
4. 오디오 특성으로 트랙별 유사곡을 계산합니다.
5. 두 추천 결과를 결합해 최종 사용자별 Top-10을 저장합니다.

## 주요 기능

- 타임스탬프 열(`created_at`, `timestamp`, `time`, `ts`) 자동 탐색
- 가장 최신 연도의 1~10월 데이터를 학습, 11월 데이터를 최신 DB, 12월 데이터를 테스트로 분리
- 결측률이 50% 이상인 비식별 특성 열 제거
- 학습 데이터에서 계산한 중앙값·최빈값 결측 대체, 1·99 백분위 윈저라이징, Robust scaling
- 사용자–트랙 재생 횟수 기반 Implicit ALS Top-10 추천
- 오디오 특성 9개를 활용한 cosine distance 기반 트랙별 유사곡 추천
- ALS 점수와 콘텐츠 유사도 점수를 기본 가중치 0.7:0.3으로 결합
- 대규모 유사도 행렬 전체를 만들지 않고 최근접 이웃을 계산

## 저장소 구성

| 파일 | 설명 |
|---|---|
| `data_exploration.py` | CSV 구조, 결측률, 수치 통계, 이상치, 월별·시간대별 분포를 탐색하고 그래프 생성 |
| `preprocessing.py` | 입력 데이터 샘플링, 상호작용 생성, 시간 분할, 전처리 및 CSV 저장 |
| `Modeling_model_based.py` | Implicit ALS 학습 및 사용자별 Top-10 추천 |
| `Modeling_content_based.py` | 오디오 특성 기반 트랙별 Top-10 유사곡 계산 |
| `Modeling_hybrid_filtering.py` | ALS·콘텐츠 추천 결과 결합 및 최종 Top-10 저장 |
| `context_content_features.csv` | 파이프라인 확인용 합성 입력 데이터 |

## 사용 패키지

코드는 다음 패키지를 사용합니다. 현재 저장소에 잠금 파일(`requirements.txt`)이 포함되어 있지 않아 **실제 개발 환경에서 설치·검증된 패키지 버전을 특정할 수 없습니다.** 아래 설치 명령은 호환 패키지를 설치하며, 실행 환경의 정확한 버전을 기록하려면 설치 후 `pip freeze` 결과를 별도 파일로 저장하세요.

| 패키지 | 용도 |
|---|---|
| Python 3.10 이상 | 파이프라인 실행 환경 (`data_exploration.py`에서 Python 3.10의 타입 표기법 사용) |
| pandas | CSV 입출력, 데이터 집계·분할·전처리 |
| NumPy | 수치 연산, 배열 처리, 행 단위 L2 정규화 |
| SciPy | ALS용 희소 CSR 행렬 생성 |
| implicit | 암시적 피드백 ALS 모델 |
| scikit-learn | cosine distance 기반 `NearestNeighbors` |
| Matplotlib | EDA 그래프 |
| tqdm | 추천 생성 진행률 표시 |

## 설치 및 실행

저장소를 내려받고 가상환경을 만든 뒤 패키지를 설치합니다.

```bash
git clone https://github.com/idilla/OS-TP.git
cd OS-TP

python -m venv .venv
```

가상환경을 활성화합니다.

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

필요한 패키지를 설치합니다.

```bash
python -m pip install --upgrade pip
python -m pip install pandas numpy scipy implicit scikit-learn matplotlib tqdm
```

전체 파이프라인은 아래 순서대로 실행합니다. 모든 명령은 저장소 루트에서 실행합니다.

```bash
# 1. 원본 데이터 EDA 및 그래프 저장
python data_exploration.py

# 2. 데이터 분할 및 전처리
python preprocessing.py

# 3. ALS 협업 필터링 추천
python Modeling_model_based.py

# 4. 콘텐츠 기반 유사곡 계산
python Modeling_content_based.py

# 5. 하이브리드 추천 생성
python Modeling_hybrid_filtering.py
```

각 단계는 별도로 실행할 수 있지만, 모델링 스크립트는 앞 단계가 생성한 CSV를 필요로 합니다. 기본 입력·출력 경로는 각 스크립트 상단의 설정값을 따릅니다. 입력 파일의 위치를 바꾸는 경우 해당 경로 설정도 함께 수정하세요.

## 입력 데이터 형식

`context_content_features.csv`는 저장소 루트에서 읽습니다. 시간 분할 및 전처리에는 다음 열이 필요합니다.

- 필수 식별자: `user_id`, `track_id`
- 필수 타임스탬프: `created_at`, `timestamp`, `time`, `ts` 중 하나
- 콘텐츠 추천 특성: `danceability`, `energy`, `valence`, `acousticness`, `instrumentalness`, `tempo`, `loudness`, `liveness`, `speechiness`

콘텐츠 모델은 위 9개 특성 중 결측값이 있는 행을 제외합니다. ALS 상호작용은 입력 행을 사용자·트랙별로 집계해 `play_count`를 계산합니다.

## 출력 파일

실행 시 아래 디렉터리와 결과 파일이 생성됩니다. 생성물은 저장소의 Git 추적 대상에서 제외하는 것을 권장합니다.

| 경로 | 내용 |
|---|---|
| `ml_datasets/user_track_interactions.csv` | 사용자·트랙별 집계 재생 횟수 |
| `ml_datasets/train_<연도>_01~10_sample.csv` | 학습용 원본 샘플 |
| `ml_datasets/db_<연도>_11_sample.csv` | 11월 최신 DB 샘플 |
| `ml_datasets/test_<연도>_12_sample.csv` | 12월 테스트 샘플 |
| `ml_datasets/*after_preprocessing.csv` | 학습 기준을 적용한 전처리 데이터 |
| `eda_outputs/` | EDA 히스토그램 및 분포 그래프 |
| `results/als_top10_per_user.csv` | ALS 사용자별 추천 |
| `results/top10_per_track_final.csv` | 트랙별 유사곡 |
| `results/hybrid_top10_per_user.csv` | 최종 하이브리드 추천 |

## 데모 및 결과 확인

파이프라인 실행 후 결과를 CSV로 확인할 수 있습니다. 각 추천 파일은 추천 대상과 순위·점수를 포함합니다.

- `results/als_top10_per_user.csv`: `user_id`, `track_id`, `rank_in_user`, `score`
- `results/top10_per_track_final.csv`: `track_A`, `track_B`, `rank_in_A`, `similarity`
- `results/hybrid_top10_per_user.csv`: ALS·콘텐츠 점수와 `final_score`

GitHub에 표시되는 예시 결과나 실행 화면은 `results/` 폴더의 CSV를 생성한 다음 캡처해 README에 추가할 수 있습니다. 현재 README에는 별도 데모 이미지나 영상이 등록되어 있지 않습니다.

## 재현성과 설정

- 전처리 샘플링과 ALS 학습의 random seed는 `42`입니다.
- 전처리는 학습 데이터에서 결측 대체값, 윈저라이징 경계, Robust scaling 기준을 계산한 뒤 다른 분할에 적용합니다.
- ALS 기본 설정: 잠재 요인 64개, 정규화 0.1, 신뢰도 가중치 `alpha=40`, 반복 15회, 추천 수 10개
- 하이브리드 기본 가중치: ALS 0.7, 콘텐츠 0.3
- 데이터 분할 연도와 샘플 크기는 입력 파일 및 `preprocessing.py` 상단 설정값에 따라 달라집니다.

정확한 패키지 버전을 재현하려면 사용한 환경에서 다음을 실행하고 결과를 `requirements.txt`로 저장하세요.

```bash
python --version
python -m pip freeze > requirements.txt
```

다른 환경에서는 고정된 패키지 버전을 다음과 같이 설치할 수 있습니다.

```bash
python -m pip install -r requirements.txt
```

## 참고 자료

- [Implicit 라이브러리 문서](https://github.com/benfred/implicit)
- [scikit-learn NearestNeighbors 문서](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.NearestNeighbors.html)
- [SciPy sparse matrix 문서](https://docs.scipy.org/doc/scipy/reference/sparse.html)
- [pandas 문서](https://pandas.pydata.org/docs/)
- [NumPy 문서](https://numpy.org/doc/)
- [Matplotlib 문서](https://matplotlib.org/stable/)
- [tqdm 문서](https://tqdm.github.io/)

## 협업 및 변경 이력

프로젝트의 소스 코드는 GitHub 저장소에서 관리합니다. 작업은 기능별 브랜치에서 진행하고, 변경 사항은 Pull Request 검토·승인 후 `main` 브랜치에 반영합니다. 커밋과 병합 기록은 저장소의 GitHub commit history에서 확인할 수 있습니다.

## 라이선스

현재 저장소에 별도 라이선스 파일이 등록되어 있지 않습니다.
