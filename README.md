# Smart Traffic Management System for Ambulance Priority

## Project Summary

The Smart Traffic Management System is an innovative solution designed to prioritize ambulances in traffic using advanced audio and visual detection technologies. By dynamically adjusting traffic signals, the system ensures ambulances receive a clear path, enhancing public safety and minimizing traffic disruptions.

## Objective

The primary goal of this project is to create an intelligent traffic management system that detects and prioritizes ambulances, ensuring they can navigate through traffic efficiently and safely.

## How It Works

1. **Ambulance Detection:**
   - **Audio Sensor:** Utilizes real-time sound analysis to detect the distinct sound of an ambulance siren.
   - **CCTV Camera:** Employs image recognition to confirm the presence of an ambulance.

2. **Signal Overdrive Activation:**
   - Once verified by both systems, traffic lights enter an overdrive state to prioritize the ambulance.
   - **Safety Alert:** A 5-second red signal is displayed at all intersections to alert vehicles and pedestrians before changing lights.

3. **Traffic Control Mechanism:**
   - The system turns the ambulance's route green while switching other signals to red, creating a clear path.
   - After the ambulance exits the camera range, an additional 5 seconds of green is provided for any following emergency vehicles.

4. **Handling Out-of-Range Ambulances:**
   - If the ambulance is behind the camera range, the system uses audio cues and predictive algorithms to anticipate its approach and preemptively adjust signals.

## Technologies Used

- **Audio Sensors:** For detecting ambulance sirens with real-time sound analysis.
- **Computer Vision (OpenCV/YOLO):** Image recognition via traffic cameras to accurately identify ambulances.
- **Machine Learning:** Enhances detection accuracy using a large dataset of ambulance images and siren sounds.
- **Microcontrollers (Raspberry Pi/Arduino):** Processes sensor inputs and controls the traffic lights.
- **IoT Integration:** Facilitates real-time communication between traffic signals and detection units.
- **Predictive Algorithms:** Estimates ambulance arrival and adjusts traffic flow accordingly.

## Business Development Focus

- **Affordable Precision:** Replaces expensive sensors with low-cost alternatives while maintaining high accuracy.
- **Big Data Utilization:** Leverages large datasets to improve recognition accuracy across diverse environments.
- **Scalability:** Designs a system adaptable for multiple cities and intersections.
- **Emergency Convoy Support:** Provides extra time for vehicles following the ambulance.
- **Market Innovation:** Delivers cost-effective, intelligent traffic solutions for smart city initiatives.

## Tagline

"Smart Signals, Faster Response – Saving Lives, One Green Light at a Time."

## Project Structure

```
Ambulance-Prioritized-Traffic-System/
├── dataset/           # Training dataset for ambulance detection
├── in_footages/       # Input video files for testing
├── out_footages/      # Output processed video files
├── data.yaml         # Dataset configuration file
├── predict.py        # Main ambulance detection script
├── predict1.py       # Alternative detection script
├── predict2.py       # Alternative detection script
├── predict3.py       # Alternative detection script
├── train.py          # Model training script
├── yolov8n.pt        # Pre-trained YOLOv8 model weights
├── requirement.txt   # Python dependencies
└── README.md         # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.7 or higher
- Webcam or video files for ambulance detection
- GPU support (optional, for faster processing)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Ambulance-Prioritized-Traffic-System
   ```

2. Install required dependencies:
   ```bash
   pip install -r requirement.txt
   ```

### Procedure Process

#### Step 1: Dataset Preparation
1. Ensure the `dataset/` folder contains properly labeled ambulance images
2. Update `data.yaml` with correct dataset paths:
   ```yaml
   path: /path/to/your/dataset
   train: train
   val: valid
   test: test
   nc: 1
   names: ['ambulance']
   ```

#### Step 2: Model Training (Optional)
1. If you want to train a custom model:
   ```bash
   python train.py
   ```
2. The trained model weights will be saved for inference

#### Step 3: Ambulance Detection
1. Place input videos in the `in_footages/` directory
2. Update the video paths in the prediction scripts:
   - Modify `video_path` in `predict.py` to point to your input video
   - Modify `video_path_out` for output location
   - Update `model_path` to your trained model or use the provided `yolov8n.pt`

3. Run the detection:
   ```bash
   python predict.py
   ```

#### Step 4: Results Analysis
1. Processed videos with ambulance detection will be saved in `out_footages/`
2. Review detection accuracy and confidence scores
3. Adjust the `threshold` value in the script if needed (default: 0.5)

### Configuration

#### Model Configuration
- **Detection Threshold**: Adjust `threshold` in prediction scripts (0.0-1.0)
- **Model Path**: Update `model_path` to use custom trained models
- **Video Input/Output**: Modify paths in prediction scripts as needed

#### System Requirements
- **Minimum**: 4GB RAM, CPU-based processing
- **Recommended**: 8GB+ RAM, NVIDIA GPU with CUDA support

### Usage Examples

#### Basic Detection
```bash
# Run ambulance detection on default video
python predict.py
```

#### Using Different Prediction Scripts
```bash
# Use alternative prediction methods
python predict1.py  # Alternative detection approach
python predict2.py  # Different configuration
python predict3.py  # Enhanced detection features
```

### Troubleshooting

- **Path Issues**: Ensure all file paths in scripts match your system structure
- **Missing Dependencies**: Run `pip install -r requirement.txt` again
- **Low Detection Accuracy**: Adjust threshold or retrain model with more data
- **Performance Issues**: Consider using GPU acceleration or reducing video resolution

### Contributing

1. Fork this project
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

### Contact

For further queries, contact: karthik.manikandanmk@gmail.com
