# Smartphone HAR

스마트폰의 가속도 및 자이로 센서 데이터를 활용해 걷기, 앉기, 서기를 분류하는 딥러닝 기말 프로젝트

## 기본 모델 설정

| 항목 | 설정 |
|---|---|
| 모델 | FCN |
| 입력 데이터 | 9 × 128 |
| 분류 클래스 | Walking, Sitting, Standing |
| Epoch | 30 |
| Batch Size | 64 |
| Learning Rate | 0.001 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |

## 현재 진행 상황

기본 FCN 모델과 학습 환경, 학습 결과 그래프 출력까지 구현.

추가 모델 구현 시 기존 데이터 전처리, 학습 및 검증 함수, 그래프 출력 코드 활용 가능.

## 남은 작업

추가 모델 구현 및 성능 개선 실험, 모델별 성능 비교, 최종 성능 평가 및 결과 분석.
