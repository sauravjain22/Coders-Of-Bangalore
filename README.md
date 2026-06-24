# Coders Of Bangalore

## Overview

Coders Of Bangalore is a Python-based data analysis project that extracts, cleans, structures, and analyzes social media profile data from Bangalore's tech community.

Note: This project dont use any fancy libraries like Numpy,pandas etc , cocnepts are purely python based.

The project transforms raw profile information into structured JSON data and performs exploratory analysis to discover insights such as top creators, most followed accounts, posting activity, and community categories.

## Features

* Read and process raw profile datasets
* Parse unstructured text into structured records
* Convert data into JSON format
* Extract profile statistics
* Identify accounts with:

  * Maximum posts
  * Maximum followers
  * Maximum following
* Discover unique creator categories
* Perform basic exploratory data analysis

## Technologies Used

* Python
* Jupyter Notebook
* JSON
* Data Cleaning
* Data Parsing
* Data Analysis

## Dataset Files

* initialdata.txt
* finaldata.txt

## Generated Output

* Formatted_final_data.json

## Project Workflow

1. Load raw profile data
2. Split profiles into individual records
3. Extract profile attributes:

   * Username
   * Number of Posts
   * Followers
   * Following
   * Name
   * Category
   * Bio
4. Convert records into structured JSON
5. Perform analytical queries on the dataset

## Sample Analyses

### Most Followed Profile

Find the profile with the highest follower count.

### Most Active Creator

Identify the profile with the highest number of posts.

### Highest Following Count

Determine which creator follows the most accounts.

### Community Categories

Analyze and identify unique categories within Bangalore's tech ecosystem.

Examples include:

* Software Engineer
* Data Scientist
* Developer
* Entrepreneur
* Product Manager
* Recruiter
* Founder
* Educator

## Learning Outcomes

This project helped develop skills in:

* Python Programming
* Data Cleaning
* String Manipulation
* JSON Processing
* Data Analysis
* Exploratory Data Analysis (EDA)

## Future Improvements

* Visualizations using Matplotlib and Seaborn
* Category-wise analytics
* Follower distribution analysis
* Dashboard using Streamlit
* Recommendation engine for creator discovery


