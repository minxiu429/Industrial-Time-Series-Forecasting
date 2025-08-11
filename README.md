# README - 工业时间序列预测项目  
# README - Industrial Time Series Forecasting Project  
# README - 산업 시계열 예측 프로젝트  

---

### 项目简介 / Project Overview / 프로젝트 개요  
本项目基于工业传感器数据，利用时间序列预测技术，预测未来时刻的传感器数值。数据模拟了真实工业环境中的传感器波动，采用机器学习（随机森林）和深度学习（LSTM）方法进行建模和预测。  
This project uses industrial sensor data to perform time series forecasting, predicting future sensor values. The dataset simulates real industrial sensor fluctuations. Both machine learning (Random Forest) and deep learning (LSTM) methods are used for modeling and prediction.  
본 프로젝트는 산업용 센서 데이터를 활용하여 시계열 예측을 수행하며, 미래 시점의 센서 값을 예측합니다. 데이터는 실제 산업 환경에서 센서 변동을 시뮬레이션합니다. 머신러닝(Random Forest)과 딥러닝(LSTM) 모델을 사용하여 예측합니다.

---

### 数据集说明 / Dataset Description / 데이터셋 설명  
- 字段：  
  - timestamp：时间戳，数据采集时间点  
  - sensor_value：传感器实时测量数值  
  - target：目标变量，表示要预测的未来传感器数值  
- 时间范围：2025-01-01，采样间隔为1分钟，共1440条数据（1天）  

- Fields:  
  - timestamp: Timestamp of data collection  
  - sensor_value: Real-time sensor measurements  
  - target: Target variable representing future sensor values to predict  
- Time range: January 1, 2025, sampled every minute, 1440 records (1 day)  

- 필드:  
  - timestamp: 데이터 수집 시간  
  - sensor_value: 실시간 센서 측정값  
  - target: 예측할 미래 센서 값  
- 시간 범위: 2025년 1월 1일, 1분 단위 샘플링, 총 1440개 데이터 (1일치)  

---

### 项目步骤 / Project Steps / 프로젝트 단계  
1. 数据加载与初步分析  
2. 缺失值和异常值检测  
3. 特征工程与数据集划分  
4. 机器学习模型（随机森林）训练与评估  
5. 基于LSTM的深度学习模型训练与评估  
6. 结果对比与可视化  

1. Load data and perform exploratory analysis  
2. Detect missing and outlier values  
3. Feature engineering and dataset splitting  
4. Train and evaluate machine learning model (Random Forest)  
5. Train and evaluate deep learning model (LSTM)  
6. Compare results and visualize outputs  

1. 데이터 불러오기 및 탐색적 분석  
2. 결측치 및 이상치 탐지  
3. 특성 엔지니어링 및 데이터셋 분할  
4. 머신러닝 모델(Random Forest) 학습 및 평가  
5. 딥러닝 모델(LSTM) 학습 및 평가  
6. 결과 비교 및 시각화  

---

### 技术栈 / Tech Stack / 기술 스택  
- Python  
- pandas, numpy  
- scikit-learn (机器学习)  
- TensorFlow / Keras (深度学习)  
- matplotlib (数据可视化)  

---

### 项目结果 / Project Results / 프로젝트 결과  
- 随机森林模型表现较好，均方误差（MSE）约为0.38，决定系数（R²）约为0.97，说明模型能较准确拟合传感器数据。  
- LSTM模型表现一般，MSE约为0.63，R²约为0.35，效果不及随机森林。  

- The Random Forest model performed well, with a mean squared error (MSE) of approximately 0.38 and R² of about 0.97, indicating good fit to the sensor data.  
- The LSTM model performed moderately, with an MSE around 0.63 and R² near 0.35, which is worse than the Random Forest.  

- Random Forest 모델은 MSE 약 0.38, R² 약 0.97로 좋은 성능을 보였으며 센서 데이터를 잘 예측함을 나타냅니다.  
- LSTM 모델은 MSE 약 0.63, R² 약 0.35로 상대적으로 성능이 떨어졌습니다.  

---

### 对LSTM模型不理想表现的猜测 / Possible Reasons for LSTM’s Moderate Performance / LSTM 모델 성능 저하 추측  
- 数据量较小（仅一天的传感器数据），深度学习模型通常需要更多样本才能发挥优势。  
- 时间序列长度较短，且使用的特征较单一（仅前一时刻的传感器值），导致LSTM无法充分捕捉复杂的时序模式。  
- 模型结构较简单，训练轮数有限，可能未达到收敛最优。  

- The dataset is relatively small (only one day of sensor data), and deep learning models generally require more data to perform well.  
- The time series length is short and the features are limited (only previous timestep sensor value), restricting LSTM’s ability to capture complex temporal patterns.  
- The model architecture is simple, and training epochs limited, possibly not enough to reach optimal convergence.  

- 데이터 양이 적음(하루치 데이터만 있음), 딥러닝 모델은 일반적으로 더 많은 데이터가 필요함.  
- 시계열 길이가 짧고, 입력 특성이 단순(이전 시점 센서 값만)하여 LSTM이 복잡한 패턴을 충분히 학습하지 못함.  
- 모델 구조가 단순하고 학습 횟수가 제한적이어서 최적화가 충분하지 않았을 가능성.  
