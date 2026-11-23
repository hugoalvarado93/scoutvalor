# Modelo de valor de mercado (modulo A)

- Jugadores: 13,496 (con rendimiento de API-Football: 13,496)
- Validacion cruzada 5 particiones, predicciones fuera de muestra
- R2 en log(valor): **0.815** (linea base solo-liga: 0.401)
- Error absoluto mediano: **45.0%** del valor

## Error por liga (top 15 por jugadores)

| current_club_domestic_competition_id   |   jugadores |   error_mediano_pct |
|:---------------------------------------|------------:|--------------------:|
| ARG1                                   |         775 |                52.9 |
| MLS1                                   |         648 |                47.9 |
| GB1                                    |         586 |                49.3 |
| IT1                                    |         544 |                51.8 |
| BRA1                                   |         542 |                50.4 |
| ES1                                    |         509 |                51.5 |
| FR1                                    |         471 |                59.5 |
| L1                                     |         459 |                46.6 |
| NL1                                    |         457 |                53.3 |
| JAP1                                   |         457 |                29.9 |
| MEX1                                   |         433 |                48   |
| PO1                                    |         432 |                62   |
| TR1                                    |         425 |                52.9 |
| COL1                                   |         424 |                32.8 |
| PL1                                    |         424 |                40.2 |

## Top 15 infravalorados (todas las ligas, valor >= 500K)

| name                | current_club_name          | sub_position       |   edad |   market_value_in_eur |   valor_estimado |   brecha |
|:--------------------|:---------------------------|:-------------------|-------:|----------------------:|-----------------:|---------:|
| Alex Marchal        | Real Sociedad              | Left Winger        |     19 |                800000 |         2.4e+06  |      200 |
| Billy van Duijl     | AZ Alkmaar                 | Centre-Back        |     21 |               1500000 |         4.5e+06  |      200 |
| Himad Abdelli       | Olympique Marseille        | Attacking Midfield |     27 |               5000000 |         1.5e+07  |      200 |
| Andrea Ghion        | US Sassuolo                | Defensive Midfield |     27 |                550000 |         1.65e+06 |      200 |
| Federico Ravaglia   | Bologna Football Club 1909 | Goalkeeper         |     27 |               1800000 |         5.4e+06  |      200 |
| Alexandru Stoian    | FCSB                       | Centre-Forward     |     19 |                550000 |         1.65e+06 |      200 |
| Daniel Mikołajewski | Parma Calcio 1913          | Centre-Forward     |     21 |                500000 |         1.5e+06  |      200 |
| Ivan Smolcic        | Como 1907                  | Right-Back         |     26 |               3500000 |         1.05e+07 |      200 |
| Sofus Johannesen    | FC Midtjylland             | Central Midfield   |     19 |                550000 |         1.65e+06 |      200 |
| David Otorbi        | Valencia CF                | Right Winger       |     19 |                500000 |         1.5e+06  |      200 |
| Justin Ellis        | Orlando City Soccer Club   | Centre-Forward     |     19 |                500000 |         1.5e+06  |      200 |
| Triston Rowe        | Aston Villa                | Right-Back         |     20 |                500000 |         1.5e+06  |      200 |
| Joël van den Berg   | PSV Eindhoven              | Central Midfield   |     20 |               1500000 |         4.5e+06  |      200 |
| Lucas Jetten        | Ajax Amsterdam             | Left-Back          |     19 |                700000 |         2.1e+06  |      200 |
| Matteo Cocchi       | Inter Milan                | Left-Back          |     20 |               1500000 |         4.5e+06  |      200 |