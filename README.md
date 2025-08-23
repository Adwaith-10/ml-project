# ml-project
Health Insurance Cost Predictor

Overview
This application predicts an individual’s health insurance cost using two pre trained regression models and two matching scalers. The project splits users into segments by age and loads the appropriate model and scaler at runtime to make a prediction. The app is built with Streamlit for a simple web interface and scikit learn for modeling.

Goals
1. Provide an easy to use interface for entering personal and lifestyle information relevant to insurance pricing.
2. Apply consistent preprocessing including encoding and scaling so inputs match the training schema.
3. Select a model based on age young segment age <= 25 or rest segment age > 25.
4. Return a single predicted annual cost with clear context.

What the app does
1. Collects user inputs age income dependants plan employment gender marital status bmi category smoking status region and relevant medical history flags.
2. Converts raw inputs into the exact feature vector used at training time handling category encoding missing values and ordering of features.
3. Chooses the young model and scaler if age <= 25 otherwise chooses the rest model and scaler.
4. Applies the scaler then the model to produce a numeric cost prediction.
5. Displays the result in the Streamlit UI.

Files in this repository
main.py
prediction_helper.py
requirements.txt
runtime.txt
LICENSE
model_young.joblib
model_rest.joblib
scaler_young.joblib
scaler_rest.joblib

Important notes about the models
The four joblib files were created with a specific Python and library stack. To avoid unpickle errors use Python 3.11 with the exact versions pinned in requirements.txt. On Streamlit Community Cloud set the Python version to 3.11 either by adding runtime.txt with 3.11 and or selecting Python 3.11 in Advanced settings when deploying a new app.

Local setup quick start
1. Ensure Python 3.11 is installed.
2. Create and activate a virtual environment.
3. Install dependencies from requirements.txt.
4. Run the Streamlit app.

Commands
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
streamlit run main.py

Streamlit Community Cloud deployment
1. Ensure runtime.txt exists at the repository root with this exact content
3.11
2. Push the repository to GitHub.
3. In Streamlit Community Cloud choose New app.
4. Repository Adwaith-10 ml-project
5. Branch main
6. Main file path main.py
7. In Advanced settings choose Python 3.11 if shown then deploy.
8. After deploy open Manage app then Logs to confirm Python 3.11 is used during build.

Input details
The interface expects a set of fields typically used in premium estimation. Examples
age integer
dependants integer
annual income numeric
plan one of Bronze Silver Gold
employment one of Salaried Self Employed Freelancer
gender one of Male Female
marital status one of Unmarried Married
bmi category one of Underweight Normal Overweight Obesity
smoking status one of No Smoking Occasional Regular
region one of Northwest Northeast Southwest Southeast
medical history multiple selections such as blood pressure diabetes heart disease

Preprocessing summary
1. Validate and coerce types for numeric fields.
2. Normalize category labels and map them to training time encodings.
3. Assemble features in the exact column order used to train the models.
4. Select and apply the correct scaler per segment.
5. Pass the scaled vector to the matching model to predict cost.

Troubleshooting
Build uses Python 3.13 on Streamlit
Add runtime.txt with 3.11 at the repo root commit push and redeploy or recreate the app choosing Python 3.11 in Advanced settings.

Model not found
Make sure the four joblib files are present at the repository root or update prediction_helper.py paths if you store them in a different folder.

InconsistentVersionWarning or unpickle error
Confirm you are on Python 3.11 and installing the pinned versions from requirements.txt. Do not upgrade libraries without retraining and re exporting the models.

Port already in use locally
Close other Streamlit instances or run streamlit run main.py --server.port 8502

Extending the project
1. Add new features update preprocessing mappings and retrain both models and scalers.
2. Save new artifacts as joblib with the same filenames or update the loading paths.
3. Write basic tests that load the artifacts check the feature order and verify a known input gives a stable prediction range.

License
See LICENSE for license information.

Acknowledgment
Project inspired by the Codebasics machine learning course and adapted into a Streamlit application for learning and demonstration purposes.

