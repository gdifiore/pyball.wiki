# Player ID Lookup
`pyball` provides functionality to find the "keys" used by various stat websites to locate a given player's data. **Note:** Accent marks matter.

To get started, create a new Jupyter Notebook and use the following code:
```python
from pyball import playerid_lookup, get_lookup_table

table = get_lookup_table()
```

because all we are doing is looking up a player ID, we will not import everything from `pyball`.

`get_lookup_table()` will do all the hard work for us, it will download a bunch of `csv`s that store these player "keys", concatenate, and put them into a pandas database for us to use. You can print it if you want, however it will be very large.

Next, we can just tell a different function what player we want to search for:
```python
playerid_lookup("clase", "emmanuel")
```

simply put a player's last name as the first argument, and their first name as the second (you can also search just by last name).
<table class="dataframe" border="1">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name_last</th>
      <th>name_first</th>
      <th>key_bbref</th>
      <th>key_mlbam</th>
      <th>mlb_played_first</th>
      <th>mlb_played_last</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>clase</td>
      <td>emmanuel</td>
      <td>claseem01</td>
      <td>661403.0</td>
      <td>2019.0</td>
      <td>2022.0</td>
    </tr>
  </tbody>
</table>
there it is! All the "keys" that correspond to Emmanuel Clase on the websites `pyball` currently supports (Baseball-Reference and Baseball Savant).

## What if multiple players have the same name?
This is why the "keys" are useful, even if two players have the same name, they will have different "key" values. Let us try an example:

```python
playerid_lookup("ramírez", "josé")
```
<table class="dataframe" border="1">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name_last</th>
      <th>name_first</th>
      <th>key_bbref</th>
      <th>key_mlbam</th>
      <th>mlb_played_first</th>
      <th>mlb_played_last</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>ramírez</td>
      <td>josé</td>
      <td>NaN</td>
      <td>691342.0</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1</th>
      <td>ramírez</td>
      <td>josé</td>
      <td>ramirjo02</td>
      <td>542432.0</td>
      <td>2014.0</td>
      <td>2018.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>ramírez</td>
      <td>josé</td>
      <td>ramirjo01</td>
      <td>608070.0</td>
      <td>2013.0</td>
      <td>2022.0</td>
    </tr>
  </tbody>
</table>

It will simply print all players that match the search criteria, and the user can determine which "key" fits the player they were searching for.