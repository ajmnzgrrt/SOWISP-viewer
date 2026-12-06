# Data

This folder contains an **unmodified copy** of version v2 of the **Dataset of: SOWISP - A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain, Solar Energy, 256, 44-54, https://doi.org/10.1016/j.solener.2023.03.009.** dataset, produced by Antonio Jiménez-Garrote, Guadalupe Sánchez-Hernández, Miguel López-Cuesta and David Pozo-Vázquez (MATRAS Research Group) at Universidad de Jaén.

It is included here only so that the viewer works on its own. Please do not edit these files by hand. The authoritative sources are:

- Zenodo record (this version): https://doi.org/10.5281/zenodo.24863741
- Zenodo record (all versions): https://doi.org/10.5281/zenodo.18134880
- Official repository: https://github.com/matrasujaen/SOWISP

If you find an error in the data, please report it in the official repository.

## Files

| File | Description | Coverage |
|---|---|---|
| `Solar_PV_power_plants.csv` | Information for several solar PV plants installed in peninsular Spain | 1978-2025 |
| `SOWISP_PV.csv` | Installed solar PV capacity (MW) in each municipality, monthly resolution | 199001-202611 |
| `SOWISP_Wind.csv` | Installed wind on shore capacity (MW) in each municipality, monthly resolution | 199001-202611 |
| `Wind_Onshore_power_plants.csv` | Information for several solar PV plants installed in peninsular Spain | 1995-2025 |

## Format

- Encoding: UTF-8
- Delimiter: semicolon
- Decimal separator: point
- Missing values: NaN

## Methodology and sources

The harmonisation methodology is described in:

> Jiménez-Garrote, A., Sánchez-Hernández, G., López-Cuesta, M., & Pozo-Vázquez, D. (2023). SOWISP—A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain. Solar Energy, 256, 44-54. https://doi.org/10.1016/j.solener.2023.03.009

The data are built from the following public databases:

- Electra (MITECO): https://energia.serviciosmin.gob.es/Electra/
- PRETOR (MITECO): https://energia.serviciosmin.gob.es/Pretor/Vista/Login.aspx
- BDDAE (IGN): https://centrodedescargas.cnig.es/CentroDescargas/limites-municipales-provinciales-autonomicos
- e·sios (REE): https://www.esios.ree.es/es

and verified against installed capacity (NUTS 2 regions) from:

- REData API (REE): https://www.ree.es/en/datos/apidata

## Licence

The data are distributed under CC BY 4.0. Provincial boundaries: CC-BY 4.0 ign.es.

## How to cite

> Jiménez-Garrote, A., Sánchez Hernández, G., López Cuesta, M., & Pozo Vázquez, A. D. (2026). Dataset of: SOWISP - A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain, Solar Energy, 256, 44-54, https://doi.org/10.1016/j.solener.2023.03.009. [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24863741

If you also use the methodology, cite the article above.
