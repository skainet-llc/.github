# skAInet LLC

**Every asset deserves a witness.**

skAInet LLC is a pre-launch startup within the CDL Doha programme, led by
Atiyeh Chatrsefid (CRO) and Stephan Bökelmann (CTO).

## WITNESS

WITNESS is our core product: a combination of hardware and software for
anomaly detection in industrial plants.

Building on the lessons learned at Auto-Intern, skAInet turns
project-specific implementations into a generic anomaly detection platform.
WITNESS learns on time-series data, on-premise first, and is labelled by the
maintenance staff who know the assets best. Detected anomalies, maintenance
predictions and estimated efficiencies are provided through an API. Our
Docker containers connect WITNESS to PLC, DCS, ERP and SCADA interfaces.

### How it works

```mermaid
flowchart LR
    S[Distributed<br/>measurement devices] --> E[Edge devices<br/>pre-filtering,<br/>online triggers]
    E --> C[(On-premise<br/>Ceph cluster)]
    C --> I[skAInet<br/>inference systems]
    I --> A[API<br/>anomalies, predictions,<br/>efficiencies]
    A --> D[Docker connectors<br/>PLC · DCS · ERP · SCADA]
    M[Maintenance staff] -- labels --> C
    C -. new use cases .-> T[Training cluster]
    T -.-> I
```

- **Measurement devices** record data where it is created, distributed
  across the plant.
- **Edge devices** pre-filter the data, set online triggers and stream the
  recorded data upstream.
- **On-premise Ceph cluster** stores all data inside the plant.
- **skAInet inference systems** compute the metrics and provide them.
- **Training cluster** is an extension for new use cases.

### 100 % standard PoE

All skAInet hardware is fully compatible with standard Power over Ethernet.
One cable carries power and data, which removes many installation hurdles.

## Contact

Want to learn more about skAInet? Write to
[hello@skainet.io](mailto:hello@skainet.io).
