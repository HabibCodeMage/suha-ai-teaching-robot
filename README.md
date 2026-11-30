# Suha: AI Teaching Robot (Final Year Project)

Suha is a teaching robot built as a university final year project. A teacher repeats the same lesson in class after class, and people carry unconscious bias. A robot can deliver the same lesson tirelessly and consistently, answer students' questions, and take attendance on its own.

This repository holds the AI side of the project: the model training notebooks and the Flask server the robot calls for vision, question answering and conversation.

## What Suha can do

| Capability | How it works |
|---|---|
| **Answer subject questions** | Retrieval-based question answering: a fine-tuned Dense Passage Retriever (DPR) finds the right passage in the course documents, and a RoBERTa model fine-tuned on SQuAD 2.0 extracts the answer (Haystack) |
| **Hold a conversation** | Intent-classification chatbot trained with Keras on a custom intents file (greetings, small talk, questions about Suha) |
| **Take attendance** | Face recognition against enrolled students, with attendance records stored in MongoDB |
| **Read the classroom** | Face detection plus emotion, age, gender and eye-state detection (OpenCV, dlib, DeepFace) |
| **Everyday questions** | Date, time and live weather (OpenWeather API) |

## Architecture

```
Robot / client app
        │  HTTP
        ▼
Flask API (Google Colab GPU, exposed with ngrok)
 ├── /qa                 DPR retriever + RoBERTa reader over course documents
 ├── /suhaBot            Keras intent chatbot
 ├── /webGpt             routes a question to the right skill (QA, date, weather)
 ├── /studentAttendance  face recognition → MongoDB Atlas
 ├── /faceGenderAge      age and gender estimation
 ├── /emotion, /race     DeepFace analysis
 ├── /eye                eye-state detection (dlib landmarks)
 └── /date, /time, /weather
```

## Repository layout

```
Training/
  ChatBotTraining/         intent chatbot training notebook
  QAModel/BERT/            DPR training notebook and DBMS question-answer dataset
  QAModel/Roberta-Base-Squad-Two/   RoBERTa fine-tuning on SQuAD 2.0
colabServer/
  SuhaServerFinal.ipynb    the Flask server, run on Colab with a GPU
  chatBotWeights/          trained chatbot model and intents
  documentFiles/           course documents the QA model searches
  dprWeights/, pytorch-flask-api/   links to the larger model weights (Google Drive)
```

## Tech stack

Python · PyTorch · TensorFlow / Keras · Haystack · Hugging Face Transformers (DPR, RoBERTa) · OpenCV · dlib · face_recognition · DeepFace · NLTK · Flask · ngrok · MongoDB Atlas · Google Colab

## Running the server

1. Open `colabServer/SuhaServerFinal.ipynb` in Google Colab and enable a GPU runtime.
2. Download the model weights from the links in `colabServer/dprWeights/` and `colabServer/pytorch-flask-api/`.
3. Add your own keys in the notebook: an OpenWeather API key, an ngrok auth token and a MongoDB Atlas connection string. Never commit real keys.
4. Run all cells. The ngrok URL printed at the end is the base URL for the robot or client app.

More detail on the datasets and training is in [`Training/README.md`](Training/README.md) and [`colabServer/README.md`](colabServer/README.md).
