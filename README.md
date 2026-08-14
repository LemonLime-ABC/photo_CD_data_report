# Photo CD 예측 프로젝트

포토리소그래피 공정 데이터로부터 **CD(Critical Dimension, 선폭)를 예측**하는 모델과
Streamlit 웹앱입니다.

## 파일 구성
| 파일 | 설명 |
|---|---|
| `app.py` | **Streamlit 앱** — CD 없는 공정 CSV 업로드 → CD 예측·다운로드 |
| `cd_model.joblib` | 학습된 전처리+XGBoost 파이프라인 |
| `cd_preprocessing.py` | 공통 전처리 모듈 (모델 로드에 필수, 같은 폴더 필요) |
| `predict_cd.py` | CLI 예측 스크립트 |
| `phase5_6_model.py` | 모델 학습·교차검증 재현 스크립트 |
| `phase1_3_eda.py`, `phase3_viz.py`, `phase6_viz.py` | EDA/시각화 재현 스크립트 |
| `requirements.txt` | 의존 패키지 |
| `plan.md`, `phase1_3_report.md`, `phase5_6_report.md` | 계획서 & 분석 리포트 |
| `figs/` | 분석·성능 시각화 이미지 |

## 실행 방법

### 1) 환경 준비 (최초 1회)
```bash
pip install -r requirements.txt
```

### 2) 웹앱 실행
```bash
streamlit run app.py
```
브라우저가 자동으로 열립니다. **CD가 없는 공정 데이터 CSV**(예: `holdout_features.csv`)를
업로드하면 CD 예측 결과와 시각화가 표시되고, CSV로 다운로드할 수 있습니다.

> ⚠️ `app.py`, `cd_model.joblib`, `cd_preprocessing.py` 는 **같은 폴더**에 있어야 합니다.

### 3) 명령줄로 예측 (선택)
```bash
python predict_cd.py 입력.csv 출력.csv
```

## 입력 데이터 형식
아래 공정 컬럼이 있어야 합니다 (CD 컬럼 `resist_line_cd_nm` 은 없어도 됨 — 예측 대상):
- 범주형: `tool_id`, `pr_tone`
- 수치형: `exposure_dose_mj_cm2`, `normalized_dose_pct`, `focus_um`,
  `coat_thickness_nm`, `softbake_temp_c`, `peb_temp_c`, `develop_time_s`,
  `developer_concentration_pct`, `field_x`, `field_y`

결측치·범위 밖 이상치는 파이프라인이 자동으로 대치·처리합니다.

## 모델 성능 (5-Fold 교차검증)
- 채택 모델: **XGBoost**
- **MAE ≈ 1.0 nm**, **R² ≈ 0.67** (CD 평균 50nm, std 2.9nm 기준)
- 주요 영향 인자: `pr_tone`(감광제 톤) > `tool_id`(장비) > `exposure_dose`(노광량)

## 재학습 방법
`train.csv` 를 갱신한 경우:
```bash
python phase1_3_eda.py      # 중복 제거본(train_dedup.csv) 생성
python phase5_6_model.py    # 재학습 → cd_model.joblib 갱신
```
