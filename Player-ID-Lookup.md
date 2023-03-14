# Player ID Lookup
`pyball` provides functionality to find the "keys" used by various stat websites to locate a given player's data. **Note:** Accent marks matter.

To get started, create a new Jupyter Notebook and use the following code:
```python
from pyball import playerid_lookup

table = playerid_lookup.get_lookup_table()
```

because all we are doing is looking up a player ID, we will not import everything from `pyball`.

`get_lookup_table()` will do all the hard work for us, it will download a bunch of `csv`s that store these player "keys", concatenate, and put them into a pandas database for us to use. You can print it if you want, however it will be very large.

Next, we can just tell a different function what player we want to search for:
```python
playerid_lookup("clase", "emmanuel")
```

simply put a player's last name as the first argument, and their first name as the second (you can also search just by last name).
<html>
<body>
<!--StartFragment--><div class="output_container" style="width: 1232px; color: rgb(225, 228, 232); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; position: absolute; overflow: hidden; max-height: 37px; top: 82px; height: 37px;"><div id="1491cf47-05fd-4a15-8136-8b4289a8b6e2" class="output" output-mime-type="application/vnd.code.notebook.stdout" style="font-size: var(--notebook-cell-output-font-size); width: var(--notebook-output-width); margin-left: var(--notebook-output-left-margin); padding-top: var(--notebook-output-node-padding); padding-right: var(--notebook-output-node-padding); padding-bottom: var(--notebook-output-node-padding); padding-left: var(--notebook-output-node-left-padding); box-sizing: border-box; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; background-color: var(--theme-notebook-output-background); border-top: none !important; overflow-x: auto; position: absolute; top: 0px; left: 0px;"><span class="output-stream" output-item-id="1491cf47-05fd-4a15-8136-8b4289a8b6e2" style="display: inline-block; width: 1156px; line-height: var(--notebook-cell-output-line-height); font-family: var(--notebook-cell-output-font-family); font-size: var(--notebook-cell-output-font-size); user-select: text; cursor: auto; overflow-wrap: break-word; white-space: pre;"><span><span class="">Gathering player lookup table. This may take a moment.
</span></span></span></div></div><div class="output_container" style="width: 1232px; color: rgb(225, 228, 232); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; position: absolute; overflow: hidden; max-height: 69px; top: 119px; height: 69px;"><div id="3db66554-3ffa-4d00-b866-8c47f2cf67ae" class="output" style="font-size: var(--notebook-cell-output-font-size); width: var(--notebook-output-width); margin-left: var(--notebook-output-left-margin); padding-top: var(--notebook-output-node-padding); padding-right: var(--notebook-output-node-padding); padding-bottom: var(--notebook-output-node-padding); padding-left: var(--notebook-output-node-left-padding); box-sizing: border-box; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; background-color: var(--theme-notebook-output-background); border-top: none !important; overflow-x: auto; position: absolute; top: 0px; left: 0px;"><div class="output_html"><div>

  | name_last | name_first | key_bbref | key_mlbam | mlb_played_first | mlb_played_last
-- | -- | -- | -- | -- | -- | --
clase | emmanuel | claseem01 | 661403.0 | 2019.0 | 2022.0

</div></div></div></div><!--EndFragment-->
</body>
</html>

there it is! All the "keys" that correspond to Emmanuel Clase on the websites `pyball` currently supports (Baseball-Reference and Baseball Savant).

## What if multiple players have the same name?
This is why the "keys" are useful, even if two players have the same name, they will have different "key" values. Let us try an example:

```python
playerid_lookup("ramírez", "josé")
```

<html>
<body>
<!--StartFragment--><div class="output_container" style="width: 1232px; color: rgb(225, 228, 232); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; position: absolute; overflow: hidden; max-height: 37px; top: 82px; height: 37px;"><div id="6bfb94e3-a69b-49c0-9b60-ba2426b5f77b" class="output" output-mime-type="application/vnd.code.notebook.stdout" style="font-size: var(--notebook-cell-output-font-size); width: var(--notebook-output-width); margin-left: var(--notebook-output-left-margin); padding-top: var(--notebook-output-node-padding); padding-right: var(--notebook-output-node-padding); padding-bottom: var(--notebook-output-node-padding); padding-left: var(--notebook-output-node-left-padding); box-sizing: border-box; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; background-color: var(--theme-notebook-output-background); border-top: none !important; overflow-x: auto; position: absolute; top: 0px; left: 0px;"><span class="output-stream" output-item-id="6bfb94e3-a69b-49c0-9b60-ba2426b5f77b" style="display: inline-block; width: 1156px; line-height: var(--notebook-cell-output-line-height); font-family: var(--notebook-cell-output-font-family); font-size: var(--notebook-cell-output-font-size); user-select: text; cursor: auto; overflow-wrap: break-word; white-space: pre;"><span><span class="">Gathering player lookup table. This may take a moment.
</span></span></span></div></div><div class="output_container" style="width: 1232px; color: rgb(225, 228, 232); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; position: absolute; overflow: hidden; max-height: 122px; top: 119px; height: 122px;"><div id="91044523-9afc-4c22-a1a5-5e3035a31ffc" class="output" style="font-size: var(--notebook-cell-output-font-size); width: var(--notebook-output-width); margin-left: var(--notebook-output-left-margin); padding-top: var(--notebook-output-node-padding); padding-right: var(--notebook-output-node-padding); padding-bottom: var(--notebook-output-node-padding); padding-left: var(--notebook-output-node-left-padding); box-sizing: border-box; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; background-color: var(--theme-notebook-output-background); border-top: none !important; overflow-x: auto; position: absolute; top: 0px; left: 0px;"><div class="output_html"><div>

  | name_last | name_first | key_bbref | key_mlbam | mlb_played_first | mlb_played_last
-- | -- | -- | -- | -- | -- | --
ramírez | josé | NaN | 691342.0 | NaN | NaN
ramírez | josé | ramirjo02 | 542432.0 | 2014.0 | 2018.0
ramírez | josé | ramirjo01 | 608070.0 | 2013.0 | 2022.0

</div></div></div></div><!--EndFragment-->
</body>
</html>

It will simply print all players that match the search criteria, and the user can determine which "key" fits the player they were searching for.