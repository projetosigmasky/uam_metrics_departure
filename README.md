# UAM KPI/KPA Dashboard — condição fora da nominal: atraso de partida

Site estático (GitHub Pages) com os resultados da condição **atraso de partida** da campanha final do Produto 4
do projeto SIGMASky (rodadas de 18 a 24/11/2026): 36 configurações (C1.x a C8.x) × 50 réplicas.

- Execuções do orquestrador: `20261119_125105_3952486c` (C1 e C2), `20261120_142434_89f706db` (C3 e C7) e `20261120_210902_a92e2cae` (C4 e C8).
- Gerado com [projetosigmasky/uam_metrics](https://github.com/projetosigmasky/uam_metrics) `83ea889`
  (`generate_dashboard.py`, LoWC de 1 NM / 500 ft, TLS de 0,89 MAC por 10^5 h de voo e P(MAC|NMAC) = 0,1905,
  calibrada nos NMAC da C0 com esfera de colisão de 15,2 m).
- Inclui a análise eVTOL × tráfego aeroportuário (FR24, dia de pico de SBSP, 01/12/2022) na aba Segurança
  e em `assets/data/airport_traffic/`, e a ocupação das quadrículas da CIRCEA.
- A condição nominal correspondente está em https://projetosigmasky.github.io/uam_metrics/.
- Sem os arquivos de auditoria locais (`passage_events.jsonl`, `waypoints_by_replica.csv`,
  `assets/data/runs/`) e sem a calibração dos baselines, que pertence à condição nominal.
