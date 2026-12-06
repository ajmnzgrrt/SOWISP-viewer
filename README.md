# SOWISP viewer

Interactive viewer of solar PV and wind installed capacity data for peninsular Spain, built on the **SOWISP** database produced by the MATRAS research group (Universidad de Jaén).

**Live demo:** https://ajmnzgrrt.github.io/SOWISP-viewer/

![Screenshot of the viewer](docs/screenshot.png)

> This viewer is a personal project by Antonio Jiménez-Garrote, developed after the data were produced. It is not an official publication of the research group or the university.

## Data

The viewer uses the **Dataset of: SOWISP - A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain, Solar Energy, 256, 44-54, https://doi.org/10.1016/j.solener.2023.03.009**, produced by Antonio Jiménez-Garrote, Guadalupe Sánchez-Hernández, Miguel López-Cuesta and David Pozo-Vázquez at Universidad de Jaén within the framework of the MET4LOWCAR project (reference PID2019-107455RB-C21/AEI/10.13039/501100011033 and PID2019-107455RB-C22/AEI/10.13039/501100011033).

| | |
|---|---|
| Version included in this repository | v2 |
| DOI of this version | https://doi.org/10.5281/zenodo.24863741 |
| DOI of all versions | https://doi.org/10.5281/zenodo.18134880 |
| Official dataset repository | https://github.com/matrasujaen/SOWISP |
| Data licence | CC-BY-4.0 |
| Methodology | Jiménez-Garrote, A., Sánchez-Hernández, G., López-Cuesta, M., & Pozo-Vázquez, D. (2023). SOWISP—A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain. Solar Energy, 256, 44-54. https://doi.org/10.1016/j.solener.2023.03.009 |
| Original sources | Electra (MITECO): https://energia.serviciosmin.gob.es/Electra/; PRETOR (MITECO): https://energia.serviciosmin.gob.es/Pretor/Vista/Login.aspx; e·sios (REE): https://www.esios.ree.es/es; REData API (REE): https://www.ree.es/en/datos/apidata |

The files in the `data/sowisp/` folder are an **unmodified copy** of the version indicated above. The reference source is the official repository and the Zenodo record; if there are any discrepancies, those take precedence.

The provincial boundaries (`data/extras/spain_nuts3.geojson`) come from [BDDAE](https://centrodedescargas.cnig.es/CentroDescargas/limites-municipales-provinciales-autonomicos) and are distributed under CC-BY 4.0 ign.es.

See [`data/sowisp/README.md`](data/README.md) for a description of each file.

## How to cite

If you use the viewer:

> Jiménez-Garrote, Antonio (2026). *SOWISP viewer* (v1.0).

If you use the data, please cite the dataset and, where relevant, the article describing the methodology:

> Jiménez-Garrote, A., Sánchez Hernández, G., López Cuesta, M., & Pozo Vázquez, A. D. (2026). Dataset of: SOWISP - A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain, Solar Energy, 256, 44-54, https://doi.org/10.1016/j.solener.2023.03.009. [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24863741

> Jiménez-Garrote, A., Sánchez-Hernández, G., López-Cuesta, M., & Pozo-Vázquez, D. (2023). SOWISP—A retrospective high spatial and temporal resolution database of the installed wind and solar PV power in Spain. Solar Energy, 256, 44-54. https://doi.org/10.1016/j.solener.2023.03.009

This repository includes a `CITATION.cff` file; GitHub displays it through the "Cite this repository" button.

## Run locally

```bash
git clone https://github.com/ajmnzgrrt/SOWISP-viewer.git
cd SOWISP-viewer
python3 -m http.server
```

Open http://localhost:8000/ in your browser. Do not open `index.html` by double-clicking it: the browser blocks loading the CSV files from local files.

## Repository structure

```
.
├── data/               # copy of a specific version of the SOWISP dataset
│   ├── extras/
|   |   ├── nuts_names.json
│   |   └── spain_nuts3.geojson
|   ├── sowisp/
|   │   ├── README.md
|   │   ├── Solar_PV_power_plants.csv
|   │   ├── SOWISP_PV.csv
|   │   ├── SOWISP_Wind.csv
|   │   └── Wind_Onshore_power_plants.csv
|   └── verif/
|       ├── diffs_abs_Solar_PV.csv
|       ├── diffs_abs_Wind_Onshore.csv
|       ├── diffs_rel_Solar_PV.csv
|       └── diffs_rel_Wind_Onshore.csv
├── docs/               # screenshots and images used in the README
│   └── screenshot.png
├── CITATION.cff
├── index.html          # viewer (own code)
├── LICENSE             # licence of the code
└── README.md
```

## Licences

| Item | Licence |
|---|---|
| Viewer code (`index.html`) | MIT |
| Data (`data/sowisp/*.csv`) | CC-BY 4.0 |
| Provincial boundaries (`data/extras/spain_nuts3.geojson`) | CC-BY 4.0 ign.es |

The `LICENSE` file in the root applies to the code only. The data have their own licence, stated in `data/README.md`.

## Authorship and acknowledgements

- **Viewer:** Antonio Jiménez-Garrote (https://orcid.org/0000-0002-6957-0015).
- **Data:** Antonio Jiménez-Garrote, Guadalupe Sánchez-Hernández, Miguel López-Cuesta and David Pozo-Vázquez (MATRAS research group), Universidad de Jaén. 
- Dataset has been funded by the Spanish Research Agency, by grating the MET4LOWCAR research project (reference PID2019-107455RB-C21/AEI/10.13039/501100011033 and PID2019-107455RB-C22/AEI/10.13039/501100011033). In addition, the MATRAS research group of the Universidad de Jaén is supported by the Junta de Andalucía (Research group TEP-220) and FEDER funds.

## Contact

For bugs or suggestions about the viewer, open an issue in this repository. For questions about the data, refer to the official dataset repository.
