# Vinculacion Transfermarkt <-> API-Football

- Jugadores Transfermarkt: 50,149
- Jugadores API-Football: 53,970
- Vinculados: 29,072 (fecha: 28,724, nombre: 348)

## Cobertura por liga Transfermarkt (jugadores activos)

| current_club_domestic_competition_id   |   activos |   pct_vinculado |
|:---------------------------------------|----------:|----------------:|
| ARG1                                   |       954 |            96.1 |
| MLS1                                   |       856 |            94   |
| GB1                                    |       826 |            92.4 |
| IT1                                    |       770 |            88.1 |
| ES1                                    |       748 |            89.4 |
| JAP1                                   |       740 |            86.2 |
| TR1                                    |       726 |            87.2 |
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
| SE1                                    |       457 |            89.1 |
| SC1                                    |       453 |            92.9 |
| RSK1                                   |       452 |            79.2 |
| C1                                     |       435 |            83   |
| NO1                                    |       424 |            90.3 |
| KR1                                    |       421 |            85.5 |
| AUS1                                   |       411 |            80   |
| A1                                     |       400 |            95.2 |
| DK1                                    |       396 |            88.4 |

## Cobertura por liga API-Football (ultima liga del jugador)

|   api_liga |   jugadores |   pct_vinculado |
|-----------:|------------:|----------------:|
|         72 |        1982 |            21.9 |
|        129 |        1923 |             3.5 |
|        128 |        1896 |            60.7 |
|        239 |        1675 |            43.9 |
|         40 |        1641 |            51.8 |
|        253 |        1622 |            66   |
|        203 |        1607 |            85.3 |
|        141 |        1562 |            43.5 |
|        136 |        1505 |            45.8 |
|        307 |        1349 |            57.4 |
|         71 |        1338 |            62.5 |
|        283 |        1316 |            62.6 |
|         89 |        1287 |            39   |
|        106 |        1280 |            64.5 |
|        286 |        1278 |            63.9 |
|         98 |        1208 |            65.2 |
|         62 |        1199 |            41.3 |
|        265 |        1181 |             9.1 |
|        242 |        1160 |             7.2 |
|        113 |        1087 |            62.2 |
|        345 |        1074 |            68.7 |
|        281 |        1073 |            10.3 |
|         79 |        1070 |            46.6 |
|        333 |        1057 |            80.9 |
|         95 |        1049 |            45.9 |
|        235 |        1022 |            84.2 |
|        135 |        1015 |            82   |
|        103 |        1010 |            55   |
|        292 |        1001 |            53.7 |
|        197 |         983 |            84.8 |
|        144 |         980 |            80.6 |
|         94 |         953 |            81.3 |
|        262 |         935 |            68.7 |
|        270 |         931 |             7.3 |
|        263 |         921 |             6.8 |
|        140 |         888 |            77.9 |
|         39 |         866 |            88.3 |
|         88 |         864 |            79.6 |
|        210 |         844 |            59.6 |
|        179 |         820 |            87.2 |
|         61 |         814 |            79   |
|        207 |         724 |            64.9 |
|        218 |         715 |            66.3 |
|         78 |         709 |            82.9 |
|        250 |         681 |             3.2 |
|        119 |         660 |            82.9 |
|        188 |         659 |            70.9 |
|        252 |         509 |            13.6 |
|       1032 |          39 |             7.7 |
|        268 |           8 |            75   |

## Distribucion de puntajes

| puntaje     |   pares |
|:------------|--------:|
| (0.6, 0.7]  |     363 |
| (0.7, 0.8]  |    2080 |
| (0.8, 0.9]  |    6105 |
| (0.9, 1.01] |   20524 |

## Muestra para revision manual (zona dudosa 0.62-0.75)

| nombre_tm         | nombre_af                                  |   puntaje |   s_nombre |   s_pais |   s_club | metodo   |
|:------------------|:-------------------------------------------|----------:|-----------:|---------:|---------:|:---------|
| Chema Andrés      | jose maria andres baixauli                 |      0.71 |       0.48 |      1   |      1   | fecha    |
| Josh Maja         | joshua erowoli orisunmihare oluwaseun      |      0.68 |       0.69 |      1   |      0   | fecha    |
| David Jablonsky   | david jablonsky                            |      0.65 |       1    |      0   |      0   | fecha    |
| Saliou Diop       | serigne diop                               |      0.64 |       0.48 |      1   |      1   | fecha    |
| Frederik Roslyng  | frederik roslyng                           |      0.7  |       1    |      0.5 |      0   | fecha    |
| Tolaji Bola       | tolaji adeyinka osegie bola                |      0.74 |       0.95 |      1   |      0   | fecha    |
| Adrian Svanbäck   | adrian lars fredrik svanback               |      0.72 |       0.95 |      0   |      1   | fecha    |
| Ju-seong Woo      | joo seong woo                              |      0.68 |       0.78 |      0   |      1   | fecha    |
| One-hyung Kim     | won hyung kim                              |      0.66 |       0.74 |      0   |      1   | fecha    |
| Nikolas Ioannou   | nicholas ioannou                           |      0.73 |       0.78 |      1   |      0   | fecha    |
| Bogdan Lednev     | bohdan lednev                              |      0.68 |       0.72 |      1   |      0   | fecha    |
| Daniel Kozma      | daniel kozma                               |      0.68 |       1    |      0   |      0.5 | fecha    |
| Peter Gwargis     | peter gwargis                              |      0.73 |       1    |      0   |      0.5 | fecha    |
| Georgios Nikas    | giorgos nikas                              |      0.71 |       0.57 |      1   |      1   | fecha    |
| Mike van Beijnen  | mike johannes hendrikus joseph van beijnen |      0.72 |       0.95 |      0.5 |      0   | fecha    |
| Ifet Djakovac     | ifet akovac                                |      0.7  |       0.82 |      0   |      1   | fecha    |
| Michal Hlavaty    | michal hlavaty                             |      0.75 |       1    |      0   |      1   | fecha    |
| Jan Boril         | jan boril                                  |      0.73 |       1    |      0   |      0.5 | fecha    |
| Euri Carvalho     | eurichano lourenco setila carvalho         |      0.7  |       0.82 |      0   |      1   | fecha    |
| Jan Stovicek      | jan stovicek                               |      0.68 |       1    |      0   |      0.5 | fecha    |
| Ondrej Kolar      | ondrej kolar                               |      0.72 |       1    |      0   |      0.5 | fecha    |
| Yevgeniy Pasich   | yevhenii pasich                            |      0.63 |       0.6  |      1   |      0   | fecha    |
| Marcus Păcurar    | marcus gabriel pacurar                     |      0.72 |       0.95 |      0   |      1   | fecha    |
| Kerim Alajbegovic | kerim sam alajbegovic                      |      0.68 |       0.96 |      0   |      1   | fecha    |
| Adam Karabec      | adam karabec                               |      0.72 |       1    |      0   |      0.5 | fecha    |