🚀 Windows DirectML GPU Acceleration Guide (Intel Arc & AMD)

이 저장소는 Windows 환경에서 Intel Arc GPU 또는 AMD GPU를 활용하기 위해 DirectML을 기반으로 한 AI 개발 환경(YOLOv5, TensorFlow, PyTorch) 구축 및 트러블슈팅 과정을 정리한 가이드입니다.
🧱 1. PyTorch + YOLOv5 + DirectML 환경 구축
1단계: Conda 환경 생성 및 초기 세팅
Bash

# Conda 환경 생성 및 활성화
conda create -n yolo_final_py python=3.9 -y
conda activate yolo_final_py

# 필수 패키지 설치
pip install torch-directml torch torchvision
pip install ultralytics pandas tqdm numpy==1.24.4
pip install opencv-python pillow matplotlib seaborn jupyter gitpython pyyaml psutil requests

# 필수: Microsoft Visual C++ Redistributable (2015–2022 x64) 설치 필요

2단계: YOLOv5 소스코드 및 모델 준비
Bash

git clone https://github.com/ultralytics/yolov5.git
cd yolov5
# 가중치 파일(yolov5s.pt)을 ./weights/ 폴더에 배치

3단계: DirectML 코드 수정 (중요)

yolov5/utils/torch_utils.py 파일을 수정하여 DirectML 디바이스를 인식하도록 설정합니다.

    device = torch_directml.device() 추가

    DirectML 실패 시 CPU로 폴백(Fallback)하는 로직 구현

4단계: ImportError (TryExcept) 및 순환 참조 해결

실행 중 ImportError: cannot import name 'TryExcept' 발생 시 다음 조치를 취합니다.

    경로 수정: models/common.py, utils/autoanchor.py 등에서 from utils.general import TryExcept로 명시적 수정.

    정의 이동: utils/general.py 내 TryExcept 정의를 파일 최상단으로 이동.

    Local Import: metrics.py에서는 함수 내부에서 임포트하여 순환 참조(Circular Import) 방지.

🧠 2. 실행 및 디버깅 결과
모델 추론 실행
Bash

python detect.py --weights yolov5s.pt --source data/images/kite.jpg --device dml

기대 출력 로그
Plaintext

DirectML successfully initialized on device: Intel Arc GPU
Image 1/1 data/images/kite.jpg: 416x416 done (GPU inference)
Results saved to runs/detect/exp7

🧪 3. TensorFlow & PyTorch DirectML 개별 설정
[TensorFlow-DirectML]

    가상환경: conda create -n dmltf python=3.9

    설치: ```bash pip install tensorflow-cpu==2.10 pip install tensorflow-directml-plugin pip install "numpy<1.27" # 버전 호환성 필수

    확인 코드:
    Python

    import tensorflow as tf
    gpus = tf.config.experimental.list_physical_devices('GPU')
    print(f"사용 가능한 GPU: {len(gpus)}개")

[PyTorch-DirectML 연산 테스트]
Python

import torch
import torch_directml

dml = torch_directml.device()
tensor1 = torch.tensor([1]).to(dml)
tensor2 = torch.tensor([2]).to(dml)
print("연산 결과:", (tensor1 + tensor2).item()) # 출력: 3

🧰 4. 주요 오류 해결 요약 (Troubleshooting)
문제 상황	해결 방법
NumPy 버전 충돌	pip install numpy==1.24.4 (또는 1.26.x 유지)
DLL 로드 실패	VC++ Redistributable 패키지 재설치
ImportError (TryExcept)	모든 경로를 from utils.general import ...로 통일
DML TypeError	PyTorch 2.3.1 + torch-directml 0.3.2 조합 권장
UnicodeEncodeError	로그 출력 시 이모지(Emoji) 제거
cv2 좌표 오류	core/utils.py에서 좌표값 int() 캐스팅 처리
🎯 최종 결과

    ✅ Intel Arc GPU 가속 정상 작동 확인

    ✅ YOLOv5 추론 성공 (GPU 가속 활용)

    ✅ 모든 순환 참조 및 환경 라이브러리 충돌 해결
