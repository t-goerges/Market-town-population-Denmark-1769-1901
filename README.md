# Population of Danish market towns, 1769–1901

This repository holds a transcription of Tabel 9, "Folketallet i de enkelte Købstæder (og Handelspladser)", from *Befolkningsforholdene i Danmark i det 19. Aarhundrede*, published by Statens Statistiske Bureau in 1905. The table gives the population of each Danish market town (købstad) and trading place (handelsplads) at the censuses from 1769 to 1901.

## Source

Statens Statistiske Bureau (1905). *Befolkningsforholdene i Danmark i det 19. Aarhundrede*. Statistisk Tabelværk, Femte Række, Litra A, Nr. 5. København: Bianco Lunos Bogtrykkeri. Tabel 9, p. 17, with explanatory text on p. 16.

Scan by Danmarks Statistik (pp. 16–17 of the volume are pages 17–18 of the PDF):
<https://www.dst.dk/Site/Dst/Udgivelser/GetPubFile.aspx?id=19256&sid=befolk1905>

## Data

`town_population_transcribed.csv` has one row per town, in the order of the source table, which is by population in 1901.

| Column | Content |
| --- | --- |
| `row` | Number of the town in the source table (1 to 76) |
| `town` | Name of the town as printed in the source |
| `p1769_civil` | Population in 1769 as counted in the census ("uden Militær") |
| `p1769` | Calculated total population in 1769 ("beregnet Folketal") |
| `p1787` to `p1901` | Population at the censuses of 1787, 1801, 1834, 1840, 1845, 1855, 1860, 1870, 1880, 1890 and 1901 |
