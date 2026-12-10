<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Abhishek Payezhi Chegattil, Solution Architect at XTEL. I design how data platforms run on Kubernetes." src="assets/banner-light.svg" width="100%">
</picture>

I'm a solution architect at XTEL in Torino. I design how data platforms run on Kubernetes: how they are deployed, released, secured and kept running.

**Website:** [abhishekpcnair.github.io/Portfolio](https://abhishekpcnair.github.io/Portfolio/) &nbsp;·&nbsp; **Email:** abhishekp.cnair@gmail.com &nbsp;·&nbsp; **LinkedIn:** [abhishek-payezhi-chegattil](https://www.linkedin.com/in/abhishek-payezhi-chegattil)

---

### Now: ADAM at XTEL

XTEL makes software for consumer goods companies: trade promotion and revenue growth management. I'm a solution architect on **ADAM**, XTEL's data platform. Each customer gets its own installation on Azure, with workspaces where consultants and data teams write code, run pipelines and build reports.

| | |
|---|---|
| **Platform** | How it runs on Kubernetes: AKS, an Istio ambient mesh with Gateway API, and one Helm chart for the whole product |
| **Delivery** | One pipeline from image build to deployment, with every release described in a single manifest |
| **Charts** | Refactoring the product chart behind render tests, so a clean-up cannot change what gets deployed |
| **Access** | Sign-in and authorization handled once, at the service mesh, instead of in every module |

```text
build ─► promote ─► pin ─► deploy
image     regional    release     Helm, per customer
once      registries  manifest    installation
```

---

### Open source: [Keelson](https://github.com/abhishekpcnair/keelson)

**GitOps-first Kubeflow.** It installs the official upstream manifests at a pinned release, with no forked templates and no forked images.

```text
values.yaml ─► JSON schema ─► one Helm chart ─► ArgoCD Applications ─► Kubeflow 26.10.0 (upstream)
```

Signed charts, SLSA provenance and SBOMs. Every push to `main` is installed on Kind and smoke-tested. A public [verification ledger](https://abhishekpcnair.github.io/keelson/verification/) lists what has been tested and what has not.
[Docs](https://abhishekpcnair.github.io/keelson/) · [Design doc](https://github.com/abhishekpcnair/keelson/blob/main/docs/design/0001-architecture.md) · [Quickstart on Kind](https://github.com/abhishekpcnair/keelson/blob/main/docs/quickstart-kind.md)

**Also:** [Podr](https://github.com/abhishekpcnair/Podr) is a small CLI that reaps Kubernetes pods and jobs stuck in `Succeeded`, `Failed` or `Error`.

---

### Before XTEL

| When | Where | What |
|---|---|---|
| 2022– | Consultancy, Torino | Data platforms for telecom, energy, space and rail clients. Observability for hundreds of clusters, [replacing Thanos with CrateDB](https://abhishekpcnair.github.io/Portfolio/experience/observability-design.html). Also Spark on Kubernetes, Grafana with SSO, LLM serving with BentoML and vLLM |
| 2020–21 | CNR, Rome | Research on predicting user actions from daily phone use |
| 2017–20 | Bangalore | IoT automation that cut a fuel station's energy use by 27%, with Kafka, CrateDB and AWS |

<sub>**Daily tools:** Kubernetes · Azure · Istio · Helm · ArgoCD · Azure DevOps · Airflow · Prometheus · Grafana · Spark · Kubeflow · Python &nbsp;·&nbsp; KCNA certified &nbsp;·&nbsp; MSc Computer Science, University of Trento</sub>

### Writing

Medium: [@abhishekpcnair](https://medium.com/@abhishekpcnair) · CoderLegion: [Payezhi Chegattil Abhishek](https://coderlegion.com/user/Payezhi+Chegattil+Abhishek)
