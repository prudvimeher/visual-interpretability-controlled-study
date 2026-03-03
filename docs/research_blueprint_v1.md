# Evaluating the Effect of Gradient-Based Saliency Maps on Human Prediction of Neural Network Outputs in 2D Classification Tasks

---

## Abstract

Understanding how visual explanations affect human interpretation of machine learning models remains an open practical question. This study evaluates whether gradient-based saliency maps improve the ability of undergraduate students with no prior machine learning knowledge to predict the outputs of a single-hidden-layer neural network trained on a 2D synthetic classification dataset. Participants will be randomly assigned to either a visualization condition (input + saliency map) or a control condition (input only), and prediction accuracy will be measured across a fixed set of unseen samples. Results will quantify whether saliency visualizations significantly influence human predictive alignment with model outputs under controlled conditions.

---

## Research Question

Does providing a saliency map improve the mean prediction accuracy of undergraduate students with no prior ML knowledge on a single-hidden-layer neural network trained on a 2D synthetic classification dataset, compared to a no-visualization condition?

---

## Hypotheses

### H1 (Alternative Hypothesis)

The mean prediction accuracy of students exposed to gradient-based saliency maps will be greater than the mean prediction accuracy of students in the no-visualization condition.

### H0 (Null Hypothesis)

There is no difference in mean prediction accuracy between students exposed to gradient-based saliency maps and those in the no-visualization condition.

---

## Variable Table

**Independent Variable**  
Presence vs absence of gradient-based saliency map visualization.

**Dependent Variable**  
Mean participant prediction accuracy, defined as the percentage of correct predictions across a fixed set of 10 unseen samples.

**Control Variables**
- Neural network architecture  
- Training procedure (epochs, optimizer, random seed)  
- Fixed test sample set  
- Instructions given to participants  
- Time allowed per prediction  
- Interface layout (except visualization condition)

**Possible Confounders**
- Prior exposure to data visualization concepts  
- Mathematical background  
- Cognitive differences (spatial reasoning ability)  
- Learning effect across trials  
- Visualization complexity (too noisy to interpret)  
- Participant fatigue  

---

## Experimental Design

### Design Type

Between-subjects controlled experiment.

Two groups:
- Control group (input only)
- Treatment group (input + saliency map)

---

### Participants

Undergraduate students with no prior ML knowledge.

- Participants will be randomly assigned to groups.
- Sample size should be balanced across groups.
- Even 10 participants per group is acceptable at this scale.

---

### Procedure

1. Participants receive standardized instructions.
2. They are shown 10 unseen samples sequentially.
3. For each sample:
   - They predict the model’s output class.
4. Responses are recorded.
5. No feedback is given during the task.
6. Time limit is fixed per sample.

No feedback is provided to prevent learning effects during the experiment.

---

### Randomization Strategy

- Participants randomly assigned to groups.
- Order of test samples fixed (identical across participants).
- Random seeds fixed for dataset and model training.

---

### Data Collection

For each participant, record:
- Prediction per sample
- Correct/incorrect flag
- Time taken per sample (optional)

Compute:
- Mean accuracy per participant
- Group mean accuracy for comparison

---

## Metrics

### Primary Metric

**Mean Participant Prediction Accuracy**

Definition:  
Percentage of correct predictions across 10 test samples.

Comparison:  
Mean accuracy (Treatment) vs Mean accuracy (Control)

---

### Secondary Metric (Recommended)

**Error Detection Sensitivity**

Add 2 deliberately misclassified examples by the model.

Measure:  
Percentage of participants correctly identifying the model’s error.

Rationale:  
Prediction alignment does not necessarily equal understanding.  
Error detection measures critical reasoning.

---

### Optional Analytical Metric

**Response Time**

Average time per correct prediction.

Interpretation:  
If visualization improves accuracy but increases response time significantly, this suggests a trade-off between interpretability and cognitive load.

---

## Threats to Validity

### Internal Validity Threats
- Small sample size  
- Learning effect during experiment  
- Randomization imbalance  

### External Validity Threats
- Synthetic dataset not realistic  
- 2D tasks simpler than real-world image tasks  

### Measurement Validity Threats
- Visualization complexity bias  
- Participants guessing patterns rather than understanding model behavior  

---

## Reproducibility Plan

- The 2D synthetic dataset will be generated using a fixed random seed.
- All unseen test samples will be fixed and stored.
- Neural network architecture will consist of a single hidden layer with fixed number of neurons and activation function.
- Random seeds will be fixed during model initialization and training.
- Exact hyperparameters (learning rate, optimizer, epochs, batch size) will be documented.
- Gradient-based saliency maps will be computed using input gradients with respect to the predicted class.
- Written participant instructions will be stored and reused identically across conditions.
- Software environment (Python version, library versions) will be recorded.
- Code will be maintained in a version-controlled repository.
- Commit history will reflect major experimental stages.