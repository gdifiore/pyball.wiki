In order to get batting data, we'll be using functions found in `team_batting_stats.py` and `playerid_lookup.py`.

First, create a new file or open the python console and import pyball.

```python
import pyball
```
For teams, you need to know the shortened version of the name that shows up on the scoreboard during games (e.g. Padres = SDP) and the year you want data for and you can find the URL to use. This example shows creating the URL for the 2019 Padres team.
```python
url = pyball.createTeamURL("SDP", "2019")
```
and the result should be
```python
'https://www.baseball-reference.com/teams/SDP/2019.shtml'
```
which is a valid URL!

Now we need to parse the HTML of the page, get the batting stats table and make it into JSON.
First call the `url_to_beautiful_soup` function from `batting_stats.py`
```python
soup = pyball.url_to_beautiful_soup(url) # url is the one that was made with `pyball.makeURL`
```
Now lets parse the HTML and print a `pandas` table
```python
table = pyball.get_team_batting_stats(soup, 'all')
```
And once we have that table, we can turn it into JSON with
```python
json = pyball.stats_to_json(table)
```
Then you will have valid JSON data of the team's batting data!

[Now you can parse the JSON using the python `json` module.](https://github.com/SummitCode/pyball/wiki/Parsing-Data)