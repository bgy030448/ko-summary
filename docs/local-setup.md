# 한국어 핵심 요약 로컬 실행

[← README로 돌아가기](../README.md)

## 화면 실행

Python 3.12, 엔트리포인트 `app.py`, 브랜치 `main`을 사용합니다. 모델은 Git LFS로 보관하므로 먼저 Git LFS를 설치한 뒤 내려받습니다.

```sh
git lfs install
git clone https://github.com/bgy030448/ko-summary
cd ko-summary
pip install -r requirements.txt
streamlit run app.py
```

- `requirements.txt`는 CPU용 PyTorch를 설치합니다.
- 입력 문서는 서버 메모리에서 처리하며 앱이 파일에 자동 저장하지 않습니다.
- 업로드 한도는 `.streamlit/config.toml`의 `maxUploadSize = 10`(MB)입니다.

Windows에서 프로젝트 가상환경을 쓸 때는 아래처럼 실행합니다.

```powershell
.\.venv\Scripts\python.exe -m streamlit run .\app.py
```

## 노트북과 재학습

`ko_summary.ipynb`는 로컬 노트북의 코드·마크다운을 그대로 보관하고, 기존 출력과 실행 번호만 제거했습니다. Streamlit 서버에서는 노트북을 실행하거나 재학습하지 않습니다.

재학습에는 아래가 필요합니다.

- `requirements-nlp.txt` (Windows · Python 3.12 로컬 NLP 환경)
- 따로 확보한 [AI Hub 요약문 및 레포트 생성 데이터 (582)](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=582)
- 원본 기본 모델([gogamza/kobart-base-v2](https://huggingface.co/gogamza/kobart-base-v2))과 로컬 학습 환경

노트북을 위에서부터 전체 실행하면 저장 모델의 설정·입력·학습 코드와 현재 설정을 비교해, 바뀐 단계부터 다시 학습합니다. 새 결과는 `artifacts/training_runs/`에 설정별로 저장되어 기존 서비스 모델과 기록을 덮어쓰지 않습니다.

실험 기록은 MLflow로 확인합니다.

```powershell
.\.venv\Scripts\python.exe -m mlflow server --backend-store-uri sqlite:///artifacts/factual/mlflow.db --host 127.0.0.1 --port 5001 --workers 1
```

## 포함하지 않은 자료

학습·평가 원문, 정답 요약, 사례 데이터, MLflow 기록 및 개인 파일은 저장소에 포함하지 않습니다. 모델별 원본 기록은 `artifacts/`의 README와 설정 파일에 있습니다.

## 출처

- [gogamza/kobart-base-v2](https://huggingface.co/gogamza/kobart-base-v2)
- [Huffon/klue-roberta-base-nli](https://huggingface.co/Huffon/klue-roberta-base-nli)
- [AI Hub 요약문 및 레포트 생성 데이터 582](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=582)

생성 요약은 초안이며 주체·숫자·상태·핵심 내용을 원문과 대조해야 합니다.
