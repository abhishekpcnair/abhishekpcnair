<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Abhishek Payezhi Chegattil. I build data platforms on Kubernetes, and then keep them running." src="assets/banner-light.svg" width="100%">
</picture>

I'm an AI and data engineer in Torino. Since 2022 I have worked for clients in telecom, energy, space and rail on observability, data lakes, ML platforms and LLM serving. Before that I did IoT data work in Bangalore, research at CNR in Rome, and an MSc in Trento.

**Website:** [abhishekpcnair.github.io/Portfolio](https://abhishekpcnair.github.io/Portfolio/) &nbsp;·&nbsp; **Email:** abhishekp.cnair@gmail.com &nbsp;·&nbsp; **LinkedIn:** [abhishek-payezhi-chegattil](https://www.linkedin.com/in/abhishek-payezhi-chegattil)

---

### Now building: [Keelson](https://github.com/abhishekpcnair/keelson)

**GitOps-first Kubeflow.** It installs the official upstream manifests at a pinned release, with no forked templates and no forked images.

```text
values.yaml ─► JSON schema ─► one Helm chart ─► ArgoCD Applications ─► Kubeflow 26.10.0 (upstream)
  you write      checks it       renders          sync in waves           installed and kept in sync
```

| | |
|---|---|
| **Releases** | `v0.1.0` → `v0.4.2` since late November 2026, `v0.5.0` on the way |
| **Supply chain** | Signed charts, SLSA build provenance, SBOMs |
| **Tested** | Every push to `main` installs it on Kind and runs a smoke test |
| **Honest about gaps** | A public [verification ledger](https://abhishekpcnair.github.io/keelson/verification/) lists what has been tested and what has not |

[Docs](https://abhishekpcnair.github.io/keelson/) · [Design doc](https://github.com/abhishekpcnair/keelson/blob/main/docs/design/0001-architecture.md) · [Quickstart on Kind](https://github.com/abhishekpcnair/keelson/blob/main/docs/quickstart-kind.md)

**Also:** [Podr](https://github.com/abhishekpcnair/Podr) is a small CLI that reaps Kubernetes pods and jobs stuck in `Succeeded`, `Failed` or `Error`.

---

### Ledger

| When | Where | What |
|---|---|---|
| 2023–24 | Telecom | Observability for hundreds of clusters. We swapped Thanos for CrateDB and went [from five services to two](https://abhishekpcnair.github.io/Portfolio/experience/observability-design.html). |
| 2022– | Space · Offshore · Rail · Energy | Spark and Dask platforms on Kubernetes, Grafana with Keycloak SSO, data SDKs over MinIO and Trino, ETL |
| 2022– | Appliances | LLM serving with BentoML and vLLM, plus a RAG chatbot |
| 2020–21 | CNR, Rome | Research on predicting user actions from daily phone use |
| 2017–20 | Bangalore | IoT automation that cut a fuel station's energy use by 27%, with Kafka, CrateDB and AWS |

<sub>**Daily tools:** Kubernetes · ArgoCD · Helm · Istio · Prometheus · Grafana · CrateDB · MinIO · Trino · Spark · Kubeflow · Python &nbsp;·&nbsp; KCNA certified</sub>

---

### Writing

Medium: [@abhishekpcnair](https://medium.com/@abhishekpcnair) · CoderLegion: [Payezhi Chegattil Abhishek](https://coderlegion.com/user/Payezhi+Chegattil+Abhishek)
