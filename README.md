# 🧠 EDA for Candidate Recruitment

## 📘 1. Introduction & Objective

This project performs a **comprehensive Exploratory Data Analysis (EDA)** on a multi-modal dataset collected from **video introductions of 10 candidates**.
Each candidate’s data captures three synchronized behavioral dimensions — **speech**, **facial emotion**, and **eye gaze** — to evaluate their **emotional stability**, **communication skills**, and **engagement**.

The **primary objective** of this analysis is to:

* Integrate emotion, gaze, and speech data into a single analytical framework.
* Derive insights into each candidate’s **emotional state** and **communication effectiveness**.
* Support **data-driven decision-making** for recruitment.

---

## 📂 2. Dataset Description

Each candidate’s data is stored in **four CSV files**, representing distinct information streams:

| File Name            | Description                                                                                                                                                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`emotion.csv`**    | Frame-level dataset containing intensity scores for seven emotions — *angry, disgust, fear, happy, sad, surprise,* and *neutral* — along with the `dominant_emotion` for each video frame (`image_seq`).                                            |
| **`transcript.csv`** | Sentence-level dataset containing the transcribed speech (`text`) with `start` and `end` timestamps, and several **speech attribute scores** such as *positive, negative, neutral, confident, hesitant, concise, enthusiastic,* and *speech_speed*. |
| **`gaze.csv`**       | Frame-level dataset tracking **eye movements**, including metrics like `gaze`, `blink`, and `eye_offset` for each frame (`image_seq`).                                                                                                              |
| **`metadata.csv`**   | A synchronization file mapping `elapsed_time` (in seconds) to the corresponding `image_seq`. It links the time-based transcript data with the frame-based emotion and gaze data.                                                                    |

---

## ⚙️ 3. Project Workflow & Methodology

The workflow is divided into **three major stages**, each implemented in separate Jupyter notebooks.

---

### **Stage 1: Data Preprocessing**

📄 *Notebook: `Data Preprocessing.ipynb`*

Before any analysis, all datasets undergo rigorous cleaning and validation.

* **Libraries Used**:
  `pandas`, `numpy`, `matplotlib`, and `seaborn`.

* **Null Value Check**:
  Each CSV file (`emotion.csv`, `gaze.csv`, `transcript.csv`, and `metadata.csv`) is checked for missing values using `.isnull().sum()`.
  ✅ No null values were found across all candidates (1–10), confirming data integrity.

* **Outlier Detection**:
  Boxplots were generated for key numerical columns in both `emotion.csv` (e.g., `happy`, `sad`) and `transcript.csv` (e.g., `positive`, `confident`) to visually identify outliers and understand data distributions.

---

### **Stage 2: Univariate Analysis**

📄 *Notebooks: `emotion.ipynb`, `gaze.ipynb`, `transcript.ipynb`*

In this stage, each data stream is analyzed **independently** to understand its individual characteristics.

* **Emotion Analysis (`emotion.ipynb`)**

  * Visualizes distributions for the seven emotion scores.
  * Creates bar charts showing the frequency of `dominant_emotion` values per candidate.
  * Provides insights into each candidate’s predominant emotional expression.

* **Gaze Analysis (`gaze.ipynb`)**

  * Plots distributions and counts of gaze-related events such as `gaze` and `blink`.
  * Evaluates engagement levels and visual stability.

* **Transcript Analysis (`transcript.ipynb`)**

  * Visualizes speech-related features including `positive`, `confident`, `enthusiastic`, and `speech_speed`.
  * Assesses each candidate’s communication tone and fluency.

---

### **Stage 3: Integrated Multi-Modal Analysis**

📄 *Notebook: `Further Analysis.ipynb`*

This is the **core stage** where all three data streams — emotion, gaze, and transcript — are synchronized and analyzed together.

#### 🔗 Data Synchronization Logic

A precise mapping is implemented to align sentence-level transcripts with frame-level emotion and gaze data using `metadata.csv`:

1. For each sentence in `transcript.csv`, extract its `start` and `end` timestamps.
2. Query `metadata.csv` to find rows where `elapsed_time` lies between `start` and `end`.
3. Collect the corresponding `image_seq` values for those time intervals.
4. Use these frame numbers to extract the matching emotion and gaze records from `emotion.csv` and `gaze.csv`.

This ensures all datasets are perfectly aligned in time, allowing integrated analysis at the sentence level.

#### 🧩 Feature Engineering & Aggregation

* The most frequent **dominant emotion** and **dominant speech attribute** for each candidate are computed using `collections.Counter`.
* **Average gaze** per sentence is calculated to measure focus and engagement consistency.

#### 📊 Key Visualizations

The final notebook generates combined insights through:

* **Bar Charts**: Frequency of dominant emotions and speech attributes.
* **Scatter Plot**: Average gaze variation across sentences.
* **Pair Analysis**: Joint occurrence of emotion–speech pairs to understand expressive styles.

---

## 🧾 4. Conclusions & Recommendations

The integrated multi-modal analysis reveals that each candidate exhibits a unique communication-emotion profile. Based on emotional consistency, speech confidence, and engagement metrics, **Candidates 2 and 4** emerge as the top performers.

### **Candidate 2**

* Exhibits a **positive**, **energetic**, and **enthusiastic** demeanor.
* Suggests an optimistic, self-assured personality.
* **Top Emotion–Speech Pairs:**

  * *(happy, confident)* — 4 occurrences
  * *(happy, enthusiastic)* — 3 occurrences
  * *(happy, positive)* — 3 occurrences

### **Candidate 4**

* Displays a **balanced**, **composed**, and **positive** communication style.
* Indicates emotional stability and confidence under pressure.
* **Top Emotion–Speech Pairs:**

  * *(neutral, positive)* — 8 occurrences
  * *(neutral, hesitant)* — 4 occurrences
  * *(neutral, confident)* — 4 occurrences

➡️ **Final Recommendation:**
Candidates **2 and 4** are ideal recruitment choices as they show the highest frequency of positive, confident, and enthusiastic communication cues.

---

## 🧰 5. Tools & Libraries

| Library                   | Purpose                                              |
| ------------------------- | ---------------------------------------------------- |
| **`pandas`**              | Data loading, cleaning, and manipulation             |
| **`numpy`**               | Numerical operations and computations                |
| **`matplotlib`**          | Static and high-quality visualization                |
| **`seaborn`**             | Statistical data visualization                       |
| **`collections.Counter`** | Counting frequency of emotions and speech attributes |

---

## 🧩 6. Summary

This project demonstrates a **multi-modal analytical approach** to candidate evaluation, combining visual, verbal, and behavioral cues. The methodology can be extended to various domains such as **AI-driven recruitment**, **presentation skill assessment**, and **psychometric analysis**.

