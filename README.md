<div align="center">

<img src="docs/images/readme-banner.svg" alt="한국어 핵심 요약 - 뉴스·보도자료의 맥락을 읽고, 하나의 요약문으로 정리합니다" width="100%">

<b>KoBART</b>로 중요한 문장을 골라 요약문을 만들고, <b>문장 관계(NLI) 모델</b>로<br>
원문이 요약을 뒷받침하는지 대조하는 마케팅·IT 기획자용 한국어 요약 도구

[![서비스 바로가기](https://img.shields.io/badge/서비스_바로가기-ko--summary--original.streamlit.app-466878?style=for-the-badge)](https://ko-summary-original.streamlit.app/)
[![로컬 실행](https://img.shields.io/badge/로컬_실행-docs-555555?style=for-the-badge)](docs/local-setup.md)

[🏆 핵심 성과](#results) · [🧩 핵심 기능](#features) · [🛠 기술 스택](#stack) · [🔁 학습 파이프라인](#pipeline) · [📚 출처·사용 범위](#sources) · [🚀 실행](#run)

</div>

<br>

<a name="results"></a>
<h2 align="center">🏆 핵심 성과</h2>

<p align="center">
  <img src="docs/images/readme-results.png" alt="핵심 성과: 중요 오류 문서 3건에서 1건, 재작성 생성기 검증 손실 2.17에서 2.06, 문서 맥락 요약 입력 4,096토큰, 요약 방식 3가지" width="100%">
</p>

<details>
<summary><b>측정 조건과 설명 보기</b></summary>

<br>

> 수치는 [`artifacts/model_release.json`](artifacts/model_release.json), [`artifacts/rewrite_generator.json`](artifacts/rewrite_generator.json), [`artifacts/factual/service_release.json`](artifacts/factual/service_release.json)에서 가져왔다. 8건 비교는 AI 보조 원문 대조이며 독립적인 사람 평가가 아니다.

- **test를 보기 전에 서비스 모델을 고정했다.** 검증 손실과 문자 LCS가 개선되고, 고정 8건의 중요 오류·핵심 누락이 늘지 않은 주제 선별 모델을 골랐다. 선택할 때 test 자료는 읽지 않았고, 고정한 뒤에 따로 평가했다.
- **고정 8건 원문 대조 결과.** 중요 오류가 있는 문서 3 → 1건, 핵심 누락 문서 7 → 6건. 유형별로는 주체 오류 2 → 1, 상태·관계 오류 1 → 0, 반복·문법 3 → 1, 숫자·날짜 오류 0 → 0건이다.
- **재작성 생성기는 일부 층만 학습했다.** 학습 256건 · 튜닝 24건으로 디코더 4·5층(18,903,552개 파라미터)만 1 epoch 학습해 튜닝 검증 손실을 2.169 → 2.056으로 낮췄다. 학습 시간은 약 95초.
- **좋아 보이는 추가 학습도 채택하지 않았다.** 학습률·epoch 비교에서 나온 후보(학습률 5e-5, 1 epoch)는 검증 손실이 조금 줄었지만 ROUGE가 낮아지고 주체 오류가 새로 생겼다. 대신 기존 생성기에 보수적인 후보 선택 정책을 붙여 개발 모드로 적용했다(개발 문서 32건 기준, 독립 최종 test 아님).
- **입력 원문은 남기지 않는다.** 첨부 문서는 메모리에서만 읽고 서버 파일로 저장하지 않는다. 가중치는 Git LFS로 보관하고, 불러올 때 SHA-256을 대조한다.
- **한계:** 576토큰을 넘는 긴 문서의 요약 성능은 아직 따로 검증하지 않았다. 문장 선별 라벨은 정답 요약과의 어절 유사도로 만든 약한 라벨이며 사람이 정한 중요도가 아니다.

</details>

<br>

<a name="features"></a>
<h2 align="center">🧩 핵심 기능</h2>

<p align="center">
  <img src="docs/images/readme-features.png" alt="핵심 기능 6가지: 문서 입력, 관계·반복 개선, 문서 맥락 요약, 기존 문단 요약, 근거 확인, 사용 전 검수" width="100%">
</p>

<details>
<summary><b>기능별 상세 설명 보기</b></summary>

<br>

> 화면은 왼쪽에 원문 입력, 오른쪽에 요약과 근거를 둔다. 요약 방식은 라디오 버튼으로 고른다.

#### 1. 문서 입력
- PDF·DOCX·TXT를 첨부하거나 본문을 붙여 넣는다. TXT는 UTF-8과 CP949를 읽는다.
- 사진 캡션, 광고·후원 표시, 관련 기사·구독 안내 같은 뉴스 부속 문구와 링크를 정리한 뒤 요약한다.
- 파일 10MB, PDF 30쪽, 본문 60,000자까지 받는다. 스캔 이미지 PDF와 표 배치는 지원하지 않는다.

#### 2. 관계·반복 개선 (기본 · 개발 중)
- 선별한 근거 문장으로 요약 후보 4개를 만들고, KLUE RoBERTa NLI로 원문 구간이 각 후보를 뒷받침하는지 점수를 매겨 고른다.
- 근거가 약하면 조건부로 다시 생성하고, 원문에 없는 연속 중복 단어를 정리한다. 정리 전 문장도 펼쳐 볼 수 있다.

#### 3. 문서 맥락 요약 (개발 중)
- 문서를 문장 단위로 나눠 KoBART 인코더로 문맥 벡터를 만들고, MLP 선별기가 중요 문장을 고른다.
- 고른 문장을 원문 순서로 되돌려 최대 480토큰의 근거로 묶은 뒤 KoBART가 하나의 요약문을 쓴다. 문서는 최대 4,096토큰까지 구간별로 읽는다.

#### 4. 기존 문단 요약 (비교용)
- 마케팅·IT 주제 자료 768건으로 미세조정한 KoBART가 한 문단(최대 576토큰)을 바로 요약한다. 빔 2, 최대 64토큰.

#### 5. 근거 확인
- 요약에 사용한 핵심 문장을 펼쳐 원문과 비교한다. 원문에 없는 숫자, 반복 표현, 원문을 그대로 옮긴 경우, 뒷받침이 불확실한 경우에는 경고를 띄운다.

#### 6. 사용 전 검수
- 주체 · 숫자 · 상태와 인과 · 핵심 사건 4항목을 체크한 뒤, 요약과 원문을 TXT로 내려받는다.

</details>

<br>

<a name="stack"></a>
<h2 align="center">🛠 기술 스택</h2>

<p align="center">
  <img src="docs/images/readme-stack.png" alt="기술 스택: KoBART, KLUE RoBERTa NLI, PyTorch, Transformers, Streamlit, MLflow, AI Hub 데이터 및 요약 흐름" width="100%">
</p>
<br>

<a name="pipeline"></a>
<h2 align="center">🔁 학습 파이프라인</h2>

<p align="center">
  <img src="docs/images/readme-pipeline.png" alt="학습 파이프라인 6단계: 데이터 준비, 토큰화, 시험·주제 학습, 검증·모델 고정, 선별기·재작성, 근거 대조·실험" width="100%">
</p>

<p align="center">전 과정은 <a href="ko_summary.ipynb"><code>ko_summary.ipynb</code></a> 한 파일에 있습니다. 공개용 노트북은 코드·마크다운을 그대로 두고 출력과 실행 번호만 지웠습니다.</p>

<br>

<a name="sources"></a>
<h2 align="center">📚 출처·사용 범위</h2>

<div align="center">

| 구분 | 출처 |
|---|---|
| 기본 요약 모델 | [gogamza/kobart-base-v2](https://huggingface.co/gogamza/kobart-base-v2) |
| 문장 관계 모델 | [Huffon/klue-roberta-base-nli](https://huggingface.co/Huffon/klue-roberta-base-nli) |
| 학습 데이터 | [AI Hub 요약문 및 레포트 생성 데이터 (582)](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=582) |

</div>

<p align="center">생성 요약은 <b>초안</b>입니다. 주체·숫자·상태·핵심 내용을 원문과 대조한 뒤 사용하세요.<br>
학습·평가 원문, 정답 요약, 사례 데이터, MLflow 기록과 개인 파일은 저장소에 포함하지 않았습니다.</p>

<br>

<a name="run"></a>
<h2 align="center">🚀 실행</h2>

<p align="center">Python 3.12에서 실행하며, 모델 가중치는 Git LFS로 내려받습니다.</p>

```sh
git lfs install
git clone https://github.com/bgy030448/ko-summary
cd ko-summary
pip install -r requirements.txt
streamlit run app.py
```

<details>
<summary><b>저장소 구성 · 재학습 보기</b></summary>

<br>

| 경로 | 내용 |
|---|---|
| `app.py` | Streamlit 추론 화면. 배포 엔트리포인트(브랜치 `main`) |
| `ko_summary.ipynb` | 데이터 준비 · 학습 · 평가 노트북(서버에서는 실행하지 않음) |
| `artifacts/kobart_domain/` | 서비스용 주제 학습 KoBART |
| `artifacts/rewrite_*` | 문장 선별기와 재작성 생성기, 각 학습 기록 |
| `artifacts/klue_nli/` | 근거 대조용 문장 관계 모델 |
| `test_news_preprocess.py` | 뉴스 전처리 테스트 |

- 재학습에는 `requirements-nlp.txt`, 따로 확보한 AI Hub 데이터, 원본 기본 모델과 로컬 학습 환경이 필요하다.
- 모델별 원본 기록은 `artifacts/`의 README와 설정 파일에 있다.
- 자세한 내용은 → [로컬 실행 문서](docs/local-setup.md)

</details>
