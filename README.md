# Z-Clear · Trade Document Workflow Prototype

[English](#english) · [中文](#中文) · [Product case study / 产品案例](docs/product-case-study.md) · [Demo video](https://drive.google.com/file/d/1daulKDFL0OpkRTTyUwDFxpbITLLCjyUK/view?usp=drive_link)

**UMHackathon 2026 · Domain 1** — A prototype for turning unstructured trade-document text into structured fields and inspectable workflow states.

## English

### User problem and journey

Trade-document reviewers need to identify item names, HS codes and weights in inconsistent text. Z-Clear explores this journey: submit text → extract structured fields → inspect session status → request regulation context for human review.

### Implemented capabilities

- LLM-based field extraction with Pydantic models and regex fallback for some failure paths.
- FastAPI endpoints for extraction, session lookup and Sentinel retrieval.
- SQLAlchemy / SQLite session records and English, Chinese and Malay status labels.
- Sentinel module for embeddings, regulation retrieval and context generation; requires model access and populated regulation data.
- Extractor and Sentinel test files in [tests/](tests/). Their existence is not a claim that a fresh deployment has passed all checks.

**Stack:** Python · FastAPI · SQLAlchemy · SQLite · OpenAI-compatible SDK · HTML · Tailwind CSS · JavaScript.

### Run locally

```bash
git clone https://github.com/guruixi498-source/Z-Clear.git
cd Z-Clear
python -m pip install -r requirements.txt
```

Create a local `.env` with your provider credentials:

```dotenv
ILMU_API_KEY=your_api_key_here
ILMU_API_BASE=https://chat.ilmu.ai/api/v1
```

The extractor requests `ilmu-glm-5.1`; Sentinel requests `embedding-3` and `glm-4`. Your endpoint must support the models used. Then run:

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000`; API docs are at `/docs`.

### Current boundaries

- **Demo database reset:** `main.py` currently drops and recreates database tables at startup. Use disposable local data; this version is not a durable production deployment.
- `/extract` currently marks a successful response `COMPLETED` without propagating the extractor's separate completeness status. Review missing fields explicitly.
- Model fallback does not guarantee uptime or extraction accuracy. Regulation output needs source verification and human review; it is not a legal determination.
- No measured reduction in trade delays, production adoption or compliance accuracy is claimed.

## 中文

### 用户问题与流程

贸易单据审核者需要从格式不统一的文本中找出品名、HS 编码与重量。项目探索“提交文本 → 字段提取 → 查看处理状态 → 检索法规上下文 → 人工复核”的流程。

### 已实现能力

- 基于大模型的字段提取、Pydantic 结构定义，以及部分异常路径中的正则回退。
- FastAPI 提取、会话查询与 Sentinel 检索接口。
- SQLAlchemy / SQLite 会话记录，英、中、马来语状态显示。
- Sentinel 向量生成、法规检索与上下文生成模块；需要相应模型服务和已导入的法规数据。
- 提取与 Sentinel 测试文件，可作为实现证据；本次文档整理未运行完整测试。

### 产品取舍与边界

先把非结构化文本和处理状态变得可检查，再辅助人工审核。当前是黑客松原型，不宣称全自动合规判定或已验证的效率收益。

**启动会重建数据库表，现有数据会被清空。** 请仅使用可丢弃的演示数据。提取接口目前也未把字段不完整状态完整传递至最终状态，人工仍需检查缺失字段。回退机制不代表零故障承诺，检索生成内容不保证政策正确性。

本地运行步骤见上方；[产品案例](docs/product-case-study.md)说明流程、取舍与后续验证计划。[Sentinel 技术说明](docs/sentinel_agent.md)提供模块细节。

## Code map

| File | Responsibility |
| --- | --- |
| [main.py](main.py) | HTTP routes and session workflow |
| [agents/extractor.py](agents/extractor.py) | Structured extraction and fallback |
| [agents/sentinel_agent.py](agents/sentinel_agent.py) | Retrieval-assisted context |
| [database.py](database.py) | Session and regulation models |
| [static/index.html](static/index.html) | Demo interface |

## License

[MIT](LICENSE). Existing project documentation records AI-assisted development with Trae AI; that does not replace review of generated code.
