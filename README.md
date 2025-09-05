Road Accident Analysis in India
Project Overview

This project analyzes road accident data in India using Python, Pandas, and Plotly. It provides interactive visualizations for:

Total accidents per state for the latest year

Trend of accidents over the years across India

Monthly accident patterns

Heatmap of accidents by state and month

The visualizations make it easy to explore trends and patterns in road accidents.

Dataset

File: only_road_accidents_data_month2.csv

Columns:

STATE/UT – State or Union Territory

YEAR – Year of accident

JANUARY … DECEMBER – Monthly accidents

TOTAL – Total accidents in the year

Technologies Used

Python 3.x

Pandas – Data manipulation

Plotly – Interactive visualizations

Installation

Install required libraries:

pip install pandas plotly


Optional (for Jupyter notebooks):

pip install notebook jupyterlab

Usage

Load the dataset

import pandas as pd

file_path = r"C:\Users\Lenovo\Downloads\archive (1)\only_road_accidents_data_month2.csv"
df = pd.read_csv(file_path)


Visualizations

Total Accidents by State (Latest Year)

Total Road Accidents Trend Over Years

Monthly Accident Trend (Latest Year)

Heatmap: States vs Months (Latest Year)

The full Python code for all charts is in the main script.

Features

Interactive bar charts, line charts, and heatmaps

Insights into latest year and multi-year trends

Easy-to-read monthly and state-level accident analysis

Fully Python-based, no Excel required

License

This project is open-source and free to use for educational or personal purposes.
