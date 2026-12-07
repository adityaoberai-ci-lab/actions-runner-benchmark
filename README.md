# GitHub Actions runner benchmark

Both runners use Ubuntu 24.04 x86-64 with 4 vCPUs. Each run fetches the pinned project and locked Cargo dependencies, then compiles and runs tests with fresh build directories, four Cargo build jobs, and four test threads.

## Workloads

| Project | Source | Timed command |
| --- | --- | --- |
| bat v0.26.1 | [Pinned commit](https://github.com/sharkdp/bat/commit/979ba22628bc9d8171f2cffca2bd5c90c9fc0a9e) · Rust 1.91.1 | `cargo test --release --locked --offline` |
| Ruff 0.14.14 | [Pinned commit](https://github.com/astral-sh/ruff/commit/8b2e7b36f246b990fe473a84eef25ff429e59ecf) · Rust 1.92.0 | `CARGO_PROFILE_RELEASE_LTO=thin cargo test --release --locked --offline --package ruff --package ruff_linter --package ruff_formatter` |

## Run the benchmark

Open **Actions → Rust release build and tests → Run workflow**. Choose `main` for GitHub's `ubuntu-24.04` runner or `warpbuild` for `warp-ubuntu-2404-x64-4x`. Select **ruff** or **bat**. Pushes that change the workflow on either branch run Ruff. The workflow on the two branches differs only in the `runs-on` line.

## Recorded runs

| Workload | Runner | Full job | Release build and tests | Tests passed |
| --- | --- | ---: | ---: | ---: |
| bat | [GitHub-hosted](https://github.com/adityaoberai-ci-lab/actions-runner-benchmark/actions/runs/47771425481/job/146468554127) | 4m 02s | 2m 26s | 349 |
| bat | [WarpBuild](https://github.com/adityaoberai-ci-lab/actions-runner-benchmark/actions/runs/47841775668/job/146801183709) | 3m 47s | 1m 48s | 349 |
| Ruff | [GitHub-hosted](https://github.com/adityaoberai-ci-lab/actions-runner-benchmark/actions/runs/47871910120/job/146813354908) | 8m 52s | 8m 33s | 3,058 |
| Ruff | [WarpBuild](https://github.com/adityaoberai-ci-lab/actions-runner-benchmark/actions/runs/47872056958/job/146813866868) | 6m 59s | 6m 45s | 3,058 |

Full job time uses the job's start and completion timestamps. The timed build and tests start after dependency downloads. Each row represents one successful run. The runners have the same vCPU count and architecture and use different CPU models.

GitHub's standard hosted runner is free for this public repository. The list prices for paid 4-core Linux capacity are $0.012/min for GitHub's larger runner and $0.008/min for WarpBuild's x86-64 runner.

WarpBuild reported $0.032 for the bat job and $0.056 for the Ruff job. Applying GitHub's paid 4-core rate to the measured GitHub durations, rounded up to whole minutes, gives $0.060 and $0.108 respectively.

[GitHub runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) · [GitHub pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) · [WarpBuild pricing](https://www.warpbuild.com/pricing)
