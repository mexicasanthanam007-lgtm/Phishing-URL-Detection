# PhishLens — Phishing URL Detection System

*A Machine Learning-Based Web Application for URL Security Analysis*

## Overview

PhishLens is a machine learning-based web application designed to analyse URLs and classify them as potentially phishing or legitimate. It uses a trained Random Forest classification model to examine selected URL-based features and generate a prediction.

The application features an interactive Streamlit dashboard that displays the classification result and the model-estimated confidence score for a submitted URL.

## Key Features

- **URL Analysis:** Accepts URLs for analysis.
- **Machine Learning Classification:** Uses a trained Random Forest model.
- **URL Feature Extraction:** Extracts nine selected features from submitted URLs.
- **Prediction Results:** Displays PHISHING or LEGITIMATE classification.
- **Confidence Score:** Displays the model-estimated probability associated with the prediction.
- **Interactive Dashboard:** Provides a user-friendly interface built with Streamlit.
- **Trained Model Integration:** Loads the saved model using Joblib.

## Technology Stack

| Technology                | Purpose                             |
| ------------------------- | ----------------------------------- |
| Python                    | Core programming language           |
| Streamlit                 | Web application and dashboard       |
| Scikit-learn              | Machine learning implementation     |
| Random Forest             | URL classification algorithm        |
| Pandas                    | Data handling and processing        |
| Joblib                    | Loading the trained model           |
| HTML and CSS              | Dashboard styling                   |
| Git and GitHub            | Version control and project hosting |
| Streamlit Community Cloud | Web application deployment          |

## Machine Learning Model

PhishLens uses a trained **Random Forest Classifier** to classify URLs based on nine selected URL-based features.

The model produces one of two classification labels:

- `-1` — PHISHING
- `1` — LEGITIMATE

The application presents the predicted classification and a model-estimated confidence score through the Streamlit dashboard.

## URL Features

The model uses the following nine features:

1. `having_IPhaving_IP_Address` — Checks for an IP address used as the URL's host.
2. `URLURL_Length` — Examines the URL length.
3. `Shortining_Service` — Checks for URL-shortening services.
4. `having_At_Symbol` — Checks for the presence of the `@` symbol.
5. `double_slash_redirecting` — Examines a double-slash URL pattern.
6. `Prefix_Suffix` — Checks for a hyphen in the domain name.
7. `having_Sub_Domain` — Examines the number of subdomains.
8. `port` — Checks for a port specification in the URL.
9. `HTTPS_token` — Examines the URL for the HTTPS token pattern.

These features help the model identify URL characteristics associated with phishing.

## Project Structure

```text
PhishLens/
├── dataset/
│   └── phishingdata_clean.csv
├── models/
│   └── url_only_model.joblib
├── src/
│   ├── app.py
│   ├── url_analyzer.py
│   ├── train_url_model.py
│   ├── train_model.py
│   └── prepare_dataset.py
├── requirements.txt
└── README.md
```

## How to Use

1. Open the PhishLens web application.
2. Enter the URL you want to analyse.
3. Click the **ANALYSE URL** button.
4. View the classification result.
5. Review the model-estimated confidence score.

## Deployment

PhishLens is designed to run as a Streamlit web application and can be deployed using Streamlit Community Cloud.

The deployment uses the project files hosted in GitHub, with `src/app.py` as the application entry point and `requirements.txt` specifying the Python dependencies.

## Limitations

- **Prediction Errors:** The model may occasionally misclassify phishing or legitimate URLs.
- **Limited Features:** The system analyses nine URL-based features and may not detect every type of phishing attack.
- **Dataset Dependency:** Model performance depends on the quality and variety of the training dataset.
- **No Real-Time Website Verification:** The current system does not independently verify live website content or reputation.
- **Uncertain Predictions:** The confidence score is a model-estimated probability and does not guarantee that a URL is safe.
- **New Phishing Techniques:** Newly created phishing URLs may have patterns that the trained model has not learned.

## Future Enhancements

- Integrate real-time website reputation checking.
- Improve the model using more diverse and updated datasets.
- Explore additional URL features.
- Improve prediction reliability through further testing and probability calibration.
- Enhance the dashboard with additional analysis features.

