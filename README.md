-
# Hybrid Music Recommendation Pipeline

사용자의 음원 재생 이력과 트랙의 오디오 특성을 결합해 개인화 추천을 만드는 Python 프로젝트입니다. 재생 횟수를 이용한 **Implicit ALS 협업 필터링**과 오디오 특성 기반 **콘텐츠 유사도**를 계산한 다음, 두 점수를 결합해 사용자별 추천 결과를 생성합니다.

## 프로젝트 흐름

1. 입력 CSV의 구조, 결측치, 수치 분포, 이상치와 시간대별 이벤트를 탐색합니다.
2. 최신 연도의 월별 데이터를 분리하고 학습 세트에 맞춰 전처리 기준을 계산합니다.
3. 사용자–트랙 재생 횟수로 ALS 추천 점수를 계산합니다.
4. 트랙의 오디오 특성으로 유사 트랙을 찾습니다.
5. ALS와 콘텐츠 점수를 결합해 하이브리드 사용자 추천 결과를 저장합니다.

## 주요 기능

- CSV에서 `created_at`, `timestamp`, `time`, `ts` 중 타임스탬프 열을 찾아 날짜 형식으로 변환합니다.
- 입력 데이터에서 최대 50,000행을 고정 시드로 샘플링하고, 사용자·트랙별 행 수를 `play_count`로 집계합니다. 재생 횟수는 최대 20으로 제한합니다.
- 중복 `track_id`를 정리한 뒤 최신 연도의 1~10월 데이터에서 최대 10,000행을 학습용으로, 11월과 12월에서 각각 최대 2,000행을 추출해 저장합니다.
- 학습 데이터에서 결측률이 50% 이상인 일반 특성 열을 제외하고, 수치형 결측값은 중앙값, 범주형 결측값은 최빈값으로 대체합니다.
- 학습 데이터에서 수치형 특성의 윈저라이징 경계와 Robust scaling 기준(중앙값·IQR)을 계산해 분할 데이터에 적용합니다. 0~1 범위로 판별된 수치형 특성은 해당 범위로 제한합니다.
- `implicit`의 ALS로 재생 이력을 학습하고 사용자별 추천 후보와 점수를 계산합니다. 잠재 요인 64개, `alpha=40`, 정규화 0.1, 15회 반복을 사용합니다.
- danceability, energy, valence 등 9개 오디오 특성을 행 단위 L2 정규화하고 cosine distance 기반 최근접 이웃으로 트랙별 유사 트랙을 찾습니다. 자기 자신과 유사도 0 이하인 결과는 제외합니다.
- ALS 점수와 콘텐츠 유사도를 각각 최댓값 기준으로 정규화한 뒤 0.7:0.3 가중치로 결합하고, `final_score`가 높은 순서로 사용자별 최대 10개 행을 저장합니다.

## 사용 기술

### Language & Data Processing

- **Python 3.10+**: 데이터 탐색, 전처리, 추천 모델 실행을 위한 스크립트를 구성합니다. (`data_exploration.py`에서 `str | None` 형식 표기를 사용합니다.)
- **Pandas**: CSV 입출력, 샘플링, 사용자·트랙별 집계, 날짜 기준 분할, 결측값 처리 및 결과 병합에 사용합니다.
- **NumPy**: 수치형 데이터 처리, 백분위수 계산, L2 정규화와 벡터 연산에 사용합니다.
- **SciPy Sparse Matrix**: ALS 입력인 사용자-트랙 행렬을 `csr_matrix`로 저장합니다.

### Recommendation Models

- **Implicit ALS (`implicit`)**: 재생 횟수를 암시적 피드백으로 사용합니다. 코드에서는 관측된 상호작용 값에 `alpha`를 곱한 뒤 1을 더해 신뢰도 가중치를 구성하고, 64차원 잠재 요인을 학습합니다.
- **Content-Based Filtering (`scikit-learn`)**: 9개 오디오 특성을 행 단위 L2 정규화한 뒤 `NearestNeighbors(metric="cosine", algorithm="brute")`로 트랙별 최근접 이웃을 계산합니다.
- **Hybrid Ranking**: ALS 점수와 콘텐츠 유사도를 각각 열의 최댓값으로 나누어 정규화하고, 기본 가중치 `0.7 : 0.3`으로 결합해 `final_score`를 계산합니다.

### Preprocessing & Analysis

- **시간 기준 분할**: 가장 최신 연도에서 1~10월, 11월, 12월 데이터를 각각 학습·최신 DB·테스트 샘플로 저장합니다.
- **결측값 및 이상치 처리**: 학습 데이터에서 수치형 중앙값·범주형 최빈값 대체값, 1·99 백분위 윈저라이징 경계, Robust scaling 기준을 계산합니다.
- **Matplotlib**: 수치 특성 히스토그램·박스플롯과 월별·시간대별 이벤트 분포를 시각화합니다.
- **tqdm**: 콘텐츠 유사 트랙 및 ALS 사용자 추천 진행률을 표시합니다.

### 성능 관련 구현

- ALS 입력 행렬은 희소 CSR 형식으로 저장합니다.
- ALS 추천은 최대 1,024명씩 묶어 계산합니다.
- 콘텐츠 모델은 전체 트랙 간 유사도 행렬을 만들지 않고, 각 트랙의 최근접 이웃 결과만 계산합니다.
- EDA 그래프는 옵션에 따라 `eda_outputs/`에 저장할 수 있습니다.

### 설치 패키지 및 버전

| 패키지 | 버전 범위 | 용도 |
|---|---:|---|
| `implicit` | `>=0.7,<1` | ALS 협업 필터링 |
| `matplotlib` | `>=3.8,<4` | EDA 시각화 |
| `numpy` | `>=1.26,<3` | 수치 연산 |
| `pandas` | `>=2.1,<3` | CSV 및 데이터 처리 |
| `scikit-learn` | `>=1.4,<2` | 최근접 이웃 및 cosine 거리 |
| `scipy` | `>=1.11,<2` | 희소 행렬 |
| `tqdm` | `>=4.66,<5` | 진행률 표시 |

## 저장소 파일

| 파일 | 역할 |
|---|---|
| `data_exploration.py` | 데이터 구조·결측·통계·이상치·시간 분포 분석 및 그래프 저장 |
| `preprocessing.py` | 샘플링, 사용자-트랙 재생 횟수 집계, 시간 분리 및 전처리 |
| `Modeling_model_based.py` | ALS 학습 및 사용자별 추천 생성 |
| `Modeling_content_based.py` | 트랙별 유사곡 계산 |
| `Modeling_hybrid_filtering.py` | ALS와 콘텐츠 결과 결합 |
| `context_content_features.csv` | 합성 테스트 입력 데이터 |

## 설치

저장소를 내려받고 프로젝트 폴더로 이동한 뒤, 필요한 패키지를 설치합니다.

```bash
git clone https://github.com/idilla/OS-TP.git
cd OS-TP
python -m pip install --upgrade pip
python -m pip install "implicit>=0.7,<1" "matplotlib>=3.8,<4" "numpy>=1.26,<3" "pandas>=2.1,<3" "scikit-learn>=1.4,<2" "scipy>=1.11,<2" "tqdm>=4.66,<5"
```

## 실행 방법

명령은 저장소 루트에서 아래 순서대로 실행합니다. 각 모델 스크립트는 이전 단계가 생성한 CSV를 입력으로 사용합니다.

```bash
# 1) 데이터 탐색 및 그래프
python data_exploration.py

# 2) 데이터 분할 및 전처리
python preprocessing.py

# 3) ALS 사용자별 추천
python Modeling_model_based.py

# 4) 트랙별 콘텐츠 유사곡
python Modeling_content_based.py

# 5) 하이브리드 사용자 추천
python Modeling_hybrid_filtering.py
```

기본 입력·출력 파일 경로와 모델 파라미터는 각 스크립트 상단에서 변경할 수 있습니다.

## 입력 데이터

입력 파일은 저장소 루트의 `context_content_features.csv`입니다.

필수 열:

- 사용자 및 트랙: `user_id`, `track_id`
- 타임스탬프: `created_at`, `timestamp`, `time`, `ts` 중 하나
- 콘텐츠 오디오 특성: `danceability`, `energy`, `valence`, `acousticness`, `instrumentalness`, `tempo`, `loudness`, `liveness`, `speechiness`

콘텐츠 모델은 지정한 9개 특성에 결측값이 있는 행을 제외합니다. ALS 상호작용은 각 사용자·트랙 조합의 입력 행 수를 `play_count`로 집계합니다.

## 출력 파일과 데모

실행하면 다음 파일이 생성됩니다.

| 파일 | 의미 |
|---|---|
| `ml_datasets/user_track_interactions.csv` | 사용자·트랙별 재생 횟수 |
| `ml_datasets/*after_preprocessing.csv` | 분할 데이터에 학습 기준을 적용한 결과 |
| `results/als_top10_per_user.csv` | ALS 사용자별 추천 결과 |
| `results/top10_per_track_final.csv` | 기준 트랙별 콘텐츠 유사 트랙 |
| `results/hybrid_top10_per_user.csv` | ALS와 콘텐츠 점수를 결합한 사용자별 결과 |
| `eda_outputs/` | 데이터 탐색 그래프 |

최종 사용자 추천 결과는 `results/hybrid_top10_per_user.csv`입니다. Excel에서 열면 `user_id`, `track_id`, ALS `score`, 콘텐츠 `similarity`, 결합 점수 `final_score`를 확인할 수 있습니다. `top10_per_track_final.csv`는 **트랙별 비슷한 트랙 목록**으로, 사용자별 최종 추천 파일과 용도가 다릅니다.

### 하이브리드 추천 결과 예시

아래 이미지는 하이브리드 추천 결과를 스프레드시트로 확인한 화면입니다. 사용자별 추천 항목과 ALS 점수, 콘텐츠 유사도, 최종 결합 점수를 볼 수 있습니다.

<img width="770" height="788" alt="hybrid-recommendation-demo" src="https://github.com/user-attachments/assets/06185401-27d6-42d5-9c0f-9d3ea78c6d9c" />


## 모델 설정 및 재현성

- 고정 random seed: `42`
- ALS 잠재 요인: 64
- ALS 정규화: 0.1
- ALS 신뢰도 가중치: `alpha=40`
- ALS 학습 반복: 15회
- 하이브리드 점수 가중치: ALS 0.7, 콘텐츠 0.3
- 추천 개수: 사용자별 및 트랙별 Top-10

## 참고 자료

- [implicit 문서 및 소스 코드](https://github.com/benfred/implicit)
- [scikit-learn NearestNeighbors](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.NearestNeighbors.html)
- [SciPy sparse matrix](https://docs.scipy.org/doc/scipy/reference/sparse.html)
- [pandas 문서](https://pandas.pydata.org/docs/)
- [NumPy 문서](https://numpy.org/doc/)
- [Matplotlib 문서](https://matplotlib.org/stable/)
- [tqdm 문서](https://tqdm.github.io/)
