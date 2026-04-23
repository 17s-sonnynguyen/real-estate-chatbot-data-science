# Real Estate Chatbot (Data Science Project)

## Overview

This project demonstrates how data science can be used to build an interactive chatbot that answers questions about real estate data. Instead of focusing on a traditional machine learning pipeline, the project emphasizes transforming raw data into a user-facing application.

The chatbot allows users to explore property data using natural language queries, such as asking about average prices, locations, and property characteristics.

## Project Objectives

- Understand and clean a real-world real estate dataset
- Perform targeted exploratory data analysis (EDA)
- Build a rule-based chatbot using Python and pandas
- Map natural language queries to data-driven responses
- Demonstrate how data science can power simple interactive systems

## Dataset

The dataset contains real estate listings with features such as:

- Property price
- Location (city)
- Number of bedrooms and bathrooms
- Property type
- Listing date

The data was cleaned and processed to support efficient querying and chatbot responses.

## Project Structure

The project is organized into the following parts:

1. Problem Statement
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Chatbot Development
6. Testing and Evaluation
7. Conclusion

All steps are implemented within JupyterLab.

## Chatbot Functionality

The chatbot supports queries such as:

- Average price by city
- Average price in a specific city
- Price statistics
- Price based on number of bedrooms
- Property type distribution

Example:

User: average price in Dubai
Bot: Average price in Dubai is 2,587,409 AED

## Key Insights

- Dubai has the highest number of listings in the dataset
- Property prices vary significantly across cities
- Larger properties tend to have higher prices
- The dataset primarily contains apartments

## Limitations

- The chatbot relies on keyword matching and does not fully understand natural language
- It cannot handle complex or ambiguous queries
- The dataset is limited in property variety
- No advanced NLP or machine learning model is used

## Future Improvements

- Integrate a language model for better query understanding
- Expand the dataset with more property types and features
- Add a web interface such as Streamlit
- Improve intent detection and query flexibility

## Technologies Used

- Python
- pandas
- JupyterLab

## Conclusion

This project highlights how data science can go beyond analysis and be used to build practical, user-facing tools. By combining data exploration with simple system design, it is possible to create an interactive chatbot that provides meaningful insights from real-world data.