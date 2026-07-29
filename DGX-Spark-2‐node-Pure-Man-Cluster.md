# 2-node DGX Spark Pure Man Cluster

Reusable runbook for a temporary **2-node DGX Spark / GX10 cluster** using the **10GbE RJ-45 NIC** instead of the CX-7/QSFP cable.

This is for validation, Ray/vLLM testing, and temporary two-node serving. It is **not** the final NVIDIA-supported high-bandwidth Spark Stacking interconnect. When the CX-7/QSFP cable arrives, redo the interconnect using the official CX-7 path.


---

## 0. Target topology

| Role | Hostname | Wi-Fi / management IP | 10GbE cluster IP | Cluster NIC |
|------|---------:|----------------------:|-----------------:|------------:|
| Node 1 / head | `gx10`   | `192.168.1.6`         | `192.168.100.10` | `enP7s7`    |
| Node 2 / worker | `gx10-2` | `192.168.1.7`         | `192.168.100.11` | `enP7s7`    |

Management stays on Wi-Fi:

```bash
ip route | grep default
```

Expected on both nodes:

```text
default via 192.168.1.1 dev wlP9s9 proto dhcp metric 600
```

Cluster traffic uses the wired 10GbE interface:

```text
enP7s7
```


---

## 1. Identify NICs

Run on both nodes:

```bash
ip -br link
ip -br addr
sudo ethtool enP7s7
```

Expected for the wired NIC:

```text
Speed: 10000Mb/s
Duplex: Full
Link detected: yes
```

Your current mapping:

```text
wlP9s9 = Wi-Fi / management
enP7s7 = 10GbE wired cluster link
docker0 = Docker bridge, ignore
```


---

## 2. Create persistent 10GbE netplan config

Do **not** edit the Wi-Fi NetworkManager netplan file.

Existing Wi-Fi file looked like:

```text
/etc/netplan/90-NM-*.yaml
```

Create a separate high-numbered file:

```text
/etc/netplan/99-temp-10gbe-cluster.yaml
```

### Node 1

```bash
sudo tee /etc/netplan/99-temp-10gbe-cluster.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    enP7s7:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.100.10/24
      mtu: 9000
      optional: true
EOF

sudo chmod 600 /etc/netplan/99-temp-10gbe-cluster.yaml
sudo netplan try
```

### Node 2

```bash
sudo tee /etc/netplan/99-temp-10gbe-cluster.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    enP7s7:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.100.11/24
      mtu: 9000
      optional: true
EOF

sudo chmod 600 /etc/netplan/99-temp-10gbe-cluster.yaml
sudo netplan try
```

Do **not** add gateway, routes, nameservers, or default route on `enP7s7`.


---

## 3. Validate network and MTU

Run on both nodes:

```bash
ip -d link show enP7s7 | grep -E 'mtu|state'
ip -br addr show enP7s7
ip route | grep default
```

Expected:

```text
enP7s7 ... mtu 9000 ... state UP
```

Node 1:

```text
enP7s7 UP 192.168.100.10/24
```

Node 2:

```text
enP7s7 UP 192.168.100.11/24
```

Default route must remain on Wi-Fi:

```text
default via 192.168.1.1 dev wlP9s9
```

### Jumbo-frame test

From node 1:

```bash
ping -M do -s 8972 -c 3 192.168.100.11
```

From node 2:

```bash
ping -M do -s 8972 -c 3 192.168.100.10
```

Expected:

```text
3 packets transmitted, 3 received, 0% packet loss
```

Why `8972`:

```text
8972 ICMP payload + 20 IP header + 8 ICMP header = 9000 MTU
```


---

## 4. Configure passwordless SSH both ways

### On node 1

```bash
ls -l ~/.ssh/id_ed25519.pub
```

If missing:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

Copy key to both nodes:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub technigmaai@192.168.100.10
ssh-copy-id -i ~/.ssh/id_ed25519.pub technigmaai@192.168.100.11
```

### On node 2

```bash
ls -l ~/.ssh/id_ed25519.pub
```

If missing:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

Copy key to both nodes:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub technigmaai@192.168.100.10
ssh-copy-id -i ~/.ssh/id_ed25519.pub technigmaai@192.168.100.11
```

### Validate SSH

From node 1:

```bash
ssh technigmaai@192.168.100.10 hostname
ssh technigmaai@192.168.100.11 hostname
```

Expected:

```text
gx10
gx10-2
```

From node 2:

```bash
ssh technigmaai@192.168.100.10 hostname
ssh technigmaai@192.168.100.11 hostname
```

Expected:

```text
gx10
gx10-2
```


---

## 5. Clone `spark-vllm-docker` on node 1 only

Only clone on the head node.

```bash
cd ~/Development/ai-tools
git clone https://github.com/eugr/spark-vllm-docker.git
cd spark-vllm-docker
```

If already cloned:

```bash
cd ~/Development/ai-tools/spark-vllm-docker
git pull
```

Node 2 does **not** need the repo manually cloned. The scripts operate over SSH and Docker image copy.


---

## 6. Create `.env` for temporary 10GbE cluster

Create on node 1 in the repo root:

```bash
cd ~/Development/ai-tools/spark-vllm-docker

cat > .env <<'EOF'
CLUSTER_NODES=192.168.100.10,192.168.100.11
COPY_HOSTS=192.168.100.11
LOCAL_IP=192.168.100.10
ETH_IF=enP7s7
IB_IF=none
MASTER_PORT=29501
CONTAINER_NAME=vllm_node
CONTAINER_NCCL_SOCKET_IFNAME=enP7s7
CONTAINER_GLOO_SOCKET_IFNAME=enP7s7
CONTAINER_NCCL_IB_DISABLE=1
CONTAINER_NCCL_DEBUG=INFO
EOF
```

Important values:

```text
ETH_IF=enP7s7     # 10GbE cluster NIC
IB_IF=none        # avoids IB/CX autodetection while no QSFP cable exists
NCCL_IB_DISABLE=1 # force NCCL socket path over Ethernet
```


---

## 7. Build/copy Docker image to node 2

For TF5 image:

```bash
./build-and-copy.sh --tf5 -c 192.168.100.11
```

Verify images:

```bash
docker images | grep vllm-node
ssh technigmaai@192.168.100.11 'docker images | grep vllm-node'
```

Expected image:

```text
vllm-node-tf5
```

If using non-TF5 image:

```bash
./build-and-copy.sh -c 192.168.100.11
```


---

## 8. Validate cluster launcher

Run from node 1:

```bash
./launch-cluster.sh \
  --nodes "192.168.100.10,192.168.100.11" \
  --eth-if enP7s7 \
  --ib-if none \
  -t vllm-node-tf5 \
  -e NCCL_SOCKET_IFNAME=enP7s7 \
  -e GLOO_SOCKET_IFNAME=enP7s7 \
  -e NCCL_IB_DISABLE=1 \
  exec nvidia-smi
```

Working output should show:

```text
SSH to 192.168.100.11: OK
Starting Head Node on 192.168.100.10...
Starting Worker Node on 192.168.100.11...
Starting Ray HEAD node...
Starting Ray WORKER node...
Executing command: nvidia-smi
```

The `exec` action starts the cluster, runs the command, then stops it. That is expected.

Shorter version using `.env`:

```bash
./launch-cluster.sh -t vllm-node-tf5 exec nvidia-smi
```

Check Ray:

```bash
./launch-cluster.sh -t vllm-node-tf5 exec ray status
```


---

## 9. Recipe requirements for 2-node vLLM

A recipe that should actually split a model across two nodes must contain these vLLM flags:

```bash
--tensor-parallel-size 2
--distributed-executor-backend ray
```

Without those flags, the recipe may still start under the cluster launcher, but vLLM will not necessarily distribute the model across both nodes.

For temporary 10GbE, either place networking env in `.env` with `CONTAINER_...` prefixes, or include it directly in the recipe env:

```yaml
env:
  NCCL_SOCKET_IFNAME: enP7s7
  GLOO_SOCKET_IFNAME: enP7s7
  NCCL_IB_DISABLE: '1'
  NCCL_DEBUG: INFO
```

Recommended while on 10GbE:

```text
Use 2-node only to validate functionality or if memory requires it.
Do not judge final performance until CX-7/QSFP is installed.
```


---

## 10. Example 2-node recipe skeleton

```yaml
container: vllm-node-tf5
model: your/model-name
name: your-recipe-name
cluster_only: false
recipe_version: '1'
solo_only: false

defaults:
  host: 0.0.0.0
  port: 8000
  gpu_memory_utilization: 0.8
  max_num_seqs: 8
  max_num_batched_tokens: 32768
  max_model_len: 262144
  num_speculative_tokens: 3

env:
  NVIDIA_FORWARD_COMPAT: '1'
  FLASHINFER_DISABLE_VERSION_CHECK: '1'
  TORCH_MATMUL_PRECISION: high
  TRANSFORMERS_OFFLINE: '1'
  HF_HUB_OFFLINE: '1'
  VLLM_HTTP_TIMEOUT_KEEP_ALIVE: '600'
  NCCL_SOCKET_IFNAME: enP7s7
  GLOO_SOCKET_IFNAME: enP7s7
  NCCL_IB_DISABLE: '1'
  NCCL_DEBUG: INFO

mods:
  - mods/fix-qwen3.6-chat-template

command: |
  vllm serve your/model-name \
    --host {host} \
    --port {port} \
    --served-model-name your-served-name \
    --tensor-parallel-size 2 \
    --distributed-executor-backend ray \
    --max-model-len {max_model_len} \
    --max-num-batched-tokens {max_num_batched_tokens} \
    --max-num-seqs {max_num_seqs} \
    --gpu-memory-utilization {gpu_memory_utilization} \
    --dtype auto \
    --trust-remote-code
```


---

## 11. Example: Qwen3.6 27B PrismaSCOUT 2-node recipe

Save as:

```text
recipes/qwen3.6-27b-prismascout-n2.yaml
```

```yaml
container: vllm-node-tf5
model: rdtand/Qwen3.6-27B-PrismaSCOUT-Blackwell-NVFP4-BF16-vllm
name: qwen3.6-27b
cluster_only: false
recipe_version: '1'
solo_only: false
description: rdtand/Qwen3.6-27B-PrismaSCOUT-Blackwell-NVFP4-BF16-vllm + MTP, 2-node TP=2 Ray profile

defaults:
  host: 0.0.0.0
  gpu_memory_utilization: 0.8
  max_num_seqs: 8
  port: 8355
  max_num_batched_tokens: 32768
  max_model_len: 262144
  num_speculative_tokens: 3

env:
  NVIDIA_FORWARD_COMPAT: '1'
  VLLM_MARLIN_USE_ATOMIC_ADD: '1'
  FLASHINFER_DISABLE_VERSION_CHECK: '1'
  TORCH_MATMUL_PRECISION: high
  VLLM_TEST_FORCE_FP8_MARLIN: '1'
  TRANSFORMERS_OFFLINE: '1'
  HF_HUB_OFFLINE: '1'
  VLLM_HTTP_TIMEOUT_KEEP_ALIVE: '600'
  NCCL_SOCKET_IFNAME: enP7s7
  GLOO_SOCKET_IFNAME: enP7s7
  NCCL_IB_DISABLE: '1'
  NCCL_DEBUG: INFO

mods:
  - mods/fix-qwen3.6-chat-template

command: |
  vllm serve rdtand/Qwen3.6-27B-PrismaSCOUT-Blackwell-NVFP4-BF16-vllm \
    --host {host} \
    --port {port} \
    --served-model-name qwen3.6 \
    --language-model-only \
    --tensor-parallel-size 2 \
    --distributed-executor-backend ray \
    --max-model-len {max_model_len} \
    --max-num-batched-tokens {max_num_batched_tokens} \
    --max-num-seqs {max_num_seqs} \
    --gpu-memory-utilization {gpu_memory_utilization} \
    --dtype auto \
    --kv-cache-dtype auto \
    --load-format fastsafetensors \
    --enable-prefix-caching \
    --enable-chunked-prefill \
    --trust-remote-code \
    --quantization compressed-tensors \
    --reasoning-parser qwen3 \
    --enable-auto-tool-choice \
    --tool-call-parser qwen3_coder \
    --optimization-level 3 \
    --performance-mode throughput \
    --default-chat-template-kwargs '{{"preserve_thinking":true}}' \
    --speculative-config '{{"method":"mtp","num_speculative_tokens":{num_speculative_tokens}}}' \
    --override-generation-config '{{"temperature":0.6,"top_p":0.95,"top_k":20,"min_p":0.0,"presence_penalty":0.0,"repetition_penalty":1.0}}'
```


---

## 12. Launch recipe

List recipes:

```bash
./run-recipe.sh --list
```

First run with setup:

```bash
./run-recipe.sh qwen3.6-27b-prismascout-n2 \
  -n 192.168.100.10,192.168.100.11 \
  --setup
```

Future runs without setup:

```bash
./run-recipe.sh qwen3.6-27b-prismascout-n2 \
  -n 192.168.100.10,192.168.100.11
```

If your `run-recipe.sh` version accepts interface flags directly, this is also valid:

```bash
./run-recipe.sh qwen3.6-27b-prismascout-n2 \
  -n 192.168.100.10,192.168.100.11 \
  --eth-if enP7s7 \
  --ib-if none \
  --nccl-debug INFO
```

If interface flags are not accepted by `run-recipe.sh`, rely on `.env`.


---

## 13. Test vLLM endpoint

From node 1 or another machine that can reach node 1:

```bash
curl http://192.168.100.10:8355/v1/models | jq
```

Chat completion test:

```bash
curl http://192.168.100.10:8355/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.6",
    "messages": [
      {"role": "user", "content": "Say hello in one sentence."}
    ],
    "max_tokens": 64
  }' | jq
```

If testing the 35B recipe on port `8000`:

```bash
curl http://192.168.100.10:8000/v1/models | jq
```


---

## 14. Useful diagnostics

Cluster status:

```bash
./launch-cluster.sh -t vllm-node-tf5 status
```

Ray status:

```bash
./launch-cluster.sh -t vllm-node-tf5 exec ray status
```

Environment inside container:

```bash
./launch-cluster.sh -t vllm-node-tf5 exec env | grep -E 'NCCL|GLOO|RAY|VLLM|MASTER|CUDA'
```

GPU inside container:

```bash
./launch-cluster.sh -t vllm-node-tf5 exec nvidia-smi
```

Logs:

```bash
docker logs -f vllm_node
ssh technigmaai@192.168.100.11 'docker logs -f vllm_node'
```

Stop cluster:

```bash
./launch-cluster.sh -t vllm-node-tf5 stop
```


---

## 15. Rollback temporary 10GbE cluster config

On both nodes:

```bash
sudo rm /etc/netplan/99-temp-10gbe-cluster.yaml
sudo netplan try
```

Then verify:

```bash
ip -br addr show enP7s7
ip route | grep default
```

Expected:

```text
enP7s7 UP                 # no 192.168.100.x address
default via 192.168.1.1 dev wlP9s9
```

Do **not** remove or edit the Wi-Fi `90-NM-*.yaml` file unless you intentionally want to change Wi-Fi.


---

## 16. When CX-7/QSFP cable arrives

Replace the temporary 10GbE assumptions:

```text
ETH_IF=enP7s7
IB_IF=none
NCCL_IB_DISABLE=1
```

with the official NVIDIA Spark Stacking/CX-7 configuration.

At that point:

```text
- Use the CX-7/QSFP interface discovered by NVIDIA tooling.
- Remove temporary enP7s7 cluster IPs if no longer needed.
- Enable proper high-bandwidth interconnect settings.
- Re-test jumbo MTU and NCCL/Ray/vLLM.
```

Do not judge two-node tensor-parallel performance based on the temporary 10GbE link.