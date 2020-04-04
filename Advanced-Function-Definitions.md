This wiki page provides the definitions of all functions in pyball and what their inputs are.

**`utils.py`**

```python
def createPlayerURL(bbref_key)
```
Creates baseball-reference URL with the inputted player key (from `playerid_lookup()`)
```python
def toValidJSON(json_string)
```
Changes single quotes to double quotes for functions that output invalid JSON strings
```python
def stats_to_json(dataFrame)
```
Turn pandas data frame into json
```python
def createTeamURL(team, year)
```
Creates baseball-reference URL with the inputted shortened team name and the given year