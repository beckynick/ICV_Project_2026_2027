# Traffic Sign Detection

Final project - Introduction to Computer Vision
ENTPE | 2026–2027

## Project Overview

This project investigates traffic sign detection in street
images using the German Traffic Sign Detection Benchmark
(GTSDB).

The objective is to compare zero-shot object detection
models with a fine-tuned detector across three traffic
sign categories:

- Prohibitory
- Mandatory
- Danger

## Team Members

- Martina
- Daniel
- Yasmin
- Rebeca

## 1. Environment Setup

Python 3.11 or newer is required for the preprocessing
pipeline.

The preprocessing notebook was successfully tested with
Python 3.14.10 (conda-forge) on Windows.

The dependency versions used in this environment
are recorded in `requirements.txt`.

For consistent and reproducible results, use the Python
and library versions documented by the team.

### Create a virtual environment

```bash
python -m venv .venv
```

### Activate the environment

On Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### Install the required dependencies

```bash
python -m pip install -r requirements.txt
```

### Configure the notebook

Select the corresponding Python environment as the
Jupyter notebook kernel.

## 2. Dataset Download

Download the German Traffic Sign Detection Benchmark
(GTSDB) from the official dataset archive:

https://sid.erda.dk/public/archives/ff17dc924eba88d5d01a807357d6614c/published-archive.html

Required archives:

- FullIJCNN2013.zip
- TrainIJCNN2013.zip
- TestIJCNN2013.zip

Extract the archives into a folder named `GTSDB_Data`
in the repository root.

The expected structure is:

```text
ICV_Project_2026_2027/
├── GTSDB_Data/
│   ├── FullIJCNN2013/
│   │   └── FullIJCNN2013/
│   │       ├── gt.txt
│   │       └── *.ppm
│   ├── TrainIJCNN2013/
│   │   └── TrainIJCNN2013/
│   │       └── *.ppm
│   └── TestIJCNN2013/
│       └── TestIJCNN2013Download/
│           └── *.ppm
├── FinalProjectCV.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

The dataset folder is excluded from Git tracking through
the `.gitignore` file.

## 3. Running the Preprocessing Notebook

Open `FinalProjectCV.ipynb` in VS Code or Jupyter.

The notebook automatically searches for the `GTSDB_Data`
folder in the current directory and its parent directories.

Restart the kernel and run all cells in order.

The preprocessing pipeline includes:

1. Dataset exploration and quality assessment.
2. Duplicate image detection using SHA-256.
3. Ground-truth validation.
4. Traffic sign category mapping.
5. Descriptive statistical analysis.
6. Statistical validation of the original dataset split.
7. Stratified training and validation split.
8. Bounding box conversion to YOLO format.
9. Dataset and metadata export.

## 4. Expected Results

| Split | Images | Target annotations |
|---|---:|---:|
| Train | 480 | 524 |
| Validation | 120 | 142 |
| Test | 299 | 271 |
| Total | 899 | 937 |

The original test split is preserved, except for one
identified duplicate image.

Stratified sampling uses random_state=42.

## 5. Class Mapping

| Class ID | Category |
|---|---|
| 0 | Prohibitory |
| 1 | Mandatory |
| 2 | Danger |

## 6. Generated Outputs

The notebook generates the following structure:

```text
GTSDB_Data/YOLO_Dataset/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
├── metadata/
│   ├── image_metadata.csv
│   └── sign_metadata.csv
└── data.yaml
```

The `data.yaml` file is generated automatically using
the dataset location on the local computer.

Original dataset files remain unchanged.

Generated datasets and model weights must not be
committed to the GitHub repository.

## 7. References

Houben, S., Stallkamp, J., Salmen, J., Schlipsing, M.,
and Igel, C. (2013). Detection of Traffic Signs in
Real-World Images: The German Traffic Sign Detection
Benchmark. IJCNN 2013.

## 8. License

Dataset and project licensing information must be
confirmed and documented before final submission.