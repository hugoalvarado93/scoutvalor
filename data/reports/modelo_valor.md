# Modelo de valor de mercado (modulo A)

- Jugadores: 13,681 (con rendimiento de API-Football: 13,681)
- Validacion cruzada 5 particiones, predicciones fuera de muestra
- R2 en log(valor): **0.809** (linea base solo-liga: 0.397)
- Error absoluto mediano: **46.4%** del valor

## Error por liga (top 15 por jugadores)

| current_club_domestic_competition_id   |   jugadores |   error_mediano_pct |
|:---------------------------------------|------------:|--------------------:|
| ARG1                                   |         784 |                53.6 |
| MLS1                                   |         668 |                50.9 |
| GB1                                    |         588 |                49.3 |
| IT1                                    |         554 |                52.8 |
| BRA1                                   |         543 |                49.8 |
| ES1                                    |         515 |                48.9 |
| FR1                                    |         475 |                58.4 |
| L1                                     |         467 |                45   |
| NL1                                    |         465 |                56.3 |
| JAP1                                   |         457 |                28.6 |
| PO1                                    |         449 |                62.7 |
| MEX1                                   |         439 |                49.9 |
| TR1                                    |         429 |                54   |
| PL1                                    |         429 |                43.7 |
| COL1                                   |         427 |                35.7 |

## Top 15 infravalorados (todas las ligas, valor >= 500K)

| name              | current_club_name                  | sub_position       |   edad |   market_value_in_eur |   valor_estimado |   brecha |
|:------------------|:-----------------------------------|:-------------------|-------:|----------------------:|-----------------:|---------:|
| Luke O'Nien       | Sunderland AFC                     | Centre-Back        |     32 |                700000 |         2.1e+06  |      200 |
| Zaid Romero       | Club Brugge KV                     | Centre-Back        |     27 |               2500000 |         7.5e+06  |      200 |
| Javier Boñar      | Atlético de Madrid                 | Right-Back         |     21 |                500000 |         1.5e+06  |      200 |
| Ángel Sepúlveda   | CD Cruz Azul                       | Centre-Forward     |     36 |                500000 |         1.5e+06  |      200 |
| Eduardo Anderson  | FK Baltika                         | Centre-Back        |     26 |                500000 |         1.5e+06  |      200 |
| Stanis Idumbo     | Sevilla FC                         | Attacking Midfield |     21 |               4000000 |         1.2e+07  |      200 |
| Rafael Fernandes  | LOSC Lille                         | Centre-Back        |     24 |                500000 |         1.5e+06  |      200 |
| Ian Fray          | Club Internacional de Fútbol Miami | Centre-Back        |     24 |                800000 |         2.4e+06  |      200 |
| Rafik El Arguioui | FC Utrecht                         | Attacking Midfield |     21 |                500000 |         1.5e+06  |      200 |
| Dodi              | Grêmio Foot-Ball Porto Alegrense   | Defensive Midfield |     31 |                700000 |         2.1e+06  |      200 |
| Serhat Öztaşdelen | Kocaelispor                        | Goalkeeper         |     22 |                600000 |         1.8e+06  |      200 |
| Niek Schiks       | PSV Eindhoven                      | Goalkeeper         |     23 |                500000 |         1.5e+06  |      200 |
| Luis Hasa         | SSC Napoli                         | Central Midfield   |     23 |               2000000 |         6e+06    |      200 |
| Umar Abubakar     | FC Famalicão                       | Centre-Forward     |     21 |               1000000 |         3e+06    |      200 |
| Yunus Konak       | Brentford FC                       | Defensive Midfield |     21 |               3500000 |         1.05e+07 |      200 |