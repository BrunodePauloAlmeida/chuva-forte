# Research notes

Facts measured on 2 December 2026 by querying the public BigQuery project `datario` (Data.Rio, City of Rio de Janeiro).

## Rain gauges (`datario.clima_pluviometro`)

| Table | Rows | Notes |
| --- | --- | --- |
| `estacoes_alertario` | 37 | Alerta Rio gauges; 33 marked as operating; elevation from 0 to 355 m |
| `taxa_precipitacao_alertario` | 29,345,149 | 15-minute accumulations (15 min, 1 h, 4 h, 24 h, 96 h), partitions from 1997 |
| `taxa_precipitacao_alertario_5min` | 2,735,284 | 5-minute accumulations up to the month, 33 gauges, from February 2024 |
| `estacoes_websirene`, `taxa_precipitacao_websirene` | 83 gauges, 8,086,582 rows | Community siren network |
| `estacoes_cemaden`, `taxa_precipitacao_cemaden` | 28 gauges, 69,265 rows | Cemaden network |
| `estacoes_inea`, `taxa_precipitacao_inea` | 6 gauges, 10,515 rows | INEA network |

Both Alerta Rio tables contain partitions dated in 2099, so impossible dates are a real defect to handle.

## City operations centre (`datario.adm_cor_comando`)

- `ocorrencias`: 91,406 occurrences from February 2015 to April 2024, with type of procedure, bairro, coordinates, start, end and severity.
- Most frequent procedures:

  | Procedure | Occurrences |
  | --- | --- |
  | accident without victims | 41,611 |
  | accident with victims | 19,286 |
  | police operation | 5,060 |
  | water pocket on the road (flooding) | 4,231 |
  | fallen tree | 3,695 |

## 1746 service requests (`datario.adm_central_atendimento_1746.chamado`)

- 20,535,895 requests from 2010 to 2026, about half with coordinates. From January 2025 to November 2026, "Drenagem e Saneamento" had 102,464 requests, with a mean of 17.3 days to close.

## Methods (standard references)

- Ordinary kriging and variogram fitting: classical geostatistics.
- Annual-maximum series with the generalised extreme value (GEV) distribution, Gumbel as a special case: the standard basis of intensity-duration-frequency curves.
