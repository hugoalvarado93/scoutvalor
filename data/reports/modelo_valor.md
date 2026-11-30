# Modelo de valor de mercado (modulo A)

- Jugadores: 13,562 (con rendimiento de API-Football: 13,562)
- Validacion cruzada 5 particiones, predicciones fuera de muestra
- R2 en log(valor): **0.814** (linea base solo-liga: 0.399)
- Error absoluto mediano: **44.5%** del valor

## Error por liga (top 15 por jugadores)

| current_club_domestic_competition_id   |   jugadores |   error_mediano_pct |
|:---------------------------------------|------------:|--------------------:|
| ARG1                                   |         778 |                55.3 |
| MLS1                                   |         660 |                47   |
| GB1                                    |         586 |                47.6 |
| IT1                                    |         548 |                55.8 |
| BRA1                                   |         542 |                46.9 |
| ES1                                    |         510 |                48.6 |
| FR1                                    |         473 |                60.3 |
| L1                                     |         463 |                43.6 |
| NL1                                    |         458 |                52.2 |
| JAP1                                   |         457 |                27.8 |
| PO1                                    |         440 |                63.5 |
| MEX1                                   |         437 |                45.9 |
| TR1                                    |         426 |                53.7 |
| COL1                                   |         424 |                35   |
| PL1                                    |         424 |                38.3 |

## Top 15 infravalorados (todas las ligas, valor >= 500K)

| name                   | current_club_name                | sub_position       |   edad |   market_value_in_eur |   valor_estimado |   brecha |
|:-----------------------|:---------------------------------|:-------------------|-------:|----------------------:|-----------------:|---------:|
| İrfan Can Eğribayat    | Fenerbahce                       | Goalkeeper         |     28 |               1200000 |          3.6e+06 |      200 |
| Alessandro Gabrielloni | Como 1907                        | Centre-Forward     |     32 |                500000 |          1.5e+06 |      200 |
| Djibril Coulibaly      | OGC Nice                         | Central Midfield   |     18 |               1000000 |          3e+06   |      200 |
| Tyrese Spicer          | Orlando City Soccer Club         | Left Winger        |     26 |                500000 |          1.5e+06 |      200 |
| Gaoussou Diarra        | Feyenoord Rotterdam              | Left Winger        |     24 |               1700000 |          5.1e+06 |      200 |
| Mohammed Abu Al-Shamat | Al-Qadsiah Saudi Football Club   | Right-Back         |     24 |               1800000 |          5.4e+06 |      200 |
| Fabian Rieder          | Stade Rennais FC                 | Attacking Midfield |     25 |              12000000 |          3.6e+07 |      200 |
| Ziyad Al-Johani        | Al-Ahli Saudi Football Club      | Defensive Midfield |     25 |                800000 |          2.4e+06 |      200 |
| Daniel Luna            | RCD Mallorca                     | Attacking Midfield |     23 |                600000 |          1.8e+06 |      200 |
| Christopher Olivier    | VfB Stuttgart                    | Right-Back         |     21 |                500000 |          1.5e+06 |      200 |
| Zé Vitor               | Esporte Clube Vitória            | Central Midfield   |     26 |                500000 |          1.5e+06 |      200 |
| Pedro Santos           | FC Famalicão                     | Right Winger       |     24 |                600000 |          1.8e+06 |      200 |
| Ayumu Yokoyama         | KRC Genk                         | Left Winger        |     24 |               1500000 |          4.5e+06 |      200 |
| Dodi                   | Grêmio Foot-Ball Porto Alegrense | Defensive Midfield |     31 |                700000 |          2.1e+06 |      200 |
| Alessandro Romano      | Associazione Sportiva Roma       | Defensive Midfield |     20 |                500000 |          1.5e+06 |      200 |