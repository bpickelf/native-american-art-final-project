# Analysis of the Geogrpahic Metadata

[← Back to home](README.md)

### With and Without Geographic Information

To add an image, put the image file in the repo and link to it with an exclamation mark in front:

```python
# calculating the difference between objects with and without geography data


import pandas as pd

# Load both CSV files
df1 = pd.read_csv('artworks_combined_3.csv')
df2 = pd.read_csv('artworks_combined_3_with_state.csv')
df3 = pd.read_csv('artworks_combined_3_with_state_cleaned_coordinates.csv')
# Get row counts
count1 = len(df1) # before cleaning
count2 = len(df2) # with state cleaning
count3 = len(df3) # after cleaning

# Calculate differences
diff1 = count2 - count1 # how many works don't have state level info
diff2 = count3 - count2          # How many works are uncertain
abs_diff1 = abs(count2 - count1) # Always positive
abs_diff2 = abs(count3 - count2) # Always positive

print(f"Full Collection count (File 1): {count1:,}")
print(f"Works with State (File 2): {count2:,}")
print(f"Difference (File 2 - File 1): {diff1:+,}")
print(f"Absolute difference: {abs_diff1:,}")
print(f"Works after Cleaning (File 3): {count3:,}")
print(f"Difference (File 3 - File 2): {diff2:+,}")
print(f"Absolute difference: {abs_diff2:,}")
```
````HTML
Full Collection count (File 1): 1,120
Works with State (File 2): 897
Difference (File 2 - File 1): -223
Absolute difference: 223
Works after Cleaning (File 3): 783
Difference (File 3 - File 2): -114
Absolute difference: 114
````

*Average US Senate polling by state, late October to November 2.*

The text in the square brackets is the **alt text**.

Markdown images always fill the width of the page. To choose a size, use an HTML `<img>` tag instead. This works on GitHub.com and on the published site:

```html
<img src="women-artworks.png" alt="Bar chart of artists with the most works with 'women' in the title" width="500">
```

<img src="women-artworks.png" alt="Bar chart of artists with the most works with 'women' in the title. Edgar Degas has the most, with 14." width="500">

*Artists with the most works with "women" in the title.*

### Cleaning Geography Metadata

### By Country

Markdown tables use `|` to separate columns, and a row of dashes under the header row. Add a `:` on the right side of the dashes to right-align a column, which makes numbers easier to compare:

```markdown
|       | objectID  | isHighlight |
| ----- | --------: | ----------: |
| count | 492.00    | 492.00      |
| mean  | 338124.42 | 0.08        |
```

Here's a full example: 

|       | objectID  | isHighlight | accessionYear | isPublicDomain | objectBeginDate | objectEndDate | county | isTimelineWork |
| ----- | --------: | ----------: | ------------: | -------------: | --------------: | ------------: | -----: | -------------: |
| count | 492.00    | 492.00      | 489.00        | 492.00         | 492.00          | 492.00        | 0.00   | 492.00         |
| mean  | 338124.42 | 0.08        | 1935.58       | 0.85           | 25.12           | 117.55        | NaN    | 0.13           |
| std   | 150547.31 | 0.26        | 37.74         | 0.36           | 1319.63         | 1242.36       | NaN    | 0.33           |
| min   | 10112.00  | 0.00        | 1871.00       | 0.00           | -7000.00        | -4000.00      | NaN    | 0.00           |
| 25%   | 247556.75 | 0.00        | 1910.00       | 1.00           | -550.00         | -485.00       | NaN    | 0.00           |
| 50%   | 253507.00 | 0.00        | 1926.00       | 1.00           | -299.00         | -200.00       | NaN    | 0.00           |
| 75%   | 469534.00 | 0.00        | 1966.00       | 1.00           | 1539.50         | 1547.00       | NaN    | 0.00           |
| max   | 897321.00 | 1.00        | 2023.00       | 1.00           | 2005.00         | 2005.00       | NaN    | 1.00           |

**Tip:** You don't have to type tables by hand. pandas can write a Markdown table for you. Run this in your notebook and paste the result into your page:

```python
print(df.describe().round(2).to_markdown())
```

(`to_markdown()` needs the `tabulate` package: `conda install tabulate`.)

### By State and Territory

Upon close observation, I noticed the `state` field is being used to hold US state information and Canadian Territories. It also used extraneous characters such as **ampersands (&), commas (,), periods (.), question marks (?)**. It also contained qualifying words like **'and', 'or', 'possibly', 'probably' and 'maybe'**. Since these words are likely used to convey uncertainty or varying levels of confirmation, they are not included in the dataset below.


<img src="state_wordcloud.png" alt="Wordcloud of states and territories with the most works listed in the geography field called 'state'." style="width: 100%; height: auto;">

![Bar chart of States and Territories with Two or More Artworks](state_bargraph.png)

**Note:** Entries that likely reference the same place, but are entered differently were treated as separate categories. For example, 'New York' and 'New York State'.

<img  src="geographic-distribution-of-native-americ.png" alt="Map of artworks with US states listed in the 'state' field." width="100%" height="500" style="border:none;" allowfullscreen></iframe>

**Note:** Entries containing these words and characters listed above have been removed from the dataset.

---

Next: [Code Examples →](embedding-code.md)
