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
# Machine Learning: Teach by Doing — Day 6
## Linear Classifiers (Part 1)

**Source:** ML Teach by Doing Day 6: Linear Classifiers Part 1 (Vizuara)  
**Instructor:** Dr. Raj Dandekar  
**Primary Reference:** MIT 6.036 – Introduction to Machine Learning

---

## 1. Problem Setup & Labels

### Task
Build a **Linear Classifier** to distinguish between Dogs and Cats using two features.

### Input Features

| Feature | Description | Axis |
|---|---|---|
| X₁ | Whisker Length | X-axis |
| X₂ | Ear Flappiness Index | Y-axis |

- **Whisker Length (X₁):** Represents the length of an animal's whiskers.
- **Ear Flappiness Index (X₂):** Represents the degree of ear flappiness or movement.

### Output Labels

| Animal | Label |
|---|---|
| Dog | +1 |
| Cat | -1 |

The classifier uses these labels to distinguish between the two classes.

---

## 2. Connecting to the 6 ML Steps (Focus: Steps 1–3)

### Step 1 — Gather Data

- Collect data for Dogs and Cats.
- Represent each animal using two features (X₁, X₂).
- Plot the feature points in a 2D coordinate system.
- Assign labels: Dog (+1) and Cat (-1).

### Step 2 — Hypothesis Class

The hypothesis class is the set of all possible straight lines (decision boundaries) in 2D feature space.

Each straight line represents a possible classifier that can separate Dogs and Cats.

### Step 3 — Loss Function

The loss function measures how many training examples a hypothesis misclassifies.

- Correct prediction → 0 error
- Incorrect prediction → 1 error

**Total Loss = Number of Misclassified Training Examples**

The objective is to find a decision boundary that minimizes the total classification errors.

**Note:** Steps 4–6, including finding/running the algorithm and validation, are deferred to Day 7.

---

## 3. Mathematical Representation of the Hypothesis Class

### 3.1 Straight Line Equation

A straight line in 2D feature space is represented as:

\[
\theta_1 X_1+\theta_2 X_2+\theta_0=0
\]

Where:

- X₁ = Whisker Length
- X₂ = Ear Flappiness Index
- θ₁ = Weight of the first feature
- θ₂ = Weight of the second feature
- θ₀ = Bias or intercept

### 3.2 Hypothesis Function

The hypothesis function uses the sign operator to classify the input data.

\[
h(X;\theta_1,\theta_2,\theta_0)
=
\operatorname{sign}(\theta_1X_1+\theta_2X_2+\theta_0)
\]

The sign function returns:

\[
h(X)=
\begin{cases}
+1 & \text{if } \theta_1X_1+\theta_2X_2+\theta_0>0\\
-1 & \text{if } \theta_1X_1+\theta_2X_2+\theta_0<0
\end{cases}
\]

- Positive output (+1) → Dog
- Negative output (-1) → Cat
- Zero → Point lies on the decision boundary.

### Goal

Choose suitable values of \((\theta_1,\theta_2,\theta_0)\) so that the separating line minimizes classification errors.

---

## 4. Graphs & Visual Walkthrough

### Graph A: Conceptual Feature Space & Candidate Lines

The following graph represents the conceptual distribution of Dogs and Cats in a 2D feature space.

```text
Ear Flappiness (X2)
       ^
       |
       |   [Dogs: +1]          \   (possible straight lines)
       |     +  +  +            \
       |                         \
       |                          \   [Cats: -1]
       |                           \
       |                            -  -  -
       |
       +------------------------------------> Whisker Length (X1)
```

**Observations:**

- Dogs tend to cluster at higher ear flappiness and shorter whisker lengths.
- Cats tend to cluster at lower ear flappiness and longer whisker lengths.
- Infinite straight lines can be considered as possible decision boundaries.
- We need a rule to select the best separating line.

### Graph B: Practical Demo Dataset & Two Hypotheses

#### Dataset

**Dog Points (+1):**

\[
(1,1),\ (1,2),\ (2,3),\ (2,4)
\]

**Cat Points (-1):**

\[
(4,2),\ (5,1),\ (5,3)
\]

#### Candidate Decision Boundaries

**H₁: Diagonal Separator**

\[
X_2-X_1+1=0
\]

**H₂: Horizontal Separator**

\[
X_2-1.5=0
\]

#### Practical Graph

```text
X2 (Ear Flappiness)

  4 |        + (2,4)
  3 |        + (2,3)                 - (5,3)
  2 |  + (1,2)          - (4,2)
  1 |  + (1,1)                       - (5,1)
    |
    +-------------------------------------> X1 (Whisker Length)
        1       2       3       4       5

H1: X2 - X1 + 1 = 0  (Diagonal separator)
H2: X2 - 1.5 = 0     (Horizontal separator)
```

**Note:** The equations define the exact decision boundaries. H₁ is a diagonal line and H₂ is a horizontal line.

---

## 5. Step-by-Step Evaluation of Hypotheses

We evaluate both hypotheses using the sign function and compare their predictions with the true labels.

### Evaluation Table

| Data Point (X₁, X₂) | True Label | H₁ Value | H₁ Prediction | H₁ Error? | H₂ Value | H₂ Prediction | H₂ Error? |
|---|---:|---:|---:|---|---:|---:|---|
| (1,1) | +1 | +1 | +1 | No | -0.5 | -1 | Yes |
| (1,2) | +1 | +2 | +1 | No | +0.5 | +1 | No |
| (2,3) | +1 | +2 | +1 | No | +1.5 | +1 | No |
| (2,4) | +1 | +3 | +1 | No | +2.5 | +1 | No |
| (4,2) | -1 | -1 | -1 | No | +0.5 | +1 | Yes |
| (5,1) | -1 | -3 | -1 | No | -0.5 | -1 | No |
| (5,3) | -1 | -1 | -1 | No | +1.5 | +1 | Yes |

### Evaluation Process

For each data point:

1. Substitute X₁ and X₂ into the hypothesis equation.
2. Calculate the numerical result.
3. Apply the sign function.
4. Compare the predicted label with the true label.
5. Count the classification errors.

### H₁ Evaluation

\[
L(H_1)=0
\]

- Total training examples = 7
- Correct predictions = 7
- Misclassified examples = 0

**Result:** H₁ correctly classifies all training examples.

### H₂ Evaluation

\[
L(H_2)=3
\]

- Total training examples = 7
- Correct predictions = 4
- Misclassified examples = 3

**Result:** H₂ incorrectly classifies three training examples.

---

## 6. Final Comparison

| Criteria | H₁ | H₂ |
|---|---:|---:|
| Total Data Points | 7 | 7 |
| Correct Predictions | 7 | 4 |
| Classification Errors | 0 | 3 |
| Total Loss | 0 | 3 |

### Final Decision

Comparing the two hypotheses:

\[
L(H_1)<L(H_2)
\]

Therefore, H₁ is selected because it produces zero classification errors on the given training dataset.

\[
\boxed{H_1:X_2-X_1+1=0}
\]

---
# Machine Learning: Teach by Doing — Day 7 Notes
## Linear Classifiers (Part 2)

**Source:** [ML Teach by Doing Lecture 7: Linear Classifiers Part 2 (Vizuara)](http://www.youtube.com/watch?v=HHYF4OVI7RQ)

**Instructor:** Dr. Raj Dandekar

**Primary Reference:** MIT 6.036 *Introduction to Machine Learning*

## 1. Completing the 6 ML Steps (Focus: Steps 4–6)

Building on Day 6 (gathering data, hypothesis class, and loss function for Cats vs. Dogs), Day 7 covers:

- **Step 4 — Find the ML Algorithm:** Introduce the **Random Linear Classifier**.
- **Step 5 — Run the ML Algorithm:** Sample candidate lines and evaluate their errors.
- **Step 6 — Validate the Results:** Separate **classifier evaluation** (test error) from **learning algorithm evaluation** (cross-validation).

## 2. The Random Linear Classifier Algorithm

- **Inputs:** Dataset \(D\) and hyperparameter \(K\) (number of random choices).
- **Outputs:** Parameters \((\theta_0,\theta_1,\theta_2)\) defining the straight line:

\[
\theta_1X_1+\theta_2X_2+\theta_0=0
\]

- **Procedure:**
  1. Select \(K\) random choices of \((\theta_0,\theta_1,\theta_2)\) (i.e., \(K\) candidate lines \(h_1,h_2,\dots,h_K\)).
  2. Compute the error (number of mistakes) for each choice.
  3. Pick the hypothesis with the lowest error.

### Graph A: Error vs. Hyperparameter K

```text
Error
  ^
  | \
  |  \
  |   \___________  <-- Stagnates / plateaus at low error
  |        ^
  |     Ideal K (chosen via CV)
  +-----------------------> K (random choices)
```

- Very small \(K\) (e.g., \(K=1\)) usually yields high error.
- Increasing \(K\) raises the chance of hitting a good separator until returns diminish.

## 3. Parameters vs. Hyperparameters

| Aspect | Parameters | Hyperparameters |
|---|---|---|
| **Behavior** | Updated/changed as the model learns | Fixed **before** training begins |
| **Role** | Define the learned hypothesis itself | Control the learning process / search |
| **Lecture Example** | \(\theta_0,\theta_1,\theta_2\) | \(K\) (number of random lines tested) |

## 4. Validation: Classifier Performance vs. Learning Algorithm Performance

- **Train / Test Split:** Never train on 100% of the data; hold out a **test set** to judge generalization on unseen animals (like mock exams vs. homework).
- **Classifier Performance (Test Error):** Compares specific hypotheses (e.g., \(H_1\) vs. \(H_2\)) on the held-out test set.
- **Learning Algorithm Performance (Cross-Validation Error):** Judges whether the training procedure itself (including choices like \(K\), preprocessing, or cleaning) generalizes well.

## 5. K-Fold Cross-Validation (6-Fold Walkthrough)

Split the **training set** into 6 folds (\(D_1,D_2,D_3,D_4,D_5,D_6\)) without touching the test set:

```text
Full Dataset
├── Test Set (held out for final hypothesis validation)
└── Training Set
    ├── Fold 1: Train on [D2..D6] -> Val error ε1 on D1
    ├── Fold 2: Train on [D1,D3..D6] -> Val error ε2 on D2
    ├── ...
    └── Fold 6: Train on [D1..D5] -> Val error ε6 on D6
```

### Cross-Validation Error (CVE)

\[
\text{CVE}(K)=\frac{1}{6}\sum_{i=1}^{6}\varepsilon_i
\]

### Workflow

1. Compute \(\text{CVE}(K)\) across candidate values (e.g., \(K\in\{1,5,50,10000,100000\}\)).
2. Pick the \(K\) with the lowest \(\text{CVE}\) to finalize the learning algorithm.
3. Run the finalized algorithm to pick the best hypothesis, then report **test error** on the untouched test set.

