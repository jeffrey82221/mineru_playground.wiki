# 研究主題：

```
mineru-kit models download --tier standard \
        --small-backend torch \
        --vlm-engine vllm \
        -s huggingface"
```

--tier
    決定要準備哪一類解析能力所需的模型
    basic    → 小模型
    standard → 小模型 + VLM

--small-backend
    決定小模型使用哪一套格式／模型包
    torch → MinerU-4_models_torch
    onnx  → MinerU-4_models_onnx

--vlm-engine
    決定本地 VLM 使用的推論引擎及對應權重形式
    vllm / lmdeploy → VLM 原始權重
    llama-cpp      → GGUF / mmproj

# 如何加入指令讓 docker build 的時候可以呈現出 mineru-kit models download 下載的檔案。

Dockerfile 改成用以下指令進行 download 
```bash
RUN PYTHONUNBUFFERED=1 \
    HF_HUB_DISABLE_PROGRESS_BARS=0 \
    mineru-kit models download \
      --tier standard \
      --small-backend torch \
      --vlm-engine vllm \
      -s huggingface
```

以下指令可以呈現 progress
```bash
docker build \
  --progress=plain \
  -t mineru:4 \
  -f docker/global/Dockerfile \
  .
```
# 下載了什麼？到哪裡？


# --tier 給不同的值，下載的東西會有什麼差異？分別下載哪些 hugging face 的模型檔

| 下載參數            | --small-backend | --vlm-engine | 會下載的 Hugging Face repository                                            |
| --------------- | --------------- | ------------ | ----------------------------------------------------------------------- |
| --tier basic    | torch           | 不影響模型清單      | opendatalab/MinerU-4_models_torch                                       |
| --tier basic    | onnx            | 不影響模型清單      | opendatalab/MinerU-4_models_onnx                                        |
| --tier standard | torch           | vllm         | opendatalab/MinerU-4_models_torch ＋ opendatalab/MinerU2.5-Pro-2605-1.2B |
| --tier standard | onnx            | vllm         | opendatalab/MinerU-4_models_onnx ＋ opendatalab/MinerU2.5-Pro-2605-1.2B  |
| --tier standard | torch 或 onnx    | llama-cpp    | 對應小模型包 ＋ jinzhenj/MinerU2.5-Pro-2605-1.2B-GGUF                          |

## MinerU-4_models_torch

```
MinerU-4_models_torch/
├── Layout/
│   └── PP-DocLayoutV2/
│       ├── config.json
│       ├── inference.yml
│       ├── model.safetensors
│       └── preprocessor_config.json
├── MFR/
│   └── pp_formulanet_plus_m/
│       ├── PP-FormulaNet_plus-M.pth
│       └── PP-FormulaNet_plus-M_inference.yml
├── OCR/
│   └── paddleocr/
│       ├── ch_PP-OCRv6_small_rec_infer.safetensors
│       ├── ch_PP-OCRv6_tiny_det_infer.safetensors
│       └── seal_PP-OCRv4_det_infer.pth
└── Table/
    ├── PP-LCNet_x1_0_table_cls.onnx
    ├── slanet-plus.onnx
    └── unet.onnx
```
## [opendatalab/MinerU2.5-Pro-2605-1.2B](https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B/tree/main)

```
MinerU2.5-Pro-2605-1.2B/
├── .gitattributes
├── README.md
├── added_tokens.json
├── chat_template.jinja
├── config.json
├── generation_config.json
├── merges.txt
├── model.safetensors
├── preprocessor_config.json
├── special_tokens_map.json
├── tokenizer.json
├── tokenizer_config.json
└── vocab.json
```

# 這個指令會把模型檔放到這個 docker image os file system 的哪裡？ 哪個路徑底下


```
/root/.mineru/models/
│
├── MinerU-4_models_torch/              # 小模型：pipeline 使用
│   ├── Layout/
│   ├── MFR/
│   ├── OCR/
│   └── Table/
│
└── MinerU2.5-Pro-2605-1.2B/            # VLM：vLLM 使用
    ├── model.safetensors
    ├── config.json
    ├── tokenizer.json
    └── ...

```



```bash
docker run --rm \
  --entrypoint mineru-kit \
  mineru:4 \
  models show \
    --small-backend torch \
    --vlm-engine vllm
Config: /root/.mineru/config.yaml
Config exists: false
MINERU_MODEL_SOURCE=(unset)
model.base_dir: /root/.mineru/models
model.base_dir.source: default
model.source: auto
model.source.source: default
model.small_backend: torch
model.small_backend.source: env
model.vlm.engine: vllm
model.vlm.engine.source: env
Effective small backend: torch
Effective VLM engine: vllm
Repos:
  MinerU-4_models_torch: ready (/root/.mineru/models/MinerU-4_models_torch)
  MinerU-4_models_onnx: missing (/root/.mineru/models/MinerU-4_models_onnx)
  MinerU2.5-Pro-2605-1.2B: ready (/root/.mineru/models/MinerU2.5-Pro-2605-1.2B)
  MinerU2.5-Pro-2605-1.2B-GGUF: missing 
(/root/.mineru/models/MinerU2.5-Pro-2605-1.2B-GGUF)
Model tiers:
  basic: MinerU-4_models_torch
  standard: MinerU-4_models_torch, MinerU2.5-Pro-2605-1.2B
```