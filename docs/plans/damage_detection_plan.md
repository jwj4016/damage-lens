# 차량 파손 탐지 로컬 MVP 계획

이 문서는 차량 파손 이미지를 입력받아 파손 위치와 파손 종류를 찾는 시스템을 만들기 위한 작업 계획이다.

현재 목표는 API 서버를 바로 만드는 것이 아니라, 먼저 로컬에서 아래 흐름이 끝까지 동작하는지 확인하는 것이다.

```text
데이터 확인 -> YOLO 학습용 데이터 변환 -> 모델 학습 -> 로컬 추론 -> 결과 이미지/JSON 생성
```

핵심 용어는 반복해서 다음처럼 이해하면 된다.

```text
classification = 이미지 전체가 무슨 종류인지 맞히는 것
detection = 이미지 안에서 파손 위치 + 파손 종류를 찾는 것
bbox = 파손 위치를 표시하는 네모 박스 좌표
label = 파손 종류
YOLO = detection을 빠르게 해주는 모델 계열
```

## 1. 프로젝트 이해 및 목표 고정

- [ ] 1.1. 최종 목표 문장으로 정리하기
  - [ ] "이미지를 입력하면 파손 위치 bbox와 파손 타입 label을 반환한다"로 정의하기
- [ ] 1.2. ML 태스크 타입 확정하기
  - [ ] classification이 아니라 detection임을 이해하기
  - [ ] classification: 이미지 전체 라벨
  - [ ] detection: 이미지 안의 위치 + 라벨
- [ ] 1.3. 로컬 MVP 성공 기준 정하기
  - [ ] 테스트 이미지 1장을 넣는다
  - [ ] 파손 부위에 네모 박스가 그려진 이미지가 저장된다
  - [ ] 파손 타입과 confidence가 JSON으로 저장된다

## 2. 파이썬 개발 환경 준비

- [x] 2.1. Python 버전 확인
  - [x] `python3 --version`
- [x] 2.2. 가상환경 만들기
  - [x] `python3 -m venv .venv`
- [x] 2.3. 가상환경 활성화
  - [x] macOS/Linux: `source .venv/bin/activate`
- [x] 2.4. 필요한 라이브러리 설치
  - [x] `ultralytics`
  - [x] `opencv-python`
  - [x] `pillow`
  - [x] `pyyaml`
  - [x] `tqdm`
- [x] 2.5. `requirements.txt` 만들기

## 3. 현재 데이터 구조 파악

- [x] 3.1. `New_Sample` 폴더 구조 확인
  - [x] 원천 이미지 경로 확인
  - [x] 라벨 JSON 경로 확인
- [x] 3.2. 이미지와 JSON 개수 확인
  - [x] 이미지 `1200`장 확인
  - [x] JSON `1200`개 확인
  - [x] 이미지 파일명과 JSON 파일명이 1:1 매칭되는지 확인
- [x] 3.3. JSON 샘플 1개 읽어보기
  - [x] `images.file_name` 확인
  - [x] `annotations` 확인
  - [x] `annotations[].bbox` 확인
  - [x] `annotations[].damage` 확인
- [x] 3.4. 클래스 목록 정리
  - [x] `Scratched`
  - [x] `Separated`
  - [x] `Breakage`
  - [x] `Crushed`

## 4. YOLO 학습 데이터 구조 이해

참고 문서: [YOLO 학습 데이터 형식과 COCO 유사 라벨 변환](../ml/yolo_dataset_format.md)

- [x] 4.1. YOLO detection 라벨 형식 이해
  - [x] `class_id center_x center_y width height`
- [x] 4.2. bbox 변환 방식 이해
  - [x] 현재 bbox: `x, y, width, height`
  - [x] YOLO bbox: `center_x, center_y, width, height`
  - [x] YOLO 좌표는 이미지 크기 기준 `0~1` 값이라는 점 이해
- [x] 4.3. 클래스 ID 매핑 정하기
  - [x] `0 = Scratched`
  - [x] `1 = Separated`
  - [x] `2 = Breakage`
  - [x] `3 = Crushed`
- [x] 4.4. YOLO 데이터셋 폴더 구조 정하기
  - [x] `datasets/damage_yolo/images/train`
  - [x] `datasets/damage_yolo/images/val`
  - [x] `datasets/damage_yolo/images/test`
  - [x] `datasets/damage_yolo/labels/train`
  - [x] `datasets/damage_yolo/labels/val`
  - [x] `datasets/damage_yolo/labels/test`

## 5. 데이터 변환 스크립트 작성

- [ ] 5.1. `scripts/prepare_yolo_dataset.py` 만들기
- [ ] 5.2. JSON 파일 목록 읽기
- [ ] 5.3. 각 JSON과 대응되는 이미지 찾기
- [ ] 5.4. train/val/test로 나누기
  - [ ] 예: `80% / 10% / 10%`
- [ ] 5.5. 이미지 파일 복사하기
- [ ] 5.6. JSON annotation을 YOLO txt 라벨로 변환하기
  - [ ] `damage`를 `class_id`로 변환
  - [ ] `bbox`를 YOLO 좌표로 변환
  - [ ] 한 이미지에 annotation이 여러 개면 txt 한 파일에 여러 줄 쓰기
- [ ] 5.7. `data.yaml` 생성하기
  - [ ] train 이미지 경로
  - [ ] val 이미지 경로
  - [ ] 클래스 개수 `nc: 4`
  - [ ] 클래스 이름 목록
- [ ] 5.8. 변환 결과 검증하기
  - [ ] 이미지 수와 라벨 수가 맞는지 확인
  - [ ] 라벨 txt 파일 몇 개 열어보기
  - [ ] YOLO 좌표가 `0~1` 범위인지 확인

## 6. 변환된 라벨 시각화 검증

- [ ] 6.1. `scripts/visualize_yolo_label.py` 만들기
- [ ] 6.2. YOLO txt 라벨을 다시 픽셀 bbox로 되돌리기
- [ ] 6.3. 원본 이미지 위에 bbox 그리기
- [ ] 6.4. 파손 타입 텍스트 표시하기
- [ ] 6.5. 결과 이미지를 `outputs/label_check/`에 저장하기
- [ ] 6.6. 사람이 직접 열어보고 bbox가 실제 파손 위치와 맞는지 확인하기

## 7. YOLO 모델 학습

- [ ] 7.1. `scripts/train_yolo.py` 만들기
- [ ] 7.2. 작은 모델로 시작하기
  - [ ] 예: `yolov8n.pt` 또는 `yolo11n.pt`
- [ ] 7.3. 낮은 epoch로 먼저 테스트 학습하기
  - [ ] 예: `epochs=3`
- [ ] 7.4. 학습이 정상적으로 끝나는지 확인하기
- [ ] 7.5. 결과 폴더 확인하기
  - [ ] `runs/detect/train`
  - [ ] `best.pt`
  - [ ] `last.pt`
- [ ] 7.6. baseline 학습 늘리기
  - [ ] 예: `epochs=30`
- [ ] 7.7. 학습 결과 지표 확인하기
  - [ ] mAP
  - [ ] precision
  - [ ] recall

## 8. 로컬 추론 스크립트 작성

- [ ] 8.1. `scripts/predict_yolo.py` 만들기
- [ ] 8.2. 학습된 `best.pt` 모델 로드하기
- [ ] 8.3. 테스트 이미지 1장 입력받기
- [ ] 8.4. 모델 추론 실행하기
- [ ] 8.5. 추론 결과에서 bbox, label, confidence 추출하기
- [ ] 8.6. 이미지 위에 bbox와 label 그리기
- [ ] 8.7. 결과 이미지 저장하기
  - [ ] `outputs/predictions/result.jpg`
- [ ] 8.8. 결과 JSON 저장하기
  - [ ] `outputs/predictions/result.json`

## 9. 결과 포맷 설계

- [ ] 9.1. 로컬 JSON 결과 구조 정하기
- [ ] 9.2. API 응답으로 그대로 쓸 수 있게 설계하기
- [ ] 9.3. 예시 구조 만들기

```json
{
  "image": {
    "inputPath": "sample.jpg",
    "outputPath": "outputs/predictions/sample_result.jpg"
  },
  "damages": [
    {
      "type": "Scratched",
      "confidence": 0.91,
      "bbox": {
        "x": 120,
        "y": 80,
        "width": 300,
        "height": 90
      }
    }
  ]
}
```

## 10. 로컬 MVP 검증

- [ ] 10.1. test 이미지 여러 장으로 추론하기
- [ ] 10.2. bbox가 파손 근처에 그려지는지 확인하기
- [ ] 10.3. label이 납득 가능한지 확인하기
- [ ] 10.4. confidence 기준값 정하기
  - [ ] 예: `0.25` 미만은 버리기
- [ ] 10.5. 실패 케이스 모으기
  - [ ] bbox가 엉뚱한 곳에 생긴 이미지
  - [ ] 파손 타입을 틀린 이미지
  - [ ] 파손을 못 찾은 이미지

## 11. API 서버 준비 전 설계

- [ ] 11.1. FastAPI 사용 여부 결정
- [ ] 11.2. API endpoint 설계
  - [ ] `POST /damage-detection`
- [ ] 11.3. 요청 형식 정하기
  - [ ] multipart image upload
- [ ] 11.4. 응답 형식 정하기
  - [ ] annotated image
  - [ ] damage label JSON
- [ ] 11.5. 결과 이미지를 어떻게 반환할지 결정
  - [ ] base64로 응답
  - [ ] 파일 저장 후 URL 반환
  - [ ] object storage에 업로드 후 URL 반환

## 12. 이후 개선 과제

- [ ] 12.1. 정상 차량 이미지 추가 여부 검토
  - [ ] 파손 있음/없음 판단까지 하려면 필요
- [ ] 12.2. 데이터 불균형 확인
  - [ ] `Scratched`가 많고 `Crushed`가 적음
- [ ] 12.3. 더 긴 학습 진행
- [ ] 12.4. segmentation으로 확장 검토
  - [ ] bbox보다 정확한 파손 영역 표시
- [ ] 12.5. 운영 서버 배포 구조 검토
  - [ ] 모델 파일 관리
  - [ ] GPU/CPU 추론 성능
  - [ ] 요청당 처리 시간
  - [ ] 이미지 저장 정책

## 다음 작업

우선 다음에 할 일은 **2번 파이썬 환경 준비**와 **3번 데이터 구조 파악**이다.

그 다음부터 `prepare_yolo_dataset.py`를 직접 작성하면서 현재 JSON 라벨을 YOLO가 학습할 수 있는 구조로 변환한다.
