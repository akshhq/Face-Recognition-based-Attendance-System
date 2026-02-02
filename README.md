# Face Recognition Attendance System

## 1️⃣ Project Overview

This project aims to implement an intelligent face recognition-based attendance system. The system captures live video frames, detects faces, and verifies identity to mark attendance. The entire process ensures accuracy, scalability, and privacy.

---

## 2️⃣ Detailed Layer-wise Architecture

### 🔹 A. Input Layer (Image Acquisition)

**Components:**
- Webcam / USB Camera
- IP Camera (optional)

**Responsibilities:**
- Capture real-time video frames
- Send frames to the processing pipeline

**Output:**
- RGB image frames

---

### 🔹 B. Face Detection Layer

**Purpose:**
- Identify where faces exist in a frame.

**Technologies:**
- Haar Cascade (fast, basic)
- HOG + SVM (balanced)
- CNN-based detector (accurate)

**Process:**
1. Frame received
2. Face bounding boxes detected
3. Non-face regions ignored

**Output:**
- (x, y, width, height) of each detected face

---

### 🔹 C. Face Preprocessing Layer

**Purpose:**
- Standardize face images for consistency.

**Steps:**
1. Crop face region
2. Resize (e.g., 160×160)
3. Normalize pixel values
4. Convert color space

**Why Needed:**
- Improves recognition accuracy
- Reduces noise

---

### 🔹 D. Face Encoding Layer (Feature Extraction)

**Purpose:**
- Convert face image → numerical representation.

**Method:**
- Deep learning model generates a unique embedding.
- Each face → vector (128-D / 512-D)

**Example:**
- Face → [0.14, -0.09, 0.33, ...]

**Storage:**
- Stored once during registration
- Reused for recognition

---

### 🔹 E. Face Recognition / Matching Layer

**Purpose:**
- Identify who the person is.

**Process:**
1. Compute distance between live encoding & stored encodings
2. Compare with threshold
3. Best match selected

**Logic:**
```python
if distance < threshold:
    Known Student
else:
    Unknown
