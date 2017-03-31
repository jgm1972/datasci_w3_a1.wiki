Using GeoDa I found no obvious visual correlation between serious bicycle accidents and Address Type or Light Condition in Seattle

I downloaded all bicycle collision data from the Seattle Data portal at

https://data.seattle.gov/Transportation/bicycle-collision-data/4nyx-mzt8

And GeoDa from https://spatial.uchicago.edu/software

Next, I added dummy variables to Light Condition and Address Type.

| Address Type | Value |
|---|---|
| Alley | 1 |
| Block | 2 |
| Intersection | 3 |

| Light Condition | Value |
|---|---| 
| Dark - No Street Lights | 1 |
| Dark - Street Lights Off | 2 |
| Dark - Street Lights On | 3 |
| Dawn | 4 |
| Daylight | 5 |
| Dusk | 6 |
| Other | 7 |
| Unknown | 8 |
| Blank | 9 |

The third variable I compared, serious injury, was already categorized as 0 for no, and 1 for yes.

For each variable, I created a histogram and used brushing and linking to look for correlations between them and spatial patterns on the map.  Brushing is the process of selecting sections on the map and seeing where they are distributed on graphs.  Linking is selecting categories on a graph and seeing where they are represented  in the map and other graphs.

Unfortunately, GeoDa does not allow me to change the color or shape of the highlighted points on the map.  The unselected events are dimmed by default.  This makes it difficult to determine if an area has a high density of overlapping dimmed events, or a few selected events 

All bicycle accidents in Seattle

![](https://raw.githubusercontent.com/jgm1972/datasci_w3_a1/b1d88d9a53464463c3ffa7d0fe0f4b0baa0879ba/all_accidents.png)

Serious injuries

![](https://raw.githubusercontent.com/jgm1972/datasci_w3_a1/b1d88d9a53464463c3ffa7d0fe0f4b0baa0879ba/serious_injuries.png)

Accidents at Blocks showed no correlation to Light type or serious injuries

![](https://raw.githubusercontent.com/jgm1972/datasci_w3_a1/b1d88d9a53464463c3ffa7d0fe0f4b0baa0879ba/blocks.png)

Accidents at Dark, with street lights also showed no correlation to serious injuries or address type

![](https://raw.githubusercontent.com/jgm1972/datasci_w3_a1/b1d88d9a53464463c3ffa7d0fe0f4b0baa0879ba/light_condition.png)

Neither address type, light condition, nor seroius injury had an obvious pattern in the map.
