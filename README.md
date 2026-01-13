# 就业指导 AI Agent

一个智能就业指导助手，帮助大学生和社会新人了解就业市场、分析用工趋势、提供个性化职业建议。

## 🌟 核心功能

- **就业市场搜索**：实时搜索各行业岗位需求、薪资水平、行业动态
- **趋势分析**：生成特定行业和地区的就业趋势报告
- **用户画像分析**：根据个人信息（专业、技能、经验、兴趣等）生成结构化画像
- **个性化建议**：结合用户画像和市场数据，提供定制化求职策略

## 📦 项目结构

```
.
├── config                       # 配置文件目录
│   └── agent_llm_config.json    # Agent模型配置和系统提示词
├── src                          # 源代码目录
│   ├── agents                   # Agent核心逻辑
│   │   └── agent.py             # Agent构建和工具编排
│   ├── tools                    # 工具定义
│   │   ├── web_search_tool.py   # 联网搜索工具
│   │   └── user_profile_tool.py # 用户画像工具
│   ├── utils                    # 工具类
│   └── main.py                  # API服务入口
├── assets                       # 资源目录
├── scripts                      # 脚本目录
├── tests                        # 测试目录
└── requirements.txt             # Python依赖包
```

## 🚀 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置环境变量

确保以下环境变量已设置（通常由Coze平台自动配置）：
- `COZE_WORKSPACE_PATH`: 项目工作目录
- `COZE_WORKLOAD_IDENTITY_API_KEY`: API密钥
- `COZE_INTEGRATION_MODEL_BASE_URL`: 模型服务地址

### 3. 本地测试

```bash
# 方式1：使用HTTP服务
bash scripts/http_run.sh -m http -p 5000

# 方式2：直接运行
python -m src.main -m http -p 5000
```

访问 `http://localhost:5000/health` 检查服务状态。

## 📡 API使用示例

### 运行Agent（获取完整结果）

```bash
curl -X POST http://localhost:5000/run \
  -H "Content-Type: application/json" \
  -d '{
    "type": "query",
    "session_id": "test_session",
    "content": {
      "query": {
        "prompt": [{
          "type": "text",
          "content": {"text": "我想了解前端开发的就业市场"}
        }]
      }
    }
  }'
```

### 流式获取回复

```bash
curl -X POST http://localhost:5000/stream_run \
  -H "Content-Type: application/json" \
  -d '{
    "type": "query",
    "session_id": "test_session",
    "content": {
      "query": {
        "prompt": [{
          "type": "text",
          "content": {"text": "我是计算机专业应届生，会Python，想找后端开发工作"}
        }]
      }
    }
  }'
```

## 🔧 自定义和扩展

### 修改Agent行为

编辑 `config/agent_llm_config.json` 中的 `sp` 字段来调整Agent的系统提示词。

### 添加新工具

1. 在 `src/tools/` 目录创建新文件
2. 使用 `@tool` 装饰器定义函数
3. 在 `src/agents/agent.py` 中注册工具

示例：

```python
from langchain.tools import tool, ToolRuntime

@tool
def my_custom_tool(param: str, runtime: ToolRuntime) -> str:
    """工具描述"""
    return "工具结果"
```

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 开发流程

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 代码规范

- 遵循 PEP 8 Python代码规范
- 添加必要的注释和文档字符串
- 确保所有测试通过

## 📝 使用场景示例

### 场景1：查询就业市场

**用户输入**：`搜索北京Java开发岗位需求`

**输出**：包含薪资水平、岗位要求、活跃企业的详细报告

### 场景2：个性化建议

**用户输入**：`我是计算机专业应届生，会Python，有实习经验，想去上海工作`

**输出**：基于个人画像的求职策略、技能提升建议、薪资预期

## 🔐 鉴权和部署

当前版本默认无鉴权限制。在生产环境中，建议：

1. 添加 API Key 验证
2. 实现速率限制
3. 配置 HTTPS 证书

## 📄 许可证

[根据实际情况添加]

## 📞 联系方式

[根据实际情况添加]