# vLLM Local Inference (Podman Quadlets + AMD ROCm)

Personal homelab setup for running local LLM inference with **vLLM** on an **AMD ROCm** GPU, managed declaratively via **Podman Quadlets** (`systemd`).

## Stack & Files

All service definitions live under [`quadlets/`](quadlets/):

| File | Purpose |
| :--- | :--- |
| [`quadlets/vllm.network`](quadlets/vllm.network) | Dedicated bridge network (`10.89.0.0/24`) for vLLM and companion tools. |
| [`quadlets/vllm-hf-cache.volume`](quadlets/vllm-hf-cache.volume) | Persistent Podman volume mounted at `/root/.cache/huggingface` to cache model weights across restarts. |
| [`quadlets/vllm.container`](quadlets/vllm.container) | vLLM ROCm container exposing an OpenAI-compatible API on port `8000`, passing `/dev/kfd` and `/dev/dri` with `8 GB` shared memory (`ShmSize=8g`). |

### Current Configuration (`vllm.container`)

- **Image:** `docker.io/rocm/vllm:rocm7.13.0_gfx120X-all_ubuntu24.04_py3.13_pytorch_2.10.0_vllm_0.19.1`
- **Model:** `RedHatAI/Qwen2.5-7B-Instruct-FP8-dynamic`
- **Flags:** `--host 0.0.0.0 --port 8000 --gpu-memory-utilization 0.85 --max-model-len 8192`

## Test Hardware

- **GPU:** AMD Radeon RX 9070 XT
- **CPU:** Intel Core i5-13600KF
- **RAM:** 32 GB DDR5 (6000 MT/s)

## Usage

Copy the Quadlet unit files to your systemd Quadlet directory (for example, `~/.config/containers/systemd/` for rootless or `/etc/containers/systemd/` for system-wide) and reload systemd:

```bash
# Example (rootless user units)
mkdir -p ~/.config/containers/systemd
cp quadlets/* ~/.config/containers/systemd/

systemctl --user daemon-reload
systemctl --user start vllm.service
systemctl --user status vllm.service
```

> Make sure your user belongs to the `video` and `render` groups so the container can access `/dev/kfd` and `/dev/dri` via `GroupAdd=keep-groups`.
