# Vinculacion Transfermarkt <-> API-Football

- Jugadores Transfermarkt: 50,149
- Jugadores API-Football: 54,395
- Vinculados: 29,085 (fecha: 28,737, nombre: 348)

## Cobertura por liga Transfermarkt (jugadores activos)

| current_club_domestic_competition_id   |   activos |   pct_vinculado |
|:---------------------------------------|----------:|----------------:|
| ARG1                                   |       954 |            96.1 |
| MLS1                                   |       856 |            94   |
| GB1                                    |       826 |            92.5 |
| IT1                                    |       770 |            88.2 |
| ES1                                    |       748 |            89.4 |
| JAP1                                   |       740 |            86.2 |
| TR1                                    |       726 |            87.2 |
| BRA1                                   |       706 |            93.3 |
| MEX1                                   |       674 |            89.5 |
| FR1                                    |       673 |            87.1 |
| NL1                                    |       645 |            91.6 |
| SER1                                   |       636 |            82.7 |
| RO1                                    |       630 |            86.3 |
| SA1                                    |       616 |            83.4 |
| PO1                                    |       615 |            97.2 |
| PL1                                    |       615 |            92.8 |
| TS1                                    |       615 |            88.6 |
| L1                                     |       610 |            93.9 |
| UKR1                                   |       610 |            78.2 |
| BE1                                    |       567 |            93.8 |
| RU1                                    |       560 |            89.1 |
| COL1                                   |       550 |            92   |
| GR1                                    |       515 |            87.6 |
| SE1                                    |       457 |            89.1 |
| SC1                                    |       453 |            92.9 |
| RSK1                                   |       452 |            79.6 |
| C1                                     |       435 |            83   |
| NO1                                    |       424 |            90.3 |
| KR1                                    |       421 |            85.5 |
| AUS1                                   |       411 |            80   |
| A1                                     |       400 |            95.2 |
| DK1                                    |       396 |            88.4 |

## Cobertura por liga API-Football (ultima liga del jugador)

|   api_liga |   jugadores |   pct_vinculado |
|-----------:|------------:|----------------:|
|         72 |        1973 |            21.8 |
|        129 |        1924 |             3.5 |
|        128 |        1883 |            60.5 |
|        239 |        1684 |            44.1 |
|         40 |        1665 |            51.4 |
|        253 |        1661 |            66.3 |
|        203 |        1614 |            84.7 |
|        141 |        1566 |            43   |
|        136 |        1540 |            45.1 |
|        307 |        1354 |            56.9 |
|         89 |        1344 |            39.1 |
|         71 |        1317 |            62.1 |
|        283 |        1314 |            62.6 |
|        106 |        1283 |            64.3 |
|        286 |        1270 |            63.9 |
|         95 |        1238 |            45.7 |
|         62 |        1216 |            41.1 |
|         98 |        1206 |            65.2 |
|        242 |        1178 |             7.3 |
|        265 |        1177 |             8.9 |
|        281 |        1087 |            10.6 |
|        345 |        1081 |            68.2 |
|         79 |        1077 |            46.1 |
|        113 |        1074 |            61.7 |
|        333 |        1060 |            80.8 |
|        103 |        1043 |            54.2 |
|        135 |        1032 |            80.7 |
|        292 |        1022 |            53.1 |
|        235 |        1021 |            84.2 |
|        197 |         999 |            83.4 |
|        144 |         979 |            80.3 |
|        262 |         931 |            68.4 |
|        270 |         930 |             7.3 |
|        263 |         921 |             6.8 |
|         94 |         908 |            80.3 |
|        140 |         894 |            77.2 |
|         39 |         869 |            88   |
|        210 |         861 |            58.7 |
|         88 |         847 |            79   |
|        179 |         822 |            86.4 |
|         61 |         813 |            78.5 |
|        207 |         731 |            64   |
|         78 |         721 |            82.1 |
|        218 |         715 |            65.9 |
|        250 |         681 |             3.2 |
|        188 |         665 |            70.2 |
|        119 |         653 |            82.8 |
|        252 |         504 |            13.3 |
|       1032 |          39 |             7.7 |
|        268 |           8 |            75   |

## Distribucion de puntajes

| puntaje     |   pares |
|:------------|--------:|
| (0.6, 0.7]  |     367 |
| (0.7, 0.8]  |    2107 |
| (0.8, 0.9]  |    6108 |
| (0.9, 1.01] |   20503 |

## Muestra para revision manual (zona dudosa 0.62-0.75)

| nombre_tm                   | nombre_af                        |   puntaje |   s_nombre |   s_pais |   s_club | metodo   |
|:----------------------------|:---------------------------------|----------:|-----------:|---------:|---------:|:---------|
| Ergys Kaçe                  | ergys kace                       |      0.75 |       1    |      0.5 |      0   | fecha    |
| Tomas Jelinek               | tomas jelinek                    |      0.68 |       1    |      0   |      0.5 | fecha    |
| Matt Clarke                 | matthew edward barkell clarke    |      0.73 |       0.78 |      1   |      0   | fecha    |
| Jin-ya Kim                  | jin ya kim                       |      0.65 |       1    |      0   |      0   | fecha    |
| Mohamed Ali Diadié          | mohamed ali diadie               |      0.7  |       1    |      0   |      1   | fecha    |
| Abdoulie Manneh             | abdoulie manneh                  |      0.63 |       1    |      0   |      0.5 | fecha    |
| Tomas Hübschman             | tomas hubschman                  |      0.65 |       1    |      0   |      0   | fecha    |
| Vasilios Nikolakoulis       | vasileios nikolakoulis           |      0.69 |       0.8  |      1   |      0   | fecha    |
| Lukas Moudry                | lukas moudry                     |      0.68 |       1    |      0   |      0.5 | fecha    |
| Sang-ho Na                  | sang ho na                       |      0.65 |       1    |      0   |      0   | fecha    |
| Patrik Vydra                | patrik vydra                     |      0.72 |       1    |      0   |      0.5 | fecha    |
| Jae-suk Oh                  | jae suk oh                       |      0.65 |       1    |      0   |      0   | fecha    |
| Euse Monzó                  | eusebio monzo alfonso            |      0.7  |       0.73 |      1   |      0   | fecha    |
| José Francisco Cevallos Jr. | jose francisco cevallos enriquez |      0.74 |       0.79 |      1   |      0   | fecha    |
| Lukas Schweighofer          | lukas schweighofer               |      0.68 |       1    |      0   |      0.5 | fecha    |
| Radim Sudak                 | radim sudak                      |      0.7  |       1    |      0   |      1   | fecha    |
| Benjamin Tahirović          | benjamin tahirovic               |      0.7  |       1    |      0   |      1   | fecha    |
| Emil Mustafayev             | emil mustafaev                   |      0.67 |       0.67 |      1   |      0   | fecha    |
| Danny Ward                  | daniel ward                      |      0.72 |       0.63 |      1   |      0.5 | fecha    |
| Kaiser                      | juan carlos lazaro cervera       |      0.66 |       0.75 |      1   |      0   | fecha    |
| Aaron Gurd                  | aaron bradley gurd               |      0.72 |       0.95 |      0   |      1   | fecha    |
| Mohamed Al-Thani            | mohammed fuad ibrahim al thani   |      0.72 |       0.63 |      1   |      0.5 | fecha    |
| Joaquín Torres              | joaquin eduardo torres           |      0.72 |       0.95 |      1   |      0   | fecha    |
| Max Meyer                   | maximilian meyer                 |      0.73 |       0.78 |      1   |      0   | fecha    |
| David Jablonsky             | david jablonsky                  |      0.65 |       1    |      0   |      0   | fecha    |