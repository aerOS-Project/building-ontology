# Pilot 5 Building Ontology

## Ontology Documentation

The online documentation generated with [WIDOCO](https://github.com/dgarijo/Widoco/tree/master) is available here: https://w3id.org/aerOS/building

### Ontology overview

The following diagram provides an overview of the ontology using the [Chowlk](https://chowlk.linkeddata.es) notation format.

![aerOS Pilot 5 Building Ontology](diagrams/aeros-building-figures-Overview.svg)

## Data Exchange Identification

This section contains information that supports the "Data exchange identification" activity as defined in the [Linked Open Terms (LOT)](https://lot.linkeddata.es) methodology. The information captured in this registry serves as basis for extracting ontological requirements.

### Datasets

The `datasets` folder provides a registry of the datasets available in the use case. The following table captures the ontology coverage for each dataset and the respective declarative mappings for transforming the raw data into RDF. The datasets available are described in detail as Markdown files that can be found in folder [datasets](./data-exchange-identification/datasets).

The RML mappings used in the data fabric to transform each dataset into a data product are available in folder [knowledge-graph](./knowledge-graph/).

| Dataset                                                                                           | Ontology | Mappings |
| ------------------------------------------------------------------------------------------------- | -------- | -------- |
| [Building-Desks](./data-exchange-identification/datasets/Building-Desks.md)                       | Done     | Done     |
| [Desk-Preferences](./data-exchange-identification/datasets/Desk-Preferences.md)                   | Done     | Done     |
| [Energy-Forecast](./data-exchange-identification/datasets/Energy-Forecast.md)                     | Done     | Done     |
| [Energy-Power-Consumption](./data-exchange-identification/datasets/Energy-Power-Consumption.md)   | Done     | Done     |
| [Environment Forecast](./data-exchange-identification/datasets/Environment-Forecast.md)           | Done     | Done     |
| [Environmental-Air-Quality](./data-exchange-identification/datasets/Environmental-Air-Quality.md) | Done     | Done     |
| [Environmental-Dust](./data-exchange-identification/datasets/Environmental-Dust.md)               | Done     | Done     |
| [Environmental-Gas](./data-exchange-identification/datasets/Environmental-Gas.md)                 | Done     | Done     |
| [Environmental-TH](./data-exchange-identification/datasets/Environmental-TH.md)                   | Done     | Done     |
| [Environmental-THP](./data-exchange-identification/datasets/Environmental-THP.md)                 | Done     | Done     |
| [Health-Forecast](./data-exchange-identification/datasets/Health-Forecast.md)                     | Done     | Done     |
| [Meter-Consumption](./data-exchange-identification/datasets/Meter-Consumption.md)                 | Done     | Done     |
| [Optimization](./data-exchange-identification/datasets/Optimization.md)                           | Done     | Done     |
| [Recommender](./data-exchange-identification/datasets/Recommender.md)                             | Done     | Done     |
| [States](./data-exchange-identification/datasets/States.md)                                       | Done     | Done     |

### Dataflows

This diagram depicts the dataflows exchanged between the data sources and data consumers of the use case. The diagram shows which datasets registerd in the data catalog are required by the different data consumers.

![Data flows diagram](./data-exchange-identification/dataflows/dataflows-diagram.svg)

## Local Development

We encourage to locally develop the ontology documentation before publishing it online. For this, we recommend running WIDOCO tool via Docker container.

To generate the documentation, issue the following command:

```bash
./generate-docs.sh
```
