# 💬 NLP_20Newsgroups_RNN_Embedding_Compare

20 Newsgroups(총 18,846개 문서 / 20개 카테고리) 데이터로 텍스트 분류 모델을 만들고,
임베딩 방식(Word2Vec / FastText / GloVe)에 따라 성능이 어떻게 바뀌는지 비교한 프로젝트입니다.

이 프로젝트의 핵심은 “모델 하나 만들고 끝”이 아니라,
1) 텍스트 전처리
2) 임베딩(벡터화) 전략
3) RNN 기반 모델 설계(LSTM/GRU)
4) 학습 전략(optimizer / lr / 정규화)
이 조합이 성능에 어떤 영향을 주는지 실험으로 확인하는 것입니다.

---

## 목표
- 뉴스 문서 텍스트를 입력으로 받아 20개 카테고리 중 하나를 예측
- Word2Vec / FastText / GloVe 임베딩을 적용해 성능 비교
- 과적합/일반화 관점에서 “왜 이런 결과가 나왔는지”까지 분석
- 성능 개선 실험을 통해 baseline(0.65대) → 개선(0.73대) 점프를 달성

---

## 데이터
- `fetch_20newsgroups(subset="all", remove=("headers","footers","quotes"))`
- 헤더/푸터/인용문 제거 이유:
  - 본문과 무관한 패턴(메일 헤더/서명/인용문)이 분류를 “치팅”하거나 잡음이 될 수 있어서
  - 본문 중심의 의미 기반 분류 성능을 보고 싶어서

---

## 실험 구성
1) Baseline 비교 (공정 비교)
- 동일한 전처리/토큰화/모델 구조(LSTM)에서 임베딩만 바꿔서 비교
- Word2Vec: 우리 학습 데이터로 임베딩 학습
- FastText: subword 기반(고유명사/오타/신조어에 비교적 강할 수 있음)
- GloVe: 대규모 말뭉치로 사전학습된 전이학습 임베딩(200d)

2) 성능 개선 실험
- stratify split 적용(라벨 비율 안정화)
- 전처리 강화(1~2글자 제거 + 표제어화 lemmatization)
- 모델 개선: GRU + 양방향 정보 결합(concat) + BatchNorm + Dropout
- 학습 개선: AdamW + lr 0.001

---

## 결과 요약

Baseline (LSTM)
- Word2Vec + LSTM: Test Accuracy = 0.6552
- FastText + LSTM: Test Accuracy = 0.6599
- GloVe(200d) + LSTM: Test Accuracy = 0.6578

개선 실험 (GloVe + GRU + 전처리/학습 개선)
- Epoch 4에서 Best F1-score = 0.7367 (Acc 0.7342)
- 최고 Accuracy = 0.7353 (Epoch 5)
- 최종 classification report(주요 관찰):
  - rec.sport.hockey: F1 0.89
  - rec.sport.baseball: F1 0.87
  - rec.autos: Precision 0.48 / Recall 0.86 (과검출 성향)
  - talk.religion.misc: F1 0.48 (유사 주제 간 구분 어려움)

---

## 분석/인사이트 
- 임베딩만 바꿔서는 큰 차이가 안 날 수 있다 (0.65~0.66 근처로 비슷)
- 성능을 진짜 올린 건 “파이프라인 전체 개선”
  - stratify + 전처리 강화 + (양방향 concat) + AdamW/lr 조정 + BatchNorm/Dropout 조합이 시너지를 냄
- 특히 “양방향 정보 결합(concat)”과 “학습 안정화(BN + lr 낮춤)”이 0.66 → 0.73 점프의 핵심 기여 요인으로 보인다
- 카테고리별로 쉬운/어려운 주제가 분명히 갈린다
  - 스포츠는 강함(특징 단어가 강함)
  - 종교/정치/유사 토픽은 겹쳐서 어려움

