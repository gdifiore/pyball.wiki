In order to get batting data, we'll be using functions found in `batting_stats.py` and `playerid_lookup.py`.

First, create a new file or open the python console and import pyball.

```python
import pyball
```
Now we need to find the baseball-reference id for the player we're searching. Let's use [Francisco Lindor](https://www.baseball-reference.com/players/l/lindofr01.shtml) as our example.

```python
pyball.playerid_lookup("Lindor", "Francisco")
```
After a brief minute it should come up with this result:
```
Gathering player lookup table. This may take a moment.  
 name_last name_first  key_bbref  mlb_played_first  mlb_played_last
0    lindor  francisco  lindofr01            2015.0           2018.0
```
So we're looking for the `key_bbref` which in this case is `lindofr01`.
Now we need the url of baseball-reference.com that points to Lindor's stats. Use the `makeURL` function in `utils.py` to do this
```python
url = pyball.makeURL("lindofr01")
```
and the result should be:
```python
'https://www.baseball-reference.com/players/l/lindofr01.shtml'
```

Now we need to parse the HTML of the page, get the batting stats table and make it into JSON.
First call the `url_to_beautiful_soup` function from `batting_stats.py`
```python
soup = pyball.url_to_beautiful_soup(url) # url is the one that was made with `pyball.makeURL`
```
Now lets parse the HTML and make the output valid JSON
```python
json = pyball.toValidJSON(str(pyball.batting_stats_from_soup(soup)))
```
Now if you print the JSON you'll get
```python
>>> print(json)
[{"Age": "21", "Team": "CLE", "League": "AL", "Games Played or Pitched": "99", "Plate Appearances": "438", "At Bats": "390", "Runs Scored/Allowed": "50", "Hits/Hits Allowed": "122", "2B": "22", "3B": "4", "HR": "12", "RBI": "51", "SB": "12", "CS": "2", "BB": "27", "SO": "69", "BA": ".313", "OBP": ".353", "SLG": ".482", "OPS": ".835", "OPX+": "121", "TB": "188", "GDP": "12", "HBP": "1", "SH": "13", "SF": "7", "IBB": "0", "Pos": "6/D", "Awards": "RoY-2", "Year": "2015"}, {"Age": "22", "Team": "CLE", "League": "AL", "Games Played or Pitched": "158", "Plate Appearances": "684", "At Bats": "604", "Runs Scored/Allowed": "99", "Hits/Hits Allowed": "182", "2B": "30", "3B": "3", "HR": "15", "RBI": "78", "SB": "19", "CS": "5", "BB": "57", "SO": "88", "BA": ".301", "OBP": ".358", "SLG": ".435", "OPS": ".794",
"OPX+": "106", "TB": "263", "GDP": "18", "HBP": "5", "SH": "3", "SF": "15", "IBB": "3", "Pos": "*6/D", "Awards": "AS,MVP-9,GG", "Year": "2016"}, {"Age": "23", "Team": "CLE", "League": "AL", "Games Played or Pitched": "159", "Plate Appearances": "723", "At Bats": "651", "Runs Scored/Allowed": "99", "Hits/Hits Allowed": "178", "2B": "44", "3B": "4", "HR": "33", "RBI": "89", "SB": "15", "CS": "3", "BB": "60", "SO": "93", "BA": ".273", "OBP": ".337", "SLG": ".505", "OPS": ".842", "OPX+": "114", "TB": "329", "GDP": "11", "HBP": "4", "SH": "5", "SF": "3", "IBB": "6", "Pos": "*6/D", "Awards": "AS,MVP-5,SS", "Year": "2017"}, {"Age": "24", "Team": "CLE", "League": "AL", "Games Played or Pitched": "106", "Plate Appearances": "496", "At Bats": "433", "Runs Scored/Allowed": "92", "Hits/Hits Allowed": "126", "2B": "34", "3B": "1", "HR": "27", "RBI": "67", "SB": "16", "CS": "4", "BB": "51", "SO": "75", "BA": ".291", "OBP": ".371", "SLG": ".561", "OPS": ".932", "OPX+": "144", "TB": "243", "GDP": "4", "HBP": "6", "SH": "3", "SF": "3", "IBB": "4", "Pos": "*6/D", "Awards": "AS", "Year": "2018"}]
```
And if that JSON is formatted it looks like:
```json
[
   {
      "Age":"21",
      "Team":"CLE",
      "League":"AL",
      "Games Played or Pitched":"99",
      "Plate Appearances":"438",
      "At Bats":"390",
      "Runs Scored/Allowed":"50",
      "Hits/Hits Allowed":"122",
      "2B":"22",
      "3B":"4",
      "HR":"12",
      "RBI":"51",
      "SB":"12",
      "CS":"2",
      "BB":"27",
      "SO":"69",
      "BA":".313",
      "OBP":".353",
      "SLG":".482",
      "OPS":".835",
      "OPX+":"121",
      "TB":"188",
      "GDP":"12",
      "HBP":"1",
      "SH":"13",
      "SF":"7",
      "IBB":"0",
      "Pos":"6/D",
      "Awards":"RoY-2",
      "Year":"2015"
   },
   {
      "Age":"22",
      "Team":"CLE",
      "League":"AL",
      "Games Played or Pitched":"158",
      "Plate Appearances":"684",
      "At Bats":"604",
      "Runs Scored/Allowed":"99",
      "Hits/Hits Allowed":"182",
      "2B":"30",
      "3B":"3",
      "HR":"15",
      "RBI":"78",
      "SB":"19",
      "CS":"5",
      "BB":"57",
      "SO":"88",
      "BA":".301",
      "OBP":".358",
      "SLG":".435",
      "OPS":".794",
      "OPX+":"106",
      "TB":"263",
      "GDP":"18",
      "HBP":"5",
      "SH":"3",
      "SF":"15",
      "IBB":"3",
      "Pos":"*6/D",
      "Awards":"AS,MVP-9,GG",
      "Year":"2016"
   },
   {
      "Age":"23",
      "Team":"CLE",
      "League":"AL",
      "Games Played or Pitched":"159",
      "Plate Appearances":"723",
      "At Bats":"651",
      "Runs Scored/Allowed":"99",
      "Hits/Hits Allowed":"178",
      "2B":"44",
      "3B":"4",
      "HR":"33",
      "RBI":"89",
      "SB":"15",
      "CS":"3",
      "BB":"60",
      "SO":"93",
      "BA":".273",
      "OBP":".337",
      "SLG":".505",
      "OPS":".842",
      "OPX+":"114",
      "TB":"329",
      "GDP":"11",
      "HBP":"4",
      "SH":"5",
      "SF":"3",
      "IBB":"6",
      "Pos":"*6/D",
      "Awards":"AS,MVP-5,SS",
      "Year":"2017"
   },
   {
      "Age":"24",
      "Team":"CLE",
      "League":"AL",
      "Games Played or Pitched":"106",
      "Plate Appearances":"496",
      "At Bats":"433",
      "Runs Scored/Allowed":"92",
      "Hits/Hits Allowed":"126",
      "2B":"34",
      "3B":"1",
      "HR":"27",
      "RBI":"67",
      "SB":"16",
      "CS":"4",
      "BB":"51",
      "SO":"75",
      "BA":".291",
      "OBP":".371",
      "SLG":".561",
      "OPS":".932",
      "OPX+":"144",
      "TB":"243",
      "GDP":"4",
      "HBP":"6",
      "SH":"3",
      "SF":"3",
      "IBB":"4",
      "Pos":"*6/D",
      "Awards":"AS",
      "Year":"2018"
   }
]
```

[Now you can parse the JSON using the python `json` module.](https://github.com/SummitCode/pyball/wiki/Parsing-Data)