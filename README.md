# kodros-gb10-deepseek-tp2

How the [Kodros](https://kodros.ai) local inference cluster serves DeepSeek-V4.1-Flash-1017 across two GB10 machines (an NVIDIA DGX Spark and an ASUS Ascent GX10) with tensor parallelism. The repo holds the settings, one patch to the upstream recipe, the watchdogs that keep the pair serving, and the measurements behind each setting. No model weights are here.

## On your computer

- Does: serves one large open model from two machines in your rack. Clients on your network use an OpenAI-compatible API.
- Needs: two NVIDIA GB10 machines with 128 GB unified memory each (256 GB together), a ConnectX-7 link between them (two 200 Gb/s RoCE rails) and about 400 GB of free disk for the first download. The settings are tuned for that pair only.
- Model: DeepSeek-V4.1-Flash-1017 at 2.9 bits per weight, 196 GiB of weights. DeepSeek is a China-origin model (MIT license).
- Stays on-prem: serving runs on the two machines. The weights download once from Hugging Face during setup. The API listens on the head's link address and has no API key, so limit who can reach it.

## How it works

Two GB10 machines serve one model as a pair; a gateway, a gate and four watchdogs sit around them.

```mermaid
flowchart LR
  subgraph b0["Workstation"]
    gw["Gateway<br/>cluster proxy on 127.0.0.1:8080"]
  end
  subgraph b1["Two GB10 nodes, 128 GB unified memory each"]
    swap["cluster-swap :8010<br/>health, model gate, hold file"]
    rank0["Rank 0: head (DGX Spark)<br/>TensorFold serve, OpenAI API on the link"]
    rank1["Rank 1: worker (Ascent GX10)<br/>other half of every layer"]
    nfs[("Checkpoint on head NVMe<br/>NFSv4 read-only export to the worker")]
    guard["Thermal and memory guards<br/>both nodes: stop at 89 C or < 1 GiB free"]
    keep["Keepalive timer<br/>head only, every 2 min, restarts when cool"]
  end
  client["Agents and chat clients<br/>on the workstation, no key"]
  client ==>|"HTTP /v1"| gw
  gw ==>|"Tailscale, bearer added"| swap
  swap ==>|"model check, then stream"| rank0
  rank0 ==>|"RDMA ring, 2 x 200 Gb/s RoCE"| rank1
  nfs -.->|"NFS volume at /hf"| rank1
  guard -->|"docker stop or kill"| rank0
  guard -->|"docker stop or kill"| rank1
  keep -.->|"start.sh restart"| rank0
```

1. **Gateway.** Agents call `127.0.0.1:8080` with no key; the cluster proxy adds the cluster bearer and forwards to the head over Tailscale.
2. **Gate.** `cluster-swap` on the head answers `/health`, honors a thermal hold file, checks the served model, then streams.
3. **Pair.** Rank 0 on the DGX Spark serves the OpenAI API; rank 1 on the Ascent GX10 holds the other half of every layer. They meet over an RDMA ring on two 200 Gb/s RoCE rails. One rank stops, both stop.
4. **Weights once.** The checkpoint lives on the head and is exported read-only over NFS to the worker.
5. **Guards stop.** Thermal guard at 89 C, memory guards below 1 GiB free. None restarts.
6. **One timer starts.** The keepalive restarts the pair only when both nodes are cool, holds are clear and the restart budget allows.

The engine is TensorFold's native engine running the EXL3 2.9 bpw quantization at TP=2, with a 1,048,576-token context and 8 concurrent streams. Full walkthrough with request path, storage, control loops and memory budget: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Step-by-step build: [BUILD.md](BUILD.md).

## Measured (2026-10-27, full client path)

| Measurement | Result |
| --- | ---: |
| Decode, 1 stream | 96.1 tok/s |
| Decode, 8 streams, aggregate | 327.9 tok/s |
| Cold prefill at 45.3K prompt tokens | 4,322 tok/s |
| Repeat of a 45K-token prompt (prefix reuse) | 0.44 s vs 10.5 s cold |
| Agent traffic over 8.7 h, prompt tokens recomputed | 4.15 % of 76.6M |
| Hottest SoC sensor, 60 s at 8 streams | 70.5 C |

Two changes from the recipe defaults did most of the work: `PARALLEL=8` raised 4-stream throughput 73 %, and `RDMA_NAP_US=2000` cut sustained SoC peak by 6 C at the same speed. Evidence for every row: [docs/evidence/](docs/evidence/).

## Stack

TensorFold native engine (Zig), EXL3 weights, Docker with the NVIDIA runtime, RoCE v2 over ConnectX-7, systemd units, Python and Bash watchdogs.

## Run

You need two GB10 machines prepared as the [upstream recipe](https://github.com/MiaAI-Lab/DeepSeek-v4.1-Flash-1017-2x-DGX-Sparks) describes. Clone it at the pinned commit, apply `recipe/patches/0001-start-port-check-bound-host.patch`, copy `recipe/env` and `recipe/local.sh.example` with your own addresses, then `DRY_RUN=1 ./start.sh`. Step by step: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md). Watchdogs and units: [docs/OPERATIONS.md](docs/OPERATIONS.md).

Published files use `192.0.2.1` (head), `192.0.2.2` (worker) and `user` in place of real addresses and accounts.

## Status and limits

- Output quality of the abliterated overlay against the stock checkpoint has not been measured.
- The thermal guard stopped the pair 9 times between 2026-10-22 and 2026-10-27. Multi-day uptime under these settings is not proven.
- The cluster has since moved between models; this repo records one dated deployment.

## License and credits

Apache License 2.0 for the scripts, units and docs here ([LICENSE](LICENSE), [NOTICE](NOTICE)). The recipe is by Mia's AI Lab, the engine by TensorFold contributors, the model by DeepSeek. Full credits: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md#license-and-credits).
