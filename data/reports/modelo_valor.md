# Modelo de valor de mercado (modulo A)

- Jugadores: 13,615 (con rendimiento de API-Football: 13,615)
- Validacion cruzada 5 particiones, predicciones fuera de muestra
- R2 en log(valor): **0.810** (linea base solo-liga: 0.398)
- Error absoluto mediano: **45.1%** del valor

## Error por liga (top 15 por jugadores)

| current_club_domestic_competition_id   |   jugadores |   error_mediano_pct |
|:---------------------------------------|------------:|--------------------:|
| ARG1                                   |         782 |                57.3 |
| MLS1                                   |         661 |                48.1 |
| GB1                                    |         587 |                46.5 |
| IT1                                    |         550 |                56.2 |
| BRA1                                   |         543 |                51.8 |
| ES1                                    |         512 |                51.1 |
| FR1                                    |         472 |                65.7 |
| L1                                     |         465 |                43.7 |
| NL1                                    |         460 |                49.4 |
| JAP1                                   |         457 |                29.3 |
| PO1                                    |         444 |                64   |
| MEX1                                   |         437 |                45.6 |
| TR1                                    |         429 |                54.1 |
| COL1                                   |         425 |                32.9 |
| PL1                                    |         425 |                40.6 |

## Top 15 infravalorados (todas las ligas, valor >= 500K)

| name              | current_club_name             | sub_position     |   edad |   market_value_in_eur |   valor_estimado |   brecha |
|:------------------|:------------------------------|:-----------------|-------:|----------------------:|-----------------:|---------:|
| Ali Majrashi      | Al-Ahli Saudi Football Club   | Right-Back       |     27 |               1400000 |         4.2e+06  |      200 |
| Florent Muslija   | Fortuna Düsseldorf            | Left Winger      |     28 |               1800000 |         5.4e+06  |      200 |
| Wouter George     | Oud-Heverlee Leuven           | Central Midfield |     25 |                700000 |         2.1e+06  |      200 |
| Lucas Freitas     | Club de Regatas Vasco da Gama | Centre-Back      |     26 |               1000000 |         3e+06    |      200 |
| Daouda Weidmann   | FC Twente Enschede            | Central Midfield |     23 |                750000 |         2.25e+06 |      200 |
| Branimir Mlacic   | Udinese Calcio                | Centre-Back      |     20 |               5000000 |         1.5e+07  |      200 |
| David Otorbi      | Valencia CF                   | Right Winger     |     19 |                500000 |         1.5e+06  |      200 |
| Sam Silvera       | Middlesbrough FC              | Left Winger      |     26 |               1500000 |         4.5e+06  |      200 |
| Rasmus Holten     | Sportsklubben Brann           | Centre-Back      |     22 |                500000 |         1.5e+06  |      200 |
| Oleksandr Yatsyk  | Dynamo Kyiv                   | Central Midfield |     24 |               1000000 |         3e+06    |      200 |
| Justin Ellis      | Orlando City Soccer Club      | Centre-Forward   |     19 |                500000 |         1.5e+06  |      200 |
| Billy van Duijl   | AZ Alkmaar                    | Centre-Back      |     21 |               1500000 |         4.5e+06  |      200 |
| Serhat Öztaşdelen | Kocaelispor                   | Goalkeeper       |     22 |                600000 |         1.8e+06  |      200 |
| Niek Schiks       | PSV Eindhoven                 | Goalkeeper       |     23 |                500000 |         1.5e+06  |      200 |
| Luis Hasa         | SSC Napoli                    | Central Midfield |     23 |               2000000 |         6e+06    |      200 |