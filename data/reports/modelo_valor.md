# Modelo de valor de mercado (modulo A)

- Jugadores: 13,615 (con rendimiento de API-Football: 13,615)
- Validacion cruzada 5 particiones, predicciones fuera de muestra
- R2 en log(valor): **0.809** (linea base solo-liga: 0.398)
- Error absoluto mediano: **44.9%** del valor

## Error por liga (top 15 por jugadores)

| current_club_domestic_competition_id   |   jugadores |   error_mediano_pct |
|:---------------------------------------|------------:|--------------------:|
| ARG1                                   |         782 |                56.2 |
| MLS1                                   |         661 |                49.1 |
| GB1                                    |         587 |                46.2 |
| IT1                                    |         550 |                56.1 |
| BRA1                                   |         543 |                49.2 |
| ES1                                    |         512 |                53.4 |
| FR1                                    |         472 |                61.7 |
| L1                                     |         465 |                43.6 |
| NL1                                    |         460 |                49.9 |
| JAP1                                   |         457 |                29.7 |
| PO1                                    |         444 |                63.1 |
| MEX1                                   |         437 |                46.1 |
| TR1                                    |         429 |                57.9 |
| COL1                                   |         425 |                32.2 |
| PL1                                    |         425 |                40.5 |

## Top 15 infravalorados (todas las ligas, valor >= 500K)

| name               | current_club_name                | sub_position       |   edad |   market_value_in_eur |   valor_estimado |   brecha |
|:-------------------|:---------------------------------|:-------------------|-------:|----------------------:|-----------------:|---------:|
| Clayton            | Sport Club Internacional         | Centre-Back        |     27 |                700000 |         2.1e+06  |      200 |
| Turki Al-Ammar     | Al-Qadsiah Saudi Football Club   | Left Winger        |     27 |                800000 |         2.4e+06  |      200 |
| Dodi               | Grêmio Foot-Ball Porto Alegrense | Defensive Midfield |     31 |                700000 |         2.1e+06  |      200 |
| Buba Sangaré       | Associazione Sportiva Roma       | Right-Back         |     19 |               4500000 |         1.35e+07 |      200 |
| Amine Boukamir     | Royal Charleroi Sporting Club    | Defensive Midfield |     20 |                500000 |         1.5e+06  |      200 |
| Ángel Sepúlveda    | CD Cruz Azul                     | Centre-Forward     |     36 |                500000 |         1.5e+06  |      200 |
| Tidiam Gomis       | RB Leipzig                       | Left Winger        |     20 |               5000000 |         1.5e+07  |      200 |
| Fodé Sylla         | RC Lens                          | Defensive Midfield |     21 |                900000 |         2.7e+06  |      200 |
| Trent Koné-Doherty | Liverpool FC                     | Left Winger        |     20 |                600000 |         1.8e+06  |      200 |
| Cleiton            | VfL Wolfsburg                    | Centre-Back        |     24 |                800000 |         2.4e+06  |      200 |
| Wessel Kuhn        | PSV Eindhoven                    | Centre-Back        |     20 |                500000 |         1.5e+06  |      200 |
| Dominic Sadi       | AFC Bournemouth                  | Right Winger       |     23 |                800000 |         2.4e+06  |      200 |
| Aitor Mañas        | Deportivo Alavés                 | Centre-Forward     |     24 |                600000 |         1.8e+06  |      200 |
| Ethan Kohler       | New England Revolution           | Centre-Back        |     21 |                500000 |         1.5e+06  |      200 |
| Otávio Costa       | Cruzeiro Esporte Clube           | Goalkeeper         |     21 |                500000 |         1.5e+06  |      200 |