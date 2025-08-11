\# Fake Profile Identification in Social Networks using Machine Learning \& NLP



\## 📌 Overview

This project detects fake profiles on social networking platforms using \*\*Machine Learning (ML)\*\* and \*\*Natural Language Processing (NLP)\*\* techniques.  

It analyses profile details, user activity, and textual content to identify suspicious accounts and help platform moderators maintain trust and safety.



---



\## 🚀 Features

\- \*\*Data Preprocessing\*\*: Cleans and transforms raw profile data (tokenization, stop-word removal, stemming/lemmatization, TF-IDF).

\- \*\*NLP-based Analysis\*\*: Extracts features from bios, posts, and comments.

\- \*\*Machine Learning Classification\*\*: Uses trained models to classify profiles as `Genuine` or `Fake`.

\- \*\*User-Friendly Web Interface\*\*: Admins or users can submit profiles for analysis and view results.



---



\## 🛠️ Technologies Used

\- \*\*Programming Language\*\*: Python 3.x  

\- \*\*Backend Framework\*\*: Django (project uses Django for business logic and DB interactions)  

\- \*\*Libraries \& Tools\*\*:  pandas, NumPy, Jupyter Notebook, PyCharm, Git  

\- \*\*Database\*\*: MySQL 

\- \*\*Frontend\*\*: HTML, CSS, JavaScript



---



\## 📂 Dataset

\- \*\*Source\*\*: Facebook / publicly available social-network dataset (profile info, posts, activity logs).  

\- \*\*Features used\*\*: friend/follower count, posting frequency, profile completeness, language, sentiment, bio text, etc.  

\- \*\*Labels\*\*: Profiles labeled as `Genuine` or `Fake` for supervised training.



---



\## 📊 Model Performance

\- \*\*Algorithms evaluated\*\*: Support Vector Machine (SVM), Naive Bayes, K-Nearest Neighbour (KNN).  

\- \*\*Result summary\*\*: SVM achieved the highest accuracy on the test set, Naive Bayes performed close behind, and KNN had relatively lower performance.  

\- \*\*Benchmark\*\*: Test runs met the project benchmark (accuracy ≥ 85%).  

\- ## 📊 Model Performance

| Algorithm       | Accuracy | Notes |

|-----------------|----------|-------|

| SVM             | \*\*97%\*\*  | Best-performing model |

| Naive Bayes     | \*\*92%\*\*  | Good balance between speed and accuracy |

| KNN             | \*\*85%\*\*  | Lowest accuracy, higher runtime |



---



\## 📂 Project Structure

── data/ # Dataset files

│── models/ # Trained ML models

│── scripts/ # Data preprocessing \& training scripts

│── static/ # CSS, JS, and other static files

│── templates/ # HTML templates for Django app

│── manage.py # Django manage script

│── requirements.txt # Required dependencies

│── README.md # Project documentation



---



\## 🔧 Installation \& Usage

1\. \*\*Clone the repository\*\*:

&nbsp;  ```bash

&nbsp;  git clone https://github.com/VinuthnaReddy07/Fake\_Profile\_Identification.git

2.Navigate to the project folder:

cd Fake\_Profile\_Identification

3.Install dependencies:

pip install -r requirements.txt

Run the Django app:

4.Run the Django app:

python manage.py runserver

📜 License

This project is licensed under the MIT License.

