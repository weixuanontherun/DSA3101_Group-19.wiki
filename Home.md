# Sentiment Analysis of Customer Feedback

## Introduction
*Insert intro

## Features

### Sentiment Analysis

### Intent Extraction

### GPT for Review Reply

## Our Solution Architecture

## Installation of App
Before trying to run the app, make sure you have started docker on your machine. To create the two docker containers (database and app), run `docker-compose up`. For faster runs of the fine-tuned pre-trained models, it is advised that you connect the app to a GPU (such that your uploaded data gets processed faster). 

## Usage of App 
When uploading data, the webpage may seem to have finished loading even though the process of processing the newly uploaded data is not finished. Users can see their progress by opening a new tab with the API localhost:3000/new_data and observe how long the API takes to load. When loaded finish with a text that says file has finished processing, users should be able to see that the database has been updated with the new processed data and the webpages have been edited with the changes. Users can filter for the uploaded data by searching for null in generated reply content in the customer review webpage. 



