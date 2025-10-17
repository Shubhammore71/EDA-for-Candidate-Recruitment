# EDA for Candidate Recruitment

## 1\. Introduction & Objective

[cite\_start]This project involves performing a comprehensive Exploratory Data Analysis (EDA) on a dataset collected from the video introductions of 10 candidates[cite: 1]. The dataset is composed of multiple data streams, including transcribed speech, frame-by-frame emotion analysis, and gaze tracking.

[cite\_start]The primary objective is to analyze these data points to assess each candidate's emotional stability and communication skills, ultimately generating actionable insights to assist recruiters in making data-driven decisions[cite: 1]. [cite\_start]The analysis integrates these distinct data sources to build a holistic profile of each candidate's suitability for a role[cite: 1].

## 2\. Dataset Description

The dataset for each of the 10 candidates is organized into four key CSV files:

  * **`emotion.csv`**: A frame-level dataset containing scores for seven emotions: 'angry', 'disgust', 'fear', 'happy', 'sad', 'surprise', and 'neutral'. [cite\_start]It also includes a `dominant_emotion` column for each frame (image\_seq)[cite: 3].
  * [cite\_start]**`transcript.csv`**: A sentence-level dataset containing the transcribed `text`, its `start` and `end` timestamps in the video, and a suite of speech attribute scores, including 'positive', 'negative', 'neutral', 'confident', 'hesitant', 'concise', 'enthusiastic', and 'speech\_speed'[cite: 6].
  * [cite\_start]**`gaze.csv`**: A frame-level dataset that tracks the candidate's eye movements, including 'gaze', 'blink', and 'eye\_offset' data for each `image_seq`[cite: 5].
  * **`metadata.csv`**: This is the crucial synchronization file. [cite\_start]It maps the `elapsed_time` (in seconds) of the video to the corresponding `image_seq` (frame number), acting as the bridge between the time-stamped `transcript.csv` and the frame-based `emotion.csv` and `gaze.csv` files[cite: 4].

## 3\. Project Workflow & Methodology

The analysis is structured in a multi-stage process, as detailed in the project notebooks.

### Stage 1: Data Preprocessing (`Data Preprocessing.ipynb`)

Before analysis, the data for all candidates was rigorously cleaned and validated.

  * [cite\_start]**Libraries Used**: The project primarily uses `pandas` for data manipulation, `numpy` for numerical operations, and `matplotlib` and `seaborn` for visualization[cite: 2].
  * [cite\_start]**Null Value Check**: The notebook iterates through the `emotion.csv`, `gaze.csv`, `transcript.csv`, and `metadata.csv` files for candidates 1 through 9. Using the `.isnull().sum()` method, it confirms that **no null values** are present in any of the datasets, ensuring data integrity[cite: 2].
  * **Outlier Detection**: To understand the distribution of scores, boxplots are generated for all numerical features in the `emotion.csv` (e.g., 'angry', 'happy') and `transcript.csv` (e.g., 'positive', 'confident') files for all 10 candidates. [cite\_start]This step helps in visually identifying any potential outliers or unusual data points[cite: 2].

### Stage 2: Univariate Analysis (`emotion.ipynb`, `gaze.ipynb`, `transcript.ipynb`)

[cite\_start]This stage, as outlined in the "Proposed Strategy"[cite: 1], involves analyzing each data stream in isolation to understand its individual characteristics.

  * [cite\_start]**Emotion Analysis (`emotion.ipynb`)**: This notebook plots the distributions of the seven emotion scores and creates bar charts for the frequency of the `dominant_emotion`[cite: 3]. This provides a baseline for each candidate's primary emotional expressions.
  * [cite\_start]**Gaze Analysis (`gaze.ipynb`)**: This notebook loads the gaze data and plots the counts of gaze-related events (e.g., 'gaze', 'blink'), offering insights into the candidate's visual focus and engagement[cite: 5].
  * [cite\_start]**Transcript Analysis (`transcript.ipynb`)**: This notebook visualizes the distributions of the various speech attribute scores (e.g., 'positive', 'confident', 'speech\_speed') to evaluate the candidate's communication style and delivery[cite: 6].

### Stage 3: Integrated Analysis (`Further Analysis.ipynb`)

This is the core of the project, where all data streams are synchronized to provide a comprehensive, multi-modal analysis.

  * [cite\_start]**Data Synchronization Logic**: The notebook implements a precise method to link the sentence-level transcripts with the frame-level emotion and gaze data[cite: 4]. The process is as follows:
    1.  Iterate through each row (i.e., each sentence) in `transcript.csv`.
    2.  [cite\_start]Extract the `start` and `end` timestamp for that sentence[cite: 4].
    3.  [cite\_start]Query the `metadata.csv` file to find all rows where the `elapsed_time` is between the sentence's `start` and `end` time[cite: 4].
    4.  [cite\_start]From these matching rows, extract the list of corresponding `image_seq` (frame) numbers[cite: 4].
    5.  This list of `image_seq` numbers is then used to filter `emotion.csv` and `gaze.csv`, perfectly isolating the emotion and gaze data that occurred *while that specific sentence was being spoken*.
  * **Feature Engineering & Aggregation**: With the data synchronized, new aggregated features are created. [cite\_start]The notebook uses `collections.Counter` to determine the most frequent `dominant_emotion` and `dominant_speech_attribute` for each candidate[cite: 4]. It also calculates the `average_gaze` for each sentence.
  * **Final Visualizations**: This notebook generates the key visualizations for the final report, including:
      * [cite\_start]Frequency of Dominant Emotions (Bar Chart) [cite: 4]
      * [cite\_start]Frequency of Dominant Speech Attributes (Bar Chart) [cite: 4]
      * [cite\_start]Average Gaze vs. Sentence number (Scatter Plot) [cite: 4]

## 4\. Conclusions & Recommendations

[cite\_start]The integrated analysis reveals unique combinations of emotions and speech characteristics for each candidate, providing valuable information about their communication styles[cite: 1].

[cite\_start]Based on the analysis of the top pairs of emotion and speech attributes, **Candidates 2 and 4 stand out as the top choices for recruitment**[cite: 1].

  * **Candidate 2**: Demonstrates a highly positive and energetic communication style. [cite\_start]This suggests a candidate who is optimistic, self-assured, and energetic[cite: 1].

      * Top Pairs:
          * (happy, confident)[cite\_start]: 4 occurrences [cite: 1]
          * (happy, enthusiastic)[cite\_start]: 3 occurrences [cite: 1]
          * (happy, positive)[cite\_start]: 3 occurrences [cite: 1]

  * **Candidate 4**: Shows a balanced, composed, and positive communication style. [cite\_start]This indicates a candidate who maintains composure while still conveying positivity and confidence[cite: 1].

      * Top Pairs:
          * (neutral, positive)[cite\_start]: 8 occurrences [cite: 1]
          * (neutral, hesitant)[cite\_start]: 4 occurrences [cite: 1]
          * (neutral, confident)[cite\_start]: 4 occurrences [cite: 1]

[cite\_start]These candidates are preferred as they exhibit a higher frequency of positive, confident, and enthusiastic speech attributes compared to the other candidates in the dataset[cite: 1].

## 5\. Tools & Libraries

This project was developed using Python 3 and the following core data science libraries:

  * [cite\_start]**`pandas`**: For data loading, manipulation, and cleaning[cite: 2].
  * [cite\_start]**`numpy`**: For numerical operations[cite: 2].
  * [cite\_start]**`matplotlib`**: For creating static, publication-quality plots[cite: 2].
  * [cite\_start]**`seaborn`**: For enhanced statistical data visualization[cite: 2].
  * [cite\_start]**`collections.Counter`**: Used for efficiently counting hashable objects (like dominant emotions and speech attributes)[cite: 4].

## 6\. How to Run This Project

1.  **Clone the Repository**:

    ```bash
    git clone <your-repository-url>
    cd <repository-directory>
    ```

2.  **Install Dependencies**:

    ```bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

3.  **\<span style="color:red;font-weight:bold;"\>IMPORTANT: Update File Paths\</span\>**
    [cite\_start]The Jupyter notebooks in this project contain **hardcoded absolute file paths** (e.g., `C:/Users/birud/OneDrive - iitgn.ac.in/github/EDA/...`)[cite: 2, 4]. You **must** open each notebook and update these file paths to match the directory structure on your local machine.

4.  **Run the Notebooks**:
    It is recommended to run the notebooks in the following order to replicate the analysis:

    1.  `Data Preprocessing.ipynb` (To verify data integrity)
    2.  `emotion.ipynb`, `gaze.ipynb`, `transcript.ipynb` (To perform individual univariate analyses)
    3.  `Further Analysis.ipynb` (To run the final integrated analysis and generate the key project conclusions)
