# Sentiment Analysis of Customer Feedback

## Introduction
This project streamlines the process of analysing customer feedback through the use of various Natural Language Processing (NLP) techniques. It will also allow users to overcome the limitations of manual analysis, which is typically time-consuming and error-prone.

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


## Installation of App
Before trying to run the app, make sure you have started docker on your machine. To create the two docker containers (database and app), run `docker-compose up`. For faster runs of the fine-tuned pre-trained models, it is advised that you connect the app to a GPU (such that your uploaded data gets processed faster). 

## Usage of App 
To open the HTML webpages, double click on .HTML files or use the live server extension included in VS code.
When uploading data, the webpage may seem to have finished loading even though the process of processing the newly uploaded data is not finished. Users can see their progress by opening a new tab with the API localhost:3000/new_data and observe how long the API takes to load. When loaded finish with a text that says file has finished processing, users should be able to see that the database has been updated with the new processed data and the webpages have been edited with the changes. Users can filter for the uploaded data by searching for null in generated reply content in the customer review webpage. 

## Front-end 
Our front-end consist of 

HTML: index.html, wordcloud.html, customer_reviews.html, upload_csv.html

JS: dashboard.js, wordcloud.js, customer_review.js, upload_csv.js

css: styles.css

Reason for this structure:

1) Breaking down the front-end into multiple HTML and JavaScript files enhances its modularity and maintainability. Each file represents a specific feature or component, making the codebase easier to understand, navigate, and modify. 

2) Organising code into smaller files fosters better collaboration among team members. With clear file organization, multiple people can work on different parts of the application simultaneously, reducing conflicts and enhancing team efficiency. 

3) Multiple HTML and JavaScript files provide a scalable architecture for the project. This approach enables us to organise the codebase effectively and add new features or components without compromising its structure. It also facilitates the incorporation of third-party libraries or frameworks, ensuring that the application remains flexible and adaptable to future changes and enhancements.




How the different components of our frontend work together:

### HTML 

Our web application's structure is laid out in HTML across four main files:

- index.html: Serves as the dashboard's homepage.
- wordcloud.html: Utilized for rendering the word cloud visualization.
- customer_reviews.html: Displays customer reviews and feedback.
- upload_csv.html: Provides the interface for users to upload CSV files.

These HTML files are interconnected through navigational links, usually in a menu or sidebar, allowing our users to click and move between the different segments of the application.

### CSS 

- styles.css: This one CSS file gives a universal look and feel to our web application. It is linked within the <head> section of each HTML file, ensuring consistent styling across:

  - The header and the main layout.
  - The navigation elements.
  - Buttons, forms, and tables found within the index.html, wordcloud.html, customer_reviews.html, and upload_csv.html.

### JavaScript

Each HTML file is associated with a corresponding JavaScript file that dictates its behavior:

- dashboard.js: Linked to index.html, this script might handle dynamic widgets or data summaries on the dashboard.
- wordcloud.js: This script is utilized in wordcloud.html to generate and control word cloud visualizations from user data.
- customer_review.js: Associated with customer_reviews.html, it likely manages searching, filtering, and sorting functionalities within the customer reviews table.
- upload_csv.js: Linked to upload_csv.html, it handles the file selection, upload process, feedback, and error messaging.

The inclusion of each JavaScript file is at the bottom of the <body> section of its corresponding HTML page using a <script src="..."> tag.

Within the GXS Dashboard, elements like buttons or menu items in index.html would act as links to wordcloud.html, customer_reviews.html, and upload_csv.html, by using <a> tags with href attributes pointing to these HTML files, creating the navigational structure of the app.

The styles.css file is referenced in each HTML file's <head> section to apply global styles, ensuring all pages have the same header, font, color scheme, and more.

Each JavaScript file (e.g., dashboard.js, wordcloud.js, etc.) is responsible for adding functionality to its related HTML file. They add event listeners for user actions, communicate with the server, and update the user interface accordingly.

When a user interacts with the app (for example, uploading a file through upload_csv.html), the upload_csv.js captures the user's file input, handles the uploading process, and if needed, other scripts (like dashboard.js) will update the dashboard view (index.html) with new data visualizations or summaries based on the uploaded file.






