# 学校公选课 Multi-Agent 推荐系统

面向教务选课场景的 AI Agent 项目。学生用自然语言描述选课偏好，系统从真实公选课数据集中召回课程、排序、检查选课风险，并返回可解释的推荐结果。

## 快速启动

### 1. 准备环境

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .\.venv\Scripts\Activate.ps1
pip install -r python/requirements.txt
```

### 2. 配置 LLM 和向量模型

创建 `python/.env`：

```env
LLM_API_KEY=你的API Key
LLM_BASE_URL=https://api.deepseek.com
LLM_MODEL=deepseek-v4-pro

EMBEDDING_PROVIDER=local
```

### 3. 启动 Docker 服务

```bash
docker compose -f docker-compose.python.yml --profile python up -d --build
```

### 4. 导入课程数据

```bash
cd python
python scripts/ingest_course_dataset.py --limit 20  # 少量验证
python scripts/ingest_course_dataset.py              # 完整导入
```

### 5. 测试

```bash
curl http://localhost:8000/health
```

```bash
curl -sS -X POST "http://localhost:8000/api/v1/recommend" \
  -H "Content-Type: application/json" \
  --data-binary "@python/scripts/curl_recommend_payload.json"
```

## Agent 编排

```
学生自然语言需求
  → SupervisorOrchestrator
    → Phase 1 并行：学生画像 Agent + 课程召回 Agent
    → Phase 2 并行：课程重排 Agent + 可行性检查 Agent
    → Phase 3 串行：推荐理由 Agent
  → 课程列表 + 推荐理由 + 风险提醒
```

## 技术栈

FastAPI · LangGraph · Multi-Agent · Milvus · MySQL · Redis · Docker · OpenAI-Compatible LLM

## License

MIT
