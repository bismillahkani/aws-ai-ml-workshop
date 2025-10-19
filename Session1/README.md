# Session 1 – End-to-end Machine Learning using Amazon SageMaker Canvas

Objective: Build a complete ML workflow with a no-code UI. You will import data, explore it, build and evaluate a model, and generate predictions. No coding required.

Estimated time: 2.5–3 hours
Region: us-east-1 (N. Virginia)

## What you will do

1. Set up SageMaker domain access
2. Launch SageMaker Canvas
3. Import a dataset from Amazon S3
4. Explore data and set the target column
5. Train a model (Quick build)
6. Review model quality
7. Run batch predictions and download results
8. Cleanup

## Prerequisites

- IAM role with access to SageMaker and S3
- A small CSV dataset in S3 (example: customer churn, housing prices, or similar)
- If you do not have a dataset, prepare one CSV with a clear target column (e.g., Churn Yes/No)

## Lab

### 1. Open SageMaker Canvas

1. Go to the AWS console → search for "SageMaker".
2. In left menu, choose "Domains". If a domain exists, use it. If not:
   - Click "Create domain".
   - Authentication: IAM.
   - Default settings: Keep defaults.
   - Create the domain.
3. After the domain is Active, click "Launch" → "SageMaker Canvas".

Checkpoint: You should now see the SageMaker Canvas home screen.

![Canvas Home](./images/canvas-home.png)

### 2. Create a new dataset

1. In Canvas, go to "Datasets".
2. Click "Import".
3. Choose "Amazon S3".
4. Browse to your S3 bucket and select your CSV file.
5. Name the dataset and click "Import".

Checkpoint: You should now see your dataset listed with a status of Imported.

![Dataset Imported](./images/dataset-imported.png)

### 3. Explore the dataset

1. Click the dataset name to open it.
2. Review the preview table.
3. Click "Analyze" (or "Data analysis") to see data types, missing values, and distributions.
4. Identify the target column (the value you want to predict).

Checkpoint: You should now know which column is the target (e.g., Churn).

![Dataset Analysis](./images/dataset-analysis.png)

### 4. Create a new model in Canvas

1. Go to "Models" and click "Create".
2. Enter a model name (e.g., churn-prediction-canvas).
3. Select your dataset.
4. Choose the target column.
5. Leave other settings as default for now.
6. Click "Create".

Checkpoint: You should now see a model canvas with your dataset and target column.

![Model Setup](./images/model-setup.png)

### 5. Train the model (Quick build)

1. Click "Build".
2. Select "Quick build".
3. Click "Start".
4. Wait for training to finish (usually minutes for small datasets).

Checkpoint: You should now see a Model quality card with metrics.

![Model Quality](./images/model-quality.png)

### 6. Review model metrics and insights

1. Open "Model quality".
2. Review metrics (e.g., Accuracy, F1, RMSE depending on problem type).
3. Open "Feature importance" to see top drivers.
4. Try "What-if" to test example inputs (optional).

Checkpoint: You should now understand which features matter most.

![Feature Importance](./images/feature-importance.png)

### 7. Run batch predictions

1. Click "Predict".
2. Choose "Batch predictions".
3. Select a CSV input from S3 (unlabeled records to score).
4. Choose an S3 output location.
5. Click "Run".
6. After it completes, download the output CSV from S3.

Checkpoint: You should now have a predictions CSV with a score/label column.

![Batch Predictions](./images/batch-predictions.png)

### 8. Cleanup

1. In Canvas, delete the model if you no longer need it.
2. In S3, delete the batch prediction outputs.
3. Keep the dataset if you plan to reuse it, or delete to save costs.
4. If you created a new SageMaker domain only for this workshop and do not need it, delete the domain (This removes user profiles and storage—confirm before deleting).

## Troubleshooting

- Missing model access: Ask your admin to grant SageMaker permissions.
- Dataset not visible: Check S3 region and bucket permissions.
- Quick build failed: Try a smaller dataset or check CSV formatting.

## References

- Inspired by AWS workshop flow, rewritten for this lab.
