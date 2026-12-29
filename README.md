# Hardware-Agnostic Edge AI Middleware — Project Showcase

**Magna International · MISAL · Engineering case study**  
Aditi Choudhary · Qualcomm integration, ROS 2 validation and profiling · December 2026

## 1. Project overview

A camera sends frames at about 15 frames per second. A remote accelerator reports a median inference time just over 2 ms. Why does the application sometimes return only 10 classifications per second?

That question came up while our team was building MISAL, middleware for running trained models across different edge devices. The application sees one inference service. Behind it, each target has its own model preparation tools, runtime, memory constraints and performance characteristics.

I worked on this project with Magna from May 2026. My focus was the Qualcomm path and the evidence needed to tell whether the full application was working.

![System context showing the roles of the model engineer, application and device](figures/context.png)

## 2. Problem statement

A model that runs correctly on a workstation can fail on an embedded device before the first image arrives. The accelerator may require a compiled artifact, a fixed input size or a different numeric encoding. Even when the call succeeds, reading unsigned scores as signed bytes can change the predicted class.

Applications need a consistent way to discover those requirements and reject incompatible inputs. Engineers also need to distinguish model errors from transport delays and dropped frames.

## 3. Project objectives

- Reuse client logic across CPU and accelerator deployments.
- Prepare target-specific artifacts ahead of time where the runtime supports it.
- Validate tensor names, types, dimensions and storage before execution.
- Measure numerical correctness, response time and frame delivery separately.

## 4. Key features

The command-line tools prepare models, synchronize deployment bundles and check artifacts. A Rust service exposes readiness, model information and inference over gRPC. Backend adapters handle native execution. The ROS 2 application adds image sources, classification, diagnostics and a monitor that matches results to source frames.

## 5. System architecture

![Model preparation, serving and backend selection](figures/architecture.png)

The deployed server uses a backend enabled at build time. Selecting a different precision cannot add a missing runtime. A local project can also select between enabled ONNX Runtime and OpenVINO CPU paths. The application should always inspect the loaded model before sending data.

## 6. Technology stack

| Layer | Technologies and purpose |
| --- | --- |
| Model preparation | ONNX, vendor converters and calibration tools |
| Runtime | Rust, C and C++ bridges, native inference libraries |
| Service | gRPC, Protocol Buffers, Rust and Python clients |
| Vision | ROS 2 Jazzy, Rust ROS bindings, Foxglove bridge and Lichtblick |
| Delivery and testing | Cargo, Docker Compose, Python verification tools and hardware-specific checks |

## 7. Supported hardware

| Target | Runtime | Evidence and limits |
| --- | --- | --- |
| Linux CPU | ONNX Runtime | Local FP32 reference for the vision experiments |
| Intel CPU | OpenVINO | Optional CPU integration. GPU and NPU selection are outside this adapter's scope |
| NVIDIA Orin and Thor | TensorRT and CUDA | Target-specific engines. The service accepts one input and one output |
| Radxa Dragon Q6A | Qualcomm QNN on HTP | Quantized contexts, static shapes and named tensor bindings |
| TI TDA4 | TIDL with ONNX Runtime or DLR | Build-selected paths. Native diagnostics do not qualify both runtime variants |

The team reported native profiling on Q6A, Orin, Thor and TDA4. The camera results below cover the CPU and Q6A configurations only.

## 8. End-to-end inference pipeline

![Separate branches for CPU, NVIDIA and Qualcomm model preparation](figures/conversion.png)

For the Q6A experiment, the team converted MobileNetV4-Medium to a Qualcomm model container, calibrated the graph and generated a context binary. The server loads that context. The client converts each image into the tensor layout and encoding the graph expects, sends it and decodes the returned scores.

The graph uses INT8 computation with **UINT8 input and output**. The client still needs the scale and offset from the matching model profile. The service metadata alone does not supply these values.

## 9. My engineering contributions

- **Qualcomm tensor handling.** I distinguished signed and unsigned output types and extended the adapter to handle multiple graph inputs and outputs. I added hardware tests that reverse request order and reject invalid bindings before a valid follow-up request.
- **ROS 2 integration.** I tested live input and contributed the launch configuration, visualization layout, pipeline monitor and validation records. The image loader and inference client were shared team work.
- **Profiling.** I worked on starting a real server for CPU measurements, checking first inference and comparing repeated runs. On the Q6A path I tested native profiling and strengthened input validation and evidence tracking.

The team developed the common runtime, vendor integrations and deployment tools together. Other contributors built the original QNN bridge, improved calibration and tuned HTP performance.

## 10. Engineering challenges

| Failure mode | How we checked it |
| --- | --- |
| A buffer has the right length but the wrong shape | Check metadata independently of byte count |
| A slow connection builds a backlog | Bound the queue, discard the oldest waiting frame and count drops |
| A connected server has no fresh images | Observe source rate independently of connection health |
| A fast call produces an unexpected class | Replay the same sample through a second client and compare rankings |

## 11. Performance and benchmarking

**MobileNetV4-Medium · 21 November 2026 · three camera runs per configuration**  
Each run used a 10-second warm-up and approximately one minute of measurement. Ranges show the lowest and highest run values.

| Configuration | Server p50 | Source-to-result p50 | Results/s | Drops per run |
| --- | ---: | ---: | ---: | ---: |
| Local CPU, FP32 | 9.52–9.68 ms | 24.23–24.36 ms | 15.15–15.16 | 0 |
| Q6A over Wi-Fi, INT8 | 2.09–2.17 ms | 54.21–148.75 ms | 10.04–14.99 | 12–307 |

![Comparison of the observed camera latency medians](figures/camera.png)

The Q6A returned a lower server time in every run. The local CPU delivered frames more consistently. The network, model encoding and execution device all changed together, so these measurements cannot isolate a hardware speedup. Server times are sampled once per second. The monitor measures source-to-result latency for matched frames.

In a separate 15-minute Q6A session, the monitor saw **10,900 results, 2,161 dropped frames and zero request failures**. A frame discarded before dispatch never becomes a failed request.

**Correctness remained open.** In a recorded-scene check, the Q6A and CPU agreed on the highest-ranked class for only 7 of 43 matched results. This measures agreement between two pipelines. It cannot establish accuracy against labelled ImageNet data.

## 12. Demonstration

![ROS 2 sources, inference, monitoring and visualization](figures/ros.png)

![Lichtblick view of the Q6A classification demonstration and timing plots](figures/live.png)

The live view shows a Labrador retriever prediction alongside the timing plots. It illustrates how to inspect a single result. A confident prediction on one image cannot resolve the recorded-scene discrepancy.

## 13. Development lifecycle

The team refactored the common inference interface, hardened request handling, added OpenVINO CPU support, integrated ROS 2, compared container layouts and built profiling tools. Review feedback led to separate measurements for a managed server process and vendor-specific diagnostic runs. This lets engineers ask whether a delay is visible to the client or only inside a device trace.

## 14. Limitations and future work

The priority is to replay a labelled image set with identical preprocessing and compare outputs at each conversion step. A wired Q6A run would help separate wireless variability from device execution. The demonstration covers classification. Detection and safety-critical deployment require separate validation.

## 15. Attribution and confidentiality

This case study describes a collaborative engineering project with Magna International. The diagrams are original summaries. The demonstration and results come from project validation records. The implementation, private review discussions, deployment credentials and model binaries remain outside this showcase.
