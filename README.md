# Football Data Portraits
Trends and phenomena in football data.

## Data Sources
### Pro Football Reference
This project scrapes player and team data from [Pro Football Reference](https://www.sports-reference.com/data_use.html) in compliance with their [data](https://www.sports-reference.com/data_use.html) and [bot traffic](https://www.sports-reference.com/bot-traffic.html) site terms.

## Requirements
Google Chrome installed

## Installation
```
pip install -r requirements.txt
```

## Execution
Pro Football Reference currently has one or two modal dialogs that pop up when the first page of the site loads. At the moment I haven't been able to realiably close them programatically. So when the first page of the website loads, you currently need to manually click and close any pop ups that you see. After this, the program should resume and be able to interact with the rest of the elements of the website without interruption.
```
python main.py
```

## Output
output/players.csv

output/schools.csv