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
        B1["Bayesian fusion"]
        B2["Dempster-Shafer fusion"]
        B3["Local summaries + urgent alerts"]
    end
    subgraph L3["Layer 3: Regional State Estimation"]
        C1["Kalman / particle / switching models"]
        C2["GP / graph interpolation"]
        C3["Posterior field + uncertainty"]
    end
    subgraph L4["Layer 4: City Analytics"]
        D1["Cross-region integration"]
        D2["Visualization"]
        D3["Anomaly / rapid-change detection"]
    end
    subgraph L5["Layer 5: Trust, Security, and Control"]
        E1["Trust scoring"]
        E2["Bandwidth / duty-cycle control"]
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

**Role.** Convert raw heterogeneous sensor outputs into uncertainty-aware observations.  
**Inputs.** Temperature, humidity, pollution, gas, smoke, traffic features, timestamps, location estimates, sensor health.  
**Outputs.** Observation tuples containing value or event score, timestamp, location or location confidence region, uncertainty, and provenance.  
**Techniques.** Bayesian observation models, covariance or confidence intervals for continuous variables, lightweight local posterior scores for event detectors, bounded time synchronization, and localization confidence modeling.  
**Why here.** This is the only layer that directly sees calibration state, hardware noise, and metadata quality; uncertainty must therefore be attached at the source rather than inferred later.  
**Assumptions / failure.** Clock and location errors are bounded; a biased but overconfident sensor can still distort later fusion if its uncertainty is misreported.

### Layer 2: Neighborhood Fusion and Edge Summarization

**Role.** Fuse nearby observations, reduce redundancy, and provide fast local awareness under limited backhaul.  
**Inputs.** Layer 1 observation tuples, peer messages, local trust priors, neighborhood topology.  
**Outputs.** Fused local estimates, event beliefs, conflict indicators, missing-node masks, compressed summaries, and urgent alerts.  
**Techniques.** Trust-weighted Bayesian fusion for continuous variables, Dempster-Shafer fusion for heterogeneous event evidence, local consensus or gossip, event-triggered reporting, and adaptive duty cycling.  
**Why here.** Nearby nodes observe related physical processes, so local cooperation can suppress noise, reveal conflict, and save bandwidth before infrastructure is used. Dempster-Shafer is appropriate because event detectors often provide incomplete support and explicit ignorance rather than calibrated probabilities.  
**Assumptions / failure.** Short-range communication is usually cheaper than carrier uplink; overly aggressive local summarization can suppress sparse but real events.

### Layer 3: Regional Spatio-Temporal State Estimation

**Role.** Estimate hidden regional state and reconstruct continuous spatio-temporal city profiles.  
**Inputs.** Local fused summaries, trust weights, conflict metrics, dropout masks, and regional topology.  
**Outputs.** Posterior state vectors, uncertainty maps, reconstructed fields, event trajectories, and rapid-change indicators.  
**Techniques.** State-space models, Kalman filtering for smooth latent fields, particle filtering for nonlinear or abrupt events, switching HMM-style dynamics for regime changes, Gaussian process kriging for interpolation, and graph-based spatial modeling when dependence follows roads or barriers rather than Euclidean distance alone.  
**Why here.** Hidden state estimation requires broader context and stronger compute than local nodes possess. Kalman filtering is efficient for gradual background evolution; particle filtering is needed for multimodal or non-Gaussian events; GP and graph models exploit spatial correlation while quantifying uncertainty at unobserved locations.  
**Assumptions / failure.** Regional fog nodes can buffer incomplete updates; model mismatch can oversmooth plumes or miss corridor effects.

### Layer 4: City Analytics and Visualization

**Role.** Integrate regional posteriors into a city-scale digital profile for operators and planning.  
**Inputs.** Regional posterior maps, event hypotheses, uncertainty surfaces, and historical baselines.  
**Outputs.** City-wide maps with uncertainty overlays, anomaly rankings, regional rapid-change alerts, and sensing-gap diagnostics.  
**Techniques.** Bayesian hierarchical integration, spatio-temporal residual analysis, change-point detection, and middleware-style publish/subscribe dissemination.  
**Why here.** City-level reasoning requires comparison across regions and over longer time horizons. Residual analysis is preferable to thresholding because abnormality should be judged relative to expected location- and time-dependent behavior.  
**Assumptions / failure.** Regional outputs may arrive late or out of order; ignoring posterior uncertainty would cause weakly supported estimates to be treated as hard anomalies.

### Layer 5: Trust, Security, and Communication Control

**Role.** Protect integrity, adapt sensing and routing, and keep the network useful under failures and resource constraints.  
**Inputs.** Conflict statistics, innovation residuals, packet loss, battery state, authentication results, and node behavior history.  
**Outputs.** Trust weights, suspicion flags, duty-cycle updates, reporting thresholds, and bandwidth priorities.  
**Techniques.** Trust scoring, redundancy checks, cross-modal consistency validation, cryptographic integrity and provenance, hierarchical communication control, and bandwidth-aware summarization.  
**Why here.** Authentication can verify sender identity, but not physical truth; trust must therefore be updated from long-term behavior and cross-sensor consistency. Communication policy also belongs here because local autonomy versus infrastructure upload must be adapted to congestion, energy, and urgency.  
**Assumptions / failure.** Control traffic is lighter than data traffic; an authenticated but biased node remains dangerous if identity is mistaken for correctness.

## 3. Key Inter-Layer Connections

- **Layer 1 -> Layer 2.** Information passed: calibrated measurements and event evidence with time, location, uncertainty, and provenance. Representation: mean plus covariance for continuous variables; posterior score or belief mass for events. Use: local fusion and outlier suppression. Assumption: uncertainty is roughly calibrated. Failure: underreported variance makes local consensus overconfident.
- **Layer 2 -> Layer 3.** Information passed: local fused estimates, conflict levels, trust-adjusted summaries, and dropout masks. Representation: graph-indexed summaries with means, covariances, belief masses, and availability vectors. Use: regional state estimation and field reconstruction. Assumption: local summaries preserve enough statistics. Failure: excessive compression removes weak but important event evidence.
- **Layer 2 -> Layer 4.** Information passed: urgent event alerts with supporting modalities and conflict markers. Representation: compact event object with type, time window, location, confidence, and disagreement. Use: low-latency operator warning. Assumption: urgent traffic can be prioritized. Failure: correlated local bias can create fast but false alarms.
- **Layer 3 -> Layer 4.** Information passed: posterior field maps, covariance surfaces, event trajectories, and change indicators. Representation: grid- or graph-based regional posterior objects. Use: visualization, anomaly ranking, and cross-region comparison. Assumption: regional models are physically reasonable. Failure: overconfident regional models mislead city analytics.
- **Layers 2-4 -> Layer 5 -> Lower layers.** Information passed upward: residuals, conflict, repeated disagreement, backlog, battery, and authentication outcomes; downward: trust weights, reporting thresholds, routing priorities, and re-sensing requests. Use: fault isolation, bandwidth allocation, and adaptive sensing. Assumption: control updates can be disseminated periodically. Failure: stale control policies during partitions create blind spots or unnecessary load.

## 4. Core Concept Integration

- **Continuous and event-based information.** Continuous variables are represented as uncertain numerical observations and fused probabilistically; event detections are treated as hypothesis evidence and fused in a conflict-aware manner.
- **Uncertainty and conflict.** The system never treats disagreement as mere noise. Bayesian confidence supports continuous-state estimation, while Dempster-Shafer style fusion preserves conflict and ignorance when detectors disagree.
- **Temporal tracking and hidden state.** Kalman filtering tracks smooth latent fields; particle filtering and switching dynamics capture abrupt, nonlinear, or multimodal events. This is necessary because the city contains both gradual environmental drift and rare sudden incidents.
- **Spatial modeling and dependencies.** Gaussian process kriging reconstructs continuous fields between sensors, while graph-based models encode non-Euclidean urban structure such as roads, corridors, and barriers. This improves interpolation and reveals weakly observed regions through higher posterior uncertainty.
- **Smooth versus irregular behavior.** Background models explain normal spatio-temporal evolution; anomalies are identified from residuals, change points, and regime switches rather than raw thresholds.
- **Missing nodes and incomplete observations.** Missingness is explicitly carried upward. Prediction steps continue through dropout periods, and uncertainty expands automatically where observation support is weak.
- **Node placement, density, and coordination.** Dense low-cost sensors provide granularity, while sparse anchor-grade sensors stabilize calibration and improve physical correctness. Higher density should be allocated to industrial zones, traffic corridors, and historically volatile regions.
- **Energy, bandwidth, and infrastructure constraints.** Event-triggered reporting, duty cycling, and hierarchical edge-fog-cloud communication reduce cost. Local mesh exchange supports low-latency cooperation; shared carrier infrastructure is reserved for summaries and urgent events.
- **Security and trust.** Cryptography protects integrity and provenance, but truthfulness is improved only when combined with trust scoring, redundancy, and cross-modal consistency checks.

## 5. Physical Correctness vs. System Agreement

Consensus inside the network is not equivalent to correctness about the physical world. A network may agree on the wrong answer because of correlated sensor bias, adversarial collusion, synchronized metadata error, or model mismatch. For example, many similar low-cost pollution sensors can drift together and still produce strong internal agreement; likewise, an isotropic spatial model can be confidently wrong when real transport follows wind channels or road corridors. The architecture narrows this gap by keeping disagreement visible instead of forcing early consensus: posterior covariance, Dempster-Shafer conflict, innovation residuals, trust weights, and anchor-sensor checks remain explicit. When conflict remains high, the correct response is not blind consensus but uncertainty inflation, reweighting of suspicious nodes, and, when possible, additional sensing.

```mermaid
flowchart TD
    A["Strong network agreement"] --> B{"Independent sources and calibrated?"}
    B -- "No" --> C["Consensus may be physically wrong"]
    B -- "Yes" --> D{"Model matches current dynamics?"}
    D -- "No" --> C
    D -- "Yes" --> E{"Cross-modal / anchor validation passes?"}
    E -- "No" --> C
    E -- "Yes" --> F["Higher confidence in physical correctness"]
    C --> G["Increase uncertainty"]
    C --> H["Request more sensing"]
    C --> I["Lower trust / reweight"]
```

## 6. Conclusion

The proposed design is coherent because each layer performs the form of reasoning that best matches its scope and resources: local nodes generate uncertainty-aware observations, neighborhoods fuse nearby evidence under conflict, regional fog nodes estimate hidden spatio-temporal state, city services support anomaly reasoning and visualization, and a supervisory layer manages trust, security, and communication. The architecture therefore supports continuous monitoring, event detection, spatial profiling, rapid-change alerts, and resilience to noise, dropout, adversarial behavior, and partial infrastructure. Most importantly, it is designed not merely to agree internally, but to improve correspondence with the physical world by preserving uncertainty, conflict, and model validation throughout the sensing pipeline.
