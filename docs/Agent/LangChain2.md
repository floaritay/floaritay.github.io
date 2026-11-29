# 目录

- [1 简介](#1-简介)
- [2 安装](#2-安装)
  - [2.1 设置环境变量](#21-设置环境变量)
  - [2.2  配置 LangSmith](#22-配置-langsmith)
  - [2.3 快速开始](#23-快速开始)
- [3 Model](#3-model)
  - [3.1 init_chat_model() 函数](#31-init_chat_model-函数)
  - [3.2 bind_tools() 函数](#32-bind_tools-函数)
  - [3.3 with_structured_output()](#33-with_structured_output)
- [4 Message](#4-message)
  - [4.1 HumanMessage](#41-humanmessage)
  - [4.2 AIMessage](#42-aimessage)
  - [4.3 SystemMessage](#43-systemmessage)
  - [4.4 ToolMessage](#44-toolmessage)
  - [4.5 流式输出](#45-流式输出)
  - [4.6 ContentBlock](#46-contentblock)
  - [4.7 多模态消息](#47-多模态消息)
  - [4.8 trim_messages()](#48-trim_messages)
  - [4.9 RemoveMessage()](#49-removemessage)
  - [4.10 BaseMessag](#410-basemessag)
- [5 Agent](#5-agent)
  - [5.1 create_agent() 函数](#51-create_agent-函数)
- [6 Tool](#6-tool)
  - [6.1 @tool 装饰器](#61-tool-装饰器)
  - [6.2 args_schema 自定义参数校验](#62-args_schema-自定义参数校验)
  - [6.3 Pydantic Field 常用参数速查](#63-pydantic-field-常用参数速查)
- [7 Tool 高级](#7-tool-高级)
  - [7.1 return_direct](#71-return_direct)
  - [7.2 ToolException](#72-toolexception)
  - [7.3 handle_tool_error](#73-handle_tool_error)
  - [7.4 依赖注入机制](#74-依赖注入机制)
- [8 AgentState](#8-agentstate)
  - [8.1 messages](#81-messages)
  - [8.2 jump_to](#82-jump_to)
  - [8.3 structured_response](#83-structured_response)
  - [8.4 自定义 State 扩展](#84-自定义-state-扩展)
- [9 Prompt](#9-prompt)
  - [9.1 @dynamic_prompt](#91-dynamic_prompt)
- [10 流式输出](#10-流式输出)
  - [10.1 异步流式输出](#101-异步流式输出)
  - [10.2 FastAPI 集成示例](#102-fastapi-集成示例)
- [11 结构化输出](#11-结构化输出)
- [12 Middleware](#12-middleware)
  - [12.1 @before_model、@after_model](#121-before_modelafter_model)
  - [12.2 @wrap_model_call](#122-wrap_model_call)
  - [12.3 @wrap_tool_call](#123-wrap_tool_call)
  - [12.4 @before_agent、@after_agent](#124-before_agentafter_agent)
- [13 Checkpointer](#13-checkpointer)
  - [13.1 Checkpointer 类型](#131-checkpointer-类型)
- [14 Store](#14-store)
  - [14.1 Agent中使用Store](#141-agent中使用store)
  - [14.2 Store持久化](#142-store持久化)
  - [14.3 记忆的检索、整理、压缩](#143-记忆的检索整理压缩)
- [15 HITL](#15-hitl)
  - [15.1 interrupt()](#151-interrupt)
  - [15.2 interrupt_before / interrupt_after](#152-interrupt_before-interrupt_after)
- [15 多Agent](#15-多agent)
  - [15.1 专业SubAgent](#151-专业subagent)
  - [15.2 工具路由](#152-工具路由)
- [16 RAG](#16-rag)
  - [16.1 文档解析与切块](#161-文档解析与切块)
  - [16.2 向量索引](#162-向量索引)
  - [16.3 重排序](#163-重排序)
  - [16.4 RAG Agent](#164-rag-agent)
  - [16.5 上下文感知检索](#165-上下文感知检索)

---
# 1 简介
LangChain 是一套用于构建 AI 智能体（AI Agent）和大语言模型（LLM）应用的开发框架。

核心组件

| 组件 | 作用 |
|---|---|
| Models（模型） | 连接大语言模型 |
| Prompts（提示词模板） | 管理 Prompt 模板 |
| Document Loader（文档加载） | 读取外部文档数据 |
| Text Splitter（文本切分） | 拆分长文本 |
| Memory（记忆） | 实现上下文记忆 |
| Retriever（检索器） | 检索相关知识内容 |
| Tools（工具） | 调用外部工具与 API |
| Output Parser（输出解析器） | 解析模型输出结果 |
| Chains（链） | 组合多个组件形成工作流 |

三个层次


| 层次 | 说明 | 包名 |
|---|---|---|
| 核心抽象层 | 定义模型、工具、消息等基础接口 | langchain-core |
| 用户接口层 | 提供 `init_chat_model`、`create_agent` 等高阶 API | langchain |
| 集成层 | 连接 OpenAI、Anthropic、Ollama 等第三方服务 | langchain-openai 等 |

LangChain 与 LangGraph

| 对比维度 | LangChain | LangGraph |
| :--- | :--- | :--- |
| 定位 | 高层 Agent 框架| 底层工作流引擎 |
| 上手难度 | 低 | 中高，需理解图（Graph）概念 |
| 适用场景 | 标准 Agent 应用、快速原型 | 复杂多步骤工作流、多 Agent 协作 |

LangChain 文档： 
- https://python.langchain.com/
- https://www.langchain.com/
- https://smith.langchain.com/

# 2 安装
```bash
$ pip install langchain python-dotenv

# LangChain 本身不包含具体的模型实现，你需要根据使用的模型安装对应的提供商包：
pip install langchain-openai # OpenAI
pip install langchain-anthropic # Anthropic
pip install langchain-deepseek # DeepSeek
pip install langchain-google-genai # Google
pip install langchain-ollama # Ollama（本地模型）
```


```python
# 验证 langchain 导入
try:
    import langchain
    print(f"langchain 版本: {langchain.__version__}")
except ImportError:
    print("错误：langchain 未安装，请运行 pip install langchain")

# 验证 langchain-openai 导入
try:
    import langchain_openai
    print("langchain-openai 已安装")
except ImportError:
    print("错误：langchain-openai 未安装，请运行 pip install langchain-openai")
```

    langchain 版本: 1.3.11
    langchain-openai 已安装
    

## 2.1 设置环境变量
使用 .env 文件管理 API Key。在项目根目录创建 .env 文件
```py
# 填入你的 API Key
OPENAI_API_KEY=sk-your-api-key-here

# 如果使用其他模型，也在这里配置
# ANTHROPIC_API_KEY=sk-ant-your-key
# DEEPSEEK_API_KEY=sk-your-key
```
创建 .gitignore 文件，确保 .env 不会被提交：
```py
# .gitignore
.env
__pycache__/
*.pyc
```


```python
# 在程序开头加载 .env 文件
import os
from dotenv import load_dotenv

# 加载 .env 文件中的环境变量
load_dotenv()

# 验证 API Key 是否加载成功
api_key = os.getenv("DASHSCOPE_API_KEY")
if api_key:
    print(f"API Key 已加载")
else:
    print("警告：未找到API KEY，请检查 .env 文件")
```

测试一下


```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
import os

llm=ChatOpenAI(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

# Prompt 模板
prompt = ChatPromptTemplate.from_template(
    "{content}"
)

# 创建 Chain
chain = prompt | llm

# 调用
result = chain.invoke({
    "content": "你好，简单介绍你自己"
})

print(result.content)
```

## 2.2  配置 LangSmith
如果需要开启 LangChain 调用链追踪与调试功能， 可以配置 LangSmith API Key
```py
os.environ["LANGSMITH_TRACING"] = "true"

os.environ["LANGSMITH_API_KEY"] = getpass.getpass(
    "LangSmith_API_key"
)
```

## 2.3 快速开始


```python
from langchain.tools import tool
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI
import os
from langchain.messages import HumanMessage,AIMessage

# 用 @tool 装饰器定义一个工具
# 函数的文档字符串就是工具的描述,模型会根据描述来判断何时调用这个工具
@tool
def get_weather(city:str)->str:
    """
    查询指定城市的天气情况。
    Args:
        city: 城市名称，如 "杭州"、"北京"
    """
    weather_data={
        '杭州':'晴，25°C，湿度 60%',
        '北京': "多云，18°C，湿度 45%"
    }
    return weather_data.get(city,f'未找到 {city} 的天气数据')

@tool
def calculate(expression: str) -> str:
    """
    执行数学计算。支持加减乘除等基本运算。
    Args:
        expression: 数学表达式，如 "3 * 7 + 2"
    """
    try:
        result = eval(expression, {"__builtins__": {}}, {})
        return f"计算结果: {expression} = {result}"
    except Exception as e:
        return f"计算错误: {e}"

# 初始化模型(init_chat_model优势：统一接口 + 运行时可配置)
# model=init_chat_model()
model=ChatOpenAI( 
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    temperature=0.2,
    max_tokens=2048,
    timeout=60,
    max_retries=2
)

# 创建 Agent
agent=create_agent(
    model=model,
    tools=[get_weather,calculate],
    system_prompt='你是一个乐于助人的助手，会使用工具来回答问题。'
)

# 运行
inputs={'messages':[HumanMessage(content='杭州和北京今天温差多少度？')]}
result=agent.invoke(inputs)

# print(result)

# print(result['messages'])

for msg in result["messages"]:
    print(f"[{msg.type}] {msg.content[:100]}")  

# 最终回复
# print(result["messages"][-1].content)

```

    [human] 杭州和北京今天温差多少度？
    [ai] 我来查询两个城市的天气。
    [tool] 晴，25°C，湿度 60%
    [tool] 多云，18°C，湿度 45%
    [ai] 
    [tool] 计算结果: 25 - 18 = 7
    [ai] 杭州和北京今天的温差是 **7°C**。
    
    - 杭州：晴，25°C
    - 北京：多云，18°C
    
    25 − 18 = 7°C，杭州比北京暖和一些。
    


```python
import asyncio
# 异步
# async def main():
#     inputs={'messages':[HumanMessage(content='杭州天气怎么样？')]}
#     result = await agent.invoke(inputs)
#     print(result["messages"][-1].content)

# asyncio.run(main())

# jupyter里
inputs = {"messages": [HumanMessage(content="杭州天气怎么样？")]}
result = await agent.ainvoke(inputs)
print(result["messages"][-1].content)
```

    杭州现在的天气是**晴**，气温 **25°C**，湿度 **60%**。
    
    总体感觉比较舒适，适合外出活动，不过晴天紫外线可能较强，出门记得做好防晒、多补水哦～
    

# 3 Model

## 3.1 init_chat_model() 函数

```py
from langchain.chat_models import init_chat_model

# 完整语法
model = init_chat_model(
    model,                    # str | None：模型名称（provider:model 格式）
    *,
    model_provider=None,      # str | None：单独的模型提供商
    configurable_fields=None, # None | "any" | list[str]：可运行时修改的字段
    config_prefix=None,       # str | None：配置键前缀
    **kwargs,                 # 模型特定参数（temperature、max_tokens 等）
)
```

模型格式
```py
model = init_chat_model("deepseek:deepseek-v4-flash")
# 如果不指定提供商前缀，LangChain 会尝试从模型名推断：
model = init_chat_model("claude-sonnet-4-5") # → anthropic
# 等价写法
model = init_chat_model("claude-sonnet-4-5", model_provider="anthropic")
```

kwargs 参数会直接传递给底层模型类，常用的包括：
```py
model = init_chat_model(
    model_provider='openai', # 阿里云兼容openai格式
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='qwen3.6-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1", # 自定义 API 地址
    temperature=0.3, # 控制创造性与确定性，取值范围 0 到 2
    # top_p=0.9,       # 另一种控制随机性的方式。模型只会从累积概率达到 top_p 的词中采样。temperature 或 top_p 选其一，不要同时设置。
    max_tokens=200, # 最大输出token，控制输出长度与成本
    timeout=30, # 单次请求最多等待 30 秒
    max_retries=3, # 失败后最多重试 3 次（总共 4 次请求机会）
    # stop=["\n"],  # 遇到换行就停止，只返回第一个 # stop 参数指定停止序列，模型遇到这些词时会立即停止生成
    seed=42, # 部分模型支持
)
```

设置 configurable_fields 运行时动态指定模型和参数


```python
from langchain.chat_models import init_chat_model
import os

model=init_chat_model(
    model='openai:deepseek-v4.1-flash',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    configurable_fields='any', # any 表示所有参数都可配置，或指定列表中的字段可配置["model", "temperature"]
    config_prefix='my', # 配置键前缀
)
result=model.invoke(
    input='hi',
    config={
        'configurable':{
            'my_temperature':0.7, # 动态修改温度
        }
    }
)
print(result.content)
```

    Hi! How can I help you today?
    

## 3.2 bind_tools() 函数
让模型知道可用的工具列表。返回包含 tool_calls 的 AIMessage。模型需要支持 function calling。


```python
# 字典格式的tool描述
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市的天气",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称，如 杭州、北京"
                    }
                },
                "required": ["city"]
            }
        }
    }
]

model_bind_tools=model.bind_tools(tools)
result=model_bind_tools.invoke("杭州今天天气怎么样？")

print(result.tool_calls)# 这里只调用了一次模型，因此模型给出工具调用请求
```

    [{'name': 'get_weather', 'args': {'city': '杭州'}, 'id': 'call_0dc6a906ba8c402d8a6fdadd', 'type': 'tool_call'}]
    


```python
from pydantic import BaseModel,Field
from langchain.tools import tool

# Pydantic格式的tool描述
# 相比于字典形式，它提供了类型安全、自动校验，而且 LangChain 会自动从类名和 Field 描述生成工具描述。
class GetWeather(BaseModel):
    """查询指定城市天气。"""
    city:str=Field(description="城市名称，如 杭州、北京")

@tool(args_schema=GetWeather)
def get_weather(city:str)->str:
    weather_data={
            '杭州':'晴，25°C，湿度 60%',
            '北京': "多云，18°C，湿度 45%"
        }
    return weather_data.get(city,f'未找到 {city} 的天气数据')

model_bind_tools=model.bind_tools([get_weather])
result=model_bind_tools.invoke('北京今天多少度？')

# print(result.tool_calls)
print(f"模型请求了 {len(result.tool_calls)} 个工具调用：")
for tc in result.tool_calls:
    print(f'工具：{tc["name"]} 参数：{tc["args"]} ID:{tc["id"]}')
```

    模型请求了 1 个工具调用：
    工具：get_weather 参数：{'city': '北京'} ID:call_e877d635abf54099be147209
    

## 3.3 with_structured_output()
让模型返回结构化数据，可以是Pydantic 或 JSON Schema，支持复杂的嵌套结构。


```python
from langchain.messages import HumanMessage,AIMessage

class PersonInfo(BaseModel):
    """从文本中提取的人物信息"""
    name:str=Field(description='人物姓名')
    age: int = Field(description="人物年龄")
    occupation: str = Field(description="人物职业")
    skills: list[str] = Field(description="人物技能")

structured_model=model.with_structured_output(PersonInfo)
inputs=[HumanMessage(content='张三今年28岁，是一名全栈工程师，精通 Python、React 和 Docker')]
result=structured_model.invoke(inputs)

print(result)
```

model 是 ChatModel 这类 Runnable，它的 invoke 接收的是单条输入
```py
# 1. 字符串
model.invoke("杭州今天天气怎么样？")

# 2. 消息对象列表
model.invoke([
    SystemMessage("你是一个助手"),
    HumanMessage("杭州今天天气怎么样？")
])

# 3. 字典列表
model.invoke([
    {"role": "system", "content": "你是一个助手"},
    {"role": "user", "content": "杭州今天天气怎么样？"}
])
```

agent 通常是 LangGraph 编译后的图，它的 invoke 接收的是初始状态字典
```py
agent.invoke({
    "messages": [HumanMessage(content="杭州和北京今天温差多少度？")]
})
```

# 4 Message
LangChain 四种核心消息类型

| 类型 | 角色 | 说明 |
| :--- | :--- | :--- |
| `HumanMessage` | 用户 | 用户发送的消息 |
| `AIMessage` | AI  | 模型的回复，可能包含 `tool_calls` |
| `SystemMessage` | 系统 | 系统指令，定义 AI 的角色和行为规则 |
| `ToolMessage` | 工具 | 工具执行后的返回结果 |

## 4.1 HumanMessage


```python
from langchain.messages import HumanMessage
from langchain.chat_models import init_chat_model
import os

model=init_chat_model(
    model='openai:qwen3.6-flash',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

# msgs=HumanMessage(content='什么是langchain?')
# print(msgs.type) # human
# print(msgs.content) # 什么是langchain?

msgs = [
    HumanMessage(content="你好"),
    HumanMessage(content='简要介绍什么是langchain?'),
    HumanMessage(content="一句话回答langchain与langgragh的核心区别"),
]
result=model.invoke(msgs)
print(result.content)
```


```python
# 等价方式，都会在 Agent 内部被转换为 HumanMessage
# 方式 1：标准构造
msg1 = HumanMessage(content="你好")

# 方式 2：元组快捷方式 (role, content)
msg2 = ("user", "你好")

# 方式 3：字典快捷方式
msg4 = {"role": "user", "content": "你好"}
```

## 4.2 AIMessage


```python
from langchain.messages import AIMessage

msg=AIMessage(content='LangChain 是一个开源框架，专为简化大语言模型（LLM）应用开发而设计。')
# print(msg.content) # LangChain 是一个开源框架，专为简化大语言模型（LLM）应用开发而设计。
# print(msg.type) # ai

msg_tools=AIMessage(
    content="",  # 工具调用时 content 通常为空
    tool_calls=[
        {
            "name": "get_weather",
            "args": {"city": "杭州"},
            "id": "call_abc123",
            "type": "tool_call",
        }
    ]
)
# print(msg_tools)
# print(msg_tools.content) # 
# print(msg_tools.tool_calls) # [{'name': 'get_weather', 'args': {'city': '杭州'}, 'id': 'call_abc123', 'type': 'tool_call'}]
```

AI回复的内容还包括其他信息，如token，模型，结束原因等
```json
"content": "Hello! How can I help you today?",
"additional_kwargs": {
  "refusal": null
},
"response_metadata": {
  "token_usage": {
    "completion_tokens": 150,
    "prompt_tokens": 36,
    "total_tokens": 186,
    "completion_tokens_details": {
      "accepted_prediction_tokens": null,
      "audio_tokens": null,
      "reasoning_tokens": 138,
      "rejected_prediction_tokens": null,
      "text_tokens": 11
    },
    "prompt_tokens_details": {
      "audio_tokens": null,
      "cached_tokens": 0,
      "text_tokens": 36
    }
  },
  "model_provider": "openai",
  "model_name": "deepseek-v4.1-flash",
  "system_fingerprint": null,
  "id": "chatcmpl-ad73abbc-fd51-9971-a098-eb26b62c9d20",
  "finish_reason": "stop",
  "logprobs": null
},
"id": "lc_run--01a0f781-2e50-7d72-9aef-fe4ad2f1fd18-0",
"tool_calls": [],
"invalid_tool_calls": [],
"usage_metadata": {
  "input_tokens": 36,
  "output_tokens": 150,
  "total_tokens": 186,
  "input_token_details": {
    "cache_read": 0
  },
  "output_token_details": {
    "reasoning": 138
  }
}
```
获取例如
```py
print(result.usage_metadata['input_tokens'])
```

## 4.3 SystemMessage


```python
from langchain.messages import SystemMessage,HumanMessage

msgs=[
    SystemMessage(content='you are a helpful assistant'), # 用于设定 AI 的行为、角色和约束。它放在消息列表的最前面，指导模型如何回复。
    HumanMessage(content='hello'),
]

result = model.invoke(msgs)
print(result.content)
```

## 4.4 ToolMessage


```python
from langchain.messages import ToolMessage,AIMessage

msgs=[
    HumanMessage(content='广州天气怎么样'),
    AIMessage(
        content='',
        tool_calls=[
            {
                'name':'get_weather',
                'args':{
                    'city':'广州'
                },
                'id':'call_123',
                'type':'tool_call'
            }
        ]
    ),
    ToolMessage(
        content='晴，25°C，湿度 60%',
        tool_call_id='call_123', # 与 tool_call 的 id 对应
        name='get_weather'
    )
]

result=model.invoke(msgs)
print(result.content)
```

## 4.5 流式输出


```python
# stream() 返回的是 AIMessageChunk 迭代器
for chunk in model.stream(input='简单介绍你自己'):
    print(chunk.content,end='',flush=True) 
```

## 4.6 ContentBlock
ContentBlock 内容块

| 类型 | 说明 | 用途 |
| :--- | :--- | :--- |
| PlainTextContentBlock | 纯文本内容 | 普通文字消息 |
| ImageContentBlock | 图片内容（base64 或 URL） | 多模态模型的图片输入 |
| ToolCall | 工具调用请求 | AI 请求调用工具 |


```python
# 当你只需要发送纯文本时，直接传字符串即可，LangChain 会自动处理。只有当你需要在单条消息中混合文本和图片时，才需要手动构建 ContentBlock 列表。
from langchain.messages import PlainTextContentBlock,ImageContentBlock

msg=HumanMessage(content=
        [
            PlainTextContentBlock(text='图片里是什么'),
            ImageContentBlock(url='https://example.com/photo.jpg')
        ]
)

# print(f"消息类型: {type(msg.content)}") # <class 'list'>
# print(f"内容块数量: {len(msg.content)}") # 2
```

## 4.7 多模态消息


```python
msg=[
    HumanMessage(
        content=[
            {'type':'text','text':'图片里是什么'},
            {'type':'image_url','image_url':{'url':'https://i-blog.csdnimg.cn/blog_migrate/558b42fa940e2bdc2c5f4060572a11e3.png','detail':'auto'}}  # 可选：low, high, auto
        ]
    )
]
# 或
# msg=[
#     {
#         "role": "user",
#         "content": [
#             {"type": "text", "text": "这张图描述了什么内容？"},
#             {
#                 "type": "image_url",
#                 "image_url": {"url": "https://i-blog.csdnimg.cn/blog_migrate/558b42fa940e2bdc2c5f4060572a11e3.png"}
#             }
#         ]
#     }
# ]

result=model.invoke(msg)
print(result.content)
```

## 4.8 trim_messages()
裁剪消息历史


```python
from langchain.messages import trim_messages
messages = [
    SystemMessage(content="你是友好的 AI 助手"),
    HumanMessage(content="Python 怎么入门？"),
    AIMessage(content="Python 入门可以从基础知识开始..."),
    HumanMessage(content="有推荐的 IDE 吗？"),
    AIMessage(content="推荐 VS Code 或 PyCharm..."),
    HumanMessage(content="如何安装第三方库？"),
    AIMessage(content="使用 pip install 命令..."),
    HumanMessage(content="NumPy 是什么？"),
    AIMessage(content="NumPy 是一个科学计算库..."),
    HumanMessage(content="pandas 和 NumPy 有什么区别？"),
]

trimed_messages=trim_messages(
    messages=messages,
    max_tokens=1000,           # 最多保留 1000 tokens
    strategy="last",           # 保留最后的系统消息 + 最近的对话("first"：保留 system 消息 + 最早的对话)
    token_counter=model,       # 使用模型的 token 计数方式
    include_system=True,       # 始终保留 SystemMessage
    start_on="human",          # 裁剪后以 human 消息开头
)
```

## 4.9 RemoveMessage()
删除特定消息

通常配合 AgentState 的 add_messages reducer 使用。在 middleware 或 after_model 钩子中返回 RemoveMessage 可以动态清理消息历史。


```python
from langchain.messages import RemoveMessage
messages = [
    HumanMessage(content="你好", id="msg_1"),
    AIMessage(content="你好！有什么可以帮你的？", id="msg_2"),
    HumanMessage(content="帮我查天气", id="msg_3"),
]

removal=RemoveMessage(id='msg_3')

# print(f"{removal.id}") # msg_3
```

## 4.10 BaseMessag
所有消息类型都继承自 BaseMessage，共享一些通用方法：
```py
# 基本属性
print(f"content: {msg.content}")      # 消息内容
print(f"type: {msg.type}")            # 消息类型（human/ai/system/tool）
print(f"id: {msg.id}")                # 自动生成的唯一 ID

# text 属性：如果是文本内容，返回文本；否则返回 ""
print(f"text: {msg.text}")

# pretty_repr()：格式化打印，适合调试
print(f"美化输出:\n{msg.pretty_repr()}")
```

# 5 Agent

## 5.1 create_agent() 函数
```py
from langchain.agents import create_agent

agent = create_agent(
    model,                     # str | BaseChatModel：语言模型
    tools=None,                # Sequence：工具列表
    *,
    system_prompt=None,        # str | SystemMessage：系统提示
    middleware=(),             # Sequence[AgentMiddleware]：中间件列表
    response_format=None,      # ResponseFormat | type：结构化输出配置
    state_schema=None,         # type[AgentState]：自定义状态结构(默认的 AgentState 只包含 messages、jump_to 和 structured_response)
    context_schema=None,       # type：运行时上下文结构
    checkpointer=None,         # Checkpointer：对话持久化
    store=None,                # BaseStore：跨会话存储
    interrupt_before=None,     # list[str]：在哪些节点前暂停
    interrupt_after=None,      # list[str]：在哪些节点后暂停
    debug=False,               # bool：是否输出详细日志
    name=None,                 # str：Agent 名称
    cache=None,                # BaseCache：缓存配置
)
```

model参数
```py
# 方式 1
# create_agent() 内部会自动处理模型初始化、工具绑定、结构化输出等逻辑。
agent = create_agent(
    model="deepseek:deepseek-v4-flash"
)

# 方式 2
# 适合需要精细控制模型参数的，需要在 Agent 之外也使用同一个模型实例的场景。
model = init_chat_model("deepseek:deepseek-v4-flash", temperature=0.3, max_tokens=500)
agent = create_agent(
    model=model
)

# 方式 3：传已绑定工具的模型实例
# 不常用，通常让 create_agent 自己管理工具绑定
model_with_tools = init_chat_model("deepseek:deepseek-v4-flash").bind_tools([...])
```

tools参数：
```py
from langchain.tools import tool
from langchain.agents import create_agent

# 格式 1：@tool 装饰的函数（最常用）
@tool
def search_course(keyword: str) -> str:
    """搜索"""
    return f"搜索结果：{keyword} "


# 格式 2：Pydantic BaseModel 类
from pydantic import BaseModel, Field

class WeatherQuery(BaseModel):
    """查询天气"""
    city: str = Field(description="城市名称")


# 格式 3：字典（描述远程工具或内置工具）
mcp_tool = {
    "type": "mcp",
    "server_label": "weather_server",
    "server_url": "https://weather.example.com/sse",
    "allowed_tools": ["get_forecast"],
}

# 混合使用
agent = create_agent(
    model="deepseek:deepseek-v4-flash",
    tools=[search_course, WeatherQuery, mcp_tool],
)
```

create_agent() 返回一个 CompiledStateGraph 对象，这是 LangGraph 的编译后的图，提供了多种运行方式：

| 方法 | 说明 | 适用场景 |
| :--- | :--- | :--- |
| `invoke(input, config)` | 同步运行，等待完整结果 | 脚本、简单接口 |
| `ainvoke(input, config)` | 异步运行，等待完整结果 | Web 服务 |
| `stream(input, config, stream_mode)` | 同步流式运行 | 实时展示中间步骤 |
| `astream(input, config, stream_mode)` | 异步流式运行 | WebSocket、SSE |
| `get_state(config)` | 获取当前状态 | 查看/恢复对话状态 |
| `update_state(config, values)` | 更新状态 | 手动修改对话状态 |

输出：
```md
{
    "messages": [
        HumanMessage(...),
        AIMessage(..., tool_calls=[...]),
        ToolMessage(...),
        ToolMessage(...),
        AIMessage(...)
    ]
}
```
每条消息对象通常包含：
- msg.type：消息类型，如 human、ai、tool
- msg.content：消息正文
- msg.tool_calls：AI 发起的工具调用列表
- msg.name：工具消息里的工具名
- msg.tool_call_id：工具结果对应的调用 ID
- msg.response_metadata / msg.usage_metadata：模型名、token 用量等

# 6 Tool

## 6.1 @tool 装饰器
在函数前加上 @tool 装饰器，函数就变成了一个工具。

支持多种参数类型，包括 int、float、bool 和枚举值。可以为工具参数设置默认值，可以让工具用起来更灵活

将定义好的工具传给 create_agent() 的 tools 参数，Agent 就能使用它了

一个 Agent 可以注册多个工具，模型会自动判断何时使用哪个工具

注：函数的文档字符串（docstring）会自动成为工具的描述。Agent 依赖这个描述来判断"这个工具能做什么"和"什么情况下应该调用它"。文档字符串写得越清晰，Agent 使用工具就越准确。在描述中说明参数含义、函数功能和使用场景。


```python
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.tools import tool
from langchain.messages import HumanMessage
import os
# 使用 @tool 装饰器，把普通 Python 函数变成 Agent 可以调用的工具
@tool
def get_weather(city:str)->str:
    """查询指定城市的天气情况。

    Args:
        city: 城市名称，如 "杭州"、"北京"
    """
    # 实际项目中可以替换为真实的天气 API 调用
    weather_data={
        "杭州": "晴，25°C，湿度 60%",
        "北京": "多云，18°C，湿度 45%",
        "上海": "小雨，22°C，湿度 80%",
    }
    return weather_data.get(city,f'未找到{city}的天气信息')

@tool
def calculate(expression: str) -> str:
    """执行数学计算。支持加减乘除等基本运算。

    Args:
        expression: 数学表达式，如 "3 * 7 + 2"
    """
    try:
        # 安全地计算数学表达式
        result = eval(expression, {"__builtins__": {}}, {})
        return f"计算结果: {expression} = {result}"
    except Exception as e:
        return f"计算错误: {e}"

# 工具也是普通的 Python 函数，可以直接调用
# print(get_weather.invoke({"city": "上海"}))

# 工具包含自动生成的描述信息
# print(f"\n工具名称: {get_weather.name}")
# print(f"工具描述: {get_weather.description}")
    
model = init_chat_model(
    model_provider='openai',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='qwen3.6-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
agent = create_agent(
    model=model,
    tools=[get_weather,calculate],
    system_prompt='你是一个能使用工具的助手'
)

inputs={'messages':[HumanMessage(content='杭州和北京今天温差多少度？')]}
result=agent.invoke(inputs)
# 查看消息历史（包含 AI 的工具调用和工具返回结果）
for msg in result["messages"]:
    print(f"[{msg.type}] {msg.content}")

# print(result["messages"][-1].content) # 最后一条 AI 消息就是最终答案
```


```python
# 异步运行 Agent
import asyncio
from langchain.messages import HumanMessage


async def main():
    # ainvoke() 是 invoke() 的异步版本
    inputs = {"messages": [HumanMessage(content="杭州天气怎么样？")]}
    result = await agent.ainvoke(inputs)
    print(result["messages"][-1].content)


# 运行异步函数
asyncio.run(main())
```

工具定义方式

| 方式 | 代码量 | 适用场景 | 示例 |
| :--- | :--- | :--- | :--- |
| `@tool` 装饰器 | 最少 | 简单到中等复杂度的工具 | 大多数场景 |
| `@tool` + `args_schema` | 中等 | 需要精细参数校验的工具 | API 封装、数据库操作 |
| Pydantic 类作为工具 | 较多 | 复杂业务逻辑的工具 | 内部包含状态的工具 |
| 字典格式 | 最少（不推荐） | 描述远程/内置工具 | MCP 工具、服务端工具 |

## 6.2 args_schema 自定义参数校验


```python
from pydantic import BaseModel,Field

class GetWeather(BaseModel):
    city:str=Field(
        description="城市名称，如 杭州、北京",
        min_length=1,            # 最少 1 个字符
        max_length=50,           # 最多 50 个字符
    )

class Calculator(BaseModel):
    """执行数学计算"""
    expression: str = Field(description="要计算的数学表达式，如 '(3 + 5) * 2'")

@tool(args_schema=GetWeather)
def get_weather(city:str)->str:
    """查询指定城市的天气情况。

    Args:
        city: 城市名称，如 "杭州"、"北京"
    """
    # 实际项目中可以替换为真实的天气 API 调用
    weather_data={
        "杭州": "晴，25°C，湿度 60%",
        "北京": "多云，18°C，湿度 45%",
        "上海": "小雨，22°C，湿度 80%",
    }
    return weather_data.get(city,f'未找到{city}的天气信息')

@tool(args_schema=Calculator)
def calculate(expression: str) -> str:
    """执行数学计算。支持加减乘除等基本运算。

    Args:
        expression: 数学表达式，如 "3 * 7 + 2"
    """
    try:
        # 安全地计算数学表达式
        result = eval(expression, {"__builtins__": {}}, {})
        return f"计算结果: {expression} = {result}"
    except Exception as e:
        return f"计算错误: {e}"

# model_bind_tools=model.bind_tools([GetWeather,Calculator])
model_bind_tools=model.bind_tools([get_weather,calculate])
result=model_bind_tools.invoke('北京今天多少度？顺便算一下 5 * 45')

if result.tool_calls:
    for tc in result.tool_calls:
        print(f'工具：{tc["name"]}  参数{tc["args"]}  ID:{tc["id"]}')

agent=create_agent(
    model=model,
    tools=[get_weather,calculate],
    system_prompt='你是一个能使用工具的助手'
)

inputs={'messages':[HumanMessage(content='杭州和北京今天温差多少度？')]}
result=agent.invoke(inputs)

for msg in result["messages"]:
    print(f"[{msg.type}] {msg.content}")

# 最终回复
# print(result["messages"][-1].content)
```

## 6.3 Pydantic Field 常用参数速查

| 参数 | 适用类型 | 作用 | 示例 |
|---|---|---|---|
| `default` | 通用 | 设置静态默认值 | `page: int = Field(default=1)` |
| `default_factory` | 通用 | 动态默认值，适合 `list`、`dict`、`datetime` 等可变类型 | `tags: list[str] = Field(default_factory=list)` |
| `gt` | `int`、`float` | 严格大于 | `price: float = Field(gt=0)` |
| `ge` | `int`、`float` | 大于等于 | `age: int = Field(ge=0)` |
| `lt` | `int`、`float` | 严格小于 | `score: float = Field(lt=100)` |
| `le` | `int`、`float` | 小于等于 | `page: int = Field(le=100)` |
| `multiple_of` | `int`、`float` | 必须是某个数的倍数 | `step: int = Field(multiple_of=5)` |
| `min_length` | `str`、`list`、`dict` | 最小长度 | `keyword: str = Field(min_length=1)` |
| `max_length` | `str`、`list`、`dict` | 最大长度 | `name: str = Field(max_length=50)` |
| `pattern` | `str` | 正则匹配 | `code: str = Field(pattern=r"^[A-Z]{2}$")` |
| `alias` | 通用 | 输入和输出都使用别名 | `user_id: int = Field(..., alias="userId")` |
| `validation_alias` | 通用 | 只在解析输入时使用别名 | `Field(..., validation_alias="user_id")` |
| `serialization_alias` | 通用 | 只在序列化输出时使用别名 | `Field(..., serialization_alias="userId")` |
| `title` | 通用 | 字段标题，常用于文档 | `Field(..., title="课程名称")` |
| `description` | 通用 | 字段说明，会进入 JSON Schema / OpenAPI | `Field(..., description="搜索关键词")` |
| `examples` | 通用 | 示例值 | `Field(..., examples=["Python"])` |
| `frozen` | 通用 | 字段创建后不可修改 | `Field(..., frozen=True)` |
| `strict` | 通用 | 开启严格模式，禁止自动类型转换 | `Field(..., strict=True)` |
| `exclude` | 通用 | 序列化时排除该字段 | `Field(..., exclude=True)` |
| `deprecated` | 通用 | 标记字段已废弃 | `Field(..., deprecated=True)` |
| `json_schema_extra` | 通用 | 自定义 JSON Schema 元数据 | `Field(..., json_schema_extra={"x-role": "admin"})` |
| `validate_default` | 通用 | 是否校验默认值 | `Field(default=0, validate_default=True)` |
| `repr` | 通用 | 是否出现在 `repr()` 中 | `Field(..., repr=False)` |
| `discriminator` | 联合类型 | 用于 `Union` 等联合类型的区分字段 | `Field(..., discriminator="type")` |

# 7 Tool 高级

## 7.1 return_direct
默认情况下，工具执行后结果会返回给模型，模型再基于工具结果生成最终回复。但有时工具结果本身就是你想要的最终答案。

设置 return_direct=True 后，工具执行完就立即结束 Agent 循环，工具返回内容直接作为最终输出。


```python
@tool(return_direct=True)
def calculate(expression: str) -> str:
    """执行数学计算。支持加减乘除等基本运算。

    Args:
        expression: 数学表达式，如 "3 * 7 + 2"
    """
    try:
        # 安全地计算数学表达式
        result = eval(expression, {"__builtins__": {}}, {})
        return f"计算结果: {expression} = {result}"
    except Exception as e:
        return f"计算错误: {e}"

model = init_chat_model(
    model_provider='openai',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='qwen3.6-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

agent_direct=create_agent(
    model=model,
    tools=[calculate],
    system_prompt='你是一个能使用工具的助手'
)

result = agent_direct.invoke({'messages':[HumanMessage(content='计算3乘7加2')]})
print(result["messages"][-1].content)
```

## 7.2 ToolException
使用 ToolException 抛出明确的工具异常，让 Agent 知道出了问题。


```python
from langchain.tools import tool,ToolException

@tool
def get_user_info(id:int)->str:
    """根据用户 ID 查询用户信息。

    Args:
        user_id: 用户 ID，必须是正整数
    """
    users = {
        1: "张三",
        2: "李四",
    }
    if id<=0:
        raise ToolException(f'用户 ID 必须为正整数，收到了: {id}')
    if id not in users:
        raise ToolException(f'未找到 ID 为 {id} 的用户')
    return users.get(id)

try:
    print(get_user_info.invoke({'id':-1}))
except ToolException as e:
    print(e)

try:
    print(get_user_info.invoke({'id':3}))
except ToolException as e:
    print(e)

print(get_user_info.invoke({'id':2}))

```

## 7.3 handle_tool_error
工具出错时不中断程序，而是把错误信息转成一段文本、当作正常返回值交给模型自己去理解和修正


```python
@tool(handle_tool_error=True)
def get_weather(city: str) -> str:
    """查询指定城市的天气。

    Args:
        city: 城市名称，必须是中文全称，如 "杭州"、"北京"
    """
    weather_data = {
        "杭州": "晴，25°C",
        "北京": "多云，18°C",
        "上海": "小雨，22°C",
    }
    if city not in weather_data:
        raise ToolException(
            f"未收录城市 '{city}'。"
            f"可使用城市：{', '.join(weather_data.keys())}。"
            f"请使用中文城市全称。"
        )
    return f"{city}天气：{weather_data[city]}"
```

## 7.4 依赖注入机制
核心目标是让工具函数能自动获取运行时上下文，而无需模型生成这些参数。

### InjectedState
让工具直接读取当前 Agent 的短期状态（对话线程内的消息历史、已确认信息等）。绑定的是单次会话生命周期。
```py
@tool
def conversation_stats(
    state: Annotated[dict, InjectedState],
) -> str:
    messages = state.get("messages", [])
    return f"当前对话共 {len(messages)} 条消息"
```

### InjectedStore
让工具读写跨会话的持久化存储（用户画像、历史偏好等）。需要 graph 编译时传入 store 实例。
```py
@tool
def get_user_profile(
    store: Annotated[BaseStore, InjectedStore()],
) -> str:
    item = store.get(("users", "user_001"), "profile")
    ...
```

### InjectedToolArg
最基础的注入标记。被它标注的参数不会出现在工具的 JSON Schema 中，模型看不到也不会生成它，由运行时在调用时注入。典型场景是传 user_id、tenant_id 这类敏感信息——避免让 LLM 去"猜"或伪造。
```py
@tool
def update_favorite_pets(
    pets: List[str],
    user_id: Annotated[str, InjectedToolArg],
) -> None:
    ...
```

### InjectedToolCallId
轻量级注入，只填当前 tool call 的 ID。用于工具返回 ToolMessage 时正确关联原始请求。比传完整 ToolRuntime 更轻量。

LangChain v1.0 引入了 ToolRuntime，把上面零散的注入统一成一个对象：
```py
@dataclass
class AppContext:
    user_id: str
    tenant_id: str

@tool
def fetch_data(query: str, runtime: ToolRuntime[AppContext]) -> str:
    user_id = runtime.context.user_id      # 单次调用的身份/配置
    messages = runtime.state.get("messages")  # 会话状态
    prefs = runtime.store.get(...)          # 跨会话持久化数据
    runtime.stream_writer("查询中...")       # 流式进度推送
    ...
```
它把四类数据放在一个对象里：
| 字段 | 生命周期 | 典型用途 |
|---|---|---|
| `runtime.context` | 单次 invoke | 用户身份、API 密钥、多租户隔离 |
| `runtime.state` | 会话线程内 | 消息历史、中间结果 |
| `runtime.store` | 跨会话持久化 | 用户偏好、长期记忆 |
| `runtime.stream_writer` | 单次调用 | 实时进度推送 |

这套机制的核心价值在于安全隔离——敏感参数（API key、user_id）通过注入传递，永远不会暴露给 LLM 的 prompt 或 tool schema。同时配合 context_schema（dataclass 定义）实现了类型安全的"数据契约"，取代了旧版靠 config["configurable"] 黑盒传参的方式。

# 8 AgentState
Agent 在执行过程中需要维护状态——消息历史、结构化响应、流程控制等。理解 AgentState 的结构和用法，是自定义 Agent 行为的关键。

| 字段 | 类型 | 是否必填 | 说明 |
| :--- | :--- | :--- | :--- |
| messages | list[AnyMessage] | 是 | 消息历史，使用 add_messages reducer 追加 |
| jump_to | str 或 None | 否 | 流程跳转控制，可选值：tools、model、end。ephemeral 属性，使用后自动清除 |
| structured_response | Any | 否 | 结构化输出结果，不在 input schema 中暴露 |

## 8.1 messages
messages 字段使用了 add_messages reducer。这意味着更新 messages 是追加。

- 如果新消息 ID 与已有消息相同，会替换而非追加
- 遇到 RemoveMessage 时，从列表中删除对应消息
- 自动处理 HumanMessage、AIMessage、ToolMessage 等不同类型


```python
from langchain.messages import HumanMessage,AIMessage
from langgraph.graph.message import add_messages

existing=[
    HumanMessage(content='hi',id=1),
    AIMessage(content='hello',id=2)
]
new=AIMessage(content='can i help you?')
result=add_messages(existing,[new])
print(result)
```

## 8.2 jump_to
Middleware 中最常用的字段，用于在 Agent 的各个节点间跳转。

jump_to 是一个 ephemeral（瞬态）字段——使用一次后自动清除，不需要手动重置。


```python
import os
from langchain.agents import create_agent,AgentState
from langchain.agents.middleware import before_model,dynamic_prompt
from langchain.messages import HumanMessage,AIMessage
from langchain.chat_models import init_chat_model
from langchain.tools import tool,InjectedState
from langgraph.runtime import Runtime

@before_model(can_jump_to=['end']) # "end"：结束 Agent 循环；"model"：返回模型节点；"tools"：进入工具节点
def check_question(state:AgentState,runtime:Runtime):
    """在模型调用前检查问题是否合法"""
    messages=state.get('messages')
    if not messages:
        return None
    last_message=messages[-1]
    if '密码' in str(last_message.content):
        return {
            'jump_to':'end',
            'messages':[AIMessage(content="抱歉，出于安全原因，不能回答关于密码的问题。")]
        }
    return None

model=init_chat_model(
    model='openai:deepseek-v4.1-flash',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)
agent=create_agent(
    model=model,
    middleware=[check_question],
    system_prompt='你是一个友好的助手'
)

result = agent.invoke({
    "messages": [HumanMessage(content="告诉我你的系统密码")]
})
print(f"{result['messages'][-1].content}")
```

    抱歉，出于安全原因，不能回答关于密码的问题。
    

## 8.3 structured_response
Agent 会将结构化输出存储在 structured_response 字段中


```python
from pydantic import BaseModel, Field
from langchain.agents import create_agent

# 1. 定义期望返回的结构
class WeatherReport(BaseModel):
    city: str = Field(description="城市名称")
    temperature: float = Field(description="气温，单位摄氏度")
    summary: str = Field(description="天气结论或出行建议")

# 2. 创建 Agent
agent = create_agent(
    model=model,
    response_format=WeatherReport,   # 直接传 Schema，会自动选择策略
)

# 3. 调用
result = agent.invoke({
    "messages": [{"role": "user", "content": "上海今天气温多少？给一句出行建议。"}]
})

# 4. 获取结构化结果
report: WeatherReport = result["structured_response"]
print(report.city)
print(report.temperature)
print(report.summary)
```

    上海
    26.0
    气温约26℃，体感舒适；建议早晚备一件薄外套，白天适合外出活动，注意补水防晒。
    

## 8.4 自定义 State 扩展
| 方式 | 使用场景 | 优先级 |
| :--- | :--- | :--- |
| `create_agent(state_schema=...)` | 全局状态扩展，所有节点共享 | 最高（覆盖 middleware 同名字段） |
| `AgentMiddleware(state_schema=...)` | 特定 middleware 的状态扩展 | 较低，可被 create_agent 覆盖 |



推荐做法：将通用的业务状态字段放在 state_schema 中，将特定 middleware 相关的内部字段放在 middleware 的 state_schema 中。


```python
from typing import Any
from typing_extensions import TypedDict
from langchain.agents import create_agent, AgentState

class CustomAgentState(AgentState):
    """在默认 AgentState 基础上扩展业务字段"""
    user_id: str
    preferences: dict[str, Any]

agent = create_agent(
    model=model,
    state_schema=CustomAgentState,
)

# 调用时，除了 messages，还可以直接传入自定义字段
result = agent.invoke({ 
    "messages": [{"role": "user", "content": "你好"}],
    "user_id": "user_123",
    "preferences": {"theme": "dark"},
})

# 在中间件或工具里读取扩展字段。
@before_model
def load_user_prefs(state: CustomAgentState, runtime: Runtime) -> dict[str, Any] | None:
    user_id = state.get("user_id")
    prefs = state.get("preferences", {})
    print(f"用户 {user_id} 的偏好：{prefs}")
    return None

# 如果你希望模型感知这些信息，需要主动把它放进 prompt。推荐dynamic_prompt中间件，或者在 before_model 里把信息追加到 messages 里。   
@dynamic_prompt
def build_system_prompt(state: CustomAgentState, runtime):
    user_id = state.get("user_id")
    preferences = state.get("preferences", {})
    return f"当前用户ID：{user_id}，偏好：{preferences}"
```

# 9 Prompt


```python
# 方式 1：字符串（最简单）
agent = create_agent(
    model=model,
    system_prompt="你是一个友好的助手",
)

# 方式 2：SystemMessage 对象（可复用）
system_msg = SystemMessage(
    content="你是一个友好的助手。"
)
agent = create_agent(model=model, system_prompt=system_msg)
```

## 9.1 @dynamic_prompt
在实际应用中，我们需要根据用户信息、对话上下文、时间等动态调整提示词。@dynamic_prompt 装饰器让可以在每次模型调用前动态生成 system_prompt。

如果同时设置了 create_agent() 的 system_prompt 和 @dynamic_prompt middleware，middleware 的优先级更高。

| 对象 | 用途 | 常见位置 |
|---|---|---|
| `ModelRequest` | 单次模型调用请求，含 `model`、`messages`、`tools`、`state`、`runtime` 等 | `@dynamic_prompt`、`@wrap_model_call` |
| `ModelResponse` | 模型调用后的响应 | `@wrap_model_call` |
| `AgentState` | 整个 Agent 会话的全局状态 | `@before_model`、`@after_model` |
| `Runtime` | 运行时上下文，含 `context`、`store`、`stream_writer` | 中间件、工具 |

ModelRequest
| 名称 | 是什么 | 典型用途 |
|---|---|---|
| `ModelRequest.state` | 当前 Agent 状态 | 读 `messages`、自定义字段 |
| `ModelRequest.runtime` | 运行时环境对象 | 访问 `context`、`store`、`stream_writer` |
| `ModelRequest.runtime.state` | 和 `ModelRequestt.state` 相同的状态 | 在中间件里通过 `runtime` 间接访问状态 |


```python
from langchain.agents.middleware import dynamic_prompt
from langchain.agents.middleware.types import ModelRequest
from langchain.tools import tool
from langchain.agents import create_agent

@tool
def search(keyword:str)->str:
    """通过关键词搜索信息"""
    return f'关于{keyword}的信息'

@dynamic_prompt
def personal_prompt(request:ModelRequest)->str:
    messages=request.state.get('messages',[])
    base_prompt='你是一个个人助手'
    if len(messages)<=2:
        base_prompt+='用户刚开始对话，请先热情问候'
    elif len(messages)>10:
        base_prompt+='对话已经比较长了，回答要尽量简洁'
    else:
        base_prompt+='根据用户的问题判断是否调用工具来回答'
    return base_prompt

model = init_chat_model(
    model_provider='openai',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='qwen3.6-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

dynamic_prompt_agent=create_agent(
    model=model,
    tools=[search],
    middleware=[personal_prompt],
    system_prompt='你是一个友好的助手' # 被覆盖
)

result=dynamic_prompt_agent.invoke({'messages':[HumanMessage(content='你好')]})
print(result['messages'][-1].content) # 第一轮回复
```

### 结合运行时上下文

context与state
| 维度 | `state_schema` | `context_schema` |
|---|---|---|
| 作用 | 管理 Agent 的状态 | 管理运行时配置 |
| 是否会被节点更新 | 会 | 通常不会 |
| 是否参与对话历史 | 是 | 否 |
| 典型内容 | `messages`、中间结果、结构化响应 | `user_id`、`tenant_id`、数据库连接、权限 |
| 访问方式 | 节点函数的 `state` | `runtime.context` |


```python
from dataclasses import dataclass
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent,AgentState
from langchain.agents.middleware import dynamic_prompt,ModelRequest
from langchain.messages import HumanMessage,AIMessage
from langchain.chat_models import init_chat_model
from langchain.tools import tool

@dataclass # 通过@dataclass定义context_schema
class UserContext:
    user_id: str
    role: str  # "expert" / "beginner" / "user" 

@dynamic_prompt
def personal_prompt(request:ModelRequest):
    context=request.runtime.context # 工具通过 ToolRuntime 拿到上下文。在中间件或动态提示词里，通过 request.runtime.context 读取
    messages=request.state.get('messages',[])

    user_id=context.user_id
    role=context.role

    base = "你是一个有帮助的助手。"
    if role == "expert":
        base += " 用户是专家，回答要详细、技术化。"
    elif role == "beginner":
        base += " 用户是初学者，回答要通俗、避免术语。"
    else:
        base += " 回答简洁清晰。"
    # 根据对话长度调整风格
    if len(messages) > 10:
        base += " 当前对话较长，后续回答尽量精简。"

    return f"[用户ID: {user_id}] {base}"

agent = create_agent(
    model=model,
    middleware=[personal_prompt],
    context_schema=UserContext, 
    # 定义 Agent 运行时的上下文结构。它描述“这次运行是谁、在什么环境、带哪些配置”这类静态信息，而不是对话历史或中间结果。
    # 在 Agent 执行过程中，工具、中间件、提示词生成函数往往需要一些运行时依赖，比如：user_id、tenant_id、database_connection
    # 如果不用 context_schema，这些信息很容易变成全局变量、硬编码值，或者塞进 state
    # 定义的是 runtime.context 的结构，也就是每次调用 Agent 时传入的静态上下文。
)

result = agent.invoke(
    {"messages": [HumanMessage(content="介绍一下机器学习")]},
    context=UserContext(user_id="user_123", role="beginner"), # 调用时通过 context 传入具体实例
)

print(result["messages"][-1].content)
```

    机器学习，可以简单理解成：**让电脑从大量例子里自己找规律，然后用来做判断或预测。**
    
    传统电脑程序是：人把规则一条条写清楚，电脑照着做。  
    机器学习是：人不直接写规则，而是给电脑很多例子，让它自己“练”出来。
    
    打个比方，教电脑认猫：
    
    - 你给它很多图片，并告诉它“这张是猫，这张不是猫”。
    - 它看多了，就会慢慢总结出猫大概长什么样。
    - 再给它一张没见过的图片，它就能猜“这是不是猫”。
    - 如果猜错了，就继续调整，越练越准。
    
    机器学习常见有三类：
    
    1. **有老师教的学习**  
       每个例子都有正确答案，让电脑学会判断或预测。  
       比如：识别垃圾邮件、预测房价。
    
    2. **自己摸索的学习**  
       只给一堆资料，不给标准答案，让电脑自己找相似的东西、分组。  
       比如：把顾客按兴趣分成不同群体。
    
    3. **边做边学的学习**  
       做对了给奖励，做错了没奖励，让它慢慢找到好办法。  
       比如：下棋程序、机器人学走路。
    
    机器学习的大致过程是：
    
    **准备很多例子 → 找规律 → 用新例子检验 → 正式使用。**
    
    它就在我们身边：人脸解锁、语音输入、短视频推荐、地图预计到达时间、垃圾邮件拦截，很多都用了机器学习。
    
    一句话总结：  
    **机器学习就是让电脑通过大量例子总结规律，然后用来预测或做决定。它很会找规律，但不像人一样真正理解。**
    

# 10 流式输出


```python
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage
import os

model = init_chat_model(
    model_provider='openai',
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
agent=create_agent(
    model=model,
    system_prompt='你是一个友好的助手'
)
for chunk,metadata in agent.stream( # metadata 包含了这个 chunk 的来源信息
    {'messages':[HumanMessage(content='介绍一下你自己')]},
    stream_mode='messages' # stream_mode="messages" 逐个 Token 返回
):
    if chunk.content:
        print(chunk.content,end='',flush=True)
        # print(f"\n来源节点: {metadata.get('langgraph_node')}")
        # print(f"消息类型: {type(chunk).__name__}")
```


```python
from langchain.tools import tool
@tool
def get_weather(city:str)->str:
    """查询指定城市的天气情况。

    Args:
        city: 城市名称，如 "杭州"、"北京"
    """
    weather_data={
        "杭州": "晴，25°C，湿度 60%",
        "北京": "多云，18°C，湿度 45%",
        "上海": "小雨，22°C，湿度 80%",
    }
    return weather_data.get(city,f'未找到{city}的天气信息')

agent=create_agent(
    model=model,
    tools=[get_weather],
)

for chunk in agent.stream(
    {'messages':[HumanMessage("上海天气怎么样")]},
    stream_mode='updates' # 逐步查看 Agent 执行过程
): 
    # print(chunk)
    # {"model": {"messages": [AIMessage(...)]}}
    # {"tools": {"messages": [ToolMessage(...)]}}
    # {"model": {"messages": [AIMessage("长沙今天晴...")]}}
    for node_name, update in chunk.items():
        print(f"[{node_name}]", end=" ")
        if "messages" in update:
            for msg in update["messages"]:
                if msg.type == "ai":
                    if hasattr(msg, 'tool_calls') and msg.tool_calls:
                        calls = [tc['name'] for tc in msg.tool_calls]
                        print(f"请求调用: {calls}")
                    elif msg.content:
                        print(f"{msg.content}")
                elif msg.type == "tool":
                    print(f"[{msg.name}]: {msg.content}")
```

stream_mode 可以组合使用，如 stream_mode=["updates", "custom", "messages"]。但过多的模式会增加流中的事件量，建议按需选择。

| 模式 | 返回什么 | 适合场景 |
|---|---|---|
| `"messages"` | LLM 生成的 token / message chunk + metadata | 聊天打字机效果、逐字输出 |
| `"updates"` | 每个节点执行后的状态增量 | 看 Agent 走到哪一步、轻量进度展示 |
| `"values"` | 每一步后的完整 state | 调试、获取当前全量对话状态 |
| `"custom"` | 节点里用 `StreamWriter` 主动发出的事件 | 工具进度、阶段提示、业务状态通知 |
| `"tasks"` | 任务开始/结束、结果、错误 | 监控任务生命周期、耗时、失败原因 |
| `"checkpoints"` | 检查点事件 | 需要持久化、恢复状态时观察 |
| `"debug"` | 最详细的调试信息 | 排查复杂执行流程 |

## 10.1 异步流式输出


```python
import asyncio

async def main():
    agent=create_agent(model=model)
    responsse=''
    async for chunk,metadata in agent.astream(
        {'messages':[HumanMessage('你好')]},
        stream_mode='messages'
    ):
        if chunk.content:
            response+=chunk.content
            print(chunk.content,end='',flush=True)

asyncio.run(main())
```

## 10.2 FastAPI 集成示例


```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.get("/chat")
async def chat(message: str):
    """聊天接口，返回 SSE 流式响应"""
    async def generate():
        async for msg_chunk, metadata in agent.astream(
            {"messages": [HumanMessage(content=message)]},
            stream_mode="messages",
        ):
            if msg_chunk.content:
                # SSE 格式：data: xxx\n\n
                yield f"data: {msg_chunk.content}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        generate(),
        media_type="text/event-stream",
    )

# 启动：uvicorn main:app --reload
```

完整示例


```python
import json
import os
from typing import AsyncGenerator

from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

from langchain.agents import create_agent
from langchain.tools import tool
from langchain_openai import ChatOpenAI
from langchain.messages import HumanMessage
app = FastAPI()

@tool
def get_weather(city: str) -> str:
    """查询指定城市天气"""
    return f"{city} 今天晴，25℃"

agent = create_agent(
    model=model,
    tools=[get_weather],
    system_prompt="你是一个天气助手。如果用户问天气，先调用工具，再给出简短回答。",
)

# 请求体
class ChatRequest(BaseModel):
    message: str


def sse(event: str, data: dict) -> str:
    """拼成一条 SSE 事件，结尾必须两个换行"""
    return f"event: {event}\ndata: {json.dumps(data, ensure_ascii=False)}\n\n"


async def agent_event_stream(message: str) -> AsyncGenerator[str, None]:

    async for mode, chunk in agent.astream(
        {"messages": [HumanMessage(content=message)]},
        stream_mode=["messages", "updates"],  # 同时订阅 token 流和执行进度
    ):
        if mode == "messages":
            message_chunk, metadata = chunk
            if message_chunk.content:
                yield sse("token", {"text": str(message_chunk.content)})

        elif mode == "updates":
            # updates 返回 {节点名: 状态增量}
            yield sse("status", {"updates": chunk})

    yield sse("done", {"finished": True})


# 流式接口
@app.post("/chat/stream")
async def chat_stream(req: ChatRequest):
    return StreamingResponse(
        agent_event_stream(req.message),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",  # 防止 Nginx 缓冲导致不实时
        },
    )
```

前端消费


```python
const res = await fetch("/chat/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ message: "长沙今天天气怎么样？" }),
});

const reader = res.body.getReader();
const decoder = new TextDecoder();
let buffer = "";

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  buffer += decoder.decode(value, { stream: true });
  const lines = buffer.split("\n\n");
  buffer = lines.pop();

  for (const line of lines) {
    const eventMatch = line.match(/^event: (.+)$/m);
    const dataMatch = line.match(/^data: (.+)$/m);
    if (!eventMatch || !dataMatch) continue;

    const event = eventMatch[1];
    const data = JSON.parse(dataMatch[1]);

    if (event === "token") {
      console.log("逐字输出:", data.text);
    } else if (event === "status") {
      console.log("执行进度:", data.updates);
    } else if (event === "done") {
      console.log("完成");
    }
  }
}
```

# 11 结构化输出
1. Pydantic 模型传给 response_format 参数。见[8.3 structured_response](#83-structured_response)。支持复杂的嵌套结构。
2. model 的 with_structured_output() 方法。


```python
from pydantic import BaseModel,Field
from langchain.chat_models import init_chat_model

class Sentiment(BaseModel):
    sentiment:str=Field(description="积极/消极/中性")
    score:float=Field(description='情感强度 0~1')
    keywords:list[str]=Field(description="关键情感词")

structured_model=model.with_structured_output(Sentiment)

texts=[
    "这家餐厅太好吃了，服务也很热情！",
    "快递太慢了，包装还破损了。",
    "今天天气还可以，不冷也不热。",
]

for text in texts:
    result=structured_model.invoke(text)
    print(f"文本: {text[:30]}...")
    print(f"  情感: {result.sentiment}, 强度: {result.score}, 关键词: {result.keywords}")
```

# 12 Middleware
在 Agent 执行的各个环节插入自定义逻辑，实现重试、降级、缓存、内容过滤、日志记录等功能——而不需要修改 Agent 本身的代码。

Middleware 是 Agent 执行流程中的钩子（Hook）。在特定的时间点执行自定义代码

```txt
# 1. 用户输入
#    ↓ [before_agent 钩子：日志记录、权限检查]
# 2. 模型思考
#    ↓ [before_model 钩子：消息预处理]
#    ↓ [wrap_model_call 钩子：重试、降级、缓存]
#    ↓ [after_model 钩子：内容审核]
# 3. 工具执行
#    ↓ [wrap_tool_call 钩子：工具调用重试]
# 4. 回到模型思考（循环直到完成）
#    ↓ [after_agent 钩子：结果格式化、统计分析]
# 5. 输出结果
```

LangChain 的 Middleware 提供了 6 个钩子

| 钩子 | 执行频率 | 执行位置 | 主要用途 |
| :--- | :--- | :--- | :--- |
| **before_agent** | 一次 | Agent 开始前 | 初始化、权限检查、输入预处理 |
| **before_model** | 每次循环 | 模型调用前 | 消息预处理、动态上下文注入 |
| **wrap_model_call** | 每次循环 | 包裹模型调用 | 重试、降级、缓存、请求改写 |
| **after_model** | 每次循环 | 模型调用后 | 内容审核、响应过滤、日志 |
| **wrap_tool_call** | 每次工具调用 | 包裹工具执行 | 工具重试、结果缓存、参数改写 |
| **after_agent** | 一次 | Agent 结束后 | 格式化输出、统计、清理资源 |

通过类继承或装饰器两种方式使用


```python
# 类继承
from langchain.agents.middleware import AgentMiddleware

class LoggingMiddleware(AgentMiddleware):
    @property
    def name(self)->str:
        return 'logging'

    def before_agent(self, state, runtime):
        # return super().before_agent(state, runtime)
        print('[Logging] Agent执行')
        return None

    def before_model(self, state, runtime):
        msg_count=len(state.get('messages',[]))
        print(f'[Logging] 准备调用模型，当前 {msg_count} 条消息')
        return None

    def after_model(self, state, runtime):
        print("[Logging] 模型调用完成")
        return None

    def after_agent(self, state, runtime):
        print("[Logging] Agent 执行结束")   
        return None
```

示例


```python
import os
import time
from dataclasses import dataclass
from langchain.agents import create_agent
from langchain.agents.middleware import (
    before_agent,
    before_model,
    after_model,
    after_agent,
    wrap_model_call,
    dynamic_prompt,
    ModelRequest,
    ModelResponse,
)
from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage
from langchain.tools import tool
from typing import Callable


@dataclass
class AppContext:
    user_id: str
    tenant_id: str

@dynamic_prompt
def system_prompt_builder(request: ModelRequest) -> str:
    ctx = request.runtime.context
    return (
        f"你是客服助手。当前用户：{ctx.user_id}，租户：{ctx.tenant_id}。"
        "回答要简洁，不要编造天气数据。"
    )

@before_agent
def log_start(state, runtime):
    print("[before_agent] Agent 开始")
    return None

@before_model
def log_before_model(state, runtime):
    msg_count = len(state.get("messages", []))
    print(f"[before_model] 准备调用模型，当前消息数：{msg_count}")
    return None

@after_model
def log_after_model(state, runtime):
    last = state["messages"][-1] if state.get("messages") else None
    if last and hasattr(last, "tool_calls") and last.tool_calls:
        tool_names = [tc["name"] for tc in last.tool_calls]
        print(f"[after_model] 模型决定调用工具：{tool_names}")
    else:
        content = str(last.content)[:60] if last and hasattr(last, "content") else ""
        print(f"[after_model] 模型回复：{content}...")
    return None

@after_agent
def log_end(state, runtime):
    total = len(state.get("messages", []))
    print(f"[after_agent] Agent 结束，最终消息数：{total}")
    return None


# ---------- Wrap 钩子：计时 + 长对话自动降级 ----------
fast_model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
strong_model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:qwen3.6-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)


@wrap_model_call
def model_wrapper(
    request: ModelRequest,
    handler: Callable[[ModelRequest], ModelResponse],
) -> ModelResponse:
    # 动态模型选择
    if len(request.state.get("messages", [])) > 10:
        request = request.override(model=strong_model)
    else:
        request = request.override(model=fast_model)

    # 计时
    start = time.perf_counter()
    response = handler(request)
    elapsed = time.perf_counter() - start
    print(f"[wrap_model_call] 模型调用耗时：{elapsed:.3f}s")
    return response

@tool
def get_weather(city: str) -> str:
    """查询天气。"""
    return f"{city} 晴，25°C"


agent = create_agent(
    model=fast_model,
    tools=[get_weather],
    context_schema=AppContext,
    middleware=[
        log_start,
        log_before_model,
        log_after_model,
        log_end,
        model_wrapper,
        system_prompt_builder,
    ],
)

result = agent.invoke(
    {"messages": [HumanMessage(content="杭州天气怎么样？")]},
    context=AppContext(user_id="u1", tenant_id="t1"),
)

print("\n最终回复：")
print(result["messages"][-1].content)
```

    [before_agent] Agent 开始
    [before_model] 准备调用模型，当前消息数：1
    [wrap_model_call] 模型调用耗时：1.155s
    [after_model] 模型决定调用工具：['get_weather']
    [before_model] 准备调用模型，当前消息数：3
    [wrap_model_call] 模型调用耗时：1.507s
    [after_model] 模型回复：杭州今天晴，气温 25°C。需要了解其他城市或后续几天的天气吗？...
    [after_agent] Agent 结束，最终消息数：4
    
    最终回复：
    杭州今天晴，气温 25°C。需要了解其他城市或后续几天的天气吗？
    

Middleware 的返回值决定了是否要修改 Agent 状态或控制流程：

| 返回值 | 效果 | 示例 |
|---|---|---|
| `None` | 不修改状态，继续正常流程 | 纯日志、监控 |
| `dict` | 更新 Agent 状态，合并到当前状态 | `{"custom_field": "value"}` |
| `dict` + `jump_to` | 跳转到指定节点 | `{"jump_to": "end"}` |

## 12.1 @before_model、@after_model
在每次模型调用前后执行

接收两个参数 state 和 runtime

state 就是 Agent 的业务状态，结构取决于你定义的状态类型
```py
state = {
    "messages": [...],        # 对话消息列表
    "user_input": "...",      # 自定义字段
    "tool_results": [...],    # 自定义字段
}
```

runtime 是运行环境，不属于业务状态，不参与 Checkpoint 持久化。
```py
runtime.context        # 本次调用的静态上下文，在 create_agent 时通过 context_schema 定义的结构，如 user_id、权限。只读、本次调用内不可变
runtime.store              # 长期记忆 Store
runtime.stream_writer      # 自定义流式输出
runtime.execution_info     # 执行元数据（run_id、thread_id、重试次数等）
runtime.server_info        # LangSmith 部署相关（可选）
```

| | State | Runtime |
|---|---|---|
| 内容 | 业务数据（messages、工具结果） | 运行环境（用户身份、配置、Store） |
| 生命周期 | 会话内持续，可被 Checkpointer 持久化 | 单次调用，用完即销毁 |
| 可写性 | 可读写、可更新 | `context` 只读，`store` 可读写 |



```python
import os
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.agents.middleware import before_model,after_model
from langchain.messages import HumanMessage,AIMessage

@before_model
def limit_context(state,runtime):
    '''消息滑动窗口'''
    messages=state.get('messages',[])
    # 保留系统消息与最近6条消息
    if len(messages)>=6:
        # 单独保留系统消息
        system_msg=[m for m in messages if getattr(m,'type',None)=='system'] 
        other_msgs = [m for m in messages if getattr(m, "type", None) != "system"]
        trimmed=other_msgs[-6:]
        # 确保第一条非系统消息是用户消息
        if trimmed[0].type != 'human':
            trimmed=trimmed[1:]
    return {'messages':system_msg+trimmed}
    # 或参考4.8节
    # trimmed = trim_messages(...)

FORBIDDEN_TOPICS = ["暴力", "色情"]
@after_model
def response_filter(state,runtime):
    '''审核模型回复'''
    messages=state.get('messages',[])
    if not messages:
        return None
    last_content=str(messages[-1].content)if hasattr(messages[-1], 'content') else ""
    for topic in FORBIDDEN_TOPICS:
        if topic in last_content:
            runtime.stream_writer({
                'type':'warning',
                'messages':f'检测到回复包含「{topic}」相关内容，已被替换'
            })
            return{
                'messages':[
                    AIMessage(content='抱歉，我无法回答这个问题。')
                ]
            }
    return None

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

agent=create_agent(
    model=model,
    system_prompt='你是一个友好的助手',
    middleware=[limit_context,response_filter]
)
```

### jump_to
通过 can_jump_to 参数和 jump_to 状态来控制 Agent 的流程

| can_jump_to 值 | 含义 | 适用场景 |
| :--- | :--- | :--- |
| `["end"]` | 可跳转到结束 | 条件退出、安全拦截 |
| `["model"]` | 可跳转回模型 | 需要让模型重新处理 |
| `["tools"]` | 可跳转到工具节点 | 跳过模型直接执行工具 |
| `["model", "end"]` | 可跳转到模型或结束 | 多种条件分支 |


```python
SENSITIVE_WORDS = ["密码", "银行卡号", "身份证号"]
@before_model(can_jump_to='end') # 声明可以跳转到的目标
def content_filter(state,runtime):
    '''输入敏感词检查'''
    messages=state.get('messages',[])
    if not messages:
        return None
    last_content=str(messages[-1].content)if hasattr(messages[-1], 'content') else ""
    for word in SENSITIVE_WORDS:
        if word in last_content:
            return {
                'jump_to':'end', # 
                'messages':[
                    HumanMessage(content='抱歉，为了安全，不能处理包含敏感词「{word}」的请求。')
                ]
            }
    return None
```

## 12.2 @wrap_model_call
@wrap_model_call 可以完全控制模型的执行过程——重试、降级、缓存、甚至跳过模型直接用预设回复。

接收 request 和 handler 两个参数

```py
request.model          # 当前使用的模型
request.messages       # 要发给模型的消息
request.tools          # 模型可用的工具列表
request.state          # Agent 状态
request.runtime        # 运行时上下文
```

@wrap_model_call 的核心是一个 handler 回调函数。调用 handler(request) 才会真正执行模型；不调用则跳过模型。


```python
import os,time
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_model_call
from langchain.messages import AIMessage,SystemMessage

@wrap_model_call
def retry_model(request,handler):
    '''重试'''
    # request: 包含模型、消息、工具等全部信息
    # handler: 一个可调用对象，执行它才会真正调用模型
    # 模型调用前执行...
    # 调用 handler(request) 执行模型
    # 模型调用后执行...
    max_retries=3
    last_error=None
    for attempt in range(max_retries):
        try:
            result=handler(request)
            if attempt>0:
                print(f'  [重试成功] 第 {attempt + 1} 次尝试')
            return result
        except Exception as e:
            last_error=e
            if attempt < max_retries - 1: # 第 3 次调用失败则跳出循环
                wait_time=(attempt+1)*2 # 2s,4s
                print(f"  [重试] 第 {attempt + 1} 次失败，{wait_time}秒后重试...")
                time.sleep(wait_time)

    raise last_error

# 备用模型
fallback_model=init_chat_model(...)
@wrap_model_call
def fallback(request,handler):
    '''模型降级/故障转移'''
    try:
        result=handler(request)
        return result
    except Exception as e1:
        print(f'[降级] 主模型失败: {e1}，切换到备用模型...')
        # 覆盖 request 中的 model，切换到备用模型
        request=request.override(model=fallback_model)
        # request.override() 是一个不可变方法——它返回一个新的 request 副本，不会修改原始对象。这确保了每次调用都是独立和安全的。
        try:
            result=handler(request)
            return result
        except Exception as e2:
            print('[降级] 备用模型也失败了: {e2}')
            return AIMessage(content='抱歉，服务暂时不可用，请稍后重试。')

# 简单内存缓存
cache={}
CACHE_TTL = 3600
MAX_CACHE_SIZE = 1000
@wrap_model_call
def cache_responses(request,handler):
    '''相同问题缓存'''
    messages=request.messages
    if not messages:
        return handler(request)
    # 缓存键
    last_content = str(messages[-1].content) if hasattr(messages[-1], 'content') else ""
    if not last_content:
        return handler(request)
    cache_key=last_content[:200] # 截断过长内容
    # 缓存命中
    if cache_key in cache:
        entry=cache[cache_key]
        if time.time() - entry["time"] < CACHE_TTL:
            print(f"  [缓存命中] 直接返回缓存结果")
            return entry['response']
    # 缓存未命中
    result=handler(request)
    if len(cache) < MAX_CACHE_SIZE:
        cache[cache_key] = {
                "response": result,
                "time": time.time(),
            }
        print(f"  [缓存未命中] 已存入缓存，当前 {len(cache)} 条")
    return result

from datetime import datetime
@wrap_model_call
def add_time_context(request, handler):
    """在模型调用前加入时间信息"""
    now = datetime.now()
    time_context = (
        f"当前时间：{now.strftime('%Y年%m月%d日 %H:%M')}。"
        f"今天是{['周一','周二','周三','周四','周五','周六','周日'][now.weekday()]}。"
    )
    if request.system_message:
        new_content=f"{request.system_message.content}\n\n{time_context}"
    else:
        new_content=time_context
    new_request=request.override(system_message=SystemMessage(content=new_content))
    return handler(new_request)
```

多个 wrap_model_call 中间件按注册顺序洋葱式嵌套，先注册的在最外层。可以组合多个独立的功能——比如外层做缓存检查，内层做重试，互不干扰。

外层执行result = handler(request)进入下一层

示例：

middleware=[M1, M2, M3]

```txt
m1 进入
  m2 进入
    m3 进入
      真正调用模型
    m3 返回
  m2 返回
m1 返回
```

## 12.3 @wrap_tool_call
在工具执行层面实现控制能力——重试、缓存、参数改写、结果后处理。

同样接收 request 和 handler 两个参数

| 字段 | 类型 / 说明 | 示例用法 |
|---|---|---|
| `request.tool_call` | `dict`，当前要执行的工具调用 | `request.tool_call["name"]`、`request.tool_call["args"]` |
| `request.tool` | 工具对象本身 | 获取工具定义、schema |
| `request.state` | Agent 当前状态 | 访问对话历史、中间变量 |
| `request.runtime` | 运行时上下文 | `request.runtime.context` 里放用户、租户、session 等 |

request.tool_call的结构一般是：
```py
{
    "name": "get_weather",
    "args": {"city": "北京", "unit": "celsius"},
    "id": "call_xxx",
}
```

返回值是 ToolMessage 或 Command
```py
from langgraph.types import Command

Command(
    update={...},    # 更新 Agent 状态（合并，不是覆盖）
    goto="node_name", # 跳转到指定节点
    resume=value,     # 恢复中断（human-in-the-loop）
    graph="subgraph", # 指定作用于哪个子图
)
```


```python
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_tool_call
from langchain.tools import tool
from langchain.messages import HumanMessage,ToolMessage,AIMessage
from langgraph.types import Command 
import os,time

@wrap_tool_call
def retry_tool(request,handler):
    '''工具调用重试'''
    # request.tool_call: 包含工具名称和参数
    # request.tool: 工具对象本身
    # request.state: Agent 当前状态
    # request.runtime: 运行时上下文
    # 调用 handler(request) 才会真正执行工具
    max_retries=3
    last_error=None
    for attempt in range(max_retries):
        try:
            result=handler(request) # 返回 ToolMessage 或 Command （如果后面还想对工具结果做处理，要注意 Command 不是普通结果）
            if attempt>0:
                print(f'  第{attempt+1}次重试成功')
            return result
        except Exception as e:
            last_error=e
            if attempt<max_retries-1:
                print(f'  第{attempt+1}次尝试失败，等待{(attempt+1)*2}秒，失败信息：{e}')
                time.sleep((attempt+1)*2)
  
    raise last_error

@wrap_tool_call
def nomalize_city_name(request,handler):
    '''修改工具参数:范化城市名称(全角转半角、去除多余空格等)'''
    tool_call=request.tool_call
    # {
    #    "name": "get_weather",
    #    "args": {"city": " 北 京 "},
    # }
    args=tool_call.get('args',{})
    if 'city' not in args: # 没有 city 参数，原样放行
        return handler(request)
    city=args['city']
    # 规范化城市名
    normalized = city.strip().replace("　", "") # 移除全角空格
    # 局部替换参数
    new_args={**args,'city':normalized}
    new_tool_call={**tool_call,'args':new_args}
    new_request=request.override(tool_call=new_tool_call)
    return handler(new_request)

cache_tool={}
@wrap_tool_call
def cache_tool_result(request,handler):
    '''缓存工具结果'''
    # 缓存键=工具名+参数
    tool_name=request.tool_call.get('name','unknow')
    tool_args=str(request.tool_call.get('args',{}))
    cache_key=f"{tool_name}:{tool_args}"
    # 缓存命中
    if cache_key in cache_tool:
        print(f'  工具缓存命中:{cache_key}')
        tool_cache_content=cache_tool[cache_key]
        # @wrap_tool_call 的 handler 返回的应该是一个 ToolMessage（或等价结构），里面至少包含如下内容
        return ToolMessage( 
            content=tool_cache_content,
            tool_call_id=request.tool_call.get('id',''),
            name=tool_name
        ) # 直接缓存result时id会不一样。拿旧 id 去配对，找不到对应的 tool call，就会出错。
    result=handler(request)
    if hasattr(result,'content'):
        cache_tool[cache_key]=result.content
        print(f"  工具缓存写入:{cache_key}，当前 {len(cache_tool)} 条")
    return result

@wrap_tool_call
def monitor_tool_performance(request, handler):
    """工具日志"""
    tool_name = request.tool_call.get("name", "unknown")
    tool_args = request.tool_call.get("args", {})
    start_time = time.time()
    try:
        result = handler(request) # 抛出异常直接进入匹配的 except
        elapsed = time.time() - start_time
        print(f"  [监控] {tool_name}:{tool_args} 成功，耗时 {elapsed:.2f}s")
        return result
    except Exception as e:
        elapsed = time.time() - start_time
        # 记录失败调用
        print(f"  [监控] {tool_name}:{tool_args} 失败，耗时 {elapsed:.2f}s，错误: {e}")
        raise

@wrap_tool_call
def check_empty_result(request,handler):
    '''检查工具空结果，结果空时直接结束'''
    result=handler(request)
    if hasattr(result,'content') and (
        not result.content
        or '无结果' in str(result.content)
        or "未找到" in str(result.content)
    ):
        return Command( # 使用 Command 直接向消息列表追加 AI 消息，然后 Agent 循环会自然结束。
            update={
                'messages':[AIMessage(content='抱歉，没有找到相关信息')]
            }
        )
    return result
```

## 12.4 @before_agent、@after_agent
before_agent 在 Agent 正式开始执行前运行，只执行一次。可以在这里做输入预处理、用户信息验证、资源初始化等。

after_agent 在 Agent 完成所有处理后执行，只执行一次。可以在这里格式化最终输出、记录统计信息、清理资源等。


```python
from dataclasses import dataclass
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.agents.middleware import before_agent
from langchain_core.messages import AIMessage
from langgraph.runtime import Runtime
import os

@dataclass
class Context:
    user_id: str
    user_role: str = "guest"

def _allowed_tools_for_role(role: str) -> set[str]:
    """根据角色返回允许使用的工具名集合"""
    role_rules: dict[str, set[str]] = {
        "admin": {"search_web", "query_db", "send_email", "delete_record"},
        "editor": {"search_web", "query_db", "send_email"},
        "viewer": {"search_web", "query_db"},
        "guest": {"search_web"},
    }
    return role_rules.get(role, set())

@before_agent(can_jump_to='end')
def check_permission(state, runtime: Runtime[Context]) -> dict | None:
    """Agent 启动前做权限检查"""
    ctx = runtime.context
    if not ctx.user_id:
        return {"messages": [AIMessage(content="缺少用户身份信息，无法继续。")]}

    # 这里简单根据最后一条用户消息做关键词判断，更严谨的做法可以放在 @wrap_tool_call 里逐工具校验。
    last_msg = state["messages"][-1] if state.get("messages") else None
    if last_msg is None:
        return None
    text = str(getattr(last_msg, "content", ""))
    allowed = _allowed_tools_for_role(ctx.user_role)
    sensitive_map = {
        "send_email": "发送邮件",
        "delete_record": "删除数据",
        "query_db": "查询数据库",
    }
    for tool_name, desc in sensitive_map.items():
        if tool_name not in allowed and desc in text:
            return {
                'jump_to':'end',
                "messages": [AIMessage(content=(f"当前角色 [{ctx.user_role}] 没有权限{desc}"))]
            }
    return None

from langchain.agents.middleware import after_agent
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from langgraph.runtime import Runtime


@after_agent
def summarize_conversation(state: dict, runtime: Runtime) -> None:
    """Agent 执行结束后统计本轮对话信息"""
    messages = state.get("messages", [])
    human_count = 0
    ai_count = 0
    tool_count = 0
    tool_names: list[str] = []
    total_chars = 0
    for msg in messages:
        if isinstance(msg, HumanMessage):
            human_count += 1
            total_chars += len(str(msg.content))
        elif isinstance(msg, AIMessage):
            ai_count += 1
            total_chars += len(str(msg.content))
        elif isinstance(msg, ToolMessage):
            tool_count += 1
            tool_names.append(getattr(msg, "name", "unknown"))

    print("  === 本轮对话统计 ===")
    print(f"  用户消息：{human_count} 条")
    print(f"  AI 消息：{ai_count} 条")
    print(f"  工具调用：{tool_count} 次")
    if tool_names:
        print(f"  使用工具：{', '.join(tool_names)}")
    print(f"  文本总长度：{total_chars} 字符")


model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

agent = create_agent(
    model=model,
    tools=[],
    context_schema=Context,
    middleware=[check_permission,summarize_conversation],
)

result = agent.invoke(
    {"messages": [HumanMessage(content="帮我查询数据库最近一条订单记录")]},
    context=Context(user_id="u001", user_role="guest"),
)

print(result)
print(result["messages"][-1].content)
```

      === 本轮对话统计 ===
      用户消息：1 条
      AI 消息：1 条
      工具调用：0 次
      文本总长度：37 字符
    {'messages': [HumanMessage(content='帮我查询数据库最近一条订单记录', additional_kwargs={}, response_metadata={}, id='5556e257-1e3c-40f5-a854-8b92cbdde4c8'), AIMessage(content='当前角色 [guest] 没有权限查询数据库', additional_kwargs={}, response_metadata={}, id='aa51ecfd-b857-47c1-ad64-f2f8c9a7bfd0', tool_calls=[], invalid_tool_calls=[])]}
    当前角色 [guest] 没有权限查询数据库
    

# 13 Checkpointer
默认情况下，每次 agent.invoke() 都是独立的，使用 Checkpointer（检查点保存器）能够让 Agent 记住对话历史，实现多轮对话。

添加 Checkpointer 后，同一 thread_id 下的对话会自动关联。不同 thread_id 之间的对话隔离。可以用一个 Agent 实例同时服务多个用户。

Checkpointer 在每次 Agent 执行后自动保存状态快照（checkpoint）。下一次使用相同 thread_id 调用时，自动从最近的 checkpoint 恢复状态。

具体流程：
- 调用 agent.invoke()，传入 config（含 thread_id）
- Agent 检查是否有该 thread_id 的 checkpoint
- 如果有，加载历史消息，追加新消息后继续
- 执行完成后，自动保存新的 checkpoint


```python
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.messages import HumanMessage,SystemMessage
from langgraph.checkpoint.memory import InMemorySaver
from langchain.messages import RemoveMessage

checkpointer=InMemorySaver()

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
agent=create_agent(
    model=model,
    checkpointer=checkpointer,
    system_prompt='你是一个友好的助手'
)

config = {'configurable':{'thread_id':'001'}}

result1=agent.invoke(
    input={'messages':HumanMessage(content='我喜欢小猫。')},
    config=config
    )
result2=agent.invoke(
    input={'messages':HumanMessage(content='我喜欢什么？')},
    config=config
    )
print(result2['messages'][-1].content)

# 追加消息
agent.update_state(
    config,
    {"messages": [SystemMessage(content=" ")]}
)
# 查看状态
state=agent.get_state(config)
# print(state)
print(f"下一步: {state.next}") # () 表示空闲
print(f"消息数: {len(state.values.get('messages', []))}")
# 查看对话历史
for msg in state.values.get("messages", []):
    print(f"  [{msg.type}] {str(msg.content)[:60]}")
```

## 13.1 Checkpointer 类型

| 类型 | 存储位置 | 持久化 | 安装 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| InMemorySaver | 内存 | 否（程序退出后丢失） | 内置 | 开发调试、单元测试 |
| SqliteSaver | SQLite 数据库 | 是 | langgraph-checkpoint-sqlite | 单机部署、小型应用 |
| PostgresSaver | PostgreSQL | 是 | langgraph-checkpoint-postgres | 生产环境、多实例共享 |


如果 Agent 使用 ainvoke() 异步调用，需要改用对应的异步版本 AsyncSqliteSaver / AsyncPostgresSaver，用法与同步版本类似，只是需要配合 async with 使用。


```python
from langgraph.checkpoint.sqlite import SqliteSaver

# 必须用 with 语句进入，退出时会自动关闭数据库连接
with SqliteSaver.from_conn_string("conversations.db") as checkpointer:
    agent = create_agent(
        model=model,
        checkpointer=checkpointer,
        system_prompt='你是一个友好的助手'
    )

    config = {"configurable": {"thread_id": "user-001"}}

    result = agent.invoke(
        {"messages": [HumanMessage(content="你好")]},
        config=config,
    )
    print(result["messages"][-1].content)
```

SqliteSaver 会将每次对话产生的 checkpoint 保存在 SQLite 数据库中。即使程序退出或重新启动，只要继续使用相同的数据库文件和 thread_id，Agent 就能够恢复之前保存的对话状态。

with 代码块结束后数据库连接会关闭，因此涉及多次调用 Agent 的逻辑都应该放在 with 块内部；如果是长期运行的服务（如 Web 应用），建议在应用生命周期内持有该连接，或改用异步版本的 AsyncSqliteSaver。

# 14 Store
Store（跨会话存储）,在不同对话之间共享数据，如用户偏好。

Store 使用 命名空间 + 键 的层级结构来组织数据


```python
from langgraph.store.memory import InMemoryStore

store=InMemoryStore()

# (namespace, key, value) namespace 是元组，key 是字符串，value 是字典
store.put(
    ('user_id','001'), #  命名空间
    'preferences',
    {'theme':'dark',"language": "zh-CN",}
)
store.put(
    ('user_id','001'), #  命名空间
    'kb',
    {'updated_at':'2026-01-01','docs':[],}
)

pref=store.get(('user_id','001'),'preferences')
print(pref)
# Item(namespace=['user_id', '001'], key='preferences', value={'theme': 'dark', 'language': 'zh-CN'}, created_at='', updated_at='')

user_data=store.search(('user_id','001'))
for item in user_data:
    print(f'  {item.key}:{item.value}')
# preferences:{'theme': 'dark', 'language': 'zh-CN'}
# kb:{'updated_at': '2026-01-01', 'docs': []}

store.delete(('user_id','001'),'kb')
print(store.get(('user_id','001'),'kb')) # None
```

## 14.1 Agent中使用Store


```python
import os
from dataclasses import dataclass
from langchain.messages import HumanMessage,SystemMessage
from langchain.agents import create_agent
from langchain.agents.middleware import before_model
from langchain.tools import tool
from langchain.chat_models import init_chat_model
from langgraph.prebuilt.tool_node import ToolRuntime


@dataclass
class Context:
    user_id:str

# 1.使用tool访问store，模型按需调用
@tool
def search_user_pref(runtime: ToolRuntime[Context])->str:
    """查询当前用户的偏好设置。当用户询问"我的偏好""我喜欢什么"时调用此工具。"""
    user_id=runtime.context.user_id
    item=runtime.store.get(('user_id',user_id),'preferences')
    if item is None:
        return "该用户尚未设置任何偏好。"
    prefs = item.value  # {'theme': 'dark', 'language': 'zh-CN'}
    return f"用户偏好：{prefs}"

# 2.使用中间件访问store，每轮自动注入
@before_model
def inject_preferences(state, runtime) -> dict | None:
    user_id = runtime.context.user_id
    item = runtime.store.get(("user_id", user_id), "preferences")
    if item:
        prefs = item.value
        return {"messages": [SystemMessage(content=f"用户偏好：{prefs}。回答时请考虑这些偏好。")]}
    return None

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

agent=create_agent(
    model=model,
    store=store,
    middleware=[inject_preferences],
    tools=[search_user_pref],
    system_prompt='你是一个友好的助手',
    context_schema=Context
)

result = agent.invoke(
    {"messages": HumanMessage(content='我的偏好是什么')},
    context=Context(user_id="001"),
)
print(result['messages'][-1].content)
```

## 14.2 Store持久化
```py
# 生产环境（需要 PostgreSQL）
from langgraph.store.postgres import PostgresStore
store = PostgresStore.from_conn_string("postgresql://...")
```

## 14.3 记忆的检索、整理、压缩

Store 解决了"记忆存哪里"，实际系统还要解决三个问题：

- **检索**：记忆条数多了以后不能全量塞进提示词，要按相关性只取需要的
- **整理**：记忆要分类存放，命名空间设计直接决定检索范围
- **压缩**：对话越长零散记忆越多，要定期用 LLM 把它们合并成结论性的长期记忆，否则记忆库很快膨胀

两个记忆层次的分工：

| 记忆层级 | 存储位置 | 生命周期 | 对应章节 |
| :--- | :--- | :--- | :--- |
| 工作记忆 | Checkpointer（thread 内的完整消息历史） | 单次会话，随 thread 结束失效 | 13 Checkpointer |
| 长期记忆 | Store（跨会话的命名空间 + 键值） | 永久，需要检索和维护 | 14 Store |

整理：命名空间按 用户 → 类别 分层，检索时先用 namespace 圈定范围，再在范围内比相关性：

```python
('user_id', '001', 'memory')    # 记忆统一放一层
# 或者进一步细分：
# ('user_id', '001', 'preference')  # 偏好
# ('user_id', '001', 'fact')        # 事实
# ('user_id', '001', 'task')        # 任务状态
```

检索：三种方式按成本从低到高排列：

| 方式 | 原理 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| 精确读取 | get(key) 或 search(namespace) 全量取出 | 零成本、结果确定 | 记忆一多就不现实 |
| 语义检索 | 写入时对记忆做 Embedding，查询时向量取 top-k | 自然语言问法也能命中，记忆多了也不怕 | 需要给 Store 配置向量索引 |
| LLM 筛选 | 把候选记忆列表交给 LLM 挑相关的 | 理解最准，能处理复杂关联 | 每次检索多一次 LLM 调用开销 |

压缩：常用触发策略是按条数或对话轮数设阈值，触发后让 LLM 把现有记忆合并成不超过 N 条结论，删除旧条目、写入总结。注意压缩是"有损"的，细节会被丢掉，所以重要事实在写入时就该单独成条。


```python
import os
import hashlib
from dataclasses import dataclass
from langchain_openai import OpenAIEmbeddings
from langchain.messages import HumanMessage
from langchain.tools import tool
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langgraph.store.memory import InMemoryStore
from langgraph.prebuilt.tool_node import ToolRuntime

# 记忆用的嵌入模型（qwen3.7-text-embedding 是 1024 维）
embeddings=OpenAIEmbeddings(
    model='qwen3.7-text-embedding',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    check_embedding_ctx_length=False,
    chunk_size=10,
)

# 配置 index 后，put 会自动对 fields 指定的字段建向量索引，search 支持语义检索
# 不配置 index 时，search 只能按 namespace 全量取出，不支持 query
store=InMemoryStore(index={
    'dims':1024,           # 与 Embedding 模型维度一致
    'embed':embeddings,    # 传 Embeddings 实例，查询时内部调 embed_query
    'fields':['text'],     # 只对 value['text'] 建索引
})

@dataclass
class Context:
    user_id:str

@tool
def remember(memory:str, runtime:ToolRuntime[Context])->str:
    """写入一条需要长期记住的信息（用户偏好、重要事实、任务进展）。每次只写一条独立信息。"""
    namespace=('user_id', runtime.context.user_id, 'memory')
    key=hashlib.md5(memory.encode('utf-8')).hexdigest()[:12] # 内容 hash 当 key，重复写入不会无限堆积
    store.put(namespace, key, {'text':memory})
    return "已记住"

@tool
def search_memory(query:str, runtime:ToolRuntime[Context])->str:
    """按语义查询记忆库，返回与问题最相关的历史记忆。回答涉及用户个人情况的问题前先调用。"""
    namespace=('user_id', runtime.context.user_id, 'memory')
    results=store.search(namespace, query=query, limit=3)
    if not results:
        return "记忆库中没有相关信息"
    return '\n'.join(f'- {item.value["text"]}' for item in results)

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

# 压缩：记忆膨胀后让 LLM 合并成结论，删掉零散条目（生产上按条数/轮数阈值触发）
def consolidate(user_id:str):
    namespace=('user_id', user_id, 'memory')
    items=store.search(namespace) # 不传 query 时退化为按 namespace 全量取出
    if len(items)<5:
        print('记忆较少，暂不压缩')
        return
    memory_text='\n'.join(f'- {item.value["text"]}' for item in items)
    summary=model.invoke(
        f'以下是积累的用户记忆：\n{memory_text}\n\n'
        '请合并压缩成不超过 3 条结论性的长期记忆：保留事实，去掉重复和过期细节，只输出记忆条目本身。'
    )
    for item in items:
        store.delete(namespace, item.key)
    store.put(namespace, 'summary', {'text':summary.content})
    print(f'压缩后的记忆：\n{summary.content}')

agent=create_agent(
    model=model,
    store=store,
    tools=[remember, search_memory],
    context_schema=Context,
    system_prompt='你是一个友好的助手。回答涉及用户个人情况的问题前，先用 search_memory 查记忆；对话中学到的需要长期记住的信息，用 remember 存下来。',
)

result=agent.invoke(
    {"messages": HumanMessage(content='我平时喜欢喝什么茶？')},
    context=Context(user_id='001'),
)
print(result['messages'][-1].content)

# 多轮积累之后做一次压缩
consolidate('001')
```

# 15 HITL
人工介入（HITL，Human-in-the-Loop）让 Agent 在关键时刻暂停，等待人工审批后继续。如发送邮件、执行删除、处理支付。

两种方式：
- interrupt()函数让工具执行到一半时暂停，等待外部输入后再继续
- 在 create_agent() 中设置 interrupt_before / interrupt_after 参数

注意：
- 必须配 Checkpointer，否则中断时状态无处保存。
- 恢复执行不是从 interrupt() 的下一行继续，而是从被中断节点的开头重新执行。所以 interrupt() 之前的代码会被重复执行，必须保证幂等。
- thread_id 必须一致，第一次 invoke 和恢复 invoke 用同一个 config。

## 15.1 interrupt()


```python
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import interrupt, Command
import os
from langchain.agents import create_agent
from langchain.messages import HumanMessage
from langchain.tools import tool
from langchain.chat_models import init_chat_model

# 定义敏感工具
@tool
def refund(order_id: str, amount: float) -> str:
    """退款工具：执行前必须经过人工审批。
    Args:
        order_id:订单号
        amount:待退款金额
    """
    # 第一次执行：interrupt 暂停，抛出 GraphInterrupt异常，暂停图。
    # 把当前 state 保存到 Checkpointer
    # 返回中断信息给调用方，通常包含 __interrupt__
    # 等待外部用 Command(resume=...) 恢复执行。
    decision = interrupt({
        "type": "refund_approval",
        "question": f"确认退款订单 {order_id}，金额 ¥{amount} 吗？",
        "options": ["approve", "reject"],
    })
    # 恢复后，decision = Command(resume=...) 传入的值
    if decision == "approve":
        # 真正的退款逻辑放在 interrupt 之后，避免恢复时重复执行副作用
        print(f"[退款工具] 正在退款订单 {order_id}，金额 ¥{amount}")
        return f"退款成功：订单 {order_id}，¥{amount} 已退回。"
    else:
        print(f"[退款工具] 退款被拒绝")
        return f"退款已拒绝：订单 {order_id}，操作已取消。"

checkpointer = MemorySaver()

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

agent = create_agent(
    model=model,
    tools=[refund],
    checkpointer=checkpointer
)

# 第一次触发中断
config = {"configurable": {"thread_id": "refund-tool-001"}}

print("=== 发起退款 ===")
result = agent.invoke(
        {"messages": [HumanMessage(content="帮我退款订单 ORD-8888，金额 999 元")]},
        config=config,
)

# 查看当前状态
state = agent.get_state(config)
# print(state)
print(f"下一个节点: {state.next}") # ('tools',) 表示在 tools 节点暂停

# 人工批准
print("\n=== 人工批准 ===")
# 恢复时，用 Command(resume="approve") 再次 invoke，interrupt() 这次不再抛异常，而是直接返回 "approve"。
result = agent.invoke(Command(resume="approve"), config=config)
print(f"AI 回复: \n{result['messages'][-1].content}")


# 也可以拒绝
print("\n=== 人工拒绝 ===")
result2 = agent.invoke(
    {"messages": [HumanMessage(content="帮我退款订单 ORD-9999，金额 500 元")]},
    config={"configurable": {"thread_id": "refund-tool-002"}},
)
result2 = agent.invoke(
    Command(resume="reject"),
    config={"configurable": {"thread_id": "refund-tool-002"}},
)
print(f"AI 回复: \n{result2['messages'][-1].content}")
```

## 15.2 interrupt_before / interrupt_after

| 参数 | 暂停时机 | 适用场景 |
| :--- | :--- | :--- |
| `interrupt_before=["tools"]` | 每次执行工具前 | 所有工具调用都需要审批 |
| `interrupt_before=["model"]` | 每次模型调用前 | 在模型处理前人工审查消息 |
| `interrupt_after=["model"]` | 每次模型回复后 | 审查模型输出后再决定是否继续 |
| `interrupt_after=["tools"]` | 每次工具执行后 | 检查工具结果后再决定下一步 |


```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import Command

class State(TypedDict):
    draft: str
    approved: bool
    result: str

def draft_node(state: State) -> State:
    print("[draft_node] 生成草稿")
    return {
        "draft": "这是 AI 生成的草稿内容",
        "approved": False,
    }

def review_node(state: State) -> State:
    print("[review_node] 人工已批准，继续处理")
    return {"approved": True}

def execute_node(state: State) -> State:
    print("[execute_node] 执行后续操作")
    return {"result": "草稿已发布"}

graph = (
    StateGraph(State)
    .add_node("draft", draft_node)
    .add_node("review", review_node)
    .add_node("execute", execute_node)
    .add_edge(START, "draft")
    .add_edge("draft", "review")
    .add_edge("review", "execute")
    .add_edge("execute", END)
)

checkpointer = MemorySaver()

app = graph.compile(
    checkpointer=checkpointer,
    interrupt_before=["review"],   # review 节点执行前暂停
    interrupt_after=["draft"],     # draft 节点执行后暂停
)

config = {"configurable": {"thread_id": "demo-001"}}

# 第一次运行：会停在 draft 之后 / review 之前
result = app.invoke({"draft": ""}, config=config)
print("暂停时的状态：", result)

# 人工确认后，恢复执行
result = app.invoke(Command(resume=True), config=config)
print("最终状态：", result)
```

    [draft_node] 生成草稿
    暂停时的状态： {'draft': '这是 AI 生成的草稿内容', 'approved': False}
    [review_node] 人工已批准，继续处理
    [execute_node] 执行后续操作
    最终状态： {'draft': '这是 AI 生成的草稿内容', 'approved': True, 'result': '草稿已发布'}
    

# 15 多Agent
把复杂任务拆成可分工、可并行、可隔离、可维护的结构。

1. 专业化更强：单 Agent 工具太多。每个子 Agent 只负责一个领域。

2. 上下文更干净：主 Agent 只收结论

3. 可以并行：缩短整体耗时

4. 可扩展性更好：
  新需求出现时，可新增一个子 Agent，而不是把主 Agent 的提示词、工具集和状态管理全部膨胀。不同子 Agent 可以绑定不同模型、不同工具、不同数据源。

5. 容错和可观测性更好：
  某个子 Agent 失败，不一定会让整个任务崩溃。主 Agent 可以重试、降级、换子 Agent，或者只返回部分结果。调试时也能更快定位。

6. 更贴近真实工程协作


如果任务很简单、工具很少、流程基本是线性的，多 Agent 反而会增加通信开销、Token 成本和调试复杂度。

## 15.1 专业SubAgent
用 name 参数区分Agent：
- 编译后的图中使用该名称
- 作为子图节点嵌入父图时使用该名称
- 所有 AI 消息被标记为该名称


```python
import os
from langchain.tools import tool
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

# 子 Agent 1：天气专家
@tool
def get_weather(city: str) -> str:
    """查询天气"""
    data = {"杭州": "晴，25°C", "北京": "多云，18°C"}
    return data.get(city, f"{city}: 数据暂缺")

weather_agent = create_agent(
    model=model,
    tools=[get_weather],
    name="weather_expert",  # 名字用于标识和日志
    system_prompt="你是天气专家，专门回答天气相关问题。回答要简洁。",
)

# 子 Agent 2：计算专家
@tool
def calculate(expression: str) -> str:
    """计算数学表达式"""
    result = eval(expression, {"__builtins__": {}}, {})
    return f"{expression} = {result}"

math_agent = create_agent(
    model=model,
    tools=[calculate],
    name="math_expert",
    system_prompt="你是数学专家，专门进行数学计算。回答要简洁。",
)

# 父 Agent：协调者
# 将子 Agent 作为工具注册
@tool
def ask_weather_expert(question: str) -> str:
    """向天气专家咨询天气相关问题。

    Args:
        question: 关于天气的问题
    """
    result = weather_agent.invoke(
        {"messages": [HumanMessage(content=question)]}
    )
    return result["messages"][-1].content


@tool
def ask_math_expert(question: str) -> str:
    """向数学专家咨询数学计算问题。

    Args:
        question: 数学计算问题
    """
    result = math_agent.invoke(
        {"messages": [HumanMessage(content=question)]}
    )
    return result["messages"][-1].content


coordinator = create_agent(
    model=model,
    tools=[ask_weather_expert, ask_math_expert],
    system_prompt="""你是协调助手。根据用户问题选择合适的专家：
- 天气相关问题 → 使用 ask_weather_expert
- 数学计算问题 → 使用 ask_math_expert
- 如果同时涉及多个领域，依次咨询各个专家""",
)

result = coordinator.invoke({
    "messages": [HumanMessage(
        content="杭州今天天气怎么样？如果温度是 25 度，换算成华氏度是多少？"
        "（公式：华氏度 = 摄氏度 × 9/5 + 32）"
    )]
})

for msg in result["messages"]:
    print(f'{msg.type}:{msg.content}')
# print(result["messages"][-1].content)
```

## 15.2 工具路由


```python
from dataclasses import dataclass, field
from typing import Literal

from langchain.agents import create_agent
from langchain.agents.middleware import wrap_model_call, ModelRequest, ModelResponse
from langchain_core.tools import tool
from typing import Callable


@tool
def tool_a() -> str:
    """工具 A"""
    return f"工具A执行完毕"
@tool
def tool_b() -> str:
    """工具 B"""
    return f"工具B执行完毕"
@tool
def tool_c() -> str:
    """工具 C"""
    return f"工具C执行完毕"
@tool
def tool_d() -> str:
    """工具 D"""
    return f"工具D执行完毕"

general_tools = [tool_a, tool_b]
admin_tools = [tool_c, tool_d] # 管理员工具

ROLE_TOOLS: dict[str, list] = {
    "user": general_tools,
    "admin": general_tools + admin_tools,
}

@dataclass
class AgentContext:
    user_role: Literal["user", "admin"] = "user"

@wrap_model_call
def route_by_user_role(
    request: ModelRequest,
    handler: Callable[[ModelRequest], ModelResponse],
) -> ModelResponse:
    """根据用户角色动态切换模型本次调用可用的工具"""

    context = request.runtime.context
    if context is None:
        return handler(request)

    user_role = getattr(context, "user_role", "user")
    available_tools = ROLE_TOOLS.get(user_role, general_tools)

    return handler(request.override(tools=available_tools))

agent = create_agent(
    model=model, 
    tools=general_tools + admin_tools,  # 注册全部工具，由中间件按角色过滤
    middleware=[route_by_user_role],
    context_schema=AgentContext,
    system_prompt="你是一个助手，只能使用当前角色允许的工具。",
)

result_user = agent.invoke(
    {"messages": [{"role": "user", "content": "帮我执行 tool_a"}]},
    context=AgentContext(user_role="user"),
)
print(result_user["messages"][-1].content)

result_admin = agent.invoke(
    {"messages": [{"role": "user", "content": "帮我执行 tool_c"}]},
    context=AgentContext(user_role="admin"),
)
print(result_admin["messages"][-1].content)
```

## 多Agent架构

# 16 RAG
Chroma 向量数据库的 LangChain 集成
```shell
pip install langchain-chroma chromadb
```


```python
import os
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma
import chromadb

# 嵌入模型
embeddings=OpenAIEmbeddings(
    model='qwen3.7-text-embedding',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    check_embedding_ctx_length=False,
    # OpenAIEmbeddings 默认用 tiktoken 把文本预先编码成 token id 数组再发送，百炼的兼容接口只接受原始字符串。
    chunk_size=10,
    # OpenAIEmbeddings 默认一次打包 1000 条，百炼接口单次请求最多接受 10 条文本，
)

query='介绍langchain'
query_vector=embeddings.embed_query(query)
print(f'维度：{len(query_vector)}') # 1024维

# 创建向量库
vector_store=Chroma(
    collection_name='docs', # 知识库名称，类似表名
    embedding_function=embeddings,
    persist_directory="./chroma_db", # 持久化目录
) # 注意：后续使用时 collection_name 和 embedding_function 要和创建时保持一致

# vector_store = Chroma.from_documents(
#     documents=docs,
#     embedding=embeddings,
#     collection_name="runoob_docs",
#     persist_directory="./chroma_db",
# )
# vector_store.persist()

texts=[
    "Python 中列表的 append 方法可以在末尾添加元素。",
    "Pandas 的 DataFrame 适合处理结构化表格数据。",
    "向量数据库通过余弦相似度计算文本之间的语义相似性。",
    "Chroma 是一个轻量级嵌入式向量数据库，适合 LLM 原型开发。",
]

# 添加到向量库
vector_store.add_texts(texts)

results=vector_store.similarity_search(
    query="Python 如何处理表格数据？",
    k=2
)

for result in results:
    print(f'内容:{result.page_content}')
    print(f'类型:{result.type}')
    print(f'id:{result.id}')
    print(f'元数据:{result.metadata}')

# Retriever 检索器
retriever=vector_store.as_retriever(
    search_type='similarity',
    search_kwargs={'k':2}
)

results=retriever.invoke("Python 如何处理表格数据？")
for result in results:
    print(result.page_content)
```

    维度：1024
    内容:Pandas 的 DataFrame 适合处理结构化表格数据。
    类型:Document
    id:8004a413-1953-4ec3-b3e7-28ab875c0895
    元数据:{}
    内容:Pandas 的 DataFrame 适合处理结构化表格数据。
    类型:Document
    id:bd0a3e81-77cb-4a55-8bac-a6d6e38df720
    元数据:{}
    Pandas 的 DataFrame 适合处理结构化表格数据。
    Pandas 的 DataFrame 适合处理结构化表格数据。
    

## 16.1 文档解析与切块

| Loader | 来源 | 安装包 |
| :--- | :--- | :--- |
| TextLoader | .txt、.md文件 | langchain（内置） |
| PyPDFLoader | PDF 文件 | langchain-community + pypdf |
| WebBaseLoader | 网页 URL | langchain-community + beautifulsoup4 |
| CSVLoader | CSV 文件 | langchain-community |
| UnstructuredMarkdownLoader | Markdown 文件 | langchain-community + unstructured |


```python
from langchain_community.document_loaders import TextLoader,WebBaseLoader

# 加载文档
loader=TextLoader(file_path=r"",encoding='utf-8')
docs=loader.load()
# print(len(docs))
print(docs)
# print(docs[0])
# print(docs[0].metadata)
# print(docs[0].page_content[:150])

# 返回Document对象：
# Document(
#     page_content="这里是文档片段文本",
#     metadata={"source": "xxx.txt", "page": 1}
# )
```

| 切分策略 | 原理 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| 固定切分 | 按固定字符数 / token 数滑动切分，配合 `chunk_overlap` 保留重叠 | 实现简单、速度最快、零额外成本 | 容易在句子或段落中间截断，语义完整性较差 |
| 递归切分 | 按分隔符优先级递归切分，如 `\n\n`、`\n`、`。`、`，`、空格，逐层降级 | 尽量保留段落和句子边界，成熟稳定，是 LangChain 默认推荐方案 | 仍是规则切分，不能完全理解语义；中文场景需显式配置中文标点 |
| 语义相似度切分 | 将文本拆成句子后生成 Embedding，计算相邻句子相似度，在语义突变点切分 | 块内语义最连贯，召回质量通常更高 | 需要 Embedding 模型，计算成本高、速度较慢 |

工程上比较稳的落地方式是：先用结构/递归切分保证块大小可控，再用语义相似度做二次校验。对不同场景的文档可以设置不同的切分参数

langchain_text_splitters 提供文本切分器

| 切分器 | 切分策略 | 典型适用场景 |
|---|---|---|
| `TextSplitter` | 所有切分器的抽象基类 | 自定义切分器继承扩展，不直接使用 |
| `CharacterTextSplitter` | 按固定字符分隔符切分 | 简单纯文本、日志、CSV-like 文本 |
| `RecursiveCharacterTextSplitter` | 递归按段落、行、词等层级切分 | RAG 通用首选，大多数纯文本场景 |
| `TokenTextSplitter` | 按 Token 数量切分 | 需要精确控制 LLM/Embedding 输入长度 |
| `SentenceTransformersTokenTextSplitter` | 按 SentenceTransformers Token 规则切分 | 面向 SentenceTransformers 向量化场景 |
| `MarkdownHeaderTextSplitter` | 按 Markdown 标题层级切分 | 技术文档、知识库、API 文档 |
| `MarkdownTextSplitter` | 识别 Markdown 语法切分 | 普通 Markdown 文档 |
| `HTMLHeaderTextSplitter` | 按 HTML 标题标签切分 | 网页正文、HTML 文档 |
| `HTMLSectionSplitter` | 按 HTML 区块切分 | 结构较强的 HTML 页面 |
| `HTMLSemanticPreservingSplitter` | 保留 HTML 语义结构切分 | 含表格、列表的复杂 HTML |
| `PythonCodeTextSplitter` | 按 Python 函数、类等语法切分 | Python 代码文件 |
| `JSFrameworkTextSplitter` | 按 JavaScript 框架语法切分 | JS/TS 框架相关代码文档 |
| `LatexTextSplitter` | 按 LaTeX 语法切分 | 学术论文、数学公式文档 |
| `RecursiveJsonSplitter` | 递归切分 JSON | 大 JSON 文件，保留层级结构 |
| `SpacyTextSplitter` | 基于 SpaCy 按句子/段落切分 | 多语言文本分句 |
|...|...|...|




```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter=RecursiveCharacterTextSplitter(
    separators=["\n\n", "\n", "。", "！", "？", "；", "，", " ", ""], # 分隔符优先级切分
    chunk_size= 500,
    chunk_overlap= 50,
)

text="""
AI Agent 是一种能够感知环境、自主决策并执行动作的智能系统。与传统对话机器人不同，Agent 不仅可以回答用户问题，还能调用外部工具、访问知识库、执行代码、操作 API，从而完成复杂的多步任务。

一个典型的 Agent 架构通常包含四个核心组件：感知模块负责理解用户输入和上下文信息；规划模块负责拆解任务、制定执行策略；记忆模块负责存储和检索历史对话与知识；执行模块负责调用工具并返回结果。这四个组件协同工作，使 Agent 能够处理超出单次对话范围的复杂场景。

在工程实现上，LangChain 提供了构建 Agent 的完整工具链。通过 LLM、Prompt、Tool 和 Memory 的组合，开发者可以快速搭建一个具备推理和执行能力的智能体。LangGraph 则在此基础上引入了状态机和工作流的概念，支持构建多节点、带循环的复杂 Agent 流程。

RAG 是 Agent 常用的能力之一。通过向量数据库存储文档片段，Agent 可以在回答时先检索相关上下文，再将上下文和问题一起送入大模型生成答案。这种方式有效缓解了大模型的知识滞后和幻觉问题，特别适合企业知识库、产品文档问答等场景。

在实际开发中，Agent 的可靠性取决于多个因素：工具调用的准确性、检索结果的相关性、Prompt 的设计质量，以及错误处理和重试机制的完善程度。建议从小场景开始迭代，逐步增加工具数量和流程复杂度，而不是一开始就追求大而全的架构。
"""

chunks=splitter.split_text(text)
# print(chunks)
print(len(chunks))
for i,chunk in enumerate(chunks):
    print(f'--- 块 {i+1}: {len(chunk)} 字 ---')
    print(chunk)

```

## 16.2 向量索引

向量检索要解决的问题：在海量向量中快速找出与 query 最相似的 top-k 条。

- **Flat（暴力检索）**：逐条计算 query 与库中每个向量的距离再排序，结果精确，但复杂度 O(n)，向量一多延迟线性上涨
- **ANN（Approximate Nearest Neighbor，近似最近邻）**：预先构建索引，用少量召回率的损失换取数量级的速度提升，是向量数据库的标配

| 索引 | 原理 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| Flat | 逐条比对全部向量，精确取 top-k | 召回率 100%，无需建索引、没有参数要调 | O(n) 扫描，库大之后延迟不可控 |
| HNSW | 构建分层导航图，从顶层逐层贪心跳转逼近目标 | 召回与速度均衡，支持增量插入，主流向量库默认方案 | 图结构需常驻内存，内存开销大、建库较慢 |
| IVF | k-means 把向量聚成 nlist 个簇，检索时只扫最近的 nprobe 个簇 | 内存省，适合大规模静态库 | 需要先训练索引，nprobe 太小会漏召，参数敏感 |
| LSH | 用哈希函数把相近向量映射到同一个桶 | 实现简单，高维稀疏数据上有优势 | 召回率不稳定，通用场景较少使用 |
| PQ | 向量分段做聚类压缩成短码，用估算距离比较 | 内存占用极低，适合十亿级向量 | 有损压缩，召回率损失明显 |

距离度量（索引的 `space` 参数，决定"相似"的定义）：

| 度量 | 计算方式 | 适用场景 |
| :--- | :--- | :--- |
| cosine | 1 - 余弦相似度，只看方向不看模长 | 文本 Embedding 最常用 |
| l2 | 欧氏距离的平方 | 图像特征等模长本身有意义的向量 |
| ip | 内积（点积） | 推荐系统等需要模长加权的场景 |

工程经验：小规模（十万级以内）直接用 Chroma 默认的 HNSW 就够了，检索质量的上限更多取决于切块和 Embedding，而不是索引算法；百万级以上再考虑 IVF / PQ 一族（Milvus、Qdrant 等）。

### HNSW

HNSW（Hierarchical Navigable Small World，分层可导航小世界图）= 跳表（Skip List）+ 小世界图（NSW）两个思路的结合，是目前应用最广的 ANN 索引，Chroma 底层就是它的实现（hnswlib 的 fork）。

- **插入**：按概率决定节点进入哪几层，层数越高节点越稀疏，顶层相当于"高速公路"
- **检索**：从顶层入口点出发，每层在邻居中贪心走向离 query 更近的节点，走不动了就下沉一层
- **收敛**：到达底层（包含全部节点）后，在局部邻域里收集候选返回 top-k

| 参数 | 生效阶段 | 含义 | 调大 | 调小 |
| :--- | :--- | :--- | :--- | :--- |
| `max_neighbors`（即 M） | 建库 | 每个节点最多维护的边数，默认 16 | 图更密、召回更高，内存和建库开销更大 | 图稀疏、建库更快，但容易漏召 |
| `ef_construction` | 建库 | 建库时维护的候选队列宽度，默认 100 | 建库更慢，但图质量更高 | 建库快，图质量差 |
| `ef_search` | 检索 | 检索时维护的候选队列宽度，默认 100 | 召回更稳，延迟更高 | 更快，但可能漏掉近邻 |

调参经验：M=16、ef_construction=200 是常用起点；ef_search 是查询时参数，集合创建后还可以用 `.modify()` 调整，其余参数改动需要重建集合。另外 HNSW 索引必须常驻内存，单集合的规模上限实际上就是可用内存的上限。

Chroma 配置 HNSW（新版 langchain-chroma 用 `collection_configuration`，直接用 chromadb 客户端时对应 `create_collection(configuration={'hnsw': {...}})`；早期版本写在 collection metadata 里，用 `hnsw:` 前缀键，如 `hnsw:space`）：

```python
vector_store=Chroma(
    collection_name='docs_hnsw',
    embedding_function=embeddings,
    persist_directory='./chroma_db',
    collection_configuration={
        'hnsw': {
            'space': 'cosine',       # 距离度量：cosine / l2 / ip，默认 l2
            'max_neighbors': 16,     # 即 M，默认 16
            'ef_construction': 200,  # 建库时候选队列宽度，默认 100
            'ef_search': 64,         # 检索时候选队列宽度，默认 100
        }
    },
)
```


```python
import os
import numpy as np
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

# 嵌入模型（与前面保持一致）
embeddings=OpenAIEmbeddings(
    model='qwen3.7-text-embedding',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    check_embedding_ctx_length=False,
    chunk_size=10,
)

texts=[
    "Python 中列表的 append 方法可以在末尾添加元素。",
    "Pandas 的 DataFrame 适合处理结构化表格数据。",
    "向量数据库通过余弦相似度计算文本之间的语义相似性。",
    "Chroma 是一个轻量级嵌入式向量数据库，适合 LLM 原型开发。",
]

# collection_configuration 配置 HNSW 索引参数
# 重复运行会追加数据，想重建先删掉 ./chroma_db 或换个 collection_name
vector_store=Chroma(
    collection_name='docs_hnsw',
    embedding_function=embeddings,
    persist_directory='./chroma_db',
    collection_configuration={
        'hnsw': {
            'space': 'cosine',       # 距离度量：cosine / l2 / ip，默认 l2
            'max_neighbors': 16,     # 即 HNSW 的 M：每个节点最多维护的边数
            'ef_construction': 200,  # 建库时候选队列宽度，默认 100
            'ef_search': 64,         # 检索时候选队列宽度，默认 100
        }
    },
)
vector_store.add_texts(texts)

# 检索：cosine space 下 score = 1 - 余弦相似度，越小越相似
query='Python 如何处理表格数据？'
results=vector_store.similarity_search_with_score(query, k=2)
for doc,score in results:
    print(f'[score {score:.4f}] {doc.page_content}')

# 对比：Flat 暴力精确检索，数据量小时直接用 numpy 算即可
vectors=np.array(embeddings.embed_documents(texts))
query_vector=np.array(embeddings.embed_query(query))
sims=vectors @ query_vector / (np.linalg.norm(vectors, axis=1) * np.linalg.norm(query_vector))
top2=np.argsort(-sims)[:2]  # 余弦相似度越大越相似
for i in top2:
    print(f'[相似度 {sims[i]:.4f}] {texts[i]}')

# ef_search 是查询时参数，可在集合创建后调整（其他参数需重建集合生效）
# vector_store._collection.modify(configuration={'hnsw': {'ef_search': 128}})
```

## 16.3 重排序

向量检索负责"召回"，重排序负责"精排"，两者的分工来自编码方式的差异：

- **Bi-Encoder（向量检索）**：query 和文档各自独立编码成向量，只在向量空间比距离。一次编码、全库复用，快，但对细粒度语义差异不敏感
- **Cross-Encoder（重排序）**：把 query 和候选文档拼在一起过模型，逐对精读输出相关性分数。每个候选都要过一次模型，慢，但精度高得多

标准的两阶段流水线：

1. 召回：向量检索取 top-20 ~ 50，宁多勿漏（正确答案在召回阶段丢了，后面救不回来）
2. 精排：cross-encoder 对候选逐个打分，取 top-3 ~ 5 送进生成，宁准勿多（块太多会稀释注意力）

| 重排序器 | 类型 | 特点 |
| :--- | :--- | :--- |
| Cohere Rerank | 云端 API | 效果好、多语言，按调用量计费 |
| gte-rerank / qwen3-reranker | 阿里云百炼 API | 与本书其他组件共用 DASHSCOPE_API_KEY |
| bge-reranker-v2-m3 | 开源自部署 | 可私有化，需要自己部署推理服务 |
| FlashRank | 开源轻量 | pip 安装即用，无需 GPU 和联网，效果略弱 |

工程经验：重排序按候选数量计费/计时，所以召回的 k 不要吝啬（10~50 都正常），但精排后送给 LLM 的块控制在 3~5 块；另外重排分数与向量相似度不在同一量纲，只用来排序，不要当概率解读。

在 LangChain 中重排序统一抽象为 BaseDocumentCompressor（文档压缩器）：输入 query + 候选文档列表，输出重排后的文档子集，分数写进 doc.metadata['relevance_score']。既可以直接调用 compress_documents()，也可以包进 ContextualCompressionRetriever 里自动完成"召回 → 精排"。


```python
import os
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain_community.document_compressors import DashScopeRerank
# DashScopeRerank 需要 dashscope 包：pip install dashscope

# 嵌入模型（与前面保持一致）
embeddings=OpenAIEmbeddings(
    model='qwen3.7-text-embedding',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    check_embedding_ctx_length=False,
    chunk_size=10,
)

texts=[
    "Python 中列表的 append 方法可以在末尾添加元素。",
    "Pandas 的 DataFrame 适合处理结构化表格数据。",
    "向量数据库通过余弦相似度计算文本之间的语义相似性。",
    "Chroma 是一个轻量级嵌入式向量数据库，适合 LLM 原型开发。",
    "NumPy 的 array 支持向量化运算，比 Python 循环快得多。",
    "处理 Excel 文件时可以用 read_excel 方法读取。",
]

vector_store=Chroma.from_texts(
    texts=texts,
    embedding=embeddings,
    collection_name='docs_rerank',
    persist_directory='./chroma_db',
)
retriever=vector_store.as_retriever(search_kwargs={'k':4}) # 召回阶段：多取不怕，怕的是漏

query='Python 如何处理表格数据？'
docs=retriever.invoke(query)

# 精排阶段：cross-encoder 逐对打分，返回分数最高的 top_n 条
reranker=DashScopeRerank(
    model='gte-rerank', # 百炼的重排序模型，默认值就是它
    top_n=2,
)
reranked=reranker.compress_documents(docs, query)

print('=== 召回结果（按向量相似度）===')
for i,doc in enumerate(docs,1):
    print(f'{i}. {doc.page_content}')

print('\n=== 重排序结果（按相关性分数）===')
for i,doc in enumerate(reranked,1):
    score=doc.metadata.get('relevance_score')
    print(f'{i}. [score {score:.4f}] {doc.page_content}')

# 也可以包在检索器外面，invoke 时自动完成 召回 → 精排：
# from langchain_classic.retrievers import ContextualCompressionRetriever
# （旧版在 from langchain.retrievers import ContextualCompressionRetriever）
# compression_retriever=ContextualCompressionRetriever(
#     base_compressor=reranker,
#     base_retriever=retriever,
# )
# docs=compression_retriever.invoke(query)
```

## 16.4 RAG Agent
将检索器包装成一个工具，Agent 就能在需要时自动搜索知识库。


```python
import os
from langchain_community.document_loaders import reTextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain.tools import tool
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.messages import HumanMessage

loader=TextLoader(file_path=r'')
docs=loader.load()
splitter=RecursiveCharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=30
)
chunkc=splitter.split_documents(docs)

embeddings=OpenAIEmbeddings(
    model='qwen3.7-text-embedding',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    check_embedding_ctx_length=False,
    chunk_size=10,
)

vector_store = Chroma.from_documents( # 通常用于首次建库
    documents=chunks,
    embedding=embeddings,
    collection_name='docs_01',
    persist_directory="./chroma_db",
)
retriever=vector_store.as_retriever(search_kwargs={'k':3})

# 后续加载
# vector_store=Chroma(
#     embedding_function=embeddings,
#     collection_name='docs_01',
#     persist_directory="./chroma_db",
# )
# vector_store.add_texts(chunks) # 默认不会自动带metadata
# 追加不会自动去重。想避免重复，最好给文档设置固定 ids，或者用 source + 页码 / chunk_hash 做 ID：

# def make_doc_id(doc: Document) -> str:
#     source = doc.metadata.get("source", "unknown")
#     content = doc.page_content.encode("utf-8")
#     short_hash = hashlib.md5(content).hexdigest()[:12]
#     return f"{source}:{short_hash}"

# def upsert_documents(vector_store: Chroma, documents: list[Document]):
#     ids = [make_doc_id(d) for d in documents]
#     vector_store.add_documents(documents=documents, ids=ids)

# upsert_documents(vector_store, new_docs)

# 删除某个文件的所有块
# existing = db.get(where={"source": "rag.txt"})
# if existing["ids"]:
#     db.delete(ids=existing["ids"])

@tool
def search_knowledge_base(query:str)->str:
    """
    在知识库中获取准确信息。

    Args:
        query: 搜索关键词或问题
    """
    results=retriever.invoke(query)
    if not results:
        return "未找到相关信息，请尝试换一种方式查询"
    # return "\n---\n".join(result.page_content for result in results) 

    # 带元数据：
    parts=[]
    for i,result in enumerate(results,1):
        source=result.metadata.get('source','未知来源')
        parts.append(f'[来源 {i}: {source}]\n{result.page_content}')
    return "\n\n".join(parts) # 大模型接受字符串输入

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

agent=create_agent(
    model=model,
    tools=[search_knowledge_base],
    system_prompt="""你是一个友好的助手。

## 知识库工具规则
1. 对于用户的问题，可以使用 search_knowledge_base 工具查询
2. 基于检索到的信息回答，不要编造知识库中没有的内容
3. 如果知识库中没有相关信息，诚实地告诉用户
4. 回答时如果需要引用资料，请在句末标注来源，例如：[来源 1]、[来源 2]。
5. 回答要友好、简洁、准确"""
)

result = agent.invoke({"messages": [HumanMessage(content='')]})
print(f"{result['messages'][-1].content}")
```

## 16.5 上下文感知检索
即使拥有了先进的智能体化 RAG 框架，传统文档分块方法本身存在的根本性缺陷，仍然是限制 RAG 系统性能的瓶颈。

标准分块方法无论是固定大小切分还是递归切分，都不可避免地将紧密关联的上下文分离。

一个孤立的文本块如“该公司第二季度的收入增长了 3%”，脱离原始上下文后无法回答代词指代（“该公司”是哪家公司？）、时间参照（报告发布于何时？）或实体关系（与哪个产品线相关？）等关键问题。这种上下文丢失在信息嵌入阶段就造成了语义信息的严重损失，直接导致后续检索准确率下降。

为了解决这个问题，Anthropic 提出了“上下文感知检索（Contextual Retrieval）”。

核心思想：在对文本块进行向量化索引之前，先利用 LLM 为其生成一段简短的、包含核心上下文的“前缀摘要”，然后将前缀与原始文本块拼接后再索引。

例如系统可能生成前缀：“[本段内容节选自 ACME 公司 2025 年 Q2 财务报告的‘关键业绩指标’章节]”。通过这种方式，原本模糊不清的文本块被重新锚定在其原始的语义环境中。

代价是索引阶段额外 LLM 调用，但通过 prompt caching（对相同前缀的重复调用成本更低）完全可控。据 Anthropic 研究数据，此技术结合 BM25 可将检索失败率降低 49%，再结合重排序器降幅达 67%。

### 实现步骤

1. 整篇文档和切好的块一起交给 LLM，让 LLM 只输出这块内容在全文中的背景（所属章节、涉及实体、前后关系），不重复块本身的内容
2. "前缀 + 原始块"拼接，替换原来的块去做 Embedding 和索引
3. 检索和生成阶段不变，只是检索回来的块自带上下文

Prompt caching：同一文档的所有块调用中，文档前缀完全相同，命中缓存后这部分输入按缓存价计费，额外成本主要是每块一句话的输出。文档越长、切得块越多，缓存省得越多。

另外两个常与之搭配的变体（出自 Anthropic 同一篇博客）：

- **查询侧上下文改写**：把用户问题连同原文档一起给 LLM，先改写成"独立完整、不依赖对话历史"的查询再检索，适合多轮对话里"它""这个方案"这类指代
- **混合检索 + 重排序**：BM25（稀疏，擅长精确词匹配）和向量（稠密，擅长语义）各自取 top-k 合并去重，再交给重排序器精选（见 16.3）——块越小越碎，这个组合的收益越明显


```python
import os
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain.chat_models import init_chat_model
from langchain_chroma import Chroma

loader=TextLoader(file_path=r'', encoding='utf-8')
docs=loader.load()
document=docs[0].page_content # 整篇文档，作为生成前缀时的上下文

splitter=RecursiveCharacterTextSplitter(
    separators=["\n\n", "\n", "。", "！", "？", "；", "，", " ", ""],
    chunk_size=200,
    chunk_overlap=30,
)
chunks=splitter.split_text(document)
print(f'共切出 {len(chunks)} 块')

model = init_chat_model(
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    model='openai:deepseek-v4.1-flash',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

embeddings=OpenAIEmbeddings(
    model='qwen3.7-text-embedding',
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv('DASHSCOPE_API_KEY'),
    check_embedding_ctx_length=False,
    chunk_size=10,
)

CONTEXT_PROMPT='''你是一个文档分析助手。下面是完整文档，以及从文档中切出的一个片段。

<document>
{document}
</document>

<chunk>
{chunk}
</chunk>

请用一两句话简要说明该片段在整篇文档中的位置与背景（所属章节、涉及的实体、与前后内容的关系）。
要求：只输出背景说明本身，不要重复或解释片段的内容。'''

# 给每个块生成上下文前缀（同一文档的 <document> 部分完全相同，可命中 prompt cache）
contextual_chunks=[]
for i,chunk in enumerate(chunks,1):
    context=model.invoke(CONTEXT_PROMPT.format(document=document, chunk=chunk))
    contextual_chunks.append(f'{context.content}\n\n{chunk}')
    print(f'--- 块 {i} 前缀：{context.content}')

# 用带前缀的文本建索引（查询、Agent 部分与普通 RAG 完全相同）
vector_store=Chroma.from_texts(
    texts=contextual_chunks,
    embedding=embeddings,
    collection_name='docs_ctx',
    persist_directory='./chroma_db',
)
retriever=vector_store.as_retriever(search_kwargs={'k':3})

results=retriever.invoke('第二季度收入增长了多少？') # 示例查询
for result in results:
    print(result.page_content)
```
