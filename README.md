# geo-streets

City streets of the United States, one file per state: all 50 states, Washington DC and the five territories. A browser reads a file piece by piece, so it only unpacks the streets on the screen. Made for the streets layer of LFC-Gatlas.

## What is here

- One `.geot` file per state, named by its Census code. Together 226 MB with 13,833,757 lines, street names included.
- `us-streets.json` says which state has streets where, and each file's exact size.
- `sources.json` lists the source and the SHA-256 checksum of every file.

## Good to know

- Streets stay within about 5 meters of the Census's line.
- Every line has an importance: 1 to 4 for streets, by how far the road runs on, 5 for ramps, 6 for service roads, private roads and paths. The Census gives nearly all city streets one class, so this order is our own estimate, not an official one.
- Interstates, U.S. highways and state highways are not in these files, because LFC-Gatlas draws them as a layer of their own. Their everyday street names are here as lines of kind 7, for labels.
- The files need the LFC-Gatlas street reader. The file layout is still a trial and can change.

## Source and terms

U.S. Census Bureau, TIGER/Line 2025. Public domain. The Census Bureau does not endorse this work.

## Files

| Place | File | MB |
|---|---|---|
| Alabama | `01.geot` | 4.67 |
| Alaska | `02.geot` | 0.82 |
| Arizona | `04.geot` | 6.09 |
| Arkansas | `05.geot` | 4.07 |
| California | `06.geot` | 15.51 |
| Colorado | `08.geot` | 4.93 |
| Connecticut | `09.geot` | 1.32 |
| Delaware | `10.geot` | 0.41 |
| Washington DC | `11.geot` | 0.05 |
| Florida | `12.geot` | 7.71 |
| Georgia | `13.geot` | 6.65 |
| Hawaii | `15.geot` | 0.48 |
| Idaho | `16.geot` | 4.82 |
| Illinois | `17.geot` | 4.51 |
| Indiana | `18.geot` | 3.57 |
| Iowa | `19.geot` | 2.31 |
| Kansas | `20.geot` | 2.88 |
| Kentucky | `21.geot` | 3.98 |
| Louisiana | `22.geot` | 3.12 |
| Maine | `23.geot` | 2.04 |
| Maryland | `24.geot` | 2.56 |
| Massachusetts | `25.geot` | 2.55 |
| Michigan | `26.geot` | 4.99 |
| Minnesota | `27.geot` | 4.22 |
| Mississippi | `28.geot` | 3.90 |
| Missouri | `29.geot` | 6.48 |
| Montana | `30.geot` | 5.30 |
| Nebraska | `31.geot` | 2.46 |
| Nevada | `32.geot` | 3.27 |
| New Hampshire | `33.geot` | 1.16 |
| New Jersey | `34.geot` | 2.18 |
| New Mexico | `35.geot` | 4.99 |
| New York | `36.geot` | 5.16 |
| North Carolina | `37.geot` | 7.18 |
| North Dakota | `38.geot` | 2.43 |
| Ohio | `39.geot` | 4.90 |
| Oklahoma | `40.geot` | 4.61 |
| Oregon | `41.geot` | 8.29 |
| Pennsylvania | `42.geot` | 7.18 |
| Rhode Island | `44.geot` | 0.37 |
| South Carolina | `45.geot` | 3.80 |
| South Dakota | `46.geot` | 1.36 |
| Tennessee | `47.geot` | 5.37 |
| Texas | `48.geot` | 18.85 |
| Utah | `49.geot` | 4.52 |
| Vermont | `50.geot` | 0.86 |
| Virginia | `51.geot` | 8.51 |
| Washington | `53.geot` | 5.84 |
| West Virginia | `54.geot` | 3.57 |
| Wisconsin | `55.geot` | 3.80 |
| Wyoming | `56.geot` | 3.72 |
| American Samoa | `60.geot` | 0.02 |
| Guam | `66.geot` | 0.09 |
| Northern Mariana Islands | `69.geot` | 0.04 |
| Puerto Rico | `72.geot` | 1.62 |
| US Virgin Islands | `78.geot` | 0.10 |
