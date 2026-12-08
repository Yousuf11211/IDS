# 🛡️ IDS — Explainable Intrusion Detection System

> **Network flow monitoring and incident response**
>
> Follow a flow from CSV import through classification, inspect the evidence behind an alert, and track its handoff to a responder.

![Web](https://img.shields.io/badge/ASP.NET_Core-8-blue.svg)
![Worker](https://img.shields.io/badge/Python-3.11%2B-green.svg)
![Storage](https://img.shields.io/badge/storage-SQL_Server-lightgrey.svg)
![Model](https://img.shields.io/badge/XGBoost-120_features-orange.svg)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Detection models](#-detection-models)
- [Installation](#-installation)
- [Essential commands](#-essential-commands)
- [Usage and web interface](#-usage-and-web-interface)
- [Security and troubleshooting](#-security-and-troubleshooting)
- [Technology stack](#-technology-stack)
- [Educational value](#-educational-value)
- [Contributing](#-contributing)
- [License](#-license)
- [Disclaimer](#-disclaimer)
- [Acknowledgments](#-acknowledgments)
- [Contact and support](#-contact-and-support)
- [Additional resources](#-additional-resources)

---

## 🎯 Overview

IDS turns exported network-flow measurements into records that an analyst can investigate. A Python worker classifies incoming CSV rows and writes the results to SQL Server. The ASP.NET Core application reads those records into a live feed, detection history, and incident workflows. A second Python worker explains eligible detections in the background.

The operational model comes from the Raw_Script_DPT research project. With a compatible database and model release, operators can run the application without retraining either classifier.

---

## ✨ Features

- **CSV intake** validates headers, tracks imports and rows, and moves files into archive, duplicate, or quarantine directories according to their outcome.
- **Two-stage detection** scores every flow for malicious activity and assigns an attack category to flows that pass the binary threshold.
- **Model inspection** shows stage-specific SHAP contributions for eligible detections. Frozen inputs and release fingerprints connect an explanation to the model that made the decision.
- **Incident response** groups eligible detections into alerts and lets staff escalate individual detections to support tickets. The inbox records handoffs and updates.
- **Operations monitoring** reports detection and explanation worker health independently, including when a worker is idle.

---

## 🏗️ Architecture

```text
Flow CSV → incoming/ → Python detection worker → SQL Server
                                                 ├─ raw flows and classified results
                                                 ├─ explanation jobs ↔ Python SHAP worker
                                                 └─ alerts, tickets, audit and inbox
                                                        ↕
                                                 ASP.NET Core web host
                                                        ↓ Razor Pages / SignalR
                                                 Operator's browser
```

The web host and the two workers are three independently started processes. SQL Server connects them. SignalR delivers live notifications to signed-in browsers, and the history pages query the stored records.

---

## 🧠 Detection Models

| Stage | Input | Decision |
| --- | --- | --- |
| Binary gatekeeper | 120 ordered flow features | At the default attack probability threshold of 0.50, forward the row to the attack classifier. Otherwise record a benign result. |
| Attack classifier | The same features for forwarded rows | Select the highest-scoring of 15 mapped attack labels under the default policy. |
| Explanation worker | A queued stage, its frozen inputs, and the matching release | Compute feature contributions for the recorded decision and save them for inspection. |

The feature list defines model order even when CSV columns arrive in a different order. The release also needs both label maps and the attack policy. [Ordered features](pipeline/Features_used/features_used.json) · [Worker configuration](pipeline/config/pipeline.toml)

---

## 🚀 Installation

1. **Get the project and build the web host.** The local setup uses the .NET 8 SDK, SQL Server, Windows Python 3.11 or later, and Microsoft ODBC Driver 18 or 17 for SQL Server. Run in PowerShell.

   ```powershell
   git clone https://github.com/Yousuf11211/IDS.git
   cd IDS
   dotnet restore IDS.sln
   dotnet build IDS.sln --no-restore
   ```

2. **Select a development database.** Set `CONNECTION_STRING` for the web host and both workers, using the same SQL Server database and compatible authentication. Check for an existing `IDS/.env` override. For first-admin setup, supply `ADMIN_EMAIL` and `ADMIN_PASSWORD` privately. Employee invitations also require mail delivery and a configured public origin. [Account setup](IDS/Docs/AccountSetup.md)

3. **Start from a compatible IDS schema.** Restore a known-good IDS development baseline with its EF migration history before first startup. The historical migration chain can fail on an empty database when it attempts to create `Roles` twice. Development startup applies pending migrations to the selected database. [Migration guide](IDS/Docs/DatabaseMigrationGuide.md) · [Documented bootstrap limitation](IDS/Docs/ShapInspection.md)

4. **Supply the detector release.** Git excludes `pipeline/models/`. On a fresh clone, obtain the matching UBJ files and JSON label maps from the project maintainer or your release archive. The default paths under `pipeline/` are:

   ```text
   models/converted_ubj/binary.ubj
   models/converted_ubj/multiclass.ubj
   models/gatekeeper/binary_label_mapping.json
   models/multiclass/multiclass_label_mapping.json
   ```

5. **Prepare the worker and check the files.** From the repository root:

   ```powershell
   cd pipeline
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   python -m ids_pipeline check-models
   ```

---

## 🔧 Essential Commands

| Where to run it | Command | Purpose |
| --- | --- | --- |
| Repository root, terminal 1 | `dotnet run --project IDS/IDS.csproj --launch-profile https` | Start the Development web host and apply pending EF migrations. |
| Activated worker environment in `pipeline/` | `python -m ids_pipeline init-db` | Once the web schema is ready, create the import tracking tables if needed. |
| Same environment | `python -m ids_pipeline check` | Check database and model compatibility before importing flows. |
| `pipeline/`, terminal 2 | `python -m ids_pipeline run` | Watch the incoming directory and classify settled files. |
| `pipeline/`, terminal 3 | `python -m ids_pipeline explain` | Process eligible SHAP jobs independently. |
| `pipeline/` | `python -m ids_pipeline status` | Inspect import checkpoints. |

Activate the worker environment in each Python terminal. Leave the web host and both continuous workers running while using the dashboard.

---

## 💻 Usage and Web Interface

1. Open `https://localhost:7157`, sign in, and complete the account setup prompted for your role.
2. In a fourth terminal with the worker environment active, run `python generate_csv.py --rows 100 --seed 42` from `pipeline/`. This creates a synthetic CSV and ready marker. The detector saves the resulting classifications in the selected database.
3. Open **Live Dashboard** at `/LiveDashboard` to watch the detections. Use **Detection History** at `/DetectionHistory` to look up a stored result after the live event has passed.
4. As an authorized Admin or Support user, select **Inspect** on an attack to review the gate and family decisions. If explanations are enabled, each stage shows its status until the worker finishes.
5. For an incident that needs follow-up, use the escalation workflow and check the assigned responder's inbox. [Operations and incident guide](IDS/Docs/Phase2.md)

---

## 🔒 Security and Troubleshooting

| Symptom | What to check |
| --- | --- |
| The website loads but the feed is empty | Check the detector heartbeat, run `status`, and confirm the web host and worker resolve the same database. |
| A CSV stays in the inbox | The default worker waits for four seconds of stable size and modification time. An empty companion `.csv.ready` marker signals that writing is complete. |
| Detection works but an explanation stays queued | Check the explanation worker heartbeat and release fingerprint. Automatic enqueueing for new detections is controlled in Administration settings. |
| An employee cannot open an invitation | Verify mail delivery, the configured public origin, and whether the one-time link has expired. |

Identity roles govern access to operator screens and administrative actions. Keep model releases with their metadata so historical jobs can be processed against the correct files. [Administrator security](IDS/Docs/AdminSecurity.md) · [Detection and explanation runbook](pipeline/README.md)

---

## 🛠️ Technology Stack

| Component | Technologies |
| --- | --- |
| Web and identity | ASP.NET Core 8, Razor Pages, Identity, SignalR |
| Persistence | SQL Server, Entity Framework Core, pyodbc |
| Classification and explanations | Python, NumPy, XGBoost, SHAP |
| Browser and tests | Bootstrap, Plotly, xUnit, Python unittest |

---

## 📚 Educational Value

Follow one imported row through the binary decision, family prediction, explanation queue, and incident history. The same example shows why model confidence, a feature's contribution, and an analyst's decision to escalate answer different questions.

---

## 🤝 Contributing

For changes to detection or inspection, include the input shape, affected stage, and expected operator-visible result. Run `dotnet test IDS.sln` from the repository root and `python -m unittest discover -s tests -v` from the activated pipeline environment. Some integration checks require a configured SQL Server or browser. [Pipeline tests and setup](pipeline/README.md)

---

## 📄 License

The repository has no top-level license file. Bundled frontend libraries carry their own license notices.

---

## ⚠️ Disclaimer

The CSV generator writes synthetic flows into the normal import queue. Use a dedicated development database when demonstrating the dashboard so those detections stay out of operational reports.

---

## 🙏 Acknowledgments

The detector release and benign reference profile come from the Raw_Script_DPT flow research. XGBoost supplies the classifiers and SHAP supplies the feature attributions.

---

## 📞 Contact and Support

For setup questions, include the failing preflight command and a sanitized error message. [Email the maintainer](mailto:yousuffuddin2003@gmail.com)

---

## 🔗 Additional Resources

- [Model pipeline](IDS/Docs/ModelPipeline.md)
- [Explanation and inspection guide](IDS/Docs/ShapInspection.md)
- [Raw_Script_DPT research repository](https://github.com/Yousuf11211/Raw_Script_DPT)

---

<div align="center">

**IDS · Explainable network flow monitoring**

</div>
