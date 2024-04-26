## Features
Our project consists of 3 main features that builds on existing HuggingFace models.

HuggingFace is an open-source library that contains a large library of pre-trained models for NLP tasks. We chose to use HuggingFace's pre-trained models as they allow users to leverage transfer learning without the need to train from scratch, significant reducing the time and effort required for model development.

### Sentiment Analysis
Sentiment analysis is an NLP technique that analyses the emotional tone in a piece of text, typically classifying it into positive, negative, or neutral. Apart from customer reviews, applications of sentiment analysis can extend to other sectors such as social media monitoring and market research.

Our algorithm fine-tunes the existing HuggingFace DistilBERT model based on pre-labelled, domain-specific data (i.e. banking), allowing it to perform better in our use case. Sentiment analysis allows us to classify reviews into positive or negative without the need for manual labelling.

### Intent Extraction
Intent extraction is a type of Natural Language Understanding (NLU) task that allows us to extract the purpose, intention, or idea from a body of text. While there is no specific model for intent extraction, some techniques for this include:
1. Text summarisation -- condenses large chunks of text into a succinct summary, capturing the essential information and main ideas of the original text
2. Topic modelling -- uses unsupervised machine learning to identify clusters of similar words in a body of text
3. Keyword extraction -- automatically identifies and extracts the most relevant keywords from a text input

Our final model makes use of keyword extraction to identify areas of satisfaction (keywords associated with positive sentiment) and improvement (keywords associated with negative sentiment).

### GPT for Review Reply
GPTs, or generative pre-trained transformers, are general-purpose language prediction models that uses deep learning for tasks such as language translation, document summarisation, and text generation.

In our case, the HuggingFace OpenAI GPT-2 model was fine-tuned for responding to customer reviews (text generation). Ideally, the automatic generation of responses would allow the organisation to reduce time and labour costs, so that they would be able to focus on other areas of higher priority.

#### Prompt Engineering
Prompt engineering refers to the design and optimisation of prompts (inputs) to improve the output of LLMs for specific tasks. Prompt engineering was performed on our fine-tuned model.

## Our Solution Architecture
![architecture](https://github.com/weixuanontherun/DSA3101_Group-19/assets/136544340/85db24e4-bcee-4511-9620-a54763b9cc3d)
