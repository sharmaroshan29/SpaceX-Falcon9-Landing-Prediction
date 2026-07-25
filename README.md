\# 🚀 SpaceX Falcon 9 First-Stage Landing Prediction

\*\*IBM Data Science Professional Certificate Capstone Project\*\*



\## 📌 Project Overview

The commercial space transportation market relies heavily on launch pricing. SpaceX advertises Falcon 9 rocket launches at \*\*$62 million\*\*, whereas traditional competitors often exceed \*\*$165 million\*\* per launch. A major factor driving these savings is SpaceX's ability to reuse the first-stage booster.



This project predicts whether a SpaceX Falcon 9 first-stage booster will land successfully using public data, machine learning, and geospatial visualization.



\---



\## 🛠️ Tech Stack \& Methodologies

\* \*\*Data Science Workflow:\*\* Python, Pandas, NumPy

\* \*\*Data Extraction:\*\* REST APIs (SpaceX API) \& Web Scraping (`BeautifulSoup`)

\* \*\*Exploratory Data Analysis:\*\* SQL (SQLite / DB2), Seaborn, Matplotlib

\* \*\*Geospatial \& Dashboarding:\*\* Folium Maps, Plotly Dash

\* \*\*Machine Learning:\*\* Scikit-Learn (`LogisticRegression`, `SVC`, `DecisionTreeClassifier`, `KNeighborsClassifier`, `GridSearchCV`)



\---



\## 📊 Key Findings \& Results

1\. \*\*Launch Site Performance:\*\* \*\*KSC LC-39A\*\* achieved the highest overall landing success rate (\~76.9%) and total successful launches.

2\. \*\*Payload Mass Range:\*\* Payloads between \*\*2,000 kg and 4,000 kg\*\* yielded the highest success rate.

3\. \*\*Model Evaluation:\*\*

&#x20;  \* All 4 classification models achieved an identical test accuracy of \*\*83.3%\*\*.

&#x20;  \* \*\*Logistic Regression\*\* and \*\*Support Vector Machine (Sigmoid Kernel)\*\* were selected as the optimal models due to low model variance and stability on small datasets.



\---



\## 📁 Repository Structure

```text

├── notebooks/            # Jupyter notebooks covering API extraction to ML modeling

├── dataset/              # Cleaned datasets used for EDA and ML

├── presentation/         # Final PowerPoint / PDF presentation slides

└── README.md             # Project documentation

