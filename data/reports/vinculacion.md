# Vinculacion Transfermarkt <-> API-Football

- Jugadores Transfermarkt: 50,149
- Jugadores API-Football: 53,804
- Vinculados: 29,058 (fecha: 28,710, nombre: 348)

## Cobertura por liga Transfermarkt (jugadores activos)

| current_club_domestic_competition_id   |   activos |   pct_vinculado |
|:---------------------------------------|----------:|----------------:|
| ARG1                                   |       954 |            96.1 |
| MLS1                                   |       856 |            94   |
| GB1                                    |       826 |            92.4 |
| IT1                                    |       770 |            88.1 |
| ES1                                    |       748 |            89.3 |
| JAP1                                   |       740 |            86.2 |
| TR1                                    |       726 |            86.9 |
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
|         72 |        2015 |            22.9 |
|        129 |        1923 |             3.3 |
|        128 |        1848 |            61.3 |
|        239 |        1663 |            43.7 |
|         40 |        1650 |            52   |
|        253 |        1632 |            66.2 |
|        203 |        1583 |            85.3 |
|        141 |        1563 |            43.6 |
|        136 |        1518 |            46.3 |
|         89 |        1332 |            40.1 |
|        307 |        1330 |            57.6 |
|         71 |        1314 |            61.9 |
|        283 |        1313 |            62.6 |
|        106 |        1272 |            64.5 |
|        286 |        1264 |            64.1 |
|         62 |        1211 |            41.8 |
|         98 |        1210 |            65.3 |
|        265 |        1184 |             9.6 |
|        242 |        1168 |             7.4 |
|        281 |        1087 |            10.7 |
|         79 |        1085 |            47.1 |
|        113 |        1082 |            63.4 |
|         95 |        1077 |            46.8 |
|        345 |        1062 |            68.6 |
|        333 |        1060 |            81.2 |
|        235 |        1031 |            84.3 |
|        197 |         997 |            85.5 |
|        103 |         996 |            55   |
|        292 |         992 |            53.6 |
|        135 |         991 |            81.8 |
|        144 |         989 |            80.8 |
|        262 |         943 |            68.4 |
|        270 |         924 |             7.7 |
|         94 |         917 |            81.4 |
|        263 |         900 |             6.8 |
|        140 |         884 |            78.4 |
|         39 |         861 |            89.1 |
|        210 |         843 |            60   |
|         88 |         819 |            80.2 |
|        179 |         818 |            87   |
|         61 |         813 |            79   |
|        218 |         703 |            66.3 |
|        207 |         701 |            64.8 |
|         78 |         691 |            83.8 |
|        119 |         673 |            83.4 |
|        250 |         668 |             2.8 |
|        188 |         649 |            71.2 |
|        252 |         506 |            13.4 |
|       1032 |          41 |             7.3 |
|        268 |           8 |            75   |

## Distribucion de puntajes

| puntaje     |   pares |
|:------------|--------:|
| (0.6, 0.7]  |     368 |
| (0.7, 0.8]  |    2136 |
| (0.8, 0.9]  |    6072 |
| (0.9, 1.01] |   20482 |

## Muestra para revision manual (zona dudosa 0.62-0.75)

| nombre_tm            | nombre_af                       |   puntaje |   s_nombre |   s_pais |   s_club | metodo   |
|:---------------------|:--------------------------------|----------:|-----------:|---------:|---------:|:---------|
| Gi-min Kwon          | gi min kwon                     |      0.75 |       1    |        0 |     1    | fecha    |
| Marek Naskos         | marek naskos                    |      0.68 |       1    |        0 |     0.5  | fecha    |
| Yuriy Kopyna         | yurii kopyna                    |      0.73 |       0.83 |        1 |     0.5  | fecha    |
| Pedro Mateus         | pedro leonardo goncalves mateus |      0.65 |       1    |        0 |     0    | fecha    |
| Vlad Morar           | vladut calin morar              |      0.7  |       0.73 |        1 |     0    | fecha    |
| Martin Ambler        | martin ambler                   |      0.63 |       1    |        0 |     0.5  | fecha    |
| Leon Guwara          | leon guwara                     |      0.65 |       1    |        0 |     0    | fecha    |
| Darius Randell       | alisa randell                   |      0.69 |       0.53 |        1 |     1    | fecha    |
| Viktor Baier         | viktor baier                    |      0.68 |       1    |        0 |     0.5  | fecha    |
| Tim Civeja           | tim civeja                      |      0.65 |       1    |        0 |     0    | fecha    |
| Milan Skoda          | milan skoda                     |      0.72 |       1    |        0 |     0.5  | fecha    |
| Tomas Necid          | tomas necid                     |      0.65 |       1    |        0 |     0    | fecha    |
| David Dundjerski     | david dunerski                  |      0.7  |       0.62 |        1 |     0.5  | fecha    |
| Mykhaylo Shershen    | mykhailo shershen               |      0.74 |       0.79 |        1 |     0    | fecha    |
| Kerim Alajbegovic    | kerim sam alajbegovic           |      0.68 |       0.96 |        0 |     1    | fecha    |
| Matej Hanousek       | matej hanousek                  |      0.7  |       1    |        0 |     0.33 | fecha    |
| Filip Vecheta        | filip vecheta                   |      0.7  |       1    |        0 |     1    | fecha    |
| Tom Hill             | thomas daniel hill              |      0.67 |       0.49 |        1 |     1    | fecha    |
| Mohamed Al-Thani     | mohammed fuad ibrahim al thani  |      0.72 |       0.63 |        1 |     0.5  | fecha    |
| Tony Springett       | anthony gary springett          |      0.66 |       0.84 |        0 |     1    | fecha    |
| Thiago Gigena        | thiago gael gigena ruiz         |      0.72 |       0.95 |        0 |     1    | fecha    |
| Charalampos Makridis | charalambos makridis            |      0.72 |       0.77 |        1 |     0    | fecha    |
| Venaque              | pedro henrique venaque barbosa  |      0.72 |       0.95 |        1 |     0    | fecha    |
| Oleg Bilyk           | oleh bilyk                      |      0.73 |       0.78 |        1 |     0    | fecha    |
| Tomas Hübschman      | tomas hubschman                 |      0.65 |       1    |        0 |     0    | fecha    |