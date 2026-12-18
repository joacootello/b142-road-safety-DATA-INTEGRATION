# UK Road Safety Data Integration with Apache Spark

Individual project for B142 Data Integration, Gisma University of Applied Sciences
Joaquin Tello Alvarado
GH1045157

## Overview
This project joins UK road collision, casualty and bank holiday data.
Cleaned the data with PySpark, then saved it in Parquet and answer three questions with SQL:

1. At what time and which day do most collisions happen?
2. Which speed limit are injuries most serious?
3. Are there more collisions on bank holidays than normal days?

## Where does data come from
- [Road safety open data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)
- [UK bank holidays](https://www.gov.uk/bank-holidays.json), GOV.UK (JSON)

## How to use it:
1. First open the file ".dbc" or ".ipynb" in Databricks.
2. Create a catalog called "b142" or change the name inside the notebook.
3. Execute the first cell of the code to create the "raw" volume.
4. Download all three data files and upload them to that volume.
5. Click "run all".

## What I found:
- There are more collisions at 17:00 and on fridays.
- Injuries are more serious on 60 mph roads (28.2%).
- Bank holidays have 31% less collisions per day than normal days (England and Wales).

## Video:
Link: https://youtu.be/eQ3VBNXiN6s
