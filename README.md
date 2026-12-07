# GitHub Actions runner benchmark

This benchmark builds and runs the tests for [bat v0.26.1](https://github.com/sharkdp/bat/releases/tag/v0.26.1), an open source Rust command-line tool. It fetches an upstream commit and its submodules, installs Rust 1.91.1, and uses the checked-in `Cargo.lock`. The job runs on Ubuntu 24.04 x86-64 with 4 vCPUs. There is no restored build cache or artificial wait.

After dependency downloads, the timed step runs `cargo test --release --locked --offline` with four build jobs and four test threads. The step writes its build-and-test time to the run summary. GitHub Actions also reports the whole job duration, including setup and downloads.

## Run the benchmark

Open **Actions → bat release build and tests → Run workflow**. On `main`, `build-and-test` uses GitHub's `ubuntu-24.04` runner. To use WarpBuild in an organization that has enabled it for this public repository, change the job's `runs-on` line to `warp-ubuntu-2404-x64-4x`. The rest of the workflow can be reused as-is. The workflow only runs on a manual dispatch or on pushes that change the workflow on `main` or `warpbuild`.

## Recorded runs

| Runner | Full job | Release build and tests | Tests passed |
| --- | ---: | ---: | ---: |
| [GitHub-hosted Ubuntu 24.04](https://github.com/adityaoberai/actions-runner-benchmark/actions/runs/47771425481/job/146468554127) | 4m 02s | 2m 26s | 349 |

The full job time uses the job's start and completion timestamps. The build-and-test time comes from the workflow's timed step.

## Compare runner time and cost

Compare successful runs of the same workload and use the whole job duration when estimating per-run costs. Standard GitHub-hosted runners are free on public repositories. For a paid-runner comparison, GitHub lists its 4-core Linux larger runner at $0.012/min and WarpBuild lists its 4-vCPU Linux x86-64 runner at $0.008/min. The paid GitHub SKU is a price reference for the same core count. The baseline here uses GitHub's free public runner.

[GitHub runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) · [GitHub pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) · [WarpBuild pricing](https://www.warpbuild.com/pricing)
