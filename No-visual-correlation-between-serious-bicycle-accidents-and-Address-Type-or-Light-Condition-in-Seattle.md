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
