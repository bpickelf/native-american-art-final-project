# Analysis of the Geogrpahic Metadata

[← Back to home](README.md)

### With and Without Geographic Information

Once I created my dataset of Native American Artwork based on the list of federally recognized tribe in the United States, I needed to filter through the dataset for usable geographic metadata down to the state level. There are a number of reasons why artworks may or may not have fully catalogued geographic information or information that is hard to parse, especially since many of these cultures have existed before modern geographic nameplaces existed or were migratory cultures to begin with. 

I wanted to find out how many artworks had geographic information and to what degree. Artworks that do not have geographic information are not necessarily incomplete or unusable, but it makes me wonder if it is empty because it is simply unknown or neglected. We can't really answer that from the dataset.

Below is how I cleaned the dataset to get a new dataset with mappable geographic metadata. First I filtered for rows that have anything in the state field. Then, I filtred a secodn time to get rid of foreign characters:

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

### Cleaning Geography Metadata

### By Country

Even though I am coosing to focus in on the United States for my project, the dataset captured other countries as well:

![Pie chart of Artworks by Country](native-american-artworks-by-country.png)

**Note:** There are entries that likely reference the same place, but are entered differently were treated as separate categories. For example, 'United States or Canada' and 'Canada or United States'.

The majority of the dataset represents the United States and Canada. Combined, these countries are linked to `92.5%` of the dataset.

### By State and Territory

Upon close observation, I noticed the `state` field is being used to hold US state information and Canadian Territories. It also used extraneous characters such as **ampersands (&), commas (,), periods (.), question marks (?)**. It also contained qualifying words like **'and', 'or', 'possibly', 'probably' and 'maybe'**. Since these words are likely used to convey uncertainty or varying levels of confirmation, they are not included in the dataset below.


<img src="state_wordcloud.png" alt="Wordcloud of states and territories with the most works listed in the geography field called 'state'." style="width: 100%; height: auto;">

![Bar chart of States and Territories with Two or More Artworks](native-american-artworks-by-us-state-or.png)

**Note:** There are entries that likely reference the same place, but are entered differently were treated as separate categories. For example, 'New York' and 'New York State'.

<img  src="geographic-distribution-of-native-americ.png" alt="Map of artworks with US states listed in the 'state' field." width="100%" height="500" style="border:none;" allowfullscreen >

**Note:** Entries containing these words and characters listed above have been removed from the dataset.

### A Case Study of Sioux Artwork

I wanted to take a closer look at just the Sioux tribes to see if I could find more detail.

<img  src="geographic-distribution-of-sioux-artwork.png" alt="The first map I made of Sioux Artwork to focus in on distribution" width="100%" height="500" style="border:none;" allowfullscreen >

<img  src="geographic-distribution-of-sioux-artwork 2.png" alt="The second map I made of Sious Artwork to display the different Sioux tribes separately." width="100%" height="500" style="border:none;" allowfullscreen >

**[Open the example notebook to see the code →](notebook/notebooks/index.html?path=mapping.ipynb)**

---

Next: [Code Examples →](4_embedding-code.md)
