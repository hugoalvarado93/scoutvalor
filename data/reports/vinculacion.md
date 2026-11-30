# Vinculacion Transfermarkt <-> API-Football

- Jugadores Transfermarkt: 50,149
- Jugadores API-Football: 53,863
- Vinculados: 29,061 (fecha: 28,713, nombre: 348)

## Cobertura por liga Transfermarkt (jugadores activos)

| current_club_domestic_competition_id   |   activos |   pct_vinculado |
|:---------------------------------------|----------:|----------------:|
| ARG1                                   |       954 |            96.1 |
| MLS1                                   |       856 |            94   |
| GB1                                    |       826 |            92.4 |
| IT1                                    |       770 |            88.1 |
| ES1                                    |       748 |            89.3 |
| JAP1                                   |       740 |            86.2 |
| TR1                                    |       726 |            87.1 |
| BRA1                                   |       706 |            93.3 |
| MEX1                                   |       674 |            89.5 |
| FR1                                    |       673 |            87.1 |
| NL1                                    |       645 |            91.5 |
| SER1                                   |       636 |            82.7 |
| RO1                                    |       630 |            86.3 |
| SA1                                    |       616 |            83.4 |
| PO1                                    |       615 |            97.1 |
| PL1                                    |       615 |            92.8 |
| TS1                                    |       615 |            88.6 |
| L1                                     |       610 |            93.8 |
| UKR1                                   |       610 |            78.2 |
| BE1                                    |       567 |            93.8 |
| RU1                                    |       560 |            89.1 |
| COL1                                   |       550 |            92   |
| GR1                                    |       515 |            87.6 |
| SE1                                    |       457 |            88.8 |
| SC1                                    |       453 |            92.9 |
| RSK1                                   |       452 |            78.3 |
| C1                                     |       435 |            83   |
| NO1                                    |       424 |            90.1 |
| KR1                                    |       421 |            85.5 |
| AUS1                                   |       411 |            79.8 |
| A1                                     |       400 |            95.2 |
| DK1                                    |       396 |            88.4 |

## Cobertura por liga API-Football (ultima liga del jugador)

|   api_liga |   jugadores |   pct_vinculado |
|-----------:|------------:|----------------:|
|         72 |        2000 |            22.3 |
|        129 |        1925 |             3.5 |
|        128 |        1844 |            61.1 |
|        239 |        1674 |            43.8 |
|         40 |        1647 |            51.9 |
|        253 |        1633 |            66.3 |
|        203 |        1605 |            85.4 |
|        141 |        1557 |            43.4 |
|        136 |        1504 |            45.9 |
|        307 |        1342 |            57.5 |
|         71 |        1320 |            62.3 |
|        283 |        1315 |            62.7 |
|         89 |        1292 |            39.2 |
|        286 |        1278 |            63.9 |
|        106 |        1275 |            64.6 |
|         98 |        1209 |            65.2 |
|         62 |        1194 |            41.1 |
|        265 |        1170 |             9.1 |
|        242 |        1165 |             7.4 |
|        281 |        1077 |            10.7 |
|        345 |        1071 |            68.8 |
|         79 |        1067 |            46.7 |
|        113 |        1066 |            62.9 |
|        333 |        1057 |            81   |
|         95 |        1048 |            45.9 |
|        235 |        1028 |            84.3 |
|        135 |        1015 |            82.3 |
|        103 |        1002 |            55   |
|        292 |         995 |            53.7 |
|        144 |         985 |            80.5 |
|        197 |         981 |            84.8 |
|         94 |         956 |            81.6 |
|        262 |         933 |            69   |
|        270 |         931 |             7.3 |
|        263 |         924 |             6.9 |
|        140 |         885 |            78.2 |
|         88 |         863 |            79.7 |
|         39 |         857 |            88.8 |
|        210 |         843 |            59.5 |
|        179 |         821 |            87.1 |
|         61 |         813 |            79.2 |
|        207 |         721 |            64.9 |
|        218 |         714 |            66.4 |
|         78 |         707 |            83.6 |
|        250 |         682 |             3.2 |
|        119 |         661 |            83.1 |
|        188 |         655 |            71.1 |
|        252 |         508 |            13.6 |
|       1032 |          40 |             5   |
|        268 |           8 |            75   |

## Distribucion de puntajes

| puntaje     |   pares |
|:------------|--------:|
| (0.6, 0.7]  |     364 |
| (0.7, 0.8]  |    2094 |
| (0.8, 0.9]  |    6100 |
| (0.9, 1.01] |   20503 |

## Muestra para revision manual (zona dudosa 0.62-0.75)

| nombre_tm                | nombre_af                    |   puntaje |   s_nombre |   s_pais |   s_club | metodo   |
|:-------------------------|:-----------------------------|----------:|-----------:|---------:|---------:|:---------|
| Georges Gope-Fenepej     | georges gope fenepej         |      0.65 |       1    |      0   |      0   | fecha    |
| Kleiton Cuéllar          | klieton david cuellar gamboa |      0.74 |       0.62 |      1   |      1   | fecha    |
| Martin Sherif            | martin sherif                |      0.7  |       1    |      0   |      1   | fecha    |
| Tomas Pekhart            | tomas pekhart                |      0.72 |       1    |      0   |      0.5 | fecha    |
| Kami Doyle               | kamari doyle                 |      0.73 |       0.78 |      0.5 |      1   | fecha    |
| Lasso Coulibaly          | lasso coulibaly              |      0.7  |       1    |      0   |      1   | fecha    |
| Koray Yagci              | koray yagc                   |      0.71 |       0.75 |      1   |      0   | fecha    |
| Andrej Djokanovic        | andrej okanovic              |      0.67 |       0.77 |      0   |      1   | fecha    |
| Will Mannion             | william john mannion         |      0.69 |       0.8  |      1   |      0   | fecha    |
| San Jeong                | san jeong                    |      0.65 |       1    |      0   |      0   | fecha    |
| David Zima               | david zima                   |      0.72 |       1    |      0   |      0.5 | fecha    |
| Bogdan Butko             | bohdan butko                 |      0.68 |       0.69 |      1   |      0   | fecha    |
| Giannis-Fivos Botos      | ioannis foivos botos         |      0.7  |       0.59 |      1   |      0.5 | fecha    |
| Yvann Maçon              | yvann macon                  |      0.65 |       1    |      0   |      0   | fecha    |
| Oscar Surmay             | oscar daniel surmay vasquez  |      0.72 |       0.95 |      0   |      1   | fecha    |
| Hyeung-jun Noh           | noh hyeung jun               |      0.75 |       1    |      0   |      1   | fecha    |
| Charlie Taylor           | charles james taylor         |      0.73 |       0.65 |      1   |      1   | fecha    |
| Nikita Stoinov           | nikita stoioanov             |      0.68 |       0.64 |      1   |      0.5 | fecha    |
| Yellu Santiago           | jesus santiago perez         |      0.71 |       0.48 |      1   |      1   | fecha    |
| Goran Vuklis             | goran vuklis                 |      0.67 |       1    |      0   |      0.5 | fecha    |
| David Jurásek            | david jurasek                |      0.72 |       1    |      0   |      0.5 | fecha    |
| Yevgen Zaporozhets       | yevhen zaporozhets           |      0.72 |       0.83 |      1   |      0   | fecha    |
| Konstantinos Karagiannis | constantinos karagiannis     |      0.75 |       0.91 |      1   |      0   | fecha    |
| Emil Audero              | emilio audero mulyadi        |      0.67 |       0.77 |      0   |      1   | fecha    |
| Leon Guwara              | leon guwara                  |      0.65 |       1    |      0   |      0   | fecha    |