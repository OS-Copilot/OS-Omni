<div align="center">

# OS-Omni Live

### Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms

[![Project Page](https://img.shields.io/badge/Project-Website-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://os-copilot.github.io/OS-Omni-Home/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.34232-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34232)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Paper-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/papers/2611.34232)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/fADJQaMTRb)

**One benchmark. Multiple platforms. Connected workflows. Continuously evolving tasks.**

[![Release](https://img.shields.io/badge/Release-v1-16A34A?style=flat-square)](tasks/v1/README.md)
[![Tasks](https://img.shields.io/badge/Benchmark%20Tasks-300-2563EB?style=flat-square)](tasks/v1/manifest.json)
[![Tracks](https://img.shields.io/badge/Evaluation%20Tracks-7-7C3AED?style=flat-square)](#benchmark-v1)
[![VM Images](https://img.shields.io/badge/VM%20Images-Hugging%20Face-FFD21E?style=flat-square)](https://huggingface.co/datasets/Cloudriver/OS-Omni-VM/tree/main)

[Overview](#overview) · [Benchmark](#benchmark-v1) · [Cross-Device](#cross-device-workflows) · [Quick Start](#quick-start) · [Results](#results) · [Repository](#repository-structure)

</div>

---

## Overview

**OS-Omni** is a live, cross-platform GUI benchmark and runtime stack for evaluating generalist computer-using agents on long-horizon workflows. It goes beyond single-platform evaluation, bringing desktop, mobile, web, and cross-device interactions into a unified benchmark suite.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🌐 Cross-Platform</h3>
      <p>Evaluate agents across Android, iOS, Linux, macOS, Windows, and the Web, rather than a single operating system.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔗 Cross-Device</h3>
      <p>Complete connected workflows spanning desktop and mobile interfaces, with file transfers and results returned to the phone.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📱 Open-Series Apps</h3>
      <p>Evaluate agents in controlled application environments for banking, shopping, travel, note-taking, and social interactions.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔄 Live Benchmark</h3>
      <p>Versioned releases of 300 tasks each, enabling the benchmark to evolve while keeping evaluation comparisons tied to a specific release.</p>
    </td>
  </tr>
</table>

## Benchmark v1

Our first public task release, **v1**, contains **300 benchmark tasks** across seven evaluation tracks.

<div align="center">
<table>
  <tr>
    <td align="center" width="25%"><h2>300</h2>Benchmark tasks</td>
    <td align="center" width="25%"><h2>7</h2>Evaluation tracks</td>
    <td align="center" width="25%"><h2>180</h2>Open-series tasks</td>
    <td align="center" width="25%"><h2>12</h2>Cross-device tasks</td>
  </tr>
</table>
</div>

| Evaluation track | Environment | Tasks |
| :--- | :--- | ---: |
| 🤖 **Android** | Mobile | 48 |
| 📱 **iOS** | Mobile | 48 |
| 🐧 **Linux** | Desktop | 48 |
| 🍎 **macOS** | Desktop | 48 |
| 🪟 **Windows** | Desktop | 48 |
| 🌐 **Web** | Browser on Linux VM | 48 |
| 🔗 **Cross-device** | Desktop + Android, single screen | 12 |
| **Total** | | **300** |

[Full Task Inventory](tasks/v1/manifest.json) · [Release Guide](tasks/v1/README.md) · [Execution Configs](executions/v1/)

### Open-Series Applications

v1 prioritizes the recently added Open-series applications, with **180 tasks** drawn from the Open-series and the remaining slots filled by other reviewed and earlier tasks.

<div align="center">

![OpenBank](https://img.shields.io/badge/OpenBank-Banking-2563EB?style=flat-square)
![OpenShop](https://img.shields.io/badge/OpenShop-Shopping-F59E0B?style=flat-square)
![OpenTrip](https://img.shields.io/badge/OpenTrip-Travel-0891B2?style=flat-square)
![OpenNote](https://img.shields.io/badge/OpenNote-Productivity-16A34A?style=flat-square)
![OpenTwitter](https://img.shields.io/badge/OpenTwitter-Social-7C3AED?style=flat-square)

</div>

## Cross-Device Workflows

Unlike independent desktop and mobile tasks, OS-Omni's cross-device workflows require agents to coordinate actions across both devices within a **single-screen environment**. A companion Android phone is displayed in a `scrcpy` window on the Linux or Windows desktop.

<div align="center">

```mermaid
flowchart LR
    A[Computer-Using Agent] --> B
    subgraph B[Single-Screen Environment]
        direction LR
        C[Linux / Windows Desktop] <-->|File transfer| D[Android Phone via scrcpy]
    end
    D --> E[Results on Phone]
```

</div>

| Desktop + mobile combination | Tasks | Difficulty | Setup |
| :--- | ---: | :--- | :--- |
| Linux + Android | 6 | Hard | [Guide](docs/linux_android_companion.md) |
| Windows + Android | 6 | Hard | [Guide](docs/windows_android_companion.md) |
| **Total** | **12** | | |

The agent operates both interfaces, transfers the required file between devices, and returns the result to the phone. These workflows replace the earlier cross-VM workflows; the original stage definitions remain as supporting files and are not counted as additional benchmark tasks.

## Live Releases

OS-Omni releases tasks in versioned waves of **300 tasks each**. Each release defines a fixed task inventory, while subsequent waves allow the benchmark to evolve.

| Release | Status | Task count | Resources |
| :--- | :--- | ---: | :--- |
| **v1** | ✅ Released | 300 | [Manifest](tasks/v1/manifest.json) · [Guide](tasks/v1/README.md) |
| v2 and later | Planned | 300 per release | To be published |

> [!IMPORTANT]
> Always report the **OS-Omni release version** alongside evaluation results. Comparisons should be made on the same task inventory (e.g., v1 vs. v1), rather than across different release waves.

Task definitions and required local assets are under [`tasks/v1/`](tasks/v1/). Platform execution configurations are under [`executions/v1/`](executions/v1/). Tasks outside v1 have been removed from the working tree and remain accessible through Git history.

## Quick Start

### 1. Prepare the environment

OS-Omni uses platform-specific runtimes. Start with the [repository guide](docs/REPOSITORY.md), install the dependencies specified in [`pyproject.toml`](pyproject.toml), and follow the setup documentation for your target platform.

Preconfigured virtual machine images are available on Hugging Face:

[![Download VM Images](https://img.shields.io/badge/Hugging%20Face-OS--Omni%20VM%20Images-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/Cloudriver/OS-Omni-VM/tree/main)

> [!NOTE]
> The task release does not bundle runtime prerequisites such as VM snapshots, installed applications, or model credentials. Task initializers and evaluators resolve locally. The reviewed import records task provenance in its [review manifest](tasks/v1/cua_tasks_review_manifest.json).

### 2. Run an evaluation

For example, once the Linux QEMU runtime is configured, run the Linux or Web track from the repository root:

```bash
# Linux desktop
python scripts/run_linux_qemu_batch.py --execution executions/v1/linux.yaml

# Web
python scripts/run_linux_qemu_batch.py --execution executions/v1/web.yaml
```

For other platforms, use the corresponding runner and execution configuration below.

<details>
<summary><b>Android</b></summary>

```bash
python -m platforms.android.cli --execution executions/v1/android.yaml
```

For a cold-reset, single-task evaluation, use [`local_eval/run_one.py`](local_eval/run_one.py).

[Android setup guide](docs/android/HANDOVER.md)

</details>

<details>
<summary><b>iOS</b></summary>

```bash
python -m platforms.ios.cli --execution executions/v1/ios.yaml
```

[iOS setup guide](platforms/ios/README.md)

</details>

<details>
<summary><b>macOS</b></summary>

```bash
python -m platforms.macos.host.cli --execution executions/v1/macos.yaml
```

[macOS setup guide](platforms/macos/README.md)

</details>

<details>
<summary><b>Windows</b></summary>

```bash
python -m platforms.windows.cli --execution executions/v1/windows.yaml
```

For QEMU, use [`scripts/run_linux_qemu_batch.py`](scripts/run_linux_qemu_batch.py) with `--platform windows`.

[Windows setup guide](platforms/windows/README.md)

</details>

<details>
<summary><b>Cross-device: Linux + Android</b></summary>

```bash
python scripts/run_linux_qemu_batch.py \
    --execution executions/v1/cross_device_linux_android.yaml
```

[Linux + Android setup guide](docs/linux_android_companion.md)

</details>

<details>
<summary><b>Cross-device: Windows + Android</b></summary>

```bash
python scripts/run_linux_qemu_batch.py \
    --platform windows \
    --execution executions/v1/cross_device_windows_android.yaml
```

[Windows + Android setup guide](docs/windows_android_companion.md)

</details>

### 3. Platform documentation

| Platform | Execution configuration | Documentation |
| :--- | :--- | :--- |
| Android | [`android.yaml`](executions/v1/android.yaml) | [Setup](docs/android/HANDOVER.md) |
| iOS | [`ios.yaml`](executions/v1/ios.yaml) | [Setup](platforms/ios/README.md) |
| Linux | [`linux.yaml`](executions/v1/linux.yaml) | [Headless QEMU](docs/linux_headless.md) |
| macOS | [`macos.yaml`](executions/v1/macos.yaml) | [Setup](platforms/macos/README.md) |
| Windows | [`windows.yaml`](executions/v1/windows.yaml) | [Setup](platforms/windows/README.md) |
| Web | [`web.yaml`](executions/v1/web.yaml) | [Headless QEMU](docs/linux_headless.md) |
| Linux + Android | [`cross_device_linux_android.yaml`](executions/v1/cross_device_linux_android.yaml) | [Setup](docs/linux_android_companion.md) |
| Windows + Android | [`cross_device_windows_android.yaml`](executions/v1/cross_device_windows_android.yaml) | [Setup](docs/windows_android_companion.md) |

## Results

The repository provides evaluation outputs at both task and platform granularity, together with an evaluator-alignment scan.

| Artifact | Description |
| :--- | :--- |
| 📊 [`task_results.csv`](task_results.csv) | Per-task PASS/FAIL outcomes for every evaluated model. |
| 📈 [`platform_summary.csv`](platform_summary.csv) | Aggregated evaluation totals by platform. |
| 🔍 [`scan.csv`](scan.csv) | Evaluator–instruction alignment scan for the v1 tasks. |

See the [paper](https://arxiv.org/pdf/2611.34232) and [project page](https://os-copilot.github.io/OS-Omni-Home/) for the broader benchmark methodology and analysis.

## Repository Structure

```text
OS-Omni/
├── core/             # Shared LLM, prompts, specs, and runtime abstractions
├── platforms/        # Android, iOS, Linux, macOS, and Windows runtimes
├── tasks/
│   └── v1/           # Released tasks, supporting definitions, and assets
├── evaluators/       # Task-specific evaluation logic
├── initializers/     # Task setup and environment seeding
├── executions/
│   └── v1/           # Platform execution configurations
├── scripts/          # Benchmark runners and environment setup
├── tools/            # Task-map maintenance and re-scoring helpers
├── apps/             # Application sources
├── services/         # OpenDriver backend and supporting services
├── assets/           # Shared fixtures and assets
├── local_eval/       # Android host runner, cold reset, OpenDriver / GreenMail
├── workbench/        # Local benchmark inspection UI
└── docs/             # Repository and platform setup guides
```

For more details, see the [repository guide](docs/REPOSITORY.md).

## Citation

If you use OS-Omni in your research, please cite our paper:

> **OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms.** arXiv:2611.34232.

[Paper (PDF)](https://arxiv.org/pdf/2611.34232) · [arXiv](https://arxiv.org/abs/2611.34232) · [Hugging Face Paper Page](https://huggingface.co/papers/2611.34232)

---

<div align="center">

**Help us build the next generation of generalist computer-using agents.**

[Project Page](https://os-copilot.github.io/OS-Omni-Home/) · [Join our Discord](https://discord.gg/fADJQaMTRb) · [VM Images](https://huggingface.co/datasets/Cloudriver/OS-Omni-VM/tree/main)

⭐ If you find OS-Omni useful, consider starring this repository.

</div>
