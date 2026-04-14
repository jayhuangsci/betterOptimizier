# ECE 659 Take-Home Final Exam

## Coherent Smart-City IoT Sensor Network for Environmental Monitoring and Event Awareness

## 1. Overall Design Strategy

The proposed system treats the smart city as a **partially observed dynamic system** rather than a collection of isolated sensors. Its goal is to maintain a city-scale, continuously updated estimate of hidden environmental state while simultaneously detecting sparse events such as smoke and traffic anomalies. The design principle is to **preserve uncertainty, conflict, and provenance as information moves upward**, because noisy sensing, hidden states, unreliable nodes, and partial infrastructure make early hard decisions unsafe. The architecture therefore combines local probabilistic sensing, neighborhood conflict-aware fusion, regional spatio-temporal state estimation, city-level analytics, and a cross-cutting control layer for trust, security, and communication adaptation.

## 2. Architecture

```mermaid
flowchart TB
    P["Physical city processes"] --> L1
    subgraph L1["Layer 1: Local Observation Modeling"]
        A1["Raw sensing -> uncertainty tuple<br/>Bayesian observation models"]
        A2["Clock ordering for fusion<br/>TPSN bounded time sync"]
        A3["Node localization under NLOS<br/>TDOA + Huber"]
        A4["Output packaging<br/>value/event tuple + provenance"]
    end
    subgraph L2["Layer 2: Neighborhood Fusion and Edge Summarization"]
        B1["Conflict-aware nearby fusion<br/>Dempster-Shafer fusion"]
        B2["State separation<br/>agreement + conflict + uncertainty"]
        B3["Traffic reduction before uplink<br/>Q-digest compression"]
        B4["Low-latency alerting<br/>event-triggered reporting"]
        B5["Local worthy-information upload<br/>edge intelligence"]
    end
    subgraph L3["Layer 3: Regional Spatio-Temporal State Estimation"]
        C1["Hidden regional tracking<br/>Kalman filter"]
        C2["Normal/abnormal transition capture<br/>switching state model"]
        C3["Neighbor-consistency reconstruction<br/>GSP"]
        C4["Offline-node value rebuilding<br/>missing-node reconstruction"]
        C5["Regional estimate output<br/>posterior state + uncertainty maps"]
    end
    subgraph L4["Layer 4: City Analytics and Visualization"]
        D1["City-scale storage and analytics<br/>cloud computing + big data"]
        D2["City-facing dissemination<br/>MQTT publish/subscribe"]
        D3["Message importance control<br/>QoS 0 telemetry / QoS 1 alerts"]
        D4["Localized anomaly separation<br/>low-pass graph filtering"]
        D5["Operator-facing output<br/>visualization + anomaly regions"]
    end
    subgraph L5["Layer 5: Trust, Security, and Communication Control"]
        E1["Identity and message protection<br/>authentication + integrity checks"]
        E2["Trusted update enforcement<br/>secure boot + signed updates"]
        E3["Device health supervision<br/>logs + watchdogs + dashboards"]
        E4["Network behavior adaptation<br/>trust weights + adaptive policy"]
        E5["Degraded-operation protection<br/>safe fallback mode"]
    end

    L1 -->|"uncertainty-aware observations"| L2
    L2 -->|"fused local estimates + compressed summaries"| L3
    L2 -.->|"urgent alerts"| L4
    L3 -->|"posterior maps + uncertainty"| L4
    L2 -->|"conflict statistics"| L5
    L3 -->|"persistent residual mismatch"| L5
    L4 -->|"suspicious regions feedback"| L5
    L5 -->|"integrity / trust / safe control"| L1
    L5 -->|"adaptive reporting + routing"| L2
    L5 -->|"safe reduced mode"| L3
```

Layer 1: Local Observation Modeling

This layer Turn raw data into value’s tuple with additional infomation e.g. noise(uncertainty).
Raw measurements as temperature, humidity, gas, pollution, smoke, traffic features, timestamps, location estimates, and health metadata are turned into tuples containing value or event score, timestamp, location or location confidence region, uncertainty, and provenance.  
We chose Bayesian observation models, TPSN-style bounded time synchronization, and TDOA-style multilateration with explicit confidence bounds embedded here.The architecture here is hierarchical,so using TPSN time sync that gives bounded timing error to do top-down tracking.And we use TDOA-based algorithm (Huber) to localize nodes and it is better than RSSI which is not for precise location,and in urban environment,sensor net tends to be densitive. A Too rough position is not acceptable.And in the city environment,NLOS(none line of sight)appears a lot.Instead of using RANSAC,using Huber can save energy in such constraint environment,and it provides higher accurancy than LS(least square).
The localization and time synchronization is not auxiliary data,but prerequisiteds for a accurate fusion. We track those data to prevent clock-related error that leading to wrong event order or false causality,and localization-related error that causing incorrect spatial infos. And make sure the visualization layer can rely on those datas.
Failure:Clock error and location error are bounded.That is , a biased sensor with overconfidence can still mislead later fusion if uncertainty is not reported.

Layer 2: Neighborhood Fusion and Edge Summarization

Role:This layer fuse nearby observations,compress data, and provide low-latency local awareness.
Inputs -> outputs: This Layer take 1 tuples, peer messages, trust priors, and neighborhood topology  into fused local estimates, event beliefs, conflict indicators, missing-node masks, compressed summaries, and urgent alerts. 
Techniques:In large city IoT,there will be huge data production. So we need to pre-process it and compress those data into smaller dataset,but still reflex the correct state of the environment.We think Dempster-shafer fusion is a better choice than simple Bayesian fusion model,because it separate 3 different state of data:agreement,conflict and uncertainty. In city IoT,just putting a weight on every data is not efficient enough because it may lead to a Domino effect,which is error from lower layer can be magnified much larger in upper layers. Also we need Q-digest  to do compression of data to reduce traffic loads before it sent to another layer or neighbour nodes.Reports of data should be event-triggered rather than raw upload in a fixed period in purpose of saving energy and compute capacity.
Layer 2 here is edge intelligence layer,it is close to real physical event and uploads worthy infomation.


Assumptions/failure:short-range communication is cheaper than carrier link;Too aggressive local summarization can suppress rare but important events.

Layer 3: Regional Spatio-Temporal State Estimation

Role: Estimate hidden regional state and reconstruct data when node offline.
Inputs -> outputs: Local fused summaries, trust weights, conflict metrics, dropout masks, and regional topology are converted into posterior state vectors, uncertainty maps, reconstructed fields, event trajectories, and rapid-change indicators.
Techniques:Using Kalman filter to track the hidden area in the city,and using switching state model to capture transitions of normal and abnormal state of current city environment.The combination can tell the current state of particular area with confidence value.
GSP,graph signal processing is to fill missing nodes using neighbor consistency. In large city IoT,there will be lots of nodes unavailable temporally or permanally.Gsp can use other neighbour data to rebuild a value,fulfill missing blanket.
Assumptions/failure:Regional fog nodes can buffer incomplete updates; model mismatch can oversmooth plumes or miss corridor effects.

Layer 4: City Analytics and Visualization

Role: Integrate regional-level sensing information and transform it into a city-scale profile for operators to understand and make decisions.
Inputs -> outputs: Take posterior regional maps and uncertainty surfaces from Layer 3, region-level event hypotheses,topic-based telemetry or alert summaries arriving from gateways and cloud ingestion pipelines as input and turn into city-wide environmental maps with uncertainty overlays, anomaly regions and rapid-change alerts, data trend summaries and cross-region consistency checks and suspicious regions’ feedback.
Techniques: This layer is mainly doing cloud computing, because the cloud is the best fit for doing storage, analytics, decision support and visualization APIs, and big data is used to turn regional-level estimates into maps reports, and city-wide insights. Then MQTT is used as the city-facing publish/subscribe dissemination mechanism. Regional outputs such as map updates, anomaly candidates, trend summaries, and alerts are published to semantically structured topics, alert services, and analytics pipelines to subscribe independently. And QoS is selected by message importance: periodic telemetry can use QoS 0, while critical alerts should use QoS 1. About GSP, a low-pass graph filtering can be used to distinguish localized anomalies. 
Assumptions/failure: However, if layer over-smooths regional outputs or relies on stale cloud summaries, it may suppress a localized anomaly and missclassify it as part of the background trend.

Layer 5: Trust, Security, and Communication Control

Role: Cross-cutting supervises and protects system integrity, governs updates and identity, monitors health, and adapts communication/control policy when the network or sensing process becomes unreliable.
Inputs -> outputs: This layer receives authentication and integrity outcomes, node health and battery state, packet loss and latency indicators, conflict statistics from local fusion, and persistent residual mismatches from regional inference, then output trust weights, suspicion alerts, adaptive reporting thresholds, routing and bandwidth priorities, and safe fallback commands.
Techniques: At this layer, the key components are authentication and integrity checks, it authenticates nodes and verifies message integrity, enforces secure boot and signed updates. Because authenticated nodes can still be faulty, biased, or compromised, so sensors’ health is also being monitored through logs/watchdogs/dashboards, assign trust based on behavioral consistency, and adapt reporting/routing policies under energy and bandwidth constraints. In addition, a fallback mechanism is designed, when connectivity, confidence, or device health degrades, the system will switch to a safe reduced mode, such as local control, lower sampling, emergency alert only reporting.
Assumptions/failure: If this layer only relies on authentication, some legit nodes with biased data may remain trusted and continue distorting the system.

## 3. Key Inter-Layer Connections

- **Layer 1 -> Layer 2.** Information passed: calibrated measurements and event evidence with time, location, uncertainty, and provenance. Representation: mean plus covariance for continuous variables; posterior score or belief mass for events. Use: local fusion and outlier suppression. Assumption: uncertainty is roughly calibrated. Failure: underreported variance makes local consensus overconfident.
- **Layer 2 -> Layer 3.** Information passed: local fused estimates, conflict levels, trust-adjusted summaries, and dropout masks. Representation: graph-indexed summaries with means, covariances, belief masses, and availability vectors. Use: regional state estimation and field reconstruction. Assumption: local summaries preserve enough statistics. Failure: excessive compression removes weak but important event evidence.
- **Layer 2 -> Layer 4.** Information passed: urgent event alerts with supporting modalities and conflict markers. Representation: compact event object with type, time window, location, confidence, and disagreement. Use: low-latency operator warning. Assumption: urgent traffic can be prioritized. Failure: correlated local bias can create fast but false alarms.
- **Layer 3 -> Layer 4.** Information passed: posterior field maps, covariance surfaces, event trajectories, and change indicators. Representation: grid- or graph-based regional posterior objects. Use: visualization, anomaly ranking, and cross-region comparison. Assumption: regional models are physically reasonable. Failure: overconfident regional models mislead city analytics.
- **Layers 2-4 -> Layer 5 -> Lower layers.** Information passed upward: residuals, conflict, repeated disagreement, backlog, battery, and authentication outcomes; downward: trust weights, reporting thresholds, routing priorities, and re-sensing requests. Use: fault isolation, bandwidth allocation, and adaptive sensing. Assumption: control updates can be disseminated periodically. Failure: stale control policies during partitions create blind spots or unnecessary load.

## 4. Core Concept Integration

- **Continuous and event-based sensing.** Continuous variables are propagated as uncertain numerical observations, while event detections are propagated as hypothesis evidence and fused in a conflict-aware manner.
- **Uncertainty, conflict, and hidden state.** Bayesian confidence supports continuous-state estimation, Dempster-Shafer fusion preserves conflict and ignorance, and state-space estimation separates noisy observations from hidden physical state.
- **Temporal and spatial structure.** A Kalman filter tracks the smooth latent background, a switching state model or HMM captures abrupt regime changes, and graph signal processing reconstructs fields over non-Euclidean urban structure. In graph-spectral terms, low-frequency content captures smooth regional background variation, whereas high-frequency content captures localized anomalies or sharp gradients.
- **Smooth versus irregular behavior.** Background models explain normal spatio-temporal evolution, whereas anomalies are identified from residuals, change points, and regime switches rather than raw thresholds.
- **Coverage, observability, and missing data.** Detection coverage determines whether sparse events are likely to be seen at all; estimation coverage determines whether continuous fields can be reconstructed with bounded uncertainty; k-coverage improves redundancy against node failures and adversarial behavior. Dropout is explicitly marked, prediction continues through missing periods, and posterior uncertainty widens where sensing support is weak; sparse anchor-grade nodes improve calibration and spatial observability, while graph-based reconstruction helps recover smooth fields under partial loss.
- **Energy and communication constraints.** Event-triggered reporting and hierarchical edge-fog-cloud communication trade bandwidth against latency: local constrained links use CoAP-style exchanges, gateways bridge local domains to infrastructure-assisted services, and MQTT-style publish/subscribe fits summarized uplink, regional dissemination, and operator-facing analytics. Where scalar distribution compression is needed, gateway-side Q-digest-style summarization can further reduce traffic.
- **Security and trust.** Cryptographic integrity protects provenance, but trustworthy inference requires trust scoring, redundancy, and cross-modal consistency validation.

## 5. Physical Correctness vs. System Agreement

Consensus inside the network is not equivalent to correctness about the physical world. A network may agree on the wrong answer because of correlated sensor bias, adversarial collusion, synchronized metadata error, or model mismatch. For example, many similar low-cost pollution sensors can drift together and still produce strong internal agreement; likewise, an isotropic spatial model can be confidently wrong when real transport follows wind channels or road corridors. The architecture narrows this gap by keeping disagreement visible instead of forcing early consensus: posterior covariance, Dempster-Shafer conflict, innovation residuals, trust weights, and anchor-sensor checks remain explicit. When conflict remains high, the correct response is not blind consensus but uncertainty inflation, reweighting of suspicious nodes, and, when possible, additional sensing.

## 6. Conclusion

The design is coherent because each layer performs the form of reasoning that best matches its scope and resources: source-level uncertainty modeling, neighborhood fusion, regional state estimation, city analytics, and supervisory trust and communication control. It therefore supports continuous monitoring, event detection, spatial profiling, rapid-change alerts, and resilience to noise, dropout, adversarial behavior, and partial infrastructure. Most importantly, it seeks not only internal consensus but improved correspondence with the physical world by preserving uncertainty, conflict, and model validation throughout the sensing pipeline.
