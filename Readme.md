# RAG-Based AI Teaching Assistant

This project is a Retrieval-Augmented Generation (RAG) based AI Teaching Assistant
that allows users to ask questions from their own video-based learning content.

## How This Project Works

Video Files  
→ Audio Extraction  
→ Speech to Text (JSON)  
→ Vector Embeddings  
→ Context Retrieval  
→ LLM Response  

# How to use this RAG AI Teaching Assistant on you own data
## Step 1- Collect your videos
Move all your video files to video folder

## Step 2 - Convert to mp3
Convert all the video files to mp3 by running video_to_mp3

## Step 3 - Convert mp3 to json
Convert all the mp3 files to json by running mp3_to_json

## Step 4 - Convert the json files to Vectors
Use the file preprocess_json to convert the json files to a dataframe with Embeddings and save it as a joblib pickle

## Step 5 - Prompt generation and feeding to LLM
Read the joblib file and load it into the memory. Then create a relevant prompt as per the user query and feed it to the LLM.
