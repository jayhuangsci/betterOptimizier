# ECE 659 Take-Home Final Exam
## Coherent Smart City IoT Sensor Network for Environmental Monitoring and Event Awareness

## 1. Design Thesis

The proposed system is a hierarchical probabilistic sensing architecture for city-scale environmental monitoring and event awareness. Its objective is not merely to gather measurements from heterogeneous sensors, but to maintain a continuously updated and uncertainty-aware estimate of the hidden physical state of the city while also detecting sparse or abrupt events such as smoke, pollution spikes, and traffic anomalies. The central design principle is to delay irreversible decisions: instead of collapsing all observations into a single hard answer at the edge, the system preserves uncertainty, conflict, missingness, and provenance as information flows upward from local sensing to regional state estimation and city-level analytics. This is essential because the sensing environment contains noisy measurements, hidden states, conflicting evidence, faulty or adversarial nodes, intermittent communication, and resource-constrained devices.

Three architectural ideas organize the design:

1. Separate raw measurement from physical truth.
2. Fuse locally, infer regionally, decide globally.
3. Treat uncertainty, conflict, and trust as first-class signals rather than secondary annotations.

## 2. System-Wide Design Principles

The system must support four functions simultaneously: continuous environmental sensing, event-based sensing, continuous spatio-temporal profiling, and decision support for anomaly detection and visualization. A flat architecture would be inconsistent with the problem constraints. End devices are too energy-limited to perform city-scale inference, while a cloud-only design would be too bandwidth-intensive and too dependent on infrastructure that is shared, limited, and not fully controllable. A layered architecture is therefore appropriate because it aligns algorithmic complexity, communication cost, and decision scope: sensor-facing nodes model noise and calibration, local neighborhoods exploit redundancy, regional fog nodes estimate hidden state over space and time, city services compare regions and present decisions, and a supervisory layer adapts trust and communication policy.

## 3. Overall Architecture

```mermaid
flowchart TB
    W["Physical City Processes<br/>temperature, pollution, gas dispersion,<br/>smoke, traffic dynamics"] --> L1

    subgraph L1["Layer 1: Local Sensing and Observation Modeling"]
        S1["Continuous sensors"]
        S2["Event detectors/classifiers"]
        S3["Time/location alignment"]
        S4["Uncertainty-tagged observation tuples"]
    end

    subgraph L2["Layer 2: Neighborhood Fusion and Edge Summarization"]
        E1["Local Bayesian fusion"]
        E2["Dempster-Shafer event fusion"]
        E3["Local consensus / gossip"]
        E4["Event-triggered summaries"]
    end

    subgraph L3["Layer 3: Regional Spatio-Temporal State Estimation"]
        R1["State-space tracking"]
        R2["Kalman / particle / switching models"]
        R3["Gaussian process / graph interpolation"]
        R4["Regional posterior maps + uncertainty"]
    end

    subgraph L4["Layer 4: City Knowledge, Visualization, Analytics"]
        C1["Cross-region integration"]
        C2["Anomaly and change detection"]
        C3["Visualization and decision support"]
        C4["Historical model validation"]
    end

    subgraph L5["Layer 5: Trust, Security, and Communication Control"]
        T1["Trust scoring"]
        T2["Integrity / provenance checks"]
        T3["Energy-aware scheduling"]
        T4["Bandwidth-aware routing/reporting"]
    end

    L1 -->|"uncertainty-aware observations"| L2
    L2 -->|"local fused beliefs + conflict + missingness"| L3
    L3 -->|"regional posterior fields + event trajectories"| L4
    L2 -.->|"urgent local event path"| L4
    L2 -->|"residuals, conflict, node behavior"| L5
    L3 -->|"innovation, mismatch, dropout"| L5
    L4 -->|"cross-region validation feedback"| L5
    L5 -->|"trust weights, reporting policy, duty cycle"| L1
    L5 -->|"routing and aggregation policy"| L2
    L5 -->|"re-sensing and model requests"| L3
```

The architecture is intentionally not purely feed-forward. Upward flows carry information about the environment; downward flows carry trust adjustments, reporting priorities, and adaptive sensing policies. This feedback loop is necessary because the best sensing and communication policy depends on uncertainty, battery state, network congestion, and assessed node reliability.

## 4. Layered Architecture in Depth

### 4.1 Layer 1: Local Sensing, Alignment, and Observation Modeling

**Main role.**  
Layer 1 converts raw heterogeneous sensor outputs into observation tuples that later layers can safely fuse and interpret.

**Inputs.**

- raw scalar measurements: temperature, humidity, gas concentration, pollutant level
- raw event-related features: smoke signatures, simple traffic anomaly features
- local timestamp and synchronization metadata
- node location or localization estimate
- local diagnostics such as battery state and sensor health

**Outputs.**

- timestamp
- location or location confidence region
- sensor modality
- observed value or local event score
- uncertainty representation
- local health indicator
- provenance and node identifier

**Named techniques.**

- Bayesian observation models
- confidence intervals or covariance matrices
- lightweight posterior scoring for event detectors
- bounded time synchronization
- localization confidence modeling

**Why these techniques fit this layer.**

This layer is where sensor-specific uncertainty is visible. A gas sensor reading is not the gas field itself; it is a noisy observation influenced by calibration state, hardware noise, and environmental interference. A Bayesian observation model is therefore appropriate because it explicitly distinguishes hidden physical quantity from observed measurement. Continuous values should carry covariance or confidence intervals because later Bayesian fusion and Kalman-style estimators need a representation of reliability, not just a number. Event detectors are different: they often produce partial evidence rather than a calibrated physical value, so the right output is a local posterior score or belief-like support measure instead of a forced scalar quantity. Time and location uncertainty also belong here because later spatial and temporal reasoning becomes invalid if sensor alignment is silently assumed to be exact.

**Resource and communication assumptions.**

- end devices are energy-constrained
- raw high-rate streaming is infeasible as a default mode
- clocks and positions are only approximately known
- preprocessing at this layer must remain lightweight

**One representative failure mode.**  
An overconfident but biased sensor may report a small variance together with a wrong value. If this layer fails to encode calibration uncertainty properly, downstream fusion will overweight that node.

### 4.2 Layer 2: Neighborhood Cooperative Fusion and Edge Summarization

**Main role.**  
Layer 2 performs short-range cooperative inference among nearby sensors, cluster heads, or roadside units. Its goals are to exploit local redundancy, reduce communication cost, and provide low-latency event awareness without requiring immediate cloud support.

**Inputs.**

- Layer 1 observation tuples
- neighborhood topology or cluster membership
- local trust priors and node health
- short-range peer communication

**Outputs.**

- locally fused continuous estimates
- locally fused event beliefs
- conflict indicators and disagreement measures
- missing-node masks
- compressed summaries for regional fog nodes
- urgent local event alerts when needed

**Named techniques.**

- trust-weighted Bayesian fusion
- Dempster-Shafer evidence fusion
- local consensus or gossip
- event-triggered reporting
- adaptive duty cycling

**Why these techniques fit this layer.**

For continuous environmental variables, nearby sensors frequently observe the same underlying process. Trust-weighted Bayesian fusion is therefore appropriate because it reduces noise through redundancy while still allowing unreliable nodes to be downweighted. Dempster-Shafer fusion is better suited to event evidence because smoke detectors, traffic anomaly classifiers, and heterogeneous sensing modalities often provide incomplete and conflicting support rather than clean, comparable probabilities. The value of Dempster-Shafer here is that it preserves ignorance and conflict instead of averaging them away. Local consensus or gossip belongs at this layer because short-range communication is often cheaper and more resilient than infrastructure uplink, making it the right place for cooperative aggregation under intermittent wide-area connectivity. Event-triggered reporting and adaptive duty cycling also fit naturally here because the neighborhood layer is the first place where the system can decide whether current behavior is routine, uncertain, or urgent.

**Resource and communication assumptions.**

- local peer communication is cheaper than backhaul communication
- cluster heads or roadside units have modestly greater compute budget
- infrastructure access may be intermittent or congested

**One representative failure mode.**  
If summarization is too aggressive, a sparse but real event may be suppressed as local noise, especially when only a minority of nodes observe it.

### 4.3 Layer 3: Regional Spatio-Temporal State Estimation and Field Reconstruction

**Main role.**  
Layer 3 is the main inference layer. It transforms local fused evidence into a regional estimate of hidden environmental state over time and space.

**Inputs.**

- local fused summaries from Layer 2
- trust-adjusted weights and conflict signals
- sensor dropout masks
- regional topology, map structure, and historical priors

**Outputs.**

- regional posterior state vectors
- spatio-temporal field estimates
- uncertainty maps and confidence surfaces
- event trajectories or region-level event hypotheses
- rapid-change indicators and innovation residuals

**Named techniques.**

- state-space models
- Kalman filter
- particle filter
- switching HMM or mode-switching dynamics
- Gaussian process regression or kriging
- graph-based spatial regularization or graph signal processing

**Why these techniques fit this layer.**

The problem explicitly contains hidden physical states, so the architecture needs more than local aggregation: it needs a formal estimator of latent dynamics. State-space models are therefore the right abstraction because they separate state evolution from the observation process. Kalman filtering is appropriate for slowly varying background fields such as temperature drift or gradual pollution change because it provides efficient prediction-correction updates and propagates uncertainty naturally. Particle filtering is needed for nonlinear, non-Gaussian, or multimodal event processes such as smoke plumes or abrupt traffic incidents, where Gaussian approximations may fail. A switching HMM or mode-switching dynamics model is important because the city does not remain in one regime; normal background behavior and event behavior have different dynamics, and the estimator must be able to switch between them. Gaussian process regression or kriging is selected to reconstruct continuous fields from discrete sensors while retaining explicit uncertainty at unobserved locations. Graph-based spatial modeling complements kriging because urban dependencies often follow road connectivity, corridors, or barriers rather than pure Euclidean distance.

**Resource and communication assumptions.**

- regional fog nodes have more compute than edge devices
- summaries may arrive asynchronously or incompletely
- inference must continue even when some observations are missing

**One representative failure mode.**  
If the assumed spatial model is physically mismatched, the system may interpolate badly, for example by smearing pollution across barriers or missing directional transport effects.

### 4.4 Layer 4: City-Level Knowledge Integration, Analytics, and Visualization

**Main role.**  
Layer 4 integrates regional outputs into a city-wide digital representation that supports operators, planners, and anomaly analysis.

**Inputs.**

- posterior regional maps from Layer 3
- event hypotheses and uncertainty estimates
- historical archives and baseline patterns
- inter-region communication summaries

**Outputs.**

- city-wide environmental maps with uncertainty overlays
- ranked anomalies and regional rapid-change alerts
- trend summaries and operator-facing dashboards
- sensing-gap identification and model validation feedback

**Named techniques.**

- Bayesian hierarchical integration
- spatio-temporal residual analysis
- change-point detection
- visualization with uncertainty overlays
- middleware-style publish/subscribe dissemination

**Why these techniques fit this layer.**

This layer sees multiple regions simultaneously and therefore has a broader decision horizon than regional fog nodes. Bayesian hierarchical integration is appropriate because it combines region-level posteriors without discarding their uncertainty and allows the city layer to distinguish local outliers from city-scale trends. Spatio-temporal residual analysis is preferred over simple thresholding because an anomaly is meaningful only relative to a baseline model: a high pollutant value may be expected near one corridor at rush hour but abnormal elsewhere. Change-point detection fits this layer because rapid-change detection requires comparison against temporal baselines, not only against current absolute magnitude. Visualization with explicit uncertainty overlays is essential because operators should see where a map is strongly observed versus weakly inferred. A middleware-style publish/subscribe pattern belongs here because city analytics, dashboards, archival systems, and alerting services need decoupled communication under shared infrastructure constraints.

**Resource and communication assumptions.**

- city services have greater storage and compute budget
- updates from regions may be delayed, missing, or out of order
- operators need concise state products, not raw sensor streams

**One representative failure mode.**  
If regional uncertainty is ignored, the city layer may overreact to dramatic but weakly supported estimates and mistake model artifacts for meaningful anomalies.

### 4.5 Layer 5: Trust, Security, and Communication Orchestration

**Main role.**  
Layer 5 is a cross-cutting supervisory layer that maintains system integrity, adapts communication policy, and controls sensing effort.

**Inputs.**

- authentication and provenance data
- node behavior statistics
- innovation residuals from Layer 3
- conflict measures from Layer 2
- packet loss, latency, queue state, and battery levels

**Outputs.**

- trust weights
- quarantine or suspicion flags
- adaptive reporting thresholds
- routing and bandwidth priorities
- updated duty-cycle and sampling policies

**Named techniques.**

- trust scoring
- redundancy checks
- cross-modal consistency validation
- cryptographic integrity and provenance
- hierarchical communication control
- bandwidth-aware summarization

**Why these techniques fit this layer.**

The problem includes faulty and adversarial nodes, which means correctness cannot depend on raw identity alone. Trust scoring belongs here because node reliability must be inferred over time from behavior, not assumed from a single reading. Redundancy checks and cross-modal consistency validation are important because many failures are visible only when a reading is compared with neighbors or complementary modalities. Cryptographic integrity and provenance are necessary to protect origin and message integrity, but they are insufficient by themselves: an authenticated node can still be biased, damaged, or compromised. Hierarchical communication control belongs here because the architecture must decide dynamically what remains local, what is summarized, and what is immediately escalated over a constrained infrastructure. Bandwidth-aware summarization is not just a compression convenience; it is part of maintaining end-to-end system viability under shared carrier resources.

**Resource and communication assumptions.**

- control messages are much smaller than data streams
- trust updates can be distributed periodically
- backhaul links are limited and sometimes congested

**One representative failure mode.**  
If supervision relies only on authentication, an authentic but systematically biased sensor can continue to distort system estimates for a long time.

## 5. Key Inter-Layer Connections

The architecture is coherent only if the interfaces between layers are clear. The following connections are the most important.

### 5.1 Layer 1 -> Layer 2

**Information passed.**

- calibrated continuous measurements
- event evidence
- timestamp
- location estimate
- uncertainty
- node health and provenance

**Representation format.**

- continuous values as mean plus covariance, or estimate plus confidence interval
- event outputs as posterior score or belief masses
- metadata fields for time, location uncertainty, and health

**Downstream use.**  
Layer 2 uses these objects for local fusion, outlier suppression, and short-latency alert formation.

**Assumptions.**

- sensor-provided uncertainty is approximately calibrated
- clock and location error are bounded

**Failure mode or mismatch.**  
If a sensor underreports uncertainty, local fusion may become overconfident around a wrong reading.

### 5.2 Layer 2 -> Layer 3

**Information passed.**

- fused local estimates
- event beliefs
- trust-weighted summaries
- conflict indicators
- dropout and missing-node masks

**Representation format.**

- graph-indexed neighborhood summaries
- fused means and covariances for continuous variables
- belief masses for event hypotheses
- residual and conflict statistics

**Downstream use.**  
Layer 3 uses these summaries to update regional state-space models and reconstruct spatio-temporal fields.

**Assumptions.**

- local summarization preserves sufficient statistics
- disagreement is preserved instead of silently erased

**Failure mode or mismatch.**  
Excessive compression can remove the information needed to distinguish a rare event from random noise.

### 5.3 Layer 2 -> Layer 4 via urgent path

**Information passed.**

- urgent local event alerts
- supporting evidence snapshot
- trust and conflict markers

**Representation format.**

- event hypothesis object containing type, location, time window, confidence, conflict level, and supporting modalities

**Downstream use.**  
This path supports fast operator notification before full regional smoothing completes.

**Assumptions.**

- urgent alerts are rare enough to fit constrained backhaul
- the system can prioritize urgent traffic

**Failure mode or mismatch.**  
Correlated local bias can create fast but false alarms if multiple nodes share the same failure mode.

### 5.4 Layer 3 -> Layer 4

**Information passed.**

- posterior field maps
- covariance surfaces
- event trajectories
- regional anomaly candidates

**Representation format.**

- raster or graph-indexed regional maps with posterior mean, uncertainty, and change indicators

**Downstream use.**  
Layer 4 uses these for visualization, cross-region comparison, long-horizon trend analysis, and city-wide anomaly ranking.

**Assumptions.**

- regional models are physically reasonable approximations
- uncertainty is propagated honestly

**Failure mode or mismatch.**  
If a regional model is overconfident, city-level analytics may mistake model error for certainty.

### 5.5 Layers 2, 3, and 4 -> Layer 5

**Information passed.**

- residuals
- conflict statistics
- repeated node disagreement
- packet loss and latency
- energy state
- authentication outcomes

**Representation format.**

- node-level and region-level trust feature vectors

**Downstream use.**  
Layer 5 updates trust, throttles low-value reporting, prioritizes urgent communication, and may quarantine suspicious nodes.

**Assumptions.**

- abnormal residual patterns carry information about faults or attacks
- trust should be inferred over time, not from one message

**Failure mode or mismatch.**  
A genuinely novel environmental event can resemble a sensor fault unless physical context and cross-modal evidence are considered.

### 5.6 Layer 5 -> Lower layers

**Information passed.**

- trust weights
- reporting thresholds
- duty-cycle commands
- routing priorities
- requests for additional sensing

**Representation format.**

- compact control policy messages

**Downstream use.**  
These messages adapt sensing and communication behavior to current uncertainty, congestion, battery state, and threat level.

**Assumptions.**

- nodes receive supervisory updates periodically
- control traffic is more feasible than raw data traffic

**Failure mode or mismatch.**  
If control policies become stale during a partition, nodes may continue using an inappropriate sensing and reporting strategy.

## 6. Why These Algorithms Fit the Problem Better Than Simpler Alternatives

This section matters because a strong exam answer should justify why the selected techniques match the structure of the problem.

### 6.1 Why not simply average nearby sensors?

Simple averaging ignores heterogeneous sensor quality, uncertainty calibration, adversarial behavior, and event-specific conflict. In this problem, disagreement itself is often informative. Trust-weighted Bayesian fusion is therefore preferable for continuous variables because it exploits redundancy while accounting for reliability. For event evidence, Dempster-Shafer fusion is superior to naive averaging because it can preserve support, opposition, and ignorance separately.

### 6.2 Why not use one universal dynamic model?

The city contains both smooth processes and abrupt processes. Temperature drift or background pollution may evolve gradually, while smoke, leaks, or incidents may be sparse and nonlinear. A single model class would either oversmooth abrupt events or overcomplicate normal tracking. This is why the architecture combines Kalman-style filtering for smooth latent fields with particle filtering or switching dynamics for irregular regimes.

### 6.3 Why not rely on cloud infrastructure alone?

The problem explicitly states that carrier infrastructure is partial, shared, and not fully controllable. A cloud-only system would waste bandwidth, increase latency, and degrade badly under backhaul disruption. Hierarchical edge-fog-cloud organization is therefore not an implementation preference but a direct architectural response to the communication constraints.

### 6.4 Why not rely only on cryptographic security?

Cryptography can verify identity and message integrity, but it cannot verify physical correctness. An authenticated sensor can still be faulty, biased, or compromised. Trust scoring, redundancy checks, cross-modal validation, and residual monitoring are therefore necessary complements to cryptographic protection.

### 6.5 Why use Gaussian process or graph-based interpolation?

The task is to construct continuous city profiles, not only to monitor sensor positions. Gaussian process regression or kriging provides principled interpolation and uncertainty estimation at unobserved locations. Graph-based methods are added because many urban dependencies follow road connectivity, corridors, and barriers rather than simple Euclidean distance alone.

## 7. Integration of Core Course Concepts into One Coherent Logic

### 7.1 Uncertainty representation

Uncertainty is represented at every level rather than attached at the end. Layer 1 attaches uncertainty to observations, Layer 2 preserves conflict and ignorance during local fusion, Layer 3 propagates posterior covariance through time and space, Layer 4 visualizes confidence together with estimated state, and Layer 5 interprets persistent mismatch as a trust or model issue. This is important because downstream decisions must know not only what the current estimate is, but how strongly it is supported.

### 7.2 Evidence fusion under conflict

The architecture uses different fusion strategies for different signal types. Bayesian fusion is appropriate for continuous measurements when uncertainty can be modeled probabilistically. Dempster-Shafer fusion is appropriate for heterogeneous event evidence because detectors often provide incomplete support and explicit ignorance rather than well-calibrated probabilities. This mixed strategy is coherent because it matches representation to sensing semantics instead of forcing all modalities into a single unsuitable form.

### 7.3 Temporal modeling and state estimation

Temporal reasoning is centered at Layer 3 because that is where prediction under dropout and hidden-state estimation become unavoidable. Kalman filtering supports smooth background evolution, while particle filtering or switching dynamics capture nonlinear or abrupt processes. The system therefore tracks both what the city probably looks like now and how that belief should evolve when some sensors disappear temporarily.

### 7.4 Spatial correlation and observability

Spatial dependence is exploited through Gaussian process or graph-based models. This matters not only for interpolation, but also for observability: regions with sparse sensing, persistent dropout, or weak structural anchors should appear as areas of broader posterior uncertainty. In other words, the system should reveal where the city is poorly observed, not hide that weakness behind a smooth map.

### 7.5 Smooth versus irregular behavior

Smooth field reconstruction and anomaly reasoning are treated as related but distinct tasks. Smooth models capture background environmental evolution, while anomalies are detected through innovation residuals, change-point detection, switching regimes, and persistent local conflict. This is stronger than threshold-based anomaly detection because abnormality is defined relative to expected spatio-temporal behavior.

### 7.6 Node placement, density, and coordination

A coherent architecture implies a coherent sensing strategy. Dense low-cost nodes provide local granularity, while sparse higher-quality anchors support calibration and validation. Higher density should be allocated to traffic corridors, industrial zones, dense urban canyons, and historically volatile regions. Coordination then ensures that nearby nodes do not all sample at peak rate unless uncertainty or event likelihood justifies the energy cost.

### 7.7 Missing data and node dropout

Missing data is treated structurally, not as an edge case. Local layers explicitly mark node absence, regional estimators continue through prediction steps when observations are missing, and posterior uncertainty widens when coverage degrades. This design choice directly addresses the problem requirement of random node dropout and incomplete observations.

### 7.8 Energy-aware operation

Energy awareness is embedded in the sensing and communication policy: edge preprocessing reduces uplink load, event-triggered reporting reserves transmission for informative periods, adaptive duty cycling saves battery during stable conditions, and sensing can be intensified only when uncertainty or event evidence rises. This is important because energy is not merely a hardware concern; it determines long-term network lifetime and therefore long-term observability.

### 7.9 Security, trust, and data integrity

Security is integrated with inference quality. Authentication prevents easy spoofing, but trust evolution and cross-modal consistency checks prevent the system from overbelieving authenticated yet unreliable nodes. This is particularly important in city-scale deployments where public access and environmental wear can produce both malicious and accidental faults.

### 7.10 Communication hierarchy and infrastructure constraints

The communication hierarchy directly matches the stated constraints. Local communication supports rapid cooperative sensing, regional fog nodes buffer and infer under partial connectivity, and infrastructure-assisted links are used selectively for summaries and urgent alerts. The resulting system balances low latency against low bandwidth, and local autonomy against global visibility.

## 8. Physical Correctness vs. System Agreement

One of the most important conceptual points is that agreement inside the network does not imply correctness about the physical world.

### 8.1 Why internal consensus can still be wrong

The network can converge to a wrong belief for several reasons:

1. correlated sensor bias, where many similar low-cost sensors drift in the same direction;
2. adversarial collusion, where multiple malicious nodes produce mutually consistent false evidence;
3. model mismatch, where the estimator assumes smooth or isotropic structure that the actual phenomenon does not follow;
4. common metadata error, where time synchronization or localization errors systematically distort many measurements together.

### 8.2 Why this matters architecturally

If the design only optimizes consensus, it can become confidently wrong. A strong architecture therefore tracks confidence, conflict, novelty, model residual, and source trust, so that the network distinguishes “many nodes agree” from “the physical world is likely to be this way.”

### 8.3 Mechanisms that improve physical correctness

The proposed system narrows the gap between agreement and truth using:

- reference-grade anchor sensors for calibration
- cross-modal validation so no single modality dominates uncontested
- residual-based model checking
- trust adaptation for suspicious nodes
- uncertainty-aware abstention when evidence remains weak or conflicting
- active sensing escalation when ambiguity remains high

The design principle is that the network must be able to say “current evidence is insufficient or internally inconsistent” instead of always forcing a single deterministic answer.

```mermaid
flowchart TD
    A["Sensors agree strongly"] --> B{"Are sources independent<br/>and well-calibrated?"}
    B -- "No" --> C["Consensus may still be wrong"]
    B -- "Yes" --> D{"Does the state model fit<br/>current physical dynamics?"}
    D -- "No" --> C
    D -- "Yes" --> E{"Do cross-modal and anchor checks support it?"}
    E -- "No" --> C
    E -- "Yes" --> F["Higher confidence in physical correctness"]
    C --> G["Increase uncertainty"]
    C --> H["Request more sensing"]
    C --> I["Lower trust / reweight nodes"]
    C --> J["Escalate for operator review"]
```

## 9. Communication, Latency, and Bandwidth Trade-Offs

### 9.1 Local versus infrastructure-assisted communication

Local communication is preferred for neighborhood fusion, redundancy suppression, and rapid event confirmation. Infrastructure-assisted communication is reserved for regional summaries, city-level products, urgent alerts, and archival functions. This split is justified because the infrastructure is explicitly partial and shared, so the architecture must remain useful even when wide-area bandwidth is limited.

### 9.2 Bandwidth versus latency trade-off

The system uses different reporting modes depending on operating conditions:

- stable background conditions lead to sparse summaries and low duty cycle;
- moderate uncertainty leads to more frequent local exchange but still summarized uplink;
- suspected urgent events trigger prioritized alert paths and temporarily increased sensing rate;
- severe backhaul degradation leads to greater local autonomy and deferred upload.

This adaptive behavior is preferable to any fixed reporting policy because the value of data depends on whether the city is stable or rapidly changing.

## 10. Final Exam Style Polished Outline

### 10.1 Suggested section order for a six-page answer

1. problem framing and design objective;
2. overall layered architecture and main data flow;
3. detailed layer-by-layer design with role, inputs, outputs, techniques, and rationale;
4. key inter-layer connections and information representation;
5. integrated discussion of uncertainty, fusion, temporal tracking, spatial modeling, dropout, energy, trust, and communication constraints;
6. physical correctness versus system agreement;
7. conclusion.

### 10.2 Compact thesis sentence

The proposed architecture treats the smart city as a partially observed dynamic system: it fuses heterogeneous local evidence under uncertainty, reconstructs hidden regional state over time and space, preserves conflict and trust information rather than discarding them, and adapts sensing and communication behavior to energy, bandwidth, and reliability constraints.

## 11. System Diagram Description for Hand Drawing

To draw the system quickly in an exam:

1. draw five main boxes from left to right: `Physical World -> Local Sensing -> Neighborhood Fusion -> Regional State Estimation -> City Analytics`;
2. add a side supervisory box labeled `Trust / Security / Communication Control`;
3. label the upward arrows as `uncertainty-aware observations`, `local fused beliefs + conflict`, `regional posterior fields + uncertainty`, and `city maps + anomaly reports`;
4. add a dashed shortcut arrow from `Neighborhood Fusion` to `City Analytics` labeled `urgent event path`;
5. draw downward arrows from the supervisory box labeled `trust weights`, `reporting policy`, `duty cycle`, and `routing priority`;
6. annotate the regional box with `Kalman / particle / switching model` and `GP / graph interpolation`;
7. annotate the whole path with `local mesh`, `fog aggregation`, and `partial/shared carrier backhaul`.

## 12. High-Scoring Conclusion Paragraph

In conclusion, the most coherent design for this smart-city IoT problem is a hierarchical probabilistic architecture that explicitly separates noisy observations from hidden physical state, fuses local evidence without erasing uncertainty or conflict, and performs regional spatio-temporal estimation before city-level analytics and visualization. The design is strong not because it uses many techniques, but because each technique is assigned to the layer where it is most justified: Bayesian observation modeling at the sensor interface, conflict-aware fusion in neighborhood cooperation, Kalman or particle-based state estimation in regional inference, Gaussian-process or graph-based spatial reconstruction for continuous profiling, and trust-aware communication control across the entire system. This architecture directly addresses noisy sensing, hidden state, dropout, adversarial behavior, and limited infrastructure, while also making the critical distinction that internal system agreement is not the same as physical correctness. For that reason, it preserves uncertainty, disagreement, and model validation as essential outputs rather than secondary details.
