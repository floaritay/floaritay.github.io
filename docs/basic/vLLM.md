# 目录


---
# 介绍
vLLM 用于 LLM 推理和服务

https://docs.vllm.ai/en/latest/usage/

# 安装
vLLM 是一个 Python 库，它还包含预编译的 C++ 和 CUDA (12.1) 二进制文件。

要求
- 操作系统：Linux
- Python: 3.8 – 3.12
- GPU: 计算能力 7.0 或更高（例如，V100、T4、RTX20xx、A100、L4、H100 等）

```shell
$ conda create -n myenv python=3.10 -y
$ conda activate myenv
$ pip install vllm
```
使用 conda 或 uv 来创建和管理 Python 环境，但建议使用 pip 来安装 vLLM

vLLM 默认从 HuggingFace 下载模型。如果使用来自 ModelScope 的模型，设置环境变量：
```shell
export VLLM_USE_MODELSCOPE=True
```
推荐单独下载模型，然后使用模型的本地路径。

## 其他安装


# Docker 部署
vLLM 提供了一个用于部署的官方 Docker 镜像。
```shell
docker run --runtime nvidia --gpus all \
    -v ~/.cache/huggingface:/root/.cache/huggingface \
    --env "HUGGING_FACE_HUB_TOKEN=<secret>" \
    -p 8000:8000 \
    --ipc=host \
    vllm/vllm-openai:latest \
    --model mistralai/Mistral-7B-v0.1
```

也可以通过 Dockerfile 从源代码编译成镜像。
```shell
DOCKER_BUILDKIT=1 docker build . --target vllm-openai --tag vllm/vllm-openai # optionally specifies: --build-arg max_jobs=8 --build-arg nvcc_threads=2
```
运行 vLLM：
```shell
docker run --runtime nvidia --gpus all \
    -v ~/.cache/huggingface:/root/.cache/huggingface \
    -p 8000:8000 \
    --env "HUGGING_FACE_HUB_TOKEN=<secret>" \
    vllm/vllm-openai <args...>
```

# 离线批处理


```python
from vllm import LLM,SamplingParams

prompts = [
    "Hello, my name is",
    "The president of the United States is",
    "The capital of France is",
    "The future of AI is",
]
sampling_params = SamplingParams(temperature=0.8, top_p=0.95) # 采样温度设置为 0.8，核采样概率设置为 0.95

llm = LLM(model="facebook/opt-125m")

outputs = llm.generate(prompts, sampling_params) # 将输入提示添加到 vLLM 引擎的等待队列中，并执行 vLLM 引擎以高吞吐量生成输出。

for output in outputs:
    prompt = output.prompt
    generated_text = output.outputs[0].text
    print(f"Prompt: {prompt!r}, Generated text: {generated_text!r}")
```

# OpenAI兼容服务器
默认情况下，在 http://localhost:8000 上启动服务器。可以使用 --host 和 --port 参数指定地址。该服务器目前一次只托管一个模型，并实现了**列出模型**、**创建聊天完成**和**创建完成**端点。

```shell
# 启动服务器
vllm serve facebook/opt-125m

# 默认情况下，服务器使用存储在分词器中的预定义聊天模板。可以使用 --chat-template 参数覆盖此模板
vllm serve facebook/opt-125m --chat-template ./examples/template_chatml.jinja

# 此服务器可以使用与 OpenAI API 相同的格式进行查询。例如，列出模型
curl http://localhost:8000/v1/models

curl http://localhost:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "facebook/opt-125m",
        "prompt": "San Francisco is a",
        "max_tokens": 7,
        "temperature": 0
    }'

curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "facebook/opt-125m",
        "messages": [
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "Who won the world series in 2020?"}
        ]
    }'
```



## 额外参数

## 聊天模板
使语言模型支持聊天协议，vLLM 要求模型在其分词器配置中包含一个聊天模板。聊天模板是一个 Jinja2 模板，它指定了角色、消息和其他聊天特定令牌如何在输入中编码。

把 OpenAI 格式的聊天消息列表（{"role": "system", "content": ...} 这样的多轮对话）渲染成模型能读的纯文本 prompt。不同的模型家族有不同的格式约定。

有些模型（尤其是继续预训练的 base 模型、量化版、本地微调导出）的 tokenizer_config.json 里没有 chat_template 字段。这时启动 vllm serve 会报 warning，甚至 chat 接口直接报错/行为异常。

## 工具调用
默认情况下，vLLM 仅在聊天完成 API 中支持命名函数调用。它使用 Outlines 来实现这一点(Outlines 只保证输出格式合法，不保证参数值填得对)，因此默认情况下已启用，并且可以与任何支持的模型一起使用。

要使用命名函数，需要在聊天完成请求的 tools 参数中定义函数，并在聊天完成请求的 tool_choice 参数中指定其中一个工具的 name

```shell
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-7B-Instruct",
    "messages": [
      {"role": "user", "content": "北京今天天气怎么样？"}
    ],
    "tools": [
      {
        "type": "function",
        "function": {
          "name": "get_weather",
          "description": "查询指定城市的天气",
          "parameters": {
            "type": "object",
            "properties": {
              "city": {"type": "string", "description": "城市名"},
              "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["city"]
          }
        }
      }
    ],
    "tool_choice": "get_weather"
  }'
```


```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")

tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查询指定城市的天气",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["city"]
        }
    }
}]

resp = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[{"role": "user", "content": "北京今天天气怎么样？"}],
    tools=tools,
    tool_choice="get_weather",   # 指定工具名，启用 Outlines 结构化输出。
)

msg = resp.choices[0].message
print(msg.tool_calls)
# 输出类似：ChatCompletionMessageToolCall(
#   function=Function(arguments='{"city": "北京", "unit": "celsius"}', name='get_weather')
# )
```

自动工具调用：和上一个（指定工具名 + Outlines 强制格式）不同，这个是让模型自己判断要不要调工具、调哪个工具、参数是什么，然后 vLLM 在服务端把模型输出解析成结构化 tool_calls 返回。

要启用此功能，应该设置以下标志：

--enable-auto-tool-choice – **必选** 自动工具选择。

--tool-call-parser – 选择要使用的工具解析器 - 目前为 hermes 或 mistral。

--chat-template – **可选** 用于自动工具选择。Hermes 和 Mistral 模型在其 tokenizer_config.json 文件中具有与工具兼容的聊天模板，但可以指定自定义模板。如果你的模型在 tokenizer_config.json 中配置了特定于工具使用的聊天模板，则可以将此参数设置为 tool_use。在这种情况下，它将根据 transformers 规范使用。


```python
resp = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[{"role": "user", "content": "北京今天天气怎么样？"}],
    tools=tools,
    tool_choice="get_weather",   # 模型自己决定是否调用、调用哪个
)
```

## 配置文件
serve 模块还可以从 yaml 格式的配置文件中接受参数。yaml 中的参数必须使用此处概述的 参数长格式 指定：

```yaml
# config.yaml

host: "127.0.0.1"
port: 6379
uvicorn-log-level: "info"
```
```shell
$ vllm serve SOME_MODEL --config config.yaml
```
注意：如果使用命令行和配置文件提供参数，则命令行中的值将优先。优先级顺序为：命令行 > 配置文件值 > 默认值。

# 分布式推理
- 单 GPU（无分布式推理）：
- 单节点多 GPU（张量并行推理）：模型大，无法放入单个 GPU，但它可以放入具有多个 GPU 的单个节点，用张量并行。张量并行大小是使用的 GPU 数量。
- 多节点多 GPU（张量并行加流水线并行推理）：模型太大，无法容纳在一个节点中（一台机器能插的 GPU 数量是有上限），用张量并行和流水线并行。张量并行大小是每个节点中使用的 GPU 数量，流水线并行大小是节点数量。

并行：
- 张量并行（TP）：把每一层的计算切开，多卡频繁交换中间结果，通信量大，必须在同一节点内（NVLink 带宽高）；
- 流水线并行（PP）：按层切，节点间只在层与层的交界处传一次激活值，通信量小，可以跨节点容忍慢网络。

PagedAttention（分页注意力）：
- vLLM 把 KV cache 切成固定大小的"块"（block/page）来管理，默认一块装 16 个 token 的 KV；
- 启动时 vLLM 先加载模型权重、预留激活内存，剩下的显存全部划给 KV cache 块池；
- 日志里的 # GPU blocks: 790 就是：池子里一共能划出 790 个块。790 块 × 16 token/块 ≈ 12,640 token。如果每个请求平均用 2,000 token 的 KV，大约能同时服务 6 个请求；
一个请求想跑 32K 长上下文，790 块根本不够，会直接 OOM 或拒绝。
- 模型权重占的显存是固定的、好算的，弹性的部分是 KV cache——它决定吞吐量和并发度。所以用这个数快速判断"这套配置够不够用"。

vLLM使用 Ray 或 Python 原生多进程来管理分布式运行。在单节点部署时可以使用多进程，多节点推理目前需要 Ray。

## 单节点多 GPU
运行多 GPU 服务需在启动服务器时传入 --tensor-parallel-size 参数，如4个GPU
```shell
vllm serve facebook/opt-13b \
    --tensor-parallel-size 4
```


```python
from vllm import LLM
llm = LLM("facebook/opt-13b", tensor_parallel_size=4) 
output = llm.generate("San Franciso is a")
```

## 多节点多 GPU
如果单节点没有足够的 GPU 来容纳模型，可以使用多节点运行模型。需要确保所有节点上的执行环境相同，包括模型路径和 Python 环境。推荐使用 Docker 镜像来确保相同的环境，并通过将它们映射到相同的 Docker 配置中来隐藏主机机器的异构性。

第一步是启动容器并将它们组织成一个集群。[启动脚本](https://github.com/vllm-project/vllm/tree/main/examples/run_cluster.sh)

选择一个节点作为头节点，并运行以下命令：
```shell
bash run_cluster.sh \
    vllm/vllm-openai \
    ip_of_head_node \
    --head \
    /path/to/the/huggingface/home/in/this/node
```
在其余工作节点上，运行以下命令：
```shell
bash run_cluster.sh \
    vllm/vllm-openai \
    ip_of_head_node \
    --worker \
    /path/to/the/huggingface/home/in/this/node
```
然后将获得一个容器的 Ray 集群。

注意
- 需要保持运行这些命令的 shell 处于活动状态以维持集群。任何 shell 断开连接都会终止集群。
- 参数 ip_of_head_node 应该是头节点的 IP 地址，所有工作节点都可以访问该地址。

在任何节点上，使用 `docker exec -it node /bin/bash` 进入容器，执行 `ray status` 检查 Ray 集群的状态。应该看到正确数量的节点和 GPU。

之后，在任何节点上，可以像往常一样使用 vLLM，就像你拥有一个节点上的所有 GPU 一样。常见的做法是将张量并行大小设置为每个节点的 GPU 数量，并将管道并行大小设置为节点数量。
```shell
vllm serve /path/to/the/model/in/the/container \
    --tensor-parallel-size 8 \
    --pipeline-parallel-size 2
```
也可以在没有管道并行的情况下使用张量并行，只需将张量并行大小设置为集群中的 GPU 数量。
```shell
vllm serve /path/to/the/model/in/the/container \
--tensor-parallel-size 16
```
为了使张量并行高效，应该确保节点之间的通信效率，如使用高速网络卡，如 InfiniBand。为了正确设置集群以使用 InfiniBand，请在 run_cluster.sh 脚本中添加额外的参数，例如 –privileged -e NCCL_IB_HCA=mlx5。确认 InfiniBand 是否正常工作的一种方法是使用 NCCL_DEBUG=TRACE 环境变量运行 vLLM，例如 NCCL_DEBUG=TRACE vllm serve …，并检查日志以获取 NCCL 版本和使用的网络。如果在日志中找到 [send] via NET/Socket，则表示 NCCL 使用原始 TCP Socket，这对于跨节点张量并行效率不高。如果在日志中找到 [send] via NET/IB/GDRDMA，则表示 NCCL 使用带有 GPU-Direct RDMA 的 InfiniBand，这很有效。

# LoRA适配器
vLLM 对 LoRA 的支持思路是：加载基座模型时开启 LoRA 功能，运行时可以动态挂载/切换多个 LoRA adapter，所有请求共享同一个基座，各用各的 adapter。不做合并（merge），LoRA 权重单独存放在显存里，按需激活。

在启动服务器时使用 --lora-modules {name}={path} {name}={path} 来指定每个 LoRA 模块，同时接受所有其他 LoRA 配置参数（max_loras、max_lora_rank、max_cpu_loras 等）：
```shell
vllm serve meta-llama/Llama-2-7b-hf \
    --enable-lora \
    --max-loras 4 \ 
    # 一个 batch 里同时激活的 LoRA 数量上限（影响吞吐，也影响显存）
    --max-lora-rank 64 \
    # 支持的 LoRA rank 上限，必须 ≥ 你 adapter 的实际 rank
    --max-num-seqs 256
    # 并发序列数，多 LoRA 场景要调大才能发挥多 adapter 并发的优势
    --lora-modules sql-lora=/path/to/sql-lora
    # 预注册，也可以不加，后面动态加载
```

请求示例(model 字段写成注册的名字)
```shell
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sql-lora",
    "messages": [{"role": "user", "content": "查询所有订单表..."}]
  }'
```
动态加载
```shell
curl -X POST http://localhost:8000/v1/load_lora_adapter \
  -H "Content-Type: application/json" \
  -d '{"lora_name": "medical-lora", "lora_path": "/path/to/medical-lora"}'

# 用完卸载
curl -X POST http://localhost:8000/v1/unload_lora_adapter \
  -H "Content-Type: application/json" \
  -d '{"lora_name": "medical-lora"}'
```


```python
from huggingface_hub import snapshot_download

sql_lora_path = snapshot_download(repo_id="yard1/llama-2-7b-sql-lora-test")

from vllm import LLM, SamplingParams
from vllm.lora.request import LoRARequest

llm = LLM(model="meta-llama/Llama-2-7b-hf", enable_lora=True, max_loras=1, max_lora_rank=64)

sampling_params = SamplingParams(
    temperature=0,
    max_tokens=256,
    stop=["[/assistant]"]
)

prompts = [
     "[user] Write a SQL query to answer the question based on the table schema.\n\n context: CREATE TABLE table_name_74 (icao VARCHAR, airport VARCHAR)\n\n question: Name the ICAO for lilongwe international airport [/user] [assistant]",
     "[user] Write a SQL query to answer the question based on the table schema.\n\n context: CREATE TABLE table_name_11 (nationality VARCHAR, elector VARCHAR)\n\n question: When Anchero Pantaleone was the elector what is under nationality? [/user] [assistant]",
]

outputs = llm.generate(
    prompts,
    sampling_params,
    lora_request=LoRARequest("sql_adapter", 1, sql_lora_path) # 第一个参数是人类可识别的名称，第二个参数是适配器的全局唯一 ID，第三个参数是 LoRA 适配器的路径。
)
```

# VLM

## 离线-单图像
注意：
- prompt: 提示应遵循 HuggingFace 上记录的格式。
- multi_modal_data: 这是一个字典，遵循 vllm.multimodal.MultiModalDataDict 中定义的模式。


```python
llm = LLM(model="llava-hf/llava-1.5-7b-hf")

# prompt 里必须包含一个特殊的 <image> 占位符，告诉模型"图像会插入在这个位置"。
# 不同模型的 prompt 格式不一样。要去 HuggingFace 模型仓库的 README 抄它规定的格式
prompt = "USER: <image>\nWhat is the content of this image?\nASSISTANT:" 
image = PIL_Image.open("cat.jpg")

outputs = llm.generate({
    "prompt": prompt,
    "multi_modal_data": {"image": image},
})
# 图像数据不走 prompt 文本，而是作为独立字段传入。
# 这里传的是 PIL 图片对象，vLLM 内部会用模型的视觉编码器（vision encoder）把它编码成视觉特征，再替换掉 <image> 占位符。

for o in outputs:
    generated_text = o.outputs[0].text
    print(generated_text)


# 2.直接传图像 embedding
# 已经把图片编码成了特征向量，直接把 embedding 交给语言模型部分。适合视觉编码和语言解码分离部署的场景。
image_embeds = torch.load(...)  # (1, image_feature_size, hidden_size) 大小和视觉编码器的输出对齐
outputs = llm.generate({
    "prompt": prompt,
    "multi_modal_data": {"image": image_embeds},
})

# 3.批量推理
outputs = llm.generate([
    {"prompt": ..., "multi_modal_data": {"image": image_1}},
    {"prompt": ..., "multi_modal_data": {"image": image_2}},
])
```

# 量化

# 其他

## 显存占用
```md
总显存
├── 模型权重（静态，固定）≈ 参数量 × 精度字节数
│      加载时一次性占满，推理过程中不变
├── 运行时框架开销（半静态）
│      CUDA context、NCCL、CUDA Graph 捕获的静态图、
│      vLLM 的调度器/块表等元数据、显存碎片
├── KV cache（动态，大头）
│      每个已处理 token 的 Key/Value 向量存档
│      随并发请求数和上下文长度增长，用完才释放
└── 激活值（动态，但很小）
       每一层前向计算的中间结果，算完即弃
       单 token 只有几 MB，且 vLLM 做了优化
```

## KV cache
是什么：KV cache（键值缓存）是 Transformer 推理时用来避免重复计算的一种缓存，缓存的是注意力机制中的 Key 和 Value 向量。

为什么：大模型生成文本是一个 token 一个 token 往外蹦的。生成第 N 个 token 时，模型要 attend 到前面 N-1 个 token。
- 没有缓存时，生成每个新 token 都要把前面所有 token 重新算一遍 K 和 V，成本是 O(N²)，极慢；
- 有了 KV cache：前面 token 的 K、V 已经算好存下来了，生成新 token 时只对最新的 token 算一次 K、V，再和缓存里的历史 K、V 做注意力，成本降到 O(N)。

具体：注意力公式是 Attention(Q, K, V) = softmax(QKᵀ/√d)V。对于每一个已经处理的 token：
- 每一层、每一个注意力头都会为它算出一个 Key 向量 和 Value 向量；
- 这两个向量只取决于该 token 本身（以及它左边的上下文），生成后续 token 时不会变——所以算一次、存下来、反复用。

代价：显存大小=2 × 层数 × 头数 × 头维度 × 序列长度 × 精度字节数
- 以 Llama-3-8B（32 层、8 KV 头、128 维）FP16 为例，每 1 个 token 的 KV cache 约 100KB——一个 8K 上下文就要 ~800MB，一个请求就要吃掉近 1GB 显存。

vLLM 的贡献：发明了 PagedAttention，把 KV cache 管得更好

## 推测性解码
大模型生成慢的根本原因是：每生成一个 token，都要完整跑一遍大模型前向计算（访存瓶颈，GPU 算力大量闲置）。

推测性解码（speculative decoding）：
用一个便宜的"草稿模型"先猜几个 token，再让大模型一次性并行验证。猜对了就白赚，猜错了就回退重写。

1. 小模型（draft model）快速连跑 3~5 步，猜出接下来的几个 token；
2. 大模型（target model）把这些 token 一次性并行处理，同时计算自己认为正确的 token；
3. 从前往后比对，遇到第一个不一致的 token 就截断，用大模型自己的输出替换它（从该位置继续）。

## 分块预填充
vLLM 的连续批处理里，一个 step 同一批要么做 prefill（处理新请求的 prompt），要么做 decode（给所有在跑的请求各生成一个 token）。

prefill 的耗时和 prompt 长度成正比。一个 32K token 的长 prompt 进来，prefill 可能要跑几百毫秒甚至几秒——这段时间所有 decode 中的请求全部停摆，每 token 延迟（ITL）剧烈抖动。GPU 显存越大、能并发的请求越多，被一个人卡死所有人的问题越严重。

Chunked prefill 的做法：把长 prompt 切成若干块（chunk），一个 step 只处理一小块，剩下的块排到后面的 step 里，和别的请求的 decode 交替执行。

- 长 prompt 的 TTFT（首 token 延迟）略有增加（本来一次算完，现在要排几轮）；
- 但 decode 请求的延迟变得平滑，整体吞吐反而提升；
- 短请求的公平性提升。

## 分页注意力
核心思想：把操作系统的"虚拟内存分页"搬到 KV cache 上

基于：Transformer 的注意力计算并不要求 KV cache 在物理显存里连续。注意力只看每个 block 内部的 key/value，block 之间放哪都行。

对比：
- 传统做法：为每个请求预分配一整条连续显存。如请求 A 预分配 max_len=2048 token 的连续显存，实际只用了 300 token，剩下 1748 token 的显存空着，别的请求也不能用（碎片）
- PagedAttention：把 KV cache 空间切成固定大小的 block（默认 16 token/块）请求 A 用到哪块，才分配哪块。每个请求维护一张块表：逻辑块号 → 物理块号 的映射。注意力计算时按块表找数据。

优势：
- 消灭碎片和预分配浪费
- 共享：当多个请求的 KV 前缀相同时，物理块直接共享，块表指向同一块

## 自动前缀缓存
自动前缀缓存（简称 APC）缓存现有查询的 KV 缓存，以便新查询如果与现有查询之一共享相同的前缀，可以直接重用 KV 缓存，从而使新查询能够跳过共享部分的计算。

适用：
- 长文档查询，用户使用不同的查询重复查询同一长文档。APC 允许 vLLM 仅处理一次长文档，而不是反复处理长文档。
- 多轮对话，用户可能在同一聊天会话中与应用程序进行多次聊天。APC 允许 vLLM 在所有未来的对话轮次中重用聊天历史的处理结果，而不是反复处理整个聊天历史。

APC 不会降低 vLLM 的性能。APC 仅减少处理查询的时间（预填充阶段），而不会减少生成新标记的时间（解码阶段）。因此，当 vLLM 将大部分时间用于生成对查询的答案（例如，当答案的长度很长时）或新查询与任何现有查询不共享相同的前缀（因此无法重用计算）时，APC 不会带来性能提升。
