# 🚶 People Entry/Exit Counter using Computer Vision


An accurate **people counting system** that tracks individuals crossing defined lines in video streams. Built with YOLOv8 for detection and DeepSORT for multi-object tracking, this system can count both vertical and horizontal movements with high accuracy.

---


## ✨ Features

### Core Capabilities
- ✅ **Real-time Person Detection** using YOLOv8
- ✅ **Multi-Object Tracking** with DeepSORT
- ✅ **Bidirectional Counting** (Entry/Exit)
- ✅ **Duplicate Prevention** (each person counted once)
- ✅ **Trajectory Visualization** (movement paths)
- ✅ **Two Counting Modes**:
  - **Horizontal Line**: Counts UP/DOWN movement
  - **Vertical Line**: Counts LEFT/RIGHT movement

### Advanced Features
- 🎯 Trajectory-based crossing detection
- 🔄 Handles occlusions and overlapping people
- 📊 Real-time count display
- 🎨 Color-coded visualization (Green=Entry, Red=Exit)
- 💾 Exports annotated videos
- ⚡ Optimized for real-time processing

---

## 🎥 Demo

### Horizontal Line (Vertical Movement)
```
          ↑ UP (Exit)
    =====================  ← Counting line
          ↓ DOWN (Entry)
```
[![Demo Output](results/Horizontal_Movement/demo_preview.png)](results/Vertical_Movement/1.mp4)




**Use Cases**: Doorways, Staircase traffic, Vertical entrances



### Vertical Line (Horizontal Movement)
```
    ←                |              →
    LEFT             |             RIGHT
    (Exit)           |            (Entry)
                     |  
         Counting line ↑
```

**Use Cases**: Side entrances, Corridors, Store aisles, Gates

[![Demo Output](results/Horizontal_Movement/demo_preview.png)](results/Horizontal_Movement/2.mp4)



---

## 🔍 How It Works

### Processing Pipeline

```
Video Input
    ↓
┌─────────────────────┐
│  YOLOv8 Detection   │  ← Detect people in each frame
└─────────────────────┘
    ↓
┌─────────────────────┐
│  DeepSORT Tracking  │  ← Maintain consistent IDs
└─────────────────────┘
    ↓
┌─────────────────────┐
│ Trajectory Analysis │  ← Record movement paths
└─────────────────────┘
    ↓
┌─────────────────────┐
│ Crossing Detection  │  ← Detect line crossings
└─────────────────────┘
    ↓
┌─────────────────────┐
│  Count & Visualize  │  ← Update counters & display
└─────────────────────┘
    ↓
Annotated Video Output
```

### Algorithm Overview

1. **Detection Phase**: YOLOv8 identifies all persons in the frame
2. **Tracking Phase**: DeepSORT assigns and maintains unique IDs
3. **Trajectory Phase**: Records centroid positions over time
4. **Analysis Phase**: Determines if person crossed the counting line
5. **Counting Phase**: Updates entry/exit counters (prevents duplicates)
6. **Visualization Phase**: Draws bounding boxes, trajectories, and counts

---




---

## 🚀 Usage

### Quick Start (Jupyter Notebook)

1. **Open the notebook**:
```bash
jupyter notebook notebook_final_.ipynb
```

2. **Update video path** in the processing cell:
```python
video_path = '/path/to/your/video.mp4'
```

3. **Run all cells** to process the video

### Command Line Usage (Python Script)

```bash
# For horizontal line (UP/DOWN counting)
python count_vertical.py --video input.mp4 --output output.mp4 --line-pos 0.5

# For vertical line (LEFT/RIGHT counting)
python count_horizontal.py --video input.mp4 --output output.mp4 --line-pos 0.5
```

### Python API Usage

```python
from people_counter import TrajectoryBasedCounter
import cv2
from ultralytics import YOLO

# Initialize
model = YOLO('yolov8s.pt')
counter = TrajectoryBasedCounter(line_position='vertical', offset_percent=0.5)

# Process video
cap = cv2.VideoCapture('input.mp4')
counter.set_line(frame_width, frame_height)

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break
    
    # Detect and track
    results = model(frame, classes=[0])
    # ... tracking code ...
    
    # Update counter
    counter.add_detection(track_id, centroid)
    crossing = counter.check_crossing_immediate(track_id)
    
    # Draw visualization
    counter.draw_line(frame)
    counter.draw_trajectory(frame, track_id)

# Get final counts
entry_count, exit_count = counter.entry_count, counter.exit_count
print(f"Entries: {entry_count}, Exits: {exit_count}")
```

---


## 🧮 Algorithm Details

### 1. Trajectory-Based Counter (Horizontal Line)

**Purpose**: Count vertical movement (UP/DOWN)

**Algorithm**:
1. Records centroid positions for each tracked person
2. Categorizes positions as "above" or "below" the line
3. Requires minimum trajectory length (10 frames)
4. Detects crossing when:
   - Person starts above line
   - Ends below line (or vice versa)
   - Has ≥3 positions on each side
   - Movement distance > threshold

**Parameters**:
- `max_trajectory_length`: 100 frames
- `min_trajectory_length`: 10 frames
- `crossing_threshold`: ±5 pixels
- `min_perpendicular_distance`: 15 pixels

**Pros**: Robust to noise, handles brief occlusions  
**Cons**: Requires longer observation time

---

### 2. Simple Line Crossing (Vertical Line)

**Purpose**: Count horizontal movement (LEFT/RIGHT)

**Algorithm**:
1. Uses **cross-product method** to determine side of line
2. Stores last 10 positions for each person
3. Detects crossing when:
   - First position on one side
   - Last position on opposite side
   - ≥2 positions on each side

**Math**: 
```
line_vector = line_end - line_start
point_vector = point - line_start
cross_product = line_vector × point_vector

If cross_product > 0: Right side
If cross_product < 0: Left side
```

**Pros**: Fast, mathematically accurate, simple  
**Cons**: Less robust to rapid ID switches

---

## ⚙️ Configuration

### Counter Parameters

```python
# Horizontal Line Counter
counter = TrajectoryBasedCounter(
    line_position='horizontal',    # 'horizontal' or 'vertical'
    offset_percent=0.5             # 0.0 (top/left) to 1.0 (bottom/right)
)

# Tuning parameters
counter.min_trajectory_length = 10    # Frames needed before counting
counter.crossing_threshold = 5        # Pixels of buffer around line
counter.min_perpendicular_distance = 15  # Minimum movement distance
```

### Detection & Tracking Settings

```python
# YOLO Detection
conf_threshold = 0.5    # Confidence threshold (0.0-1.0)
classes = [0]          # 0 = person in COCO dataset

# DeepSORT Tracking
max_age = 30           # Frames to keep track without detection
n_init = 3            # Frames needed to confirm track
max_iou_distance = 0.7  # IOU threshold for matching
```

### Video Processing

```python
# Input/Output
video_path = 'input.mp4'
output_path = 'output.mp4'
display_live = True     # Show processing in real-time
save_video = True       # Save annotated video
```

---

## 📊 Results

### Performance Metrics

| Metric | Value | Conditions |
|--------|-------|------------|
| **Accuracy** | >95% | Clear view, good lighting |
| **Accuracy** | 85-90% | Moderate occlusions |
| **Accuracy** | 70-80% | Crowded scenes |
| **FPS** | 25-30 | GPU (CUDA) |
| **FPS** | 10-15 | CPU only |
| **False Positives** | <2% | Proper threshold tuning |
| **False Negatives** | <5% | With lost track handling |

### Test Cases

**Video 1**: Doorway entrance (Horizontal Line)
- Total people: 15
- Detected: 15
- Accuracy: 100%
- Entry: 8, Exit: 7

**Video 2**: Corridor passage (Vertical Line)
- Total people: 23
- Detected: 22
- Accuracy: 95.7%
- Right: 12, Left: 10

### Comparison with Baseline

| Method | Accuracy | Speed | Complexity |
|--------|----------|-------|------------|
| Simple centroid | 75% | Fast | Low |
| **Our Trajectory** | **95%** | Medium | Medium |
| Zone-based | 92% | Slow | High |
| Deep learning E2E | 98% | Very Slow | Very High |

---


### Technologies Used
- **YOLOv8** by Ultralytics - State-of-the-art object detection
- **DeepSORT** - Robust multi-object tracking algorithm
- **OpenCV** - Computer vision library
- **PyTorch** - Deep learning framework

