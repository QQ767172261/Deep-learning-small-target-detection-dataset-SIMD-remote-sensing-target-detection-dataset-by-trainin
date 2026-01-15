SIMD数据集 5000张 15类
包含15种类型的遥感地物目标以下是15类目标分辨率 1024×768![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1b46640b00574c40913dc395d64d7c67.png)


共5000张，按8:1:1比例划分为train：4000张，val：500张，test：500张。标注文件为YOLO适用的txt格式。可以直接用于模型训练。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3ceb0a026e87404aafeb8e7abbd32b5a.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eed465571c26499cb1d11567e28c70b8.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/98594110c811471d813e64f6b5888679.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9f115f7bf8be436092a8b0d05d1632cc.png)


---

### 🛰️ SIMD 遥感地物目标检测数据集 信息表

| **项目** | **详细信息** |
|---------|-------------|
| **数据集名称** | SIMD（Small and Isolated Objects in Multi-view aerial images Dataset） |
| **发布单位** | NUST（南京理工大学等） |
| **发布时间** | 2020 年 |
| **数据来源** | 航拍影像（多视角、多场景） |
| **图像总数** | **5,000 张** |
| **图像尺寸** | 多样（典型为高分辨率航拍图，如 1024×1024 或更高） |
| **空间分辨率** | 亚米级至米级（具体依航拍平台而定） |
| **任务类型** | 遥感目标检测（Object Detection） |
| **标注格式** | ✅ **TXT 格式（YOLO 水平框）**<br>✅ **COCO 格式（JSON）** |
| **标注类型** | 水平边界框（Horizontal Bounding Box） |
| **目标类别数** | **15 类** |
| **数据划分** | 按 **8:1:1** 比例划分：<br>• 训练集：4,000 张<br>• 验证集：500 张<br>• 测试集：500 张 |
| **适用模型** | - YOLO 系列：YOLOv5 / v7 / v8 / v9 / v10 / v11 / v12<br>- DETR 系列：DETR, Faster-RCNN, SSD 等通用检测器 |
| **是否可直接训练** | ✅ 是（已处理为标准格式，无需额外预处理） |
| **附加福利** | 🎁 赠送 **YOLOv11 训练权重** 与 **推理结果**<br>• mAP@50: **72.3%** |

---

### 📊 15类遥感地物目标类别表

| **编号** | **类别英文名** | **中文名称** | **说明** |
|--------|----------------|--------------|--------|
| 1 | car | 小汽车 | 普通乘用车辆 |
| 2 | truck | 卡车 | 中型货运车辆 |
| 3 | van | 厢式货车 | 封闭式运输车辆 |
| 4 | long vehicle | 长型车辆 | 如拖挂车、半挂车等超长车辆 |
| 5 | bus | 公交车 | 大型客运车辆 |
| 6 | airliner | 客机 | 大型民航客机（如波音、空客） |
| 7 | propeller aircraft | 螺旋桨飞机 | 小型螺旋桨驱动飞机 |
| 8 | trainer aircraft | 教练机 | 用于飞行训练的专用飞机 |
| 9 | chartered aircraft | 包机/公务机 | 私人飞机或商务包机 |
| 10 | fighter aircraft | 战斗机 | 军用喷气式战斗机 |
| 11 | others | 其他飞机 | 无法归类的航空器 |
| 12 | stair truck | 登机梯车 | 用于乘客上下飞机的梯车 |
| 13 | pushback truck | 牵引车 | 飞机推出时使用的牵引车辆 |
| 14 | helicopter | 直升机 | 旋翼飞行器 |
| 15 | boat | 船只 | 水面小型船只（如巡逻艇、工作船） |

> ✅ 所有类别均为“小而孤立”目标，适合测试模型对小目标的检测能力。

---

### 📁 推荐数据组织结构（YOLO/DETR 友好）

```bash
SIMD_dataset/
├── images/
│   ├── train/        # 4,000 张
│   ├── val/          # 500 张
│   └── test/         # 500 张
├── labels/
│   ├── train/        # TXT 格式标签（YOLO）
│   ├── val/
│   └── test/
├── annotations/
│   ├── instances_train.json   # COCO 格式训练集
│   ├── instances_val.json     # COCO 格式验证集
│   └── instances_test.json    # COCO 格式测试集
├── dataset.yaml       # YOLO 配置文件
└── README.md
```

---

### 🧾 `dataset.yaml` 配置文件示例

```yaml
# dataset.yaml
path: ./SIMD_dataset
train: ./images/train
val: ./images/val
test: ./images/test

# 类别数量
nc: 15

# 类别名称（按上述顺序）
names:
  - car
  - truck
  - van
  - long_vehicle
  - bus
  - airliner
  - propeller_aircraft
  - trainer_aircraft
  - chartered_aircraft
  - fighter_aircraft
  - others
  - stair_truck
  - pushback_truck
  - helicopter
  - boat
```

---

### 📊 数据集统计摘要

| 统计项 | 数量/说明 |
|--------|----------|
| 总图像数 | 5,000 张 |
| 训练集 | 4,000 张（80%） |
| 验证集 | 500 张（10%） |
| 测试集 | 500 张（10%） |
| 标注格式 | TXT（YOLO）、COCO JSON |
| 目标类型 | 小目标、孤立分布、多类别 |
| 是否水平框 | ✅ 是（非旋转框） |
| 是否支持 YOLOv11 | ✅ 是（附赠训练权重与结果） |
| 基准性能（YOLOv11） | mAP@50 = **72.3%** |

---

### ✅ 数据集核心优势

| 优势 | 说明 |
|------|------|
| ✅ **高质量航拍数据** | 来自真实航拍场景，涵盖城市、机场、港口等复杂环境 |
| ✅ **小目标挑战性强** | 专为“小而孤立”目标设计，适合评估模型小目标检测能力 |
| ✅ **双格式标注** | 支持 YOLO 和 COCO 生态，兼容性强 |
| ✅ **类别丰富** | 15 类地物，覆盖陆、空、水三域目标 |
| ✅ **开箱即用** | 已划分数据集，无需预处理，可直接训练 |
| ✅ **附赠训练成果** | 赠送 YOLOv11 权重与结果，加速项目落地 |

---

### 🎯 典型应用场景

| 应用场景 | 功能实现 |
|--------|----------|
| **智慧机场管理** | 自动识别飞机类型、地面服务车辆（登机梯车、牵引车） |
| **城市交通监控** | 检测道路车辆类型（小汽车、卡车、公交车） |
| **港口/码头监控** | 识别船只与作业车辆 |
| **军事遥感分析** | 检测战斗机、直升机等军用目标 |
| **无人机巡检** | 辅助无人机自动识别地面目标 |
| **AI模型评测** | 作为小目标检测 benchmark 数据集 |

---

### ⚠️ 作者博主使用建议

- **小目标优化**：建议使用 **YOLOv8x + 多尺度训练** 或 **DETR 变体（如Deformable DETR）**
- **数据增强**：推荐使用 Mosaic、MixUp、RandomAffine 提升小目标鲁棒性
- **评估指标**：关注 mAP@50 和小目标召回率（Recall）

---
针对你提供的 **SIMD数据集**，这是一个多类目标检测任务，包含15种类型的遥感地物目标。我们将使用YOLOv8模型进行训练，因为它支持多类别目标检测，并且可以直接使用YOLO格式的标注文件（.txt）。

### 训练前准备

首先，确保你已经设置好了Python环境和必要的库：

```bash
conda create -n simd python=3.9
conda activate simd

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118  # 根据你的CUDA版本选择合适的安装包
pip install ultralytics opencv-python matplotlib tqdm
```

### 数据结构

假设同学你的数据集按照以下结构组织：

```
simd_dataset/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── data.yaml
```

`data.yaml` 文件内容示例：

```yaml
train: ./simd_dataset/images/train  # 训练图像路径
val: ./simd_dataset/images/val      # 验证图像路径

nc: 15  # 类别数量
names: ['class_0', 'class_1', ..., 'class_14']  # 每个类别的名称
```

### 训练代码

接下来是详细的训练代码：

#### 1. 导入必要的库

```python
from ultralytics import YOLO
import torch
```

#### 2. 加载预训练模型并配置训练参数

```python
# 设置设备
device = 'cuda' if torch.cuda.is_available() else 'cpu'
print(f"Using device: {device}")

# 加载预训练的YOLOv8模型
model = YOLO('yolov8s.pt')  # 可根据需求选择不同大小的模型，如'yolov8m.pt', 'yolov8l.pt'

# 开始训练
results = model.train(
    data='simd_dataset/data.yaml',
    imgsz=640,                # 输入尺寸，可根据实际情况调整
    epochs=100,               # 训练轮数
    batch=16,                 # 批次大小，根据显存调整
    name='yolov8_simd',       # 实验名称
    project='runs/simd',      # 保存实验结果的目录
    device=device,
    workers=8,                # 数据加载线程数
    optimizer='AdamW',        # 使用AdamW优化器
    lr0=0.001,                # 初始学习率
    patience=20,              # 提早停止的耐心值
    save_period=10,           # 每隔多少轮保存一次模型
    exist_ok=True,            # 如果输出目录已存在，则不报错
    augment=True,             # 启用数据增强
    close_mosaic=10           # 最后10轮关闭Mosaic增强
)

print("✅ 训练完成！")
```

#### 3. 推理与验证

在训练完成后，可以使用训练好的模型进行推理和验证：

```python
# 加载最佳模型
model = YOLO('runs/simd/yolov8_simd/weights/best.pt')

# 在验证集上评估
metrics = model.val(
    data='simd_dataset/data.yaml',
    split='val',  # 使用验证集
    batch=16,
    imgsz=640,
    device=device,
    project='val_results',
    name='simd_val'
)

print(f"mAP@0.5: {metrics.box.map:.4f}")
print(f"mAP@0.5:0.95: {metrics.box.map50_95:.4f}")
print(f"Precision: {metrics.box.precision:.4f}")
print(f"Recall: {metrics.box.recall:.4f}")
print(f"FPS: {metrics.speed['inference']:.2f}")  # 推理速度
```

#### 4. 推理单张图片

```python
# 单图推理
results = model.predict(
    source='path/to/test_image.jpg',
    conf=0.25,  # 置信度阈值
    iou=0.45,   # NMS IOU阈值
    show=False,  # 是否显示结果
    save=True,   # 是否保存结果
    project='inference_output',
    name='single_test'
)
```

#### 5. 推理视频或摄像头输入

```python
# 视频或摄像头推理
results = model.predict(
    source=0,  # 0表示默认摄像头，也可以是视频文件路径
    show=True,  # 实时显示
    save=False,
    conf=0.25
)
```



