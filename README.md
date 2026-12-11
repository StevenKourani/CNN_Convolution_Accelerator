# Design and Optimization of an FPGA-Based CNN Convolution Accelerator

**EECS 298: Deep Learning Accelerator Design, University of California, Irvine**
**Author:** Steven Kourani (individual project)

This repository contains my final project: five HLS implementations of a multi-channel CNN convolution layer, compared on one workload with AMD Vitis HLS 2023.1 for the Kria KR260's FPGA part (`xck26-sfvc784-2LV-c`, 10 ns target clock), plus an extension that builds a complete small CNN on the fastest design.

## What is in this repository

| File | Contents |
|---|---|
| `EECS298_Final_Report.pdf` | The final report: background, related work, architectures, experiments, results and discussion. |
| `CNN_Convolution_Accelerator_submission.zip` | All source code, testbenches, build scripts, documentation and measured results. |

**Why the code is a zip file:** I wrote and ran the code directly on UCI's servers, connecting from my laptop with VS Code (Remote-SSH). The project lived in my account there, so when it was finished I downloaded it as a single project archive and added that archive to this repository. The commit history here therefore does not reflect the development history.

## What the project does

The workload is one multi-channel 3x3 convolution layer (4 input channels, 8 output channels, 16x16 input, stride 1, no padding: 56,448 multiply-accumulates). It is implemented five ways, each in its own folder and its own HLS project:

1. `baseline`: nested loops, no optimization.
2. `pipeline`: loop interchange so the pixel loop pipelines at II=1.
3. `parallel`: unrolling and array partitioning (12 MACs per cycle).
4. `memory_optimized`: line buffer, 3x3 window, output-channel tiling and weight registers.
5. `fixed_point`: the pipelined structure with `ap_fixed` types.

Extensions: `cnn_inference` builds a complete CNN for MNIST (two convolutions, ReLU, pooling, a fully-connected layer) using the memory-optimized architecture, and `cnn_fixed` is its fixed-point version with a bit-width sweep.

## Results (Vitis HLS 2023.1 C synthesis estimates)

| Design | Latency (cycles) | Speedup | DSP | LUT | FF |
|---|---|---|---|---|---|
| baseline | 561,585 | 1.00x | 5 | 799 | 660 |
| pipeline | 59,745 | 9.40x | 5 | 1,887 | 960 |
| parallel | 8,572 | 65.5x | 60 | 6,703 | 6,778 |
| memory_optimized | 4,625 | 121.4x | 180 | 15,311 | 19,515 |
| fixed_point | 59,705 | 9.41x | 1 | 1,474 | 323 |

All five designs passed C simulation (10/10 tests against an independent reference). Full numbers and analysis are in `results/results.csv` and `docs/results_analysis.md` inside the zip.

For the CNN extension, accuracy is from host C simulation of the hardware model: 97.85% on all 10,000 MNIST test images. The fixed-point version keeps that accuracy from 16 down to 6 bits per weight and activation, and drops to 96.34% at 5 bits. **Its cycle and resource figures are analytical estimates calibrated on the measured kernels, not synthesis results** (see `docs/cnn_extension.md`).

## Scope and limitations

- Everything was done in simulation and synthesis only. There was no Vivado implementation, no RTL co-simulation and no board run, so all hardware numbers are synthesis estimates.
- The project covers the convolution layer, the core compute operation of a CNN, and a small CNN extension. It is not a full-size network.
- The achieved initiation interval was not parsed from the reports.
- The CNN extension was not synthesized (the school's synthesis tool license became unavailable), so its latency and resource numbers are estimates.

## How to run the code

1. Download and unzip `CNN_Convolution_Accelerator_submission.zip`.
2. With Vitis HLS 2023.1 available (`which vitis_hls`), run from the project folder:
   ```
   vitis_hls -f scripts/run_baseline.tcl
   vitis_hls -f scripts/run_pipeline.tcl
   vitis_hls -f scripts/run_parallel.tcl
   vitis_hls -f scripts/run_memory_optimized.tcl
   vitis_hls -f scripts/run_fixed_point.tcl
   python3 scripts/collect_results.py
   ```
   Each script creates its own project under `hls_projects/`, runs C simulation and C synthesis, and writes reports there. `scripts/run_all.sh` runs them in sequence.
3. The zip's own `README.md` has the full folder structure, the extension scripts and troubleshooting notes.

## Tools, references and attribution

- Software: AMD Vitis HLS 2023.1 (results), NumPy for training the CNN extension, g++ for host simulation. MNIST is by LeCun, Cortes and Burges.
- Related work and open-source projects reviewed (AMD `conv_filter`, CNNA, Vitis HLS examples) are discussed in `docs/related_work.md`. No third-party source code is included; see `THIRD_PARTY_NOTICES.md` in the zip.
- The designs, testbenches and documentation were developed with assistance from an AI assistant (Claude, Anthropic). I ran all the Vitis HLS flows and collected the results on the UCI server.
