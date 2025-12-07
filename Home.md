Welcome to the AI-Driven Automation with Make & Google Sheets wiki!

[Integration Google Sheets.blueprint.json](https://github.com/user-attachments/files/24017914/Integration.Google.Sheets.blueprint.json)
![AutomationaAIinMake](https://github.com/user-attachments/assets/06d28a76-a74e-4325-b970-bd500fc0f583)

This project implements an end-to-end automation workflow that processes customer comments using Artificial Intelligence and updates the results in real time. The system is built with Make.com, integrated with Google Sheets, and uses a HuggingFace sentiment-analysis model for text classification.

The goal of this automation is to provide a scalable, low-code solution capable of monitoring new entries, sending them to a machine-learning model for analysis, and storing the resulting sentiment automatically, without the need for manual intervention.

**Workflow Overview**

The automation follows a three-step pipeline:

1. Google Sheets – Watch New Rows

The scenario continuously monitors a Google Sheets document for newly added comments.
When a new row appears, the automation extracts fields such as:

* Customer ID

* Date

* Comment text

* Score

* Channel

* Table number

(This configuration is defined in the Make blueprint.)

2. HTTP Request to HuggingFace API

The extracted customer comment is sent to the HuggingFace model
nlptown/bert-base-multilingual-uncased-sentiment,
which returns a probability distribution for sentiment scores (1 to 5 stars).

The automation performs:

* JSON payload construction

* API authentication

* Error handling

* Response parsing

This allows real-time processing and classification of customer sentiment using a multilingual transformer model.

3. Google Sheets – Update Row

* Once the sentiment value is returned by the AI model, the automation writes the predicted value back into the corresponding row in Google Sheets.

* This closes the loop, transforming a simple spreadsheet into an AI-enhanced feedback-analysis system capable of scaling without additional manual effort.

**Key Features**

* Fully automated AI workflow

* Integration with Google Sheets as both input and output

* Real-time text classification using HuggingFace Transformers

* Low-code configuration with Make.com

* Error-handling, filtering and structured API calls

* Practical example of combining automation tools with machine learning models

**Technologies Used**

* Make.com (workflow automation)

* Google Sheets API

* HTTP module with JSON payloads

* HuggingFace Sentiment Analysis Model

* Low-code/no-code automation pipelines

**Use Cases**

This automation can be applied to:

* Customer feedback analysis

* Review monitoring systems

* Restaurant or service-sector sentiment dashboards

* Automatic labelling of incoming comments for BI reporting

* Preprocessing data for Power BI or Machine Learning pipelines
