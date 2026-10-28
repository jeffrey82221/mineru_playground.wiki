有找到。最符合你需求的是 MinerU 官方的 4.0 Dockerfile：它會在 build 階段安裝 MinerU、下載模型，建好後就能執行文件解析，不需要你自己再組一套依賴。[1]

但先釐清名稱：你要的「傳統 pipeline、只用 OCR／版面／表格／公式模型、不使用 VLM」路徑，在 MinerU 4.0 應使用基礎解析 **`basic`**；不要再沿用 3.x 的 `mineru[pipeline]` 安裝方式。[2][3]

## 1. 找到的官方文件與 Dockerfile

| 資源 | 連結與用途 |
|---|---|
| 官方 Docker 部署文件 | [Docker Deployment — MinerU 4.0 / NVIDIA](https://opendatalab.github.io/MinerU/quick_start/docker_deployment/)：包含 build、啟動與 Compose 操作。[4] |
| 官方 Dockerfile：Hugging Face | [docker/global/Dockerfile](https://github.com/opendatalab/MinerU/blob/master/docker/global/Dockerfile)：安裝 MinerU 並預先下載模型。[1] |
| 官方 Dockerfile：ModelScope | [docker/china/Dockerfile](https://github.com/opendatalab/MinerU/blob/master/docker/china/Dockerfile)：官方文件指出，此版本改用 ModelScope 下載模型。[4] |
| 官方 Docker Compose | [docker/compose.yaml](https://github.com/opendatalab/MinerU/blob/master/docker/compose.yaml)：包含 API、WebUI、Router、VLM server。[5] |
| 模型下載與離線設定 | [Model Downloads and Configuration](https://opendatalab.github.io/MinerU/usage/model_source/)：下載、驗證及 `local` 模式設定。[6] |

這裡要區分：「現成 Dockerfile」已找到；但在本次查到的官方文件中，部署流程是自行 `docker build`，不是直接拉取已確認版本、模型都已打包好的官方 MinerU 4.0 image。因此我不會提供未驗證的 `docker pull ...:4.0` 給你。[4]

## 2. 官方 Dockerfile 的實際內容與限制

目前官方主線 Dockerfile 的核心組合是：[1]

```dockerfile
FROM vllm/vllm-openai:v0.21.0

RUN apt-get update && \
    apt-get install -y libgl1 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN python3 -m pip install -U 'mineru[torch]>=4.0,<5' \
        --break-system-packages && \
    python3 -m pip cache purge

ENV MINERU_MODEL_SMALL_BACKEND=torch \
    MINERU_MODEL_VLM_ENGINE=vllm

RUN /bin/bash -c \
    "mineru-kit models download --tier standard \
        --small-backend torch \
        --vlm-engine vllm \
        -s huggingface"

ENTRYPOINT ["/bin/bash", "-c", "export MINERU_MODEL_SOURCE=local && exec \"$@\"", "--"]
```

上面省略了官方註解，保留主要指令。這份 image 預設準備的是 Torch 小模型加 vLLM 模型，也就是可供 `standard` 使用的完整配置；不是專門精簡過的 pipeline-only image。[1]

因此：

- 想最快用官方現成方案跑起來：直接 build 官方 Dockerfile，再指定 `--tier basic`。
- 只需要 pipeline、不想下載 VLM 權重：把 Dockerfile 的模型下載 tier 改成 `basic`。
- 想連 vLLM、CUDA 的體積一起移除：需要另外做 CPU／ONNX Dockerfile；官方目前這份通用 Docker 部署文件仍以 NVIDIA 為目標。[4][6]

## 3. 直接用官方 Dockerfile 執行 pipeline 路徑

### 步驟一：下載並建立 image

以下使用官方 NVIDIA／Torch 路線，主機需有相容的 NVIDIA GPU、驅動及容器 GPU 環境。官方預設 base image 使用 CUDA 13.0；Dockerfile 也有註解的 CUDA 12.9 替代版本。[4]

```bash
git clone https://github.com/opendatalab/MinerU.git
cd MinerU

docker build \
  -t mineru:4 \
  -f docker/global/Dockerfile \
  .
```

確認實際安裝版本：

```bash
docker run --rm mineru:4 \
  python3 -c \
  'from importlib.metadata import version; print(version("mineru"))'
```

注意：`mineru:4` 是你本機的 image tag，不是版本鎖定。官方 Dockerfile 使用 `>=4.0,<5`，之後重建可能安裝不同的 4.x 版本。[4]

### 步驟二：驗證 pipeline 需要的模型

`basic` 只需要所選的小模型 bundle，不需要 VLM 權重。官方的 `models verify` 檢查模型檔案是否完整，但不等同於推論測試。[4][6]

```bash
docker run --rm mineru:4 \
  mineru-kit models verify \
    --tier basic \
    --small-backend torch
```

### 步驟三：實際解析 PDF

以下掛載目前目錄，把 `document.pdf` 解析成 Markdown：

```bash
docker run --rm \
  --gpus all \
  --ipc=host \
  -v "$PWD":/work \
  mineru:4 \
  mineru-kit parse /work/document.pdf \
    -o /work/document.md \
    --tier basic
```

這裡決定走哪種解析路徑的是 `--tier basic`；`MINERU_MODEL_SMALL_BACKEND=torch` 則決定小模型使用哪個推論 backend。兩者是不同層級的設定。[2][6]

## 4. 如果你要的是 pipeline API

使用同一個 image，以 `basic` 能力啟動 API：

```bash
docker run -d \
  --name mineru-basic-api \
  --restart unless-stopped \
  --gpus all \
  --ipc=host \
  -p 127.0.0.1:8000:8000 \
  mineru:4 \
  mineru-kit api-server \
    --host 0.0.0.0 \
    --port 8000 \
    --tier basic
```

這是以官方 API 容器啟動方式為基礎，明確選用 `basic`，並將主機端 port 限制在 localhost；若需要其他機器存取，再配合你的反向代理或網路存取控制開放。[5][7]

檢查服務與能力：

```bash
docker logs -f mineru-basic-api

curl -fsS http://127.0.0.1:8000/v1/health
curl -fsS http://127.0.0.1:8000/v1/tiers
```

4.0 的文件解析 API 與 vLLM 的 OpenAI-compatible API 不同：文件解析服務是這裡的 port 8000，不能把 VLM server 的 port 30000 當成文件解析 API。[2][4]

## 5. 只跑 pipeline：官方 Dockerfile 建議改哪裡？

如果你確定這個 image 不會跑 `standard`／`advanced`，建議在官方 Dockerfile 中只替換模型下載那一段：

```dockerfile
# 原本下載 standard 所需的小模型 + VLM 權重：
# RUN /bin/bash -c "mineru-kit models download --tier standard --small-backend torch --vlm-engine vllm -s huggingface"

# 改為只下載 basic 所需的 Torch 小模型：
RUN mineru-kit models download \
      --tier basic \
      --small-backend torch \
      --source huggingface \
    && mineru-kit models verify \
      --tier basic \
      --small-backend torch
```

這個修改依據官方模型管理方式：`basic` 不需要 VLM，下載時明確指定 `torch` 可避免在沒有 GPU 的 build 主機上選錯模型 bundle。[6]

但這只省掉 VLM 權重下載，不會移除 base image 內的 vLLM、Torch 或 CUDA。若你當前目標是「先找到官方現成 Dockerfile，可靠地跑起 pipeline」，我建議先採這個小幅修改版本；不用再把你先前研究的 vLLM 0.28／0.29 相容性問題帶進來，因為 `basic` 路徑本身不使用 VLM。[1][3]

來源
[1] MinerU/docker/global/Dockerfile at master · opendatalab/MinerU https://github.com/opendatalab/MinerU/blob/master/docker/global/Dockerfile
[2] Migration to 4.0 - MinerU https://opendatalab.github.io/MinerU/reference/migration_4/
[3] Tiers and Runtimes - MinerU https://opendatalab.github.io/MinerU/usage/tiers/
[4] Docker Deployment (MinerU 4.0 / NVIDIA) https://opendatalab.github.io/MinerU/quick_start/docker_deployment/
[5] MinerU/docker/compose.yaml at master https://github.com/opendatalab/MinerU/blob/master/docker/compose.yaml
[6] Model Source - MinerU https://opendatalab.github.io/MinerU/usage/model_source/
[7] GitHub - opendatalab/MinerU: Transforms complex documents like... https://github.com/opendatalab/MinerU
[8] docker离线部署后，会访问外部网络导致解析失败，如何修改配置解决 https://github.com/opendatalab/MinerU/issues/1867
[9] docker部署MinerU web api - 稀土掘金 https://juejin.cn/post/7498555333598756903
[10] Vastai/MinerU: fork: https://github.com/opendatalab/MinerU ... - GitHub https://github.com/Vastai/MinerU
[11] lm_tool/MinerU - Gitee https://gitee.com/lm_tool/MinerU/blob/master/README.md
[12] lpdswing/mineru-web-frontend - Docker Image https://hub.docker.com/r/lpdswing/mineru-web-frontend
[13] MinerU 快速上手：从环境选型到CLI、Docker 部署与解析命令实操 https://blog.csdn.net/gitblog_00956/article/details/160278389
[14] MinerU 系列教程第十六课：Docker 容器化部署实战 - CSDN博客 https://blog.csdn.net/weixin_43674738/article/details/160356514
[15] MinerU API生产环境实战：从Docker部署到性能调优全记录（含模型 ... https://blog.csdn.net/jj890/article/details/154806387
[16] 希望可以提供V4的所有minerU的FastAPI接口       · Issue #1905 - GitHub https://github.com/opendatalab/MinerU/issues/1905
[17] OpenDataLab MinerU是否支持Docker？容器化部署完整教程 https://blog.csdn.net/weixin_42591908/article/details/157641771
[18] Docker+MinerU+Dify处理pdf等文档（已更新同步建立本地知识库内容 ... https://blog.csdn.net/AlexOasis/article/details/147956684
[19] 在docker 通过API模式启动生成，显示生成成功了，但是output没有 ... https://github.com/opendatalab/MinerU/discussions/4601
[20] OpenDataLab MinerU是否支持Docker？容器化部署完整教程 https://devpress.csdn.net/awstech/6a9218022b83d06f0ec816d9.html
[21] alexsuntop/mineru - Docker Image https://hub.docker.com/r/alexsuntop/mineru/tags
[22] Support MinerU 4.x V1 API in the built-in MinerU document loader ... https://github.com/open-webui/open-webui/discussions/32324
[23] Advanced CLI Parameters - MinerU https://opendatalab.github.io/MinerU/usage/advanced_cli_parameters/
[24] Legacy Platforms (MinerU <4) https://opendatalab.github.io/MinerU/usage/compatibility/
[25] MinerU 4.0 https://opendatalab.github.io/MinerU/
[26] Changelog - MinerU https://opendatalab.github.io/MinerU/reference/changelog/
[27] Usage - MinerU https://opendatalab.github.io/MinerU/usage/
[28] Mineru (opendatalab/mineru) - Context7 https://context7.com/opendatalab/mineru
[29] Docker 部署MinerU 教程：打造你的本地PDF 智能处理中心 https://blog.xuanyuan.me/archives/2057
[30] MinerU 4.0 功能与Docker 部署实践 - 超级智能新闻 https://news.si163.com/story/bebb90f8-1f45-4a6f-9c79-8742bd2f0357
[31] MinerU是一款将PDF转化为机器可读格式的工具（如markdown - Gitee http://111.21.101.118:8088/myhloli/MinerU?skip_mobile=true
[32] MinerU Docker 部署指南：PDF 结构化解析服务实践 - 稀土掘金 https://juejin.cn/post/7589553649132814345
