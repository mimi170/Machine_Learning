# 📘 Introduction to Machine Learning

### Topics Covered

1. **Introduction to Machine Learning**
2. **Types of Machine Learning**
3. **Supervised Learning**
4. **Unsupervised Learning**
5. **Reinforcement Learning**
6. **Regression**
7. **Classification**
8. **Clustering**
9. **Model Training and Testing**
10. **Feature Engineering**
11. **Model Evaluation**
12. **Overfitting and Underfitting**
13. **Applications of Machine Learning**


# Machine Learning: Teach by Doing — Day 2 Notes

**Source:** [Machine Learning Teach by Doing: Day 2 (Vizuara)](http://www.youtube.com/watch?v=3QlmEF6WHKg)

**Instructor:** Dr. Raj Dandekar

---

## Part 1: Microsoft ML for Beginners

### 1. Machine Learning Is All Around Us

Machine Learning impacts almost every aspect of our daily lives and across major industries.

- **Games:** AlphaGo and Chess (e.g., IBM's AI defeated world chess champion Garry Kasparov in 1996).
- **Recommendation Systems:** YouTube, Netflix, and Amazon ("Recommended for you" feeds personalized to user interactions).
- **Healthcare:** Drug discovery and cancer diagnosis.
- **Consumer Apps & Finance:** Voice assistants (Siri, Alexa), face and fingerprint unlock, stock market prediction, and character recognition.

### 2. The Hype Around ML (Google Trends)

- From **2004 to the present**, search interest in "Machine Learning" on Google Trends has increased by roughly **100 to 200 times**.

### 3. Intelligence vs. Artificial Intelligence (AI)

- **Human Intelligence:** Receiving **inputs** from our surroundings → discovering hidden **patterns** → making **decisions** based on those patterns.
- **Artificial Intelligence (AI):** Programming machines to replicate this process—taking inputs from the environment, processing them, identifying patterns, and making decisions.

### 4. AI vs. ML vs. Deep Learning vs. Data Science

These four fields are distinct, though closely related.

- **Artificial Intelligence (AI):** The broadest umbrella—any machine that mimics human intelligence.
- **Machine Learning (ML):** A subset of AI. The key element here is **data**—using data to help machines learn and make better predictions.
  - **Example (Rule-Based Restaurant Chatbot):** A chatbot programmed with 100 fixed inputs and 100 fixed outputs is **AI**, but it is **not ML** because it does not learn from user interactions or data. In contrast, Siri, Alexa, and Netflix continuously learn from users, making them examples of **ML** (and therefore AI as well).
- **Deep Learning (DL):** A subset of ML that specifically uses **Neural Networks (NN)**.
- **Data Science:** The practice of extracting patterns from data to make intelligent predictions. It overlaps with AI, ML, and DL, but also encompasses many statistical methods unrelated to AI.

### 5. History of AI & ML

- **1950:** Alan Turing introduced the concept of the **Turing Test** and thinking machines.
- **1956:** The term *Artificial Intelligence* was officially coined at the Dartmouth Summer Research Project.
- **1956–1974 (The Golden Years):** Rapid early progress, including *ELIZA* (one of the earliest chatterbots, 1966) and *Shakey the Robot* (1972).
- **The AI Winter:** Funding and confidence dropped sharply because AI failed to live up to early hype. The primary causes were a **lack of data** and a **lack of computational power**.
- **1993–2011:** Data became widely available, the chip revolution drove exponential growth in compute power, and algorithms matured.
- **Present Day:** The simultaneous rise of **big data**, **powerful hardware/compute**, and **advanced algorithms** has made modern AI applications (such as ChatGPT and MRI brain tumor detection) possible.

---

## Part 2: MIT 6.36 — Intro to ML

### 1. Definition of Machine Learning

MIT defines ML as:

> "Getting data in some form and aggregating it to make predictions."

- **Face Recognition Example:** Rather than manually writing rules to detect eyes, noses, and ears, engineers write programs that **analyze data** to learn how to recognize a face on their own.

### 2. ML Is Not a Magic Box (The 6 Steps of ML)

Machine Learning is not a "black box" where you simply feed in data and get answers automatically. Humans play a central role in building ML solutions, summarized in six steps:

1. **Get Data:** Collect and prepare the data.
2. **Think of the Space of All Possible Solutions.**
3. **Characterize What Makes a Good Solution:** Define how to distinguish good solutions from bad ones.
4. **Find the Algorithm:** Select the appropriate ML algorithm.
5. **Run the Algorithm:** This is the **only** step performed by the computer.
6. **Validate the Result:** Evaluate and verify the output.

> **Key Takeaway:** Out of all six steps, **humans handle steps 1, 2, 3, 4, and 6**. The computer only handles **step 5**.

### 3. Generalization vs. Estimation

Machine Learning focuses more on **generalization** (forecasting unseen future outcomes) than on simple estimation.

**Example: Temperature Prediction**

Suppose you record the following temperatures:

| Day | Temperature |
|---|---|
| Day 1 | 25°C |
| Day 2 | 23°C |
| Day 3 | 24°C |
| Day 4 | ? |

The core ML question is:

**What will the temperature be on Day 4?**

Just like weather forecasting, predicting unknown future outcomes from past data is what makes **generalization** the central goal of Machine Learning.

---
# Machine Learning: Teach by Doing — Day 3 Notes

**Source:** [ML Teach by Doing Day 3: Types of ML Models (Vizuara)](http://www.youtube.com/watch?v=5twXk7iZzNs)

**Primary Reference:** MIT 6.036 *Introduction to Machine Learning* (supplemented with practical demos and Microsoft *ML for Beginners*)

---

## 1. Supervised Learning

- **Core Idea:** Given a dataset of \(n\) input-output pairs \((X, Y)\), the model learns the relationship or mapping between inputs (\(X\)) and outputs (\(Y\)) so it can predict outputs for unseen future inputs.
- **Why "Supervised":** Training uses **labeled data** (question-and-answer pairs), where there is a clear right or wrong answer.

### Examples

- **Heart Attack Risk:** \(X\) = blood pressure, glucose levels → \(Y\) = whether the patient is likely to have a heart attack.
- **Face Unlock / Self-Driving Cars:** \(X\) = image → \(Y\) = identity, pedestrian, or car.
- **Cats vs. Dogs (Teachable Machine Demo):** Trained on 10 cat images and 10 dog images to classify new images.

### Classification & Binary Classification

- **Classification:** A subcategory of supervised learning where outputs take **discrete values** (e.g., +1 or -1, cat or dog).
- **Binary Classification:** Classification with exactly **two** output categories.

**Example: Brain Tumor MRI Project**

- Trained on malignant and benign MRI scans (~120 examples per class in the demo).
- Classifies new scans as tumor present/malignant or absent/benign.

---

## 2. Unsupervised Learning

- **Core Idea:** There are **no input-output pairs** and no right/wrong labels. The model is given a dataset and must discover hidden **patterns, groupings, or structure** on its own.

### Examples

- **Amazon Recommendations:** ("Customers who bought this item also bought") — Groups users with similar purchase histories and recommends items bought by similar customers.
- **Iris Flower Clustering (K-Means):** Uses measurements (sepal length, sepal width, petal length, petal width) without species labels to group flowers into 3 clusters:
  - *Iris setosa*
  - *Iris versicolor*
  - *Iris virginica*

---

## 3. Reinforcement Learning (RL)

- **Core Idea:** Maps states/inputs (\(X\)) to actions/outputs (\(Y\)) **without a static training dataset** and without direct supervised labels. Instead, learning happens through trial-and-error interaction.

### Interaction Loop

1. An **agent** observes the current **state** in an **environment**.
2. It selects an **action**.
3. It receives a **reward** (positive or negative/penalty) and transitions to a **new state**.
4. Over many iterations, it learns a strategy/policy that **maximizes cumulative reward**.

### Examples

- **AlphaGo & Chess:** Trained across millions of games; moves leading to wins are reinforced, while losing moves are discouraged.

---


