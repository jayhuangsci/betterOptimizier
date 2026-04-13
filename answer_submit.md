# ECE 659 Take-Home Final Exam

## Coherent Smart-City IoT Sensor Network for Environmental Monitoring and Event Awareness

## 1. Overall Design Strategy

The proposed system treats the smart city as a **partially observed dynamic system** rather than a collection of isolated sensors. Its goal is to maintain a city-scale, continuously updated estimate of hidden environmental state while simultaneously detecting sparse events such as smoke and traffic anomalies. The design principle is to **preserve uncertainty, conflict, and provenance as information moves upward**, because noisy sensing, hidden states, unreliable nodes, and partial infrastructure make early hard decisions unsafe. The architecture therefore combines local probabilistic sensing, neighborhood conflict-aware fusion, regional spatio-temporal state estimation, city-level analytics, and a cross-cutting control layer for trust, security, and communication adaptation.

## 2. Architecture

```mermaid
flowchart TB
    P["Physical city processes"] --> L1
    subgraph L1["Layer 1: Local Observation Modeling"]
        A1["Calibrated continuous readings"]
        A2["Event evidence"]
        A3["Time / location confidence"]
    end
    subgraph L2["Layer 2: Neighborhood Fusion"]
        B1["Bayesian + D-S fusion"]
        B2["Local summaries + urgent alerts"]
    end
    subgraph L3["Layer 3: Regional State Estimation"]
        C1["Kalman + switching state model"]
        C2["GSP field reconstruction"]
        C3["Posterior field + uncertainty"]
    end
    subgraph L4["Layer 4: City Analytics"]
        D1["Cross-region integration"]
        D2["Visualization"]
        D3["Anomaly / rapid-change detection"]
    end
    subgraph L5["Layer 5: Trust, Security, and Control"]
        E1["Trust scoring"]
        E2["CoAP / MQTT gateway control"]
        E3["Integrity / provenance checks"]
    end

    L1 -->|"uncertainty-aware observations"| L2
    L2 -->|"fused beliefs, conflict, missingness"| L3
    L3 -->|"regional posterior maps"| L4
    L2 -.->|"urgent event path"| L4
    L2 --> L5
    L3 --> L5
    L4 --> L5
    L5 -->|"trust weights, reporting policy"| L1
    L5 -->|"routing / aggregation policy"| L2
    L5 -->|"re-sensing priorities"| L3
```

### Layer 1: Local Observation Modeling

**Role.** Convert raw heterogeneous outputs into uncertainty-aware observations.
**Inputs -> outputs.** Temperature, humidity, gas, pollution, smoke, traffic features, timestamps, location estimates, and health metadata are converted into tuples containing value or event score, timestamp, location or location confidence region, uncertainty, and provenance.  
**Techniques and rationale.** Bayesian observation models, TPSN-style bounded time synchronization, and anchor-assisted TDOA-style multilateration with explicit confidence bounds are the best fit here. Bayesian observation modeling is needed because this layer alone sees calibration state and sensor noise; TPSN matches the hierarchical network structure and gives bounded timing error for downstream tracking; TDOA-style multilateration is a stronger primary choice than RSSI for urban sensing because it is less vulnerable to coarse path-loss distortion and therefore better suited to spatial mapping. For fixed nodes, surveyed installation coordinates or anchor coordinates should be used whenever available, while RSSI is better treated only as coarse initialization or fallback. In course terms, time synchronization and localization are not auxiliary metadata: they are prerequisites for valid fusion, because clock error can create false causality or wrong event ordering, while localization error maps evidence to the wrong spatial cell, graph node, or region.  
**Assumptions / failure.** Clock and location errors are bounded; a biased but overconfident sensor can still distort later fusion if uncertainty is misreported.

### Layer 2: Neighborhood Fusion and Edge Summarization

**Role.** Fuse nearby observations, reduce redundancy, and provide low-latency local awareness.  
**Inputs -> outputs.** Layer 1 tuples, peer messages, trust priors, and neighborhood topology are turned into fused local estimates, event beliefs, conflict indicators, missing-node masks, compressed summaries, and urgent alerts.  
**Techniques and rationale.** Trust-weighted Bayesian fusion is used for continuous environmental variables, and Dempster-Shafer fusion is used for heterogeneous event evidence. These are the core methods here because continuous signals benefit from probabilistic weighting, whereas event detectors often disagree under ignorance rather than calibrated probability. Bandwidth-aware neighborhood reporting can then be layered on top through compact in-network summaries, including Q-digest-style summaries when scalar distribution compression is useful at gateways.  
**Assumptions / failure.** Short-range communication is usually cheaper than carrier uplink; overly aggressive local summarization can suppress sparse but real events.

### Layer 3: Regional Spatio-Temporal State Estimation

**Role.** Estimate hidden regional state and reconstruct continuous spatio-temporal fields.  
**Inputs -> outputs.** Local fused summaries, trust weights, conflict metrics, dropout masks, and regional topology are converted into posterior state vectors, uncertainty maps, reconstructed fields, event trajectories, and rapid-change indicators.  
**Techniques and rationale.** A Kalman filter tracks the smooth hidden environmental background, a switching state model or HMM captures transitions between normal and event regimes, and graph signal processing with graph Laplacian regularization reconstructs the spatial field over the sensor or road network. This combination is preferable to a longer algorithm list because it matches the problem structure directly: the city contains a slowly varying latent field, intermittent regime changes, and strong spatial dependence. In graph-spectral terms, low-frequency components encode smooth city-scale trends, whereas high-frequency components capture localized discontinuities and anomalies.  
**Assumptions / failure.** Regional fog nodes can buffer incomplete updates; model mismatch can oversmooth plumes or miss corridor effects.

### Layer 4: City Analytics and Visualization

**Role.** Integrate regional posteriors into a city-scale digital profile for operators and planning.  
**Inputs -> outputs.** Regional posterior maps, event hypotheses, uncertainty surfaces, and historical baselines are turned into city-wide maps with uncertainty overlays, anomaly rankings, regional rapid-change alerts, and sensing-gap diagnostics.  
**Techniques and rationale.** Bayesian hierarchical integration enables cross-region comparison without discarding uncertainty; residual analysis and change-point detection are preferred to thresholding because abnormality must be defined relative to expected location- and time-dependent behavior.  
**Assumptions / failure.** Regional outputs may arrive late or out of order; ignoring posterior uncertainty would cause weakly supported estimates to be treated as hard anomalies.

### Layer 5: Trust, Security, and Communication Control

**Role.** Protect integrity, adapt sensing and routing, and keep the network useful under failures and resource constraints.  
**Inputs -> outputs.** Conflict statistics, innovation residuals, packet loss, battery state, authentication results, and node behavior history produce trust weights, suspicion flags, duty-cycle updates, reporting thresholds, and bandwidth priorities.  
**Techniques and rationale.** Trust scoring, cryptographic provenance, CoAP on constrained local links, MQTT between gateways and fog or cloud services, and gateway bridging are the core choices here. This is the right subset because authentication proves origin but not physical truth, while communication must map cleanly onto a heterogeneous network: constrained nodes need lightweight exchanges, gateways aggregate and translate, and MQTT-style publish/subscribe fits summarized regional dissemination better than raw end-node traffic.  
**Assumptions / failure.** Control traffic is lighter than data traffic; an authenticated but biased node remains dangerous if identity is mistaken for correctness.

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
