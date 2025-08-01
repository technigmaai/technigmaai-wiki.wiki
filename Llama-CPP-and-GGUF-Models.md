# Qwen3-30B-A3B Family
## Qwen3-Coder-30B-A3B-Instruct

* Unsloth suggests using `temperature=0.7`, `top_p=0.8`, `top_k=20`, `repetition_penalty=1.05` llama.cpp default turns it off, but to reduce repetitions, you can use this `presence_penalty = 0.0 to 2.0`)

`./llama-server
  -m ~/Development/Models/unsloth/Qwen3-Coder-30B-A3B-Instruct-UD-Q8_K_XL.gguf
  --alias "unsloth/Qwen3-Coder-30B-A3B-Instruct"
  --host 0.0.0.0 --port 8081 --api-key your_api_key
  --jinja --chat-template-file ~/Development/Models/unsloth/Qwen3-Coder-30B-A3B-Instruct-chat_template.jinja
  --temp 0.7 --top-p 0.80 --top-k 20 --repeat-penalty 1.05 --presence-penalty 1.5 --min-p 0.0
  --ctx-size 262144 --timeout 1800 --threads -1
  -ngl 99 --flash-attn --no-mmap --mlock --swa-full`


## Qwen3-30B-A3B-Instruct-2507

* Unsloth suggests using `temperature=0.7`, `top_p=0.8`, `top_k=20`, `repetition_penalty=1.05` llama.cpp default turns it off, but to reduce repetitions, you can use this `presence_penalty = 0.0 to 2.0`)

`./llama-server
  -m ~/Development/Models/unsloth/Qwen3-30B-A3B-Instruct-2507-UD-Q8_K_XL.gguf
  --alias "unsloth/Qwen3-30B-A3B-Instruct-2507"
  --host 0.0.0.0 --port 8081 --api-key your_api_key
  --temp 0.7 --top-p 0.80 --top-k 20 --repeat-penalty 1.05 --presence-penalty 1.5 --min-p 0.0
  --ctx-size 262144 --timeout 1800 --threads -1
  -ngl 99 --flash-attn --no-mmap --mlock --swa-full`


## Qwen3-30B-A3B-Thinking-2507

* Unsloth suggests using `temperature=0.6`, `top_p=0.95`, `top_k=20`, `repetition_penalty=1.05` llama.cpp default turns it off, but to reduce repetitions, you can use this `presence_penalty = 0.0 to 2.0`)

`./llama-server
  -m ~/Development/Models/unsloth/Qwen3-30B-A3B-Thinking-2507-UD-Q8_K_XL.gguf
  --alias "unsloth/Qwen3-30B-A3B-Thinking-2507"
  --host 0.0.0.0 --port 8081 --api-key your_api_key
  --jinja --chat-template-file ~/Development/Models/unsloth/Qwen3-30B-A3B-Thinking-2507-chat_template.jinja
  --temp 0.6 --top-p 0.95 --top-k 20 --repeat-penalty 1.05 --presence-penalty 1.5 --min-p 0.0
  --ctx-size 262144 --timeout 1800 --threads -1
  -ngl 99 --flash-attn --no-mmap --mlock --swa-full
  --reasoning-budget -1 --reasoning-format none`

## Citations
[Qwen3 2507 (https://docs.unsloth.ai/basics/qwen3-2507)](https://docs.unsloth.ai/basics/qwen3-2507)