1. Set Working Directory
matlab
% Navigate to the folder containing the Excel data file
cd("your_file_path_here");
Replace?"your_file_path_here"?with the actual directory path
2. Import Training Data
matlab
% Execute the import script to load data into workspace
run("import_1_10000.m");
% Dataset will be available as variable: trainingdataset1
3. Launch Classification Learner & Configure Session
matlab
% Open the Classification Learner application
classificationLearner

% Manual GUI steps:
% 1. Click "New Session" ¡ú "From Workspace"
% 2. Select: trainingdataset1
% 3. Validation tab settings:
%    - Validation Scheme: Holdout Validation
%    - Holdout Percentage: 10%
%    - ? Set aside a test dataset
%    - Test Data Percentage: 20%
% 4. Click "Start Session"
4. Train Models
matlab
% Within Classification Learner GUI:
% 1. Select desired model type(s) from "Model" palette
% 2. Click "Train All" button
% 3. Wait for all models to complete training
% 4. Compare results in "Models" pane

