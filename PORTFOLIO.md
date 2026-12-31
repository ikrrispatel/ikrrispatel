# Engineering portfolio

[Back to my profile](README.md)

<!-- portfolio:start -->
## Systems and Performance Engineering

### [High-Performance Matching Engine](https://github.com/ikrrispatel/high-performance-matching-engine)

C++20 · [v0.1.0](https://github.com/ikrrispatel/high-performance-matching-engine/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/high-performance-matching-engine/blob/v0.1.0/benchmarks/RESULTS.md)

Built a replayable price-time order book. Local inserts that didn’t cross the spread took 125 ns at p99. The Apple Clang arm64 run timed 100,000 one-lot orders at two prices. It excludes networking, concurrency and crossed orders.

### [MetalWeave](https://github.com/ikrrispatel/metalweave)

C++20 · Objective-C++ · Metal Shading Language · [v0.1.0](https://github.com/ikrrispatel/metalweave/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/metalweave/blob/v0.1.0/reports/native-metal.md)

Hardware-aware Apple Metal engine with independent CPU oracles and bounded parallel primitives. On an Apple M4 Pro, irregular 127×193×241 GEMM measured 0.481 ms CPU p50 versus 0.465 ms Metal p50; a 1,048,576-element reduction measured 0.539 ms CPU versus 0.694 ms Metal under synchronized end-to-end timing. The reduction includes synchronized host finalization and is not a pure GPU kernel-time comparison.

### [Pathweir](https://github.com/ikrrispatel/multi-network-connectivity-manager)

Rust · Tokio · TCP · UDP · [v0.1.0](https://github.com/ikrrispatel/multi-network-connectivity-manager/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/multi-network-connectivity-manager/blob/v0.1.0/README.md)

Selects paths for TCP echo requests using UDP health probes, bounded connection pools and one retry. In overloaded loopback trials with application-level faults, adaptive routing completed 1,179 of 1,440 offers. Lowest RTT and seeded random selection each completed 1,204.

### [PollSpindle](https://github.com/ikrrispatel/pollspindle)

Rust · Mio · Loom · [v0.1.0](https://github.com/ikrrispatel/pollspindle/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/pollspindle/blob/v0.1.0/reports/results.md)

Cooperative Rust executor with bounded queues, work stealing and TCP readiness. In a mixed FIFO workload, shorter turns reduced short-job p99 from 32.09 to 7.19 ms. Long-job p99 rose from 32.21 to 44.70 ms as total polls increased from 10,000 to 29,000.

### [StrataKV](https://github.com/ikrrispatel/stratakv)

C++20 · POSIX · CMake · [v0.1.0](https://github.com/ikrrispatel/stratakv/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/stratakv/blob/v0.1.0/reports/results.md)

Embedded key-value engine with immutable sorted tables and snapshot reads. Recovered 651 acknowledged batches across 41 process-kill trials. Full-base compaction increased write amplification as the dataset grew. Power loss was untested.

## AI, Machine Learning and Robotics

### [CurbSense](https://github.com/ikrrispatel/curbsense)

Python · Pillow · [v2.0.1](https://github.com/ikrrispatel/curbsense/releases/tag/v2.0.1) · [Evidence](https://github.com/ikrrispatel/curbsense/blob/v2.0.1/README.md)

Estimates parking occupancy from images and checks calibration on cameras held out of training. The classifier can abstain when uncertain. Spatial assignments use image coordinates.

### [DriftRod](https://github.com/ikrrispatel/adaptive-reinforcement-learning-simulator)

Python · PyTorch · MuJoCo · [v0.1.0](https://github.com/ikrrispatel/adaptive-reinforcement-learning-simulator/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/adaptive-reinforcement-learning-simulator/blob/v0.1.0/README.md)

Tested whether torque history helps balance a simulated rod after a load change. Results across ten paired seeds were inconclusive. The estimated difference against memoryless PPO was +0.249 points out of 64, with a paired 95% bootstrap interval of −0.499 to +0.723.

### [Low-Latency AI Inference Router](https://github.com/ikrrispatel/low-latency-ai-inference-router)

Go · Python · llama.cpp · Metal · [v0.1.0](https://github.com/ikrrispatel/low-latency-ai-inference-router/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/low-latency-ai-inference-router/blob/v0.1.0/README.md)

Schedules local LLM requests with bounded queues, prefix affinity and streaming failover before the first token. Measured 29,580 generated tokens across 17 conditions on one Apple M4 Pro. Shortest-work scheduling reduced median latency while increasing wait times for long outputs.

### [Passageway](https://github.com/ikrrispatel/graph-based-contextual-retrieval-engine)

Python · NumPy · SQLite · ONNX Runtime · [v0.1.0](https://github.com/ikrrispatel/graph-based-contextual-retrieval-engine/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/graph-based-contextual-retrieval-engine/blob/v0.1.0/README.md)

Retrieves linked passages under a token budget and traces each result to its source. On 200 held-out questions from a pooled HotpotQA subset, graph diffusion raised complete supporting-title recall at 10 from 77.5% to 87.0%. Weighted paths reached 90.5%. SciFact recall at 10 fell from 83.93% to 83.03% with diffusion.

### [Thermal Dispatch](https://github.com/ikrrispatel/intelligent-building-energy-optimization)

Python · scikit-learn · SciPy · HiGHS · [v0.1.0](https://github.com/ikrrispatel/intelligent-building-energy-optimization/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/intelligent-building-energy-optimization/blob/v0.1.0/README.md)

Forecasts building demand and simulates constrained HVAC and battery dispatch. Across 576 simulated building-hours, weather-aware MPC lowered the modeled bill 2.51% and peak demand 15.28% versus a scheduled rule. Electricity use rose 1.16% and modeled carbon rose 4.10%.

## Distributed Systems and Cloud Infrastructure

### [Distributed Workflow Execution Engine](https://github.com/ikrrispatel/distributed-workflow-execution-engine)

Go · PostgreSQL · [v0.1.0](https://github.com/ikrrispatel/distributed-workflow-execution-engine/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/distributed-workflow-execution-engine/blob/v0.1.0/reports/fault-trials/2026-12-17-seed-20261217.md)

Workers reclaim expired tasks with leases and fencing tokens that prevent stale workers from committing results. A seeded in-memory fault trial recovered all 400 claims and rejected 50 stale completions. Database outages were outside that trial.

### [KeelSprig](https://github.com/ikrrispatel/local-cloud-workload-platform)

Go · Docker Engine · JavaScript · [v0.1.0](https://github.com/ikrrispatel/local-cloud-workload-platform/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/local-cloud-workload-platform/blob/v0.1.0/reports/results.md)

Reconciles local Docker workloads with persistent resource reservations and health-gated rolling updates. In short single-host trials, rolling updates served 120/120 sampled requests with a third slot. Recreate served 38/113 with two slots. Both injected container failures recovered.

### [Predictive Kubernetes Autoscaler](https://github.com/ikrrispatel/predictive-kubernetes-autoscaler)

Python · Kubernetes · Prometheus · [v0.1.1](https://github.com/ikrrispatel/predictive-kubernetes-autoscaler/releases/tag/v0.1.1) · [Evidence](https://github.com/ikrrispatel/predictive-kubernetes-autoscaler/blob/v0.1.1/README.md)

Forecasting prevented latency violations in a simulated recurring burst at the cost of extra replicas. With a two-step startup delay and a 150 ms threshold, the burst violation rate fell from 0.067 to zero as replica-hours rose from 4.80 to 8.62. A surprise flash crowd saw no improvement.

## Quantitative Research and Financial Engineering

### [Adaptive Financial State-Space Models](https://github.com/ikrrispatel/adaptive-financial-state-space-models)

Python · NumPy · SciPy · [v0.1.0](https://github.com/ikrrispatel/adaptive-financial-state-space-models/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/adaptive-financial-state-space-models/blob/v0.1.0/README.md)

Evaluates Kalman filters against historical data as it was available at the time. On the December 2025 ALFRED vintage, a last-value baseline beat the fixed filter on all three held-out series.

### [Prediction Market Research Terminal](https://github.com/ikrrispatel/prediction-market-research-terminal)

Python · DuckDB · Parquet · [v1.0.0](https://github.com/ikrrispatel/prediction-market-research-terminal/releases/tag/v1.0.0) · [Evidence](https://github.com/ikrrispatel/prediction-market-research-terminal/blob/v1.0.0/README.md)

Measures probability calibration and backtests binary market strategies with walk-forward splits. The simulator accounts for fees, spread slippage, position limits and settlement.

### [QuantScientist](https://github.com/ikrrispatel/quant-scientist)

Python · SQLite · [v0.3.0](https://github.com/ikrrispatel/quant-scientist/releases/tag/v0.3.0) · [Evidence](https://github.com/ikrrispatel/quant-scientist/blob/v0.3.0/reports/french-research-report.md)

Tested seven return signals across 25 Kenneth French portfolios. None survived false discovery rate correction. The study uses chronological validation and charges turnover costs. It excludes borrowing, financing and market impact.

## Cybersecurity

### [Agent Security Control Plane](https://github.com/ikrrispatel/agent-security-control-plane)

Python · SQLite · MCP · [v0.1.1](https://github.com/ikrrispatel/agent-security-control-plane/releases/tag/v0.1.1) · [Evidence](https://github.com/ikrrispatel/agent-security-control-plane/blob/v0.1.1/README.md)

Traces indirect permissions in agent configurations and checks tool requests before dispatch. A local gateway enforces versioned, default-deny rules independently of model output.

### [Unbreak](https://github.com/ikrrispatel/Unbreak)

TypeScript · Node.js · Playwright · [v2.0.0](https://github.com/ikrrispatel/Unbreak/releases/tag/v2.0.0) · [Evidence](https://github.com/ikrrispatel/Unbreak/blob/v2.0.0/README.md)

Checks agent actions against an execution contract and verifies the result in an isolated browser. A local HTTP test compares baseline and protected runs with replayable audit records. Physical device behavior remains unverified.

## Developer Infrastructure

### [Branchloom](https://github.com/ikrrispatel/autonomous-software-testing-engine)

Python · AST · pytest · Hypothesis · [v0.1.0](https://github.com/ikrrispatel/autonomous-software-testing-engine/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/autonomous-software-testing-engine/blob/v0.1.0/README.md)

Generates tests for reviewed Python functions and reduces failures to replayable inputs. Across ten programs with controlled defects, combined and boundary generation each succeeded in 50/50 fixed-budget campaigns per pass. Random generation succeeded in 33/50. Boundary generation cost less than combined search.

### [Siftline](https://github.com/ikrrispatel/high-performance-source-code-search-engine)

Rust · Tree-sitter · [v0.1.0](https://github.com/ikrrispatel/high-performance-source-code-search-engine/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/high-performance-source-code-search-engine/blob/v0.1.0/README.md)

Searching 11,364 source files for `SearcherBuilder` took a median of 165 µs with the index in memory. Trigram postings narrowed verification to 15 files. A fresh CLI run took 282 ms including startup and index loading, versus 188 ms for ripgrep.

### [Strataform](https://github.com/ikrrispatel/visual-infrastructure-compiler)

Rust · TypeScript · React · Terraform · Kubernetes · [v0.1.0](https://github.com/ikrrispatel/visual-infrastructure-compiler/releases/tag/v0.1.0) · [Evidence](https://github.com/ikrrispatel/visual-infrastructure-compiler/blob/v0.1.0/README.md)

Compiles visual graphs and a typed language into Terraform data resources or Kubernetes objects. On synthetic graphs with 10,000 resources, median clean builds took 20.69 to 23.59 ms. Output matched across 1,200 paired edits. Incremental builds were slower in every measured condition.

## Hackathon and Applied Engineering Projects

### [Amends](https://github.com/ikrrispatel/Amends)

TypeScript · Next.js · SQLite · [v0.2.0](https://github.com/ikrrispatel/Amends/releases/tag/v0.2.0) · [Evidence](https://github.com/ikrrispatel/Amends/blob/v0.2.0/README.md)

Detects differences between intended and observed state across billing, workspace and messaging systems. Local test providers exercise plan-specific approval, checkpointed recovery and final state verification.

### [Bursar Control Room](https://github.com/ikrrispatel/bursar-control-room)

Python · FastAPI · SQLite · [Evidence](https://github.com/ikrrispatel/bursar-control-room/blob/HEAD/README.md)

Reconciles invoices through a human review step before accounting entries can be posted. Decimal arithmetic checks financial fields and durable idempotency protects against repeat submissions.

### [RELAY](https://github.com/ikrrispatel/relay-shopping-agent)

Python · REST · [Evidence](https://github.com/ikrrispatel/relay-shopping-agent/blob/HEAD/README.md)

Extends PayPilot with recovery when an approved shopping cart changes before checkout. The offline demo rejects stale approval, asks again for the replacement and permits a single mock capture.

### [Resolve](https://github.com/ikrrispatel/resolve)

TypeScript · Node.js · [v0.2.0](https://github.com/ikrrispatel/resolve/releases/tag/v0.2.0) · [Evidence](https://github.com/ikrrispatel/resolve/blob/v0.2.0/README.md)

Routes stalled tasks to a resolver and requires independent validation and a settlement receipt before resuming. Sandbox examples demonstrate escalation after a failed check and abstention when the remaining budget is too small.
<!-- portfolio:end -->
