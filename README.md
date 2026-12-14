# 사용자 특성과 상호작용 이력을 활용한 AI 의사결정 지원 예측 (AI Advice Effectiveness Prediction)

## 1. Project Overview

사용자 특성과 AI 상호작용 이력을 활용하여 AI 조언 제공 이후 사용자의 판단 정확도가 향상되는지를 예측하는 머신러닝 프로젝트이다.

## 2. Repository Structure

```text
ML_final_25011092/
├── ai_advice_effectiveness_prediction.ipynb  # 데이터 전처리, 모델 학습 및 성능 평가 코드
├── data/
│   ├── df_all_long_ext.csv                   # 모델 학습에 사용하는 원본 데이터셋
│   ├── Variable dictionary for df_all_long_ext.pdf  # 데이터셋의 변수 정의 및 설명
│   ├── base_analysis.qmd                    # 원본 연구의 기초 통계 분석 코드
│   ├── mediation_analysis.qmd               # 원본 연구의 매개효과 분석 코드
│   └── sessionInfo.txt                       # 원본 연구의 R 실행 환경 및 패키지 정보
└── README.md                                # 프로젝트 소개 및 실행 방법 안내
```

## 3. Dataset

- File: `df_all_long_ext.csv`
- Size: 약 1.14 MB
- Source: Mendeley Data
- Samples: 1,632개 (204명의 참여자, 8개 라운드)

## 4. How to Run (Google Colab)

1. GitHub에서 `ai_advice_effectiveness_prediction.ipynb`와 `data` 폴더 내 CSV 파일을 다운로드한다.
2. Google Colab(https://colab.research.google.com/)에 접속하여 다운로드한 `.ipynb` 파일을 업로드한다.
3. Colab 왼쪽의 파일 탭에서 `data` 폴더를 생성하고, 해당 폴더에 `df_all_long_ext.csv` 파일을 업로드한다.
4. 데이터 불러오기 경로가 다음과 같은지 확인한다.

```python
data = pd.read_csv('/content/data/df_all_long_ext.csv')
```

5. 필요한 라이브러리가 설치되어 있지 않은 경우 다음 명령어를 실행한다.

```python
%pip install -q scikit-learn==1.7.2 imbalanced-learn==0.14.0 catboost xgboost lightgbm seaborn
```

6. 상단 메뉴에서 **런타임 → 모두 실행(Run all)**을 선택하여 전체 코드를 순서대로 실행한다.

## 5. Final Model

- Model: Gradient Boosting Classifier
- Class Imbalance Handling: SMOTE
- Evaluation Metrics: F1-score, ROC-AUC, Precision, Recall, Average Precision
