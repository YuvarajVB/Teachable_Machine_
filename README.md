
# TEACHABLE MACHINE PROJECT

## AIM
To create, train, and test a simple machine learning model using Google’s Teachable Machine for identifying tablet devices and mobile phones through image classification.

---

# MODEL TYPE CHOSEN
Image Classification

---

# PROCEDURE

## Step 1: Access Teachable Machine

1. Open the Google Teachable Machine website:
   https://teachablemachine.withgoogle.com/

2. Click on “Get Started”.

3. Select “Image Project”.

4. Choose “Standard Image Model”.

---

## Step 2: Create and Collect Dataset

### Classes Created

1. Tablet
2. Mobile Phone

---

### Dataset Collection

- Images were collected using uploaded internet images and webcam captures.
- Around 15–20 image samples were used for each class.
- Different image angles, lighting conditions, and backgrounds were included to improve dataset diversity.

---

### Data Diversity Included

- Different tablet models and smartphone models
- Different viewing angles
- Different backgrounds
- Slight zoom and rotation variations
- Different lighting conditions

---

# Step 3: Train the Model

1. Click on the “Train Model” button.
2. Wait for the training process to complete.
3. Observe the prediction accuracy during training.

---

## Training Observation

- The model trained successfully.
- Accuracy improved gradually during training.
- The model was able to distinguish between tablets and mobile phones effectively.

---

# Step 4: Test the Model

## Testing Method

The trained model was tested using uploaded test images and live webcam input.

---

# OUTPUT

## 1. Dataset Collection / Upload

- Uploaded multiple images of tablets and smartphones.
- Verified that each class contained enough image samples before training.
<img width="1907" height="905" alt="Screenshot 2026-05-19 104225" src="https://github.com/user-attachments/assets/94dcc9f6-735b-40f7-8ac6-7ca97c21b732" />


---

## 2. Model Training

- The training process completed successfully.
- The model showed good prediction accuracy during training.
<img width="1917" height="989" alt="Screenshot 2026-05-19 103259" src="https://github.com/user-attachments/assets/d6efef59-d60a-49fc-9b64-07e475ccb3e6" />!

---

## 3. Live Testing / Prediction Output

- The webcam was used to test live predictions.
- The model identified tablets and smartphones in real time with prediction percentages.
<img width="1893" height="1019" alt="Screenshot 2026-05-19 104342" src="https://github.com/user-attachments/assets/e83ef976-5a53-414b-bb00-00a98938b282" />

---

# TEST RESULTS

| S.No | Test Case | Expected Output | Predicted Output | Result |
|------|------------|----------------|------------------|---------|
| 1 | Smartphone image | Mobile Phone | Mobile Phone | Correct |
| 2 | Android tablet image | Tablet | Tablet | Correct |
| 3 | Tilted mobile phone image | Mobile Phone | Mobile Phone | Correct |
| 4 | Large screen tablet image | Tablet | Tablet | Correct |
| 5 | Different background phone image | Mobile Phone | Mobile Phone | Correct |

---

# OBSERVATIONS

- The model successfully identified tablets and mobile phones with high accuracy.
- Prediction speed was fast during testing.
- Accuracy slightly decreased for blurry or unclear images.
- Similar-looking devices sometimes caused minor confusion.

---

# REFLECTION QUESTIONS

## 1. What worked well in your model?

The model correctly identified most tablet and mobile phone images with high accuracy. Live predictions were fast and responsive.

---

## 2. What challenges did you face during dataset collection or testing?

Some tablets and mobile phones looked visually similar, especially large smartphones and small tablets. Low-light images also reduced prediction accuracy.

---

## 3. How could you improve the model’s performance?

The model performance can be improved by:
- Collecting more training samples
- Using clearer images
- Adding more device variations
- Including different lighting and background conditions

---

# TOOLS USED

- Google Teachable Machine
- Webcam
- GitHub
- Internet Images

---

# RESULT

The Teachable Machine model was successfully trained and tested to classify tablets and mobile phones with good accuracy.
