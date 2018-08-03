Once you have the json data, you have to parse it to get the data you want.

First, make a file or open the python terminal and import the json python module.
```python
import json
```
Now copy the json data you got into a string called `json_data`. (Here I'm using [Francisco Lindor](https://www.baseball-reference.com/players/l/lindofr01.shtml)'s stats.)
```python
json_data = ''[{"Age": "21", "Team": "CLE", "League": "AL", "Games Played or Pitched": "99", "Plate Appearances": "438", "At Bats": "390", "Runs Scored/Allowed": "50", "Hits/Hits Allowed": "122", "2B": "22", "3B": "4", "HR": "12", "RBI": "51", "SB": "12", "CS": "2", "BB": "27", "SO": "69", "BA": ".313", "OBP": ".353", "SLG": ".482", "OPS": ".835", "OPX+": "121", "TB": "188", "GDP": "12", "HBP": "1", "SH": "13", "SF": "7", "IBB": "0", "Pos": "6/D", "Awards": "RoY-2", "Year": "2015"}, {"Age": "22", "Team": "CLE", "League": "AL", "Games Played or Pitched": "158", "Plate Appearances": "684", "At Bats": "604", "Runs Scored/Allowed": "99", "Hits/Hits Allowed": "182", "2B": "30", "3B": "3", "HR": "15", "RBI": "78", "SB": "19", "CS": "5", "BB": "57", "SO": "88", "BA": ".301", "OBP": ".358", "SLG": ".435", "OPS": ".794",
"OPX+": "106", "TB": "263", "GDP": "18", "HBP": "5", "SH": "3", "SF": "15", "IBB": "3", "Pos": "*6/D", "Awards": "AS,MVP-9,GG", "Year": "2016"}, {"Age": "23", "Team": "CLE", "League": "AL", "Games Played or Pitched": "159", "Plate Appearances": "723", "At Bats": "651", "Runs Scored/Allowed": "99", "Hits/Hits Allowed": "178", "2B": "44", "3B": "4", "HR": "33", "RBI": "89", "SB": "15", "CS": "3", "BB": "60", "SO": "93", "BA": ".273", "OBP": ".337", "SLG": ".505", "OPS": ".842", "OPX+": "114", "TB": "329", "GDP": "11", "HBP": "4", "SH": "5", "SF": "3", "IBB": "6", "Pos": "*6/D", "Awards": "AS,MVP-5,SS", "Year": "2017"}, {"Age": "24", "Team": "CLE", "League": "AL", "Games Played or Pitched": "106", "Plate Appearances": "496", "At Bats": "433", "Runs Scored/Allowed": "92", "Hits/Hits Allowed": "126", "2B": "34", "3B": "1", "HR": "27", "RBI": "67", "SB": "16", "CS": "4", "BB": "51", "SO": "75", "BA": ".291", "OBP": ".371", "SLG": ".561", "OPS": ".932", "OPX+": "144", "TB": "243", "GDP": "4", "HBP": "6", "SH": "3", "SF": "3", "IBB": "4", "Pos": "*6/D", "Awards": "AS", "Year": "2018"}]''
```
**Note:** you must use single quotes ('') at the beginning and end of json strings in python<br><br>
Next we need to load the data into json module.
```python
parsed_json = json.loads(json_data)
```
Now we can get any data we want from the json. Let's get Lindor's batting average from 2017.
```python
batting_average = parsed_json[3]["BA"]
```
So we're parsing the JSON so we get the Batting Average (BA) in from his 3rd year (in the 3rd set of curly braces {})

And if we print that we should get ".291"
```python
>>> print(batting_average)
.291
```