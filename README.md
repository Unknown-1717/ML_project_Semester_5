# Closed-Loop Grasp Control and Force-Based Adaptation of a Prosthetic Hand Using ROS 2

## 1. Project Overview

This project focuses on developing an intelligent robotic/prosthetic hand capable of performing object-specific grasping using computer vision, machine learning and closed-loop feedback control.

A camera captures hand and object information, which is processed using MediaPipe and OpenCV. The system uses a preprocessed grasp dataset to obtain suitable finger-angle configurations for different objects. These target angles are converted into servo motor positions and transmitted to an Arduino-based motor control system.

Camera-based feedback is then used to compare the actual finger positions with the desired positions and perform corrective movements.

The current prototype controls four fingers: index, middle, ring and pinky. The thumb is tracked by the vision system but is not motor-controlled.

## 2. Objectives

- Develop a camera-based hand tracking system.
- Extract finger angles using MediaPipe hand landmarks.
- Build an object-specific grasp configuration lookup from recorded grasp data.
- Control multiple servo motors using an Arduino and PCA9685 PWM driver.
- Implement closed-loop visual feedback for finger-position correction.
- Evaluate grasp positioning using OpenCV-based object detection and geometric checks.

## 3. System Architecture

The system consists of the following major stages:

1. Camera acquisition
2. Hand landmark detection
3. Finger-angle calculation
4. Object-specific grasp configuration selection
5. Servo position conversion
6. Motor actuation
7. Visual feedback and correction
8. Grasp status evaluation

### System Workflow

```text
        Camera Input
             |
             v
     MediaPipe Hand Detection
             |
             v
     Finger Angle Calculation
             |
             v
      Object Name Input
             |
             v
    Preprocessed Excel Dataset
             |
             v
     Median Target Angles
             |
             v
    Servo Position Conversion
             |
             v
       Python Serial Link
             |
             v
         Arduino UNO
             |
             v
         PCA9685
             |
             v
       Servo Motors
             |
             v
        Robotic Hand
             |
             v
     Camera-Based Feedback
             |
             v
    Angle Comparison and
       Correction
             |
             v
       Grasp Evaluation
```

## 4. Hardware Components

| Component | Function |
|---|---|
| Camera | Captures hand and object information |
| Arduino UNO | Receives motor commands from Python |
| PCA9685 | Generates PWM signals for servo control |
| MG996R Servo Motors (4) | Actuate the four fingers |
| Buck Converter | Provides regulated servo power |
| Robotic Hand Structure | Mechanical finger and tendon mechanism |
| External 5 V Supply | Powers the servo motors |

### Servo Channel Configuration

| Finger | PCA9685 Channel | Open Position | Closed Position |
|---|---:|---:|---:|
| Index | 1 | 0° | 100° |
| Middle | 3 | 55° | 155° |
| Ring | 4 | 0° | 120° |
| Pinky | 2 | 115° | 170° |

The servo positions are calibrated according to the mechanical limits of the individual fingers.

## 5. Software and Technologies

| Technology | Application |
|---|---|
| Python | Main application and integration |
| MediaPipe | Hand landmark detection |
| OpenCV | Image processing and object outline detection |
| NumPy | Numerical operations |
| Pandas | Dataset processing |
| Scikit-learn | Machine learning and Random Forest implementation |
| Arduino IDE | Microcontroller programming |
| PySerial | Serial communication |
| PCA9685 Library | Servo PWM control |

## 6. Machine Learning and Computer Vision

### 6.1 MediaPipe Hands

MediaPipe Hands is used to detect and track 21 landmarks on the human hand.

The landmark coordinates are used to calculate finger angles, providing information about the hand posture and grasp configuration.

### 6.2 Object-Specific Grasp Configuration

The system uses an Excel dataset containing previously recorded grasp samples.

For a selected object, successful grasp samples are retrieved and the median angles of the index, middle, ring and pinky fingers are calculated.

These median values provide the target grasp configuration for the robotic hand.

### 6.3 Random Forest Classifier

The original advanced grasp-analysis code includes a Random Forest model for grasp-success prediction.

It uses grasp-related features to estimate the probability of a successful grasp.

This model is separate from the median-based target-angle lookup used in the current integrated execution workflow.

### 6.4 OpenCV Object Detection

OpenCV is used to process camera frames and identify the object's outline within a defined image region.

Geometric checks are used to evaluate finger positioning and possible contact with the object.

## 7. Dataset Preprocessing

The grasp dataset is stored in an Excel workbook named:

`object_angle_dataset.xlsx`

### Dataset Features

The dataset contains information such as:

- Object type
- Grasp success status
- Thumb angle
- Index finger angle
- Middle finger angle
- Ring finger angle
- Pinky finger angle
- Distances between adjacent fingertips
- Wrist coordinates
- Handedness

### Preprocessing Steps

1. Load the Excel dataset using Pandas.
2. Standardise column names and object labels.
3. Remove records with missing object names.
4. Retain only successful grasp samples.
5. Convert finger-angle values into numeric format.
6. Remove incomplete samples.
7. Validate finger angles within the 0°–180° range.
8. Group samples according to object type.
9. Calculate median angles for the four motor-controlled fingers.

### Preprocessing Output

The final output is an object-to-angle lookup table containing one target angle for each motor-controlled finger per object.

## 8. Closed-Loop Control

The system uses camera-based visual feedback to correct finger positioning.

The control process consists of:

1. Retrieve target finger angles from the dataset.
2. Convert target angles into corresponding servo positions.
3. Send motor commands through serial communication.
4. Capture the robotic hand using the camera.
5. Calculate actual finger angles using hand landmark detection.
6. Compare actual and target angles.
7. Generate bounded corrections when the difference exceeds the allowed tolerance.
8. Repeat the process until the target configuration is reached or the correction limit is reached.

This allows the system to compensate for differences between the desired and actual finger positions.

**Note:** The current prototype uses visual and geometric grasp checks. It does not yet implement force-sensor-based adaptation.

## 9. Communication Protocol

Python communicates with the Arduino UNO through serial communication.

The motor command format is:

```text
MOVE,<finger>,<angle>
```

Example:

```text
MOVE,index,50
```

The Arduino responds with:

```text
ACK,index,50
DONE,index,50
```

- `ACK` indicates that the command has been received.
- `DONE` indicates that the motor movement has completed.

The motors are operated sequentially to reduce simultaneous power demand.

## 10. Installation

### Requirements

- Python 3.13 (or a compatible Python version with the required packages)
- Arduino IDE
- Webcam or compatible camera
- Arduino UNO
- PCA9685 servo driver
- Four MG996R servo motors

### Install Python Dependencies

Open a terminal and execute:

```bash
pip install opencv-python mediapipe numpy pandas openpyxl xlsxwriter pyserial scikit-learn
```

## 11. Project Structure

```text
robotic_hand_project/
│
├── robotic_hand_manual_object_control.py
├── object_angle_dataset.xlsx
├── README.md
│
└── Arduino/
    └── servo_controller.ino
```

The Excel dataset must be in the same directory as the Python program unless the dataset path is changed in the code.

## 12. Execution

### Step 1: Upload Arduino Code

- Connect the Arduino UNO to the computer.
- Upload the servo-control sketch using Arduino IDE.
- Ensure that the PCA9685 and servo power connections are correct.
- Close the Arduino Serial Monitor before running the Python program.

### Step 2: Start the Python Program

Navigate to the project directory and execute:

```bash
python robotic_hand_manual_object_control.py
```

### Step 3: Select the Object

Enter the name of the object when prompted.

The program retrieves the corresponding median grasp angles from the Excel dataset.

### Step 4: Confirm Motor Movement

The program displays the target configuration and asks for confirmation before sending physical motor commands.

### Step 5: Visual Feedback

The camera detects the robotic hand and estimates actual finger angles.

If the finger positions differ from the target configuration, corrective motor commands are generated within configured limits.

## 13. Expected Output

The system displays:

- Available objects in the dataset
- Selected object
- Target finger angles
- Servo movement status
- Live hand landmark tracking
- Actual finger angles
- Object outline
- Grasp evaluation status

## 14. Limitations

- The current prototype controls four fingers; the thumb is not motor-controlled.
- Object identification currently requires manual object-name input.
- Target grasp angles depend on the quality and variety of the recorded dataset.
- Servo-angle conversion requires physical calibration.
- Camera-based geometric checks do not directly measure gripping force.
- The Random Forest grasp-success model is available in the original advanced code but is not verified as part of the current integrated execution workflow.
- The current system does not yet implement force-based adaptive grasping.

## 15. Future Improvements

- Integrate an automatic object classification model.
- Add force-sensitive resistors (FSRs) for grip-force measurement.
- Implement force-based grasp adaptation.
- Integrate ROS 2 nodes, topics, services and actions for modular control.
- Develop a Gazebo simulation of the robotic hand.
- Improve grasp generalisation using a larger and more diverse dataset.
- Integrate real-time grasp-success prediction into the control loop.
- Extend actuation to the thumb for more complex grasp configurations.

## 16. Conclusion

This project demonstrates an integrated approach to robotic grasp control using computer vision, machine learning techniques, dataset-based grasp configuration selection and closed-loop feedback.

By combining hand landmark detection, object-specific target angles, servo actuation and visual feedback, the prototype aims to achieve more consistent and adaptable object grasping.

The system provides a foundation for future development of intelligent prosthetic and robotic manipulation systems.
