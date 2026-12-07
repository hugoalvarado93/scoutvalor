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
| GB1                                    |         587 |                46.8 |
| IT1                                    |         550 |                56.2 |
| BRA1                                   |         543 |                51.9 |
| ES1                                    |         512 |                51.2 |
| FR1                                    |         472 |                65.7 |
| L1                                     |         465 |                43.7 |
| NL1                                    |         460 |                49.4 |
| JAP1                                   |         457 |                29.4 |
| PO1                                    |         444 |                64   |
| MEX1                                   |         437 |                45.6 |
| TR1                                    |         429 |                54.1 |
| COL1                                   |         425 |                32.9 |
| PL1                                    |         425 |                40.6 |

## Top 15 infravalorados (todas las ligas, valor >= 500K)

| name                      | current_club_name                  | sub_position       |   edad |   market_value_in_eur |   valor_estimado |   brecha |
|:--------------------------|:-----------------------------------|:-------------------|-------:|----------------------:|-----------------:|---------:|
| Wouter George             | Oud-Heverlee Leuven                | Central Midfield   |     25 |                700000 |          2.1e+06 |      200 |
| Luuk de Jong              | FC Porto                           | Centre-Forward     |     36 |                500000 |          1.5e+06 |      200 |
| Ali Majrashi              | Al-Ahli Saudi Football Club        | Right-Back         |     27 |               1400000 |          4.2e+06 |      200 |
| Alieu Njie                | Torino FC                          | Left Winger        |     21 |               3000000 |          9e+06   |      200 |
| Konstantinos Chrysopoulos | Athlitiki Enosi Konstantinoupoleos | Centre-Back        |     23 |                600000 |          1.8e+06 |      200 |
| Sabino                    | São Paulo Futebol Clube            | Centre-Back        |     30 |               1000000 |          3e+06   |      200 |
| Gabin Bernardeau          | OGC Nice                           | Attacking Midfield |     21 |               1200000 |          3.6e+06 |      200 |
| Amando Lapage             | KVC Westerlo                       | Centre-Back        |     22 |                800000 |          2.4e+06 |      200 |
| Aitor Mañas               | Deportivo Alavés                   | Centre-Forward     |     24 |                600000 |          1.8e+06 |      200 |
| Stefan Gudelj             | Red Star Belgrade                  | Centre-Back        |     20 |               1000000 |          3e+06   |      200 |
| João Rego                 | SL Benfica                         | Attacking Midfield |     21 |               3000000 |          9e+06   |      200 |
| Dailon Livramento         | Hellas Verona                      | Centre-Forward     |     25 |                800000 |          2.4e+06 |      200 |
| Paul Smyth                | Queens Park Rangers                | Right Winger       |     29 |                800000 |          2.4e+06 |      200 |
| Kota Takai                | Tottenham Hotspur                  | Centre-Back        |     22 |               5000000 |          1.5e+07 |      200 |
| Thomas Keller             | 1. Fußballclub Heidenheim 1846     | Centre-Back        |     27 |                600000 |          1.8e+06 |      200 |