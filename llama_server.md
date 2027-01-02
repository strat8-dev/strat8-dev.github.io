llama serve \
  -hf unsloth/Qwen3.8-27B-GGUF:Q8_0 \
  --alias qwen3.8-27b \
  -ngl 99 -c 131072 -np 1 \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --jinja \
  --chat-template-kwargs '{"reasoning_effort":"medium"}' \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
  --host 127.0.0.1 --port 8080