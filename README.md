# DANTE

**Digital twin for ANalytics and real-Time Engineering.** A web platform to design the digital twin of a manufacturing plant and use it to make production decisions.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?logo=mqtt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> **Proprietary project developed at IKERLAN.** This repository contains no source code, only a description of the work.

DANTE is developed at [IKERLAN](https://www.ikerlan.es), a technology centre in Arrasate-Mondragón (Spain), within the Horizon Europe project [MaaSAI](https://cordis.europa.eu/project/id/101177368) (2024-2027).

## The problem

Building a digital twin usually means custom development for each plant: connecting the sensors, modelling the assets, computing the indicators and, if there is enough data, training models for that specific machine.

DANTE turns that into configuration. Users describe their plant in a web interface, connect its live data, and get monitoring, simulation, optimisation and predictive maintenance on top of the same model.

## My contribution

I worked on DANTE first as an intern (October 2025 to August 2026) and then in my Master's thesis (MSc in Applied Artificial Intelligence, Mondragon Unibertsitatea, in a dual programme with IKERLAN).

- **Architecture and interface.** Led the design of both from scratch.
- **Live data.** Led the development of the MQTT ingestion and the metrics visualisation.
- **Simulation and optimisation.** Led the integration of FMU models and the evolutionary optimisation experiments.
- **Predictive maintenance.** Developed the module based on time series foundation models.
- **Model study.** Compared those models with task-specific ones, including learning curves that show how much data it takes for a specific model to pay off.
- **Integration.** Led the end-to-end integration, from the sensor to the interface.

The validation use case is an industrial packaging line.

## Modules

- **Workspaces.** Each user organises plants and projects in separate spaces.
- **Digital Twin Designer (DTD).** Where the twin is defined:
  - assets, with their attributes and live variables (features)
  - production lines, and metrics calculated from the features
  - production planning, with batches and changeover times
  - offline experiments: simulation with FMU models (FMI standard) and optimisation with evolutionary algorithms
- **Digital Twin (DT).** The running twin: live features, metrics and asset status.
- **Predictive maintenance (PdM).** Remaining useful life and anomaly detection with time series foundation models.
- **Assistant.** A conversational assistant that runs on a language model hosted on-premise, on IKERLAN's own GPUs. Plant data never leaves IKERLAN.

## Architecture

![DANTE architecture](docs/architecture.png)

- **One container per service**, deployed with Docker Compose.
- **Ingestion.** Plant sensors publish over MQTT to Eclipse Mosquitto. Apache NiFi identifies the asset and feature of each reading, stores it and notifies the backend.
- **Live updates.** The FastAPI backend serves the Next.js frontend over REST, and pushes features, metrics and run progress over WebSocket.
- **One database.** PostgreSQL holds both the twin configuration and the time series. The project moved from InfluxDB so that both could be queried together in SQL.
- **Separate model service.** The foundation models run and are fine-tuned in their own PyTorch microservice.
- **On-premise language model.** The assistant calls a model hosted in IKERLAN's own lab, DIGILAB-AI, not a public cloud API.
- **Access control.** Keycloak handles authentication and roles.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React |
| Backend | Python, FastAPI, REST, WebSocket |
| Ingestion | MQTT, Eclipse Mosquitto, Apache NiFi |
| Data | PostgreSQL 16 |
| Machine learning | PyTorch, Hugging Face, LoRA |
| Simulation | FMI/FMU, FMPy, PythonFMU |
| Optimisation | Differential evolution, GA, NSGA-II, NSGA-III, SPEA2 |
| Authentication | Keycloak |
| Deployment | Docker, Docker Compose |

## Predictive maintenance with foundation models

Predictive maintenance usually relies on a model trained for each machine, which needs run-to-failure data that plants rarely have. A generic tool cannot depend on that.

DANTE uses pretrained time series foundation models instead (Chronos-2, TiRex-2, TimesFM 2.5 and Timestral). They work zero-shot, without training on the plant's data, and can be fine-tuned, including with LoRA, once there is history. To estimate remaining useful life, the model forecasts how degradation will evolve and finds when it crosses a failure threshold set by the user.

## Contact

**Josu Zabala Muxika** · [LinkedIn](https://www.linkedin.com/in/Josuzabala) · [GitHub](https://github.com/zJosu)
