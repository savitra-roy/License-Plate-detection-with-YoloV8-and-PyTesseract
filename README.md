# License Plate Detection using YOLOv8

This project demonstrates how to train a YOLOv8 model to detect license plates in images. The entire process, from data preprocessing to model training and evaluation, is detailed in the accompanying Jupyter Notebook.

## Project Overview

The goal of this project is to build an object detection model capable of accurately identifying and localizing license plates on vehicles. We utilize the powerful YOLOv8 architecture, a state-of-the-art, real-time object detection system.

## Dataset

The dataset used for this project is the "Car Plate Detection" dataset, which contains images of cars with corresponding annotations for the license plates. The dataset is structured as follows:

-   **/images**: Contains the PNG image files of cars.
-   **/annotations**: Contains XML files with bounding box information for the license plates in each image.

## Methodology

The project follows these key steps:

1.  **Data Loading and Preprocessing**:
    * The XML annotations are parsed to extract the bounding box coordinates (xmin, xmax, ymin, ymax) for each license plate.
    * This information is then converted into a Pandas DataFrame for easier manipulation.
    * The dataset is split into training, validation, and test sets.

2.  **YOLOv8 Data Preparation**:
    * The bounding box coordinates are converted to the YOLO format (x_center, y_center, width, height), normalized by the image dimensions.
    * The data is organized into the required directory structure for YOLOv8 training, with separate folders for images and labels for each data split (train, validation, test).
    * A `dataset.yaml` file is created to define the dataset paths and class names.

3.  **Model Training**:
    * A pre-trained YOLOv8n model is used as the base for transfer learning.
    * The model is trained on the custom license plate dataset for 300 epochs.
    * The training process is configured to run on a GPU for faster computation.

4.  **Evaluation and Results**:
    * The model's performance is evaluated using metrics such as mean Average Precision (mAP).
    * The training progress and results are visualized with plots showing the mAP@0.5 and mAP@0.5-0.95 over epochs.
    * The best-performing model achieves a mAP@0.5 of approximately 0.945.

## How to Use

1.  **Clone the repository**:
    ```bash
    git clone (https://github.com/savitra-roy/License-Plate-detection-with-YoloV8-and-PyTesseract.git)
    ```
2.  **Install the required libraries**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Download the dataset** and place it in the appropriate directory.
4.  **Run the Jupyter Notebook** `final_license_plate.ipynb` to train the model and see the results.

## Results

The trained model demonstrates high accuracy in detecting license plates. After 300 epochs, the model achieved the following performance on the validation set:

-   **mAP@0.5 (IoU threshold of 0.5):** 0.945
-   **mAP@0.5-0.95 (average over IoU thresholds from 0.5 to 0.95):** 0.77

Below is a plot of the mAP during training.

![mAP Curve](https://raw.githubusercontent.com/savitra-roy/License-Plate-detection-with-YoloV8-and-PyTesseract/main/map.png)

Here is an example of a prediction on a test image.

![Prediction Example](https://raw.githubusercontent.com/savitra-roy/License-Plate-detection-with-YoloV8-and-PyTesseract/main/prediction.png)

## Conclusion

This project successfully showcases the process of training a YOLOv8 model for license plate detection. The model can be further improved with a larger dataset and more extensive hyperparameter tuning.
