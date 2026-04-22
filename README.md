# P4 RAG 项目案例 — 智能客服知识库

一个基于 **LangChain + Chroma + 阿里云百炼（DashScope）** 的轻量级 RAG（Retrieval-Augmented Generation）演示项目，提供「知识库上传」与「智能问答」两个 Streamlit Web 页面，适合作为企业智能客服场景的最小可运行范例。

---

## ✨ 功能特性

- 📚 **知识库管理**：通过网页上传 `.txt` 文件，自动分块、向量化并写入 Chroma
- 🧠 **RAG 问答链**：检索相关片段 → 拼接 Prompt → 调用通义千问（qwen3-max）生成回答
- 💬 **多轮对话**：按 `session_id` 持久化对话历史到本地文件
- 🔁 **MD5 去重**：相同内容不会被重复写入向量库
- 🧩 **模块化设计**：UI、RAG 链、向量库、知识库服务、历史存储各司其职

---

## 🏗️ 项目结构

```
P4_RAG项目案例/
├── app_file_uploader.py     # Streamlit：知识库上传页面
├── app_qa.py                # Streamlit：智能问答页面
├── rag.py                   # RAG 链（检索 + Prompt + LLM）
├── knowledge_base.py        # 知识库入库服务（分块、MD5 去重、写向量库）
├── vector_stores.py         # 向量检索器封装
├── file_history_store.py    # 基于本地文件的对话历史
├── config_data.py           # 模型名、分块参数、路径等统一配置
│
├── data/                    # 待入库的原始语料（已被 .gitignore 忽略）
├── chat_history/            # 对话历史（运行时生成，已忽略）
├── chroma_db/               # Chroma 向量库持久化目录（运行时生成，已忽略）
└── md5.text                 # 已入库内容的 MD5 记录（运行时生成，已忽略）
```

---

## 🔑 环境变量配置（重要）

> **本项目不在代码中硬编码任何 API Key。所有密钥均通过系统环境变量读取**，LangChain 的 `DashScopeEmbeddings` 与 `ChatTongyi` 会自动从环境变量加载。

### 必需环境变量

| 变量名 | 说明 | 获取方式 |
| --- | --- | --- |
| `DASHSCOPE_API_KEY` | 阿里云百炼（DashScope）API Key，用于 embedding 和 chat 模型调用 | [百炼控制台](https://bailian.console.aliyun.com/) → API-KEY 管理 |

### 设置方法

**Windows（PowerShell，当前会话）**
```powershell
$env:DASHSCOPE_API_KEY = "sk-xxxxxxxxxxxxxxxx"
```

**Windows（永久生效）**
```powershell
setx DASHSCOPE_API_KEY "sk-xxxxxxxxxxxxxxxx"
# 设置完成后需重新打开终端
```

**macOS / Linux（当前会话）**
```bash
export DASHSCOPE_API_KEY="sk-xxxxxxxxxxxxxxxx"
```

**macOS / Linux（永久生效）**
```bash
echo 'export DASHSCOPE_API_KEY="sk-xxxxxxxxxxxxxxxx"' >> ~/.bashrc   # 或 ~/.zshrc
source ~/.bashrc
```

### 验证环境变量是否生效

```bash
# Windows PowerShell
echo $env:DASHSCOPE_API_KEY

# macOS / Linux
echo $DASHSCOPE_API_KEY
```

> ⚠️ **安全提醒**：请勿将 API Key 写入源码、提交到 Git、或粘贴到公共分享渠道。`.env`、`*.key` 等文件已在 `.gitignore` 中忽略。

---

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone <your-repo-url>
cd P4_RAG项目案例
```

### 2. 创建虚拟环境并安装依赖

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install streamlit langchain langchain-chroma langchain-community langchain-text-splitters dashscope
```

### 3. 配置 API Key

参考上文「[环境变量配置](#-环境变量配置重要)」设置 `DASHSCOPE_API_KEY`。

### 4. 启动知识库上传页面

```bash
streamlit run app_file_uploader.py
```
浏览器会自动打开上传页面，选择 `.txt` 文件 → 自动入库。项目 `data/` 目录下附带了示例语料：尺码推荐、洗涤养护、颜色选择。

### 5. 启动智能问答页面

```bash
streamlit run app_qa.py
```
在输入框中提问，例如：
- “针织毛衣如何保养？”
- “我体重 180 斤，尺码怎么选？”

### 6. CLI 烟雾测试（可选）

```bash
python rag.py
```

---

## ⚙️ 可调参数（`config_data.py`）

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `chunk_size` | `1000` | 文本分块最大字符数 |
| `chunk_overlap` | `100` | 相邻分块重叠字符数 |
| `max_split_char_number` | `1000` | 文本长度超过该阈值才分块 |
| `similarity_threshold` | `1` | 每次检索返回的文档数 k |
| `embedding_model_name` | `text-embedding-v4` | DashScope 嵌入模型 |
| `chat_model_name` | `qwen3-max` | 通义千问对话模型 |
| `collection_name` | `rag` | Chroma 集合名 |
| `persist_directory` | `./chroma_db` | Chroma 持久化目录 |

---

## 🧭 工作流程

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  用户上传 TXT │ → │  文本分块     │ → │  Embedding   │
└──────────────┘   └──────────────┘   └──────┬───────┘
                                             ▼
                                      ┌──────────────┐
                                      │   Chroma DB  │
                                      └──────┬───────┘
                                             ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  用户提问     │ → │  向量检索     │ → │ Prompt 拼装  │
└──────────────┘   └──────────────┘   └──────┬───────┘
                                             ▼
                                      ┌──────────────┐
                                      │ ChatTongyi   │ → 回答
                                      └──────────────┘
```

---

## 📝 开发约定

- Python 代码遵循 PEP 8，4 空格缩进
- 模块：`snake_case`，类：`PascalCase`
- Streamlit UI 只写在 `app_*.py`，业务逻辑放在 service 模块
- 统一配置写在 `config_data.py`，不在各文件散落硬编码

---

## 🛡️ 安全与隐私

- 所有 API Key **仅通过环境变量** 传入，不入仓
- `data/`、`chat_history/`、`chroma_db/`、`md5.text` 等运行时产物已在 `.gitignore` 中忽略
- 请勿提交包含真实用户对话或敏感业务数据的历史文件

---

## 📄 License

本项目仅用于学习与演示目的。
