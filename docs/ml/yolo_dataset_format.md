# YOLO 학습 데이터 형식과 COCO 유사 라벨 변환

이 문서는 현재 `New_Sample`의 차량 파손 라벨 JSON을 YOLO detection 학습 데이터로 변환하기 위해 알아야 하는 내용을 정리한다.

핵심 용어는 다음처럼 이해하면 된다.

```text
detection = 이미지 안에서 파손 위치 + 파손 종류를 찾는 작업
bbox = 파손 위치를 표시하는 네모 박스 좌표
label = 파손 종류
YOLO = detection을 빠르게 수행하는 모델 계열
```

## 1. YOLO 학습 데이터란?

YOLO detection 학습 데이터는 이미지와 라벨 파일로 구성된다.

이미지 1장에는 같은 이름의 `.txt` 라벨 파일 1개가 대응된다.

예:

```text
0063158_sc-155544.jpg
0063158_sc-155544.txt
```

YOLO는 파일명을 기준으로 이미지와 라벨을 매칭한다.

```text
이미지 파일명 stem == 라벨 파일명 stem
```

예:

```text
0063158_sc-155544.jpg -> 0063158_sc-155544.txt
```

## 2. YOLO 라벨 파일 형식

YOLO detection 라벨 파일은 파손 1개당 한 줄을 가진다.

한 줄의 형식은 다음과 같다.

```text
class_id center_x center_y width height
```

예:

```text
2 0.685416 0.431944 0.239583 0.080556
```

각 값의 의미:

```text
class_id = 파손 종류를 숫자로 바꾼 값
center_x = bbox 중심점 x 좌표
center_y = bbox 중심점 y 좌표
width = bbox 너비
height = bbox 높이
```

중요한 점은 `center_x`, `center_y`, `width`, `height`가 픽셀 값이 아니라 이미지 크기 기준의 비율 값이라는 것이다.

즉 모든 좌표는 `0~1` 사이 값이어야 한다.

```text
0 = 이미지의 시작
1 = 이미지의 끝
```

## 3. 이미지 하나에 파손이 여러 개 있는 경우

한 이미지 안에 파손이 여러 개 있으면 `.txt` 파일에 여러 줄을 쓴다.

예:

```text
2 0.685416 0.431944 0.239583 0.080556
0 0.530208 0.593056 0.143750 0.741667
```

이 뜻은 다음과 같다.

```text
첫 번째 파손: class_id 2, 특정 bbox
두 번째 파손: class_id 0, 특정 bbox
```

현재 데이터에서는 한 이미지에 여러 파손 annotation이 있는 경우가 많다.

```text
총 이미지: 1200
총 annotation: 3798
여러 annotation을 가진 이미지: 855
```

따라서 라벨 파일 한 개에 여러 줄이 들어갈 수 있도록 변환해야 한다.

## 4. 현재 데이터의 JSON 구조

현재 `New_Sample`의 라벨 JSON은 COCO와 비슷한 구조다.

샘플:

```json
{
  "images": {
    "id": 1,
    "width": 960,
    "height": 720,
    "file_name": "0063158_sc-155544.jpg"
  },
  "annotations": [
    {
      "bbox": [543, 282, 230, 58],
      "damage": "Breakage"
    },
    {
      "bbox": [440, 160, 138, 534],
      "damage": "Scratched"
    }
  ]
}
```

학습에 필요한 핵심 필드는 다음이다.

```text
images.file_name = 연결된 이미지 파일명
images.width = 이미지 너비
images.height = 이미지 높이
annotations[].bbox = 파손 위치
annotations[].damage = 파손 종류
```

## 5. COCO 스타일 bbox와 YOLO bbox의 차이

현재 JSON의 bbox는 COCO 스타일에 가깝다.

```text
[x, y, width, height]
```

의미:

```text
x = bbox 왼쪽 위 x 좌표, 픽셀
y = bbox 왼쪽 위 y 좌표, 픽셀
width = bbox 너비, 픽셀
height = bbox 높이, 픽셀
```

YOLO는 다음 형식을 원한다.

```text
center_x center_y width height
```

의미:

```text
center_x = bbox 중심점 x 좌표, 0~1 비율
center_y = bbox 중심점 y 좌표, 0~1 비율
width = bbox 너비, 0~1 비율
height = bbox 높이, 0~1 비율
```

따라서 변환 과정은 두 단계다.

```text
1. 왼쪽 위 좌표 기반 bbox를 중심점 기반 bbox로 바꾼다.
2. 픽셀 좌표를 이미지 크기로 나누어 0~1 비율로 바꾼다.
```

## 6. bbox 변환 공식

입력:

```text
image_width
image_height
x
y
box_width
box_height
```

현재 bbox:

```text
[x, y, box_width, box_height]
```

중심점 픽셀 좌표:

```text
center_x = x + box_width / 2
center_y = y + box_height / 2
```

YOLO 비율 좌표:

```text
yolo_center_x = center_x / image_width
yolo_center_y = center_y / image_height
yolo_width = box_width / image_width
yolo_height = box_height / image_height
```

최종 라벨:

```text
class_id yolo_center_x yolo_center_y yolo_width yolo_height
```

## 7. 변환 예시 1

입력:

```text
image_width = 960
image_height = 720
bbox = [543, 282, 230, 58]
damage = Breakage
```

클래스 매핑:

```text
Breakage = 2
```

중심점 계산:

```text
center_x = 543 + 230 / 2 = 658
center_y = 282 + 58 / 2 = 311
```

YOLO 비율 좌표:

```text
yolo_center_x = 658 / 960 = 0.685416
yolo_center_y = 311 / 720 = 0.431944
yolo_width = 230 / 960 = 0.239583
yolo_height = 58 / 720 = 0.080556
```

최종 YOLO 라벨:

```text
2 0.685416 0.431944 0.239583 0.080556
```

## 8. 변환 예시 2

입력:

```text
image_width = 960
image_height = 720
bbox = [440, 160, 138, 534]
damage = Scratched
```

클래스 매핑:

```text
Scratched = 0
```

중심점 계산:

```text
center_x = 440 + 138 / 2 = 509
center_y = 160 + 534 / 2 = 427
```

YOLO 비율 좌표:

```text
yolo_center_x = 509 / 960 = 0.530208
yolo_center_y = 427 / 720 = 0.593056
yolo_width = 138 / 960 = 0.143750
yolo_height = 534 / 720 = 0.741667
```

최종 YOLO 라벨:

```text
0 0.530208 0.593056 0.143750 0.741667
```

## 9. 클래스 ID 매핑

YOLO 라벨에는 문자열을 쓰지 않고 숫자 class id를 쓴다.

현재 차량 파손 클래스는 다음처럼 매핑한다.

```text
0 = Scratched
1 = Separated
2 = Breakage
3 = Crushed
```

파이썬 코드에서는 다음처럼 표현할 수 있다.

```python
CLASS_TO_ID = {
    "Scratched": 0,
    "Separated": 1,
    "Breakage": 2,
    "Crushed": 3,
}

ID_TO_CLASS = {
    0: "Scratched",
    1: "Separated",
    2: "Breakage",
    3: "Crushed",
}
```

## 10. YOLO 데이터셋 폴더 구조

YOLO 학습용 데이터셋은 다음 구조로 만든다.

```text
datasets/damage_yolo/
  images/
    train/
    val/
    test/
  labels/
    train/
    val/
    test/
  data.yaml
```

이미지와 라벨은 같은 split에 있어야 한다.

예:

```text
datasets/damage_yolo/images/train/0063158_sc-155544.jpg
datasets/damage_yolo/labels/train/0063158_sc-155544.txt
```

검증 데이터라면:

```text
datasets/damage_yolo/images/val/0063158_sc-155544.jpg
datasets/damage_yolo/labels/val/0063158_sc-155544.txt
```

테스트 데이터라면:

```text
datasets/damage_yolo/images/test/0063158_sc-155544.jpg
datasets/damage_yolo/labels/test/0063158_sc-155544.txt
```

## 11. train, val, test의 의미

데이터는 보통 세 부분으로 나눈다.

```text
train = 모델이 학습하는 데이터
val = 학습 중 성능을 확인하는 데이터
test = 최종 확인용 데이터
```

개발자 관점으로 비유하면:

```text
train = 구현할 때 보는 예제
val = 개발 중 계속 돌리는 검증 케이스
test = 최종 릴리스 전에 보는 독립 검증 케이스
```

처음에는 다음 비율로 나누면 된다.

```text
train: 80%
val: 10%
test: 10%
```

현재 이미지가 1200장이므로 대략 다음과 같다.

```text
train: 960장
val: 120장
test: 120장
```

## 12. data.yaml

YOLO는 `data.yaml` 파일을 통해 데이터셋 정보를 읽는다.

예:

```yaml
path: datasets/damage_yolo
train: images/train
val: images/val
test: images/test

nc: 4
names:
  0: Scratched
  1: Separated
  2: Breakage
  3: Crushed
```

각 필드 의미:

```text
path = 데이터셋 루트 경로
train = train 이미지 경로
val = val 이미지 경로
test = test 이미지 경로
nc = number of classes, 클래스 개수
names = class_id와 클래스 이름 매핑
```

## 13. 변환 스크립트가 해야 할 일

나중에 작성할 `scripts/prepare_yolo_dataset.py`는 다음 일을 해야 한다.

```text
1. New_Sample 안의 JSON 파일 목록을 읽는다.
2. 각 JSON에서 images.file_name, images.width, images.height를 읽는다.
3. 대응되는 JPG 파일을 찾는다.
4. 전체 데이터를 train/val/test로 나눈다.
5. 이미지를 datasets/damage_yolo/images/{split}/ 아래에 복사한다.
6. annotations 배열을 순회한다.
7. damage 문자열을 class_id로 바꾼다.
8. bbox를 YOLO 형식으로 변환한다.
9. datasets/damage_yolo/labels/{split}/ 아래에 같은 파일명의 txt를 만든다.
10. data.yaml을 생성한다.
```

## 14. 변환 결과 검증 포인트

변환 후에는 반드시 다음을 확인해야 한다.

```text
1. 이미지 파일 개수와 라벨 txt 파일 개수가 맞는가?
2. 이미지 파일명과 라벨 파일명이 같은가?
3. 라벨 txt의 각 줄이 5개 값으로 되어 있는가?
4. class_id가 0~3 범위인가?
5. center_x, center_y, width, height가 모두 0~1 범위인가?
6. txt 한 파일에 여러 줄이 있을 수 있음을 처리했는가?
7. 라벨을 다시 이미지 위에 그렸을 때 bbox가 파손 부위와 맞는가?
```

마지막 7번이 특히 중요하다.

숫자 검증만 통과해도 변환식이 틀렸을 수 있다. 따라서 변환된 YOLO 라벨을 다시 픽셀 좌표로 되돌려 이미지 위에 그려보는 시각화 검증이 필요하다.

## 15. 4단계 완료 기준

다음을 이해하면 계획의 4번 항목은 완료다.

```text
YOLO 라벨 한 줄은 class_id center_x center_y width height 형식이다.
현재 bbox [x, y, width, height]를 YOLO bbox로 변환해야 한다.
YOLO 좌표는 픽셀이 아니라 0~1 사이 비율 값이다.
damage 문자열은 class_id 숫자로 바꿔야 한다.
이미지와 라벨 txt는 같은 파일명을 가져야 한다.
YOLO 데이터셋은 images/train, labels/train 같은 구조를 쓴다.
data.yaml은 YOLO에게 데이터셋 경로와 클래스 정보를 알려준다.
```
