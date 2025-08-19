# LangSmith: Production-Ready LLM Application Development

This repository demonstrates **LangSmith**, the essential platform for building, monitoring, and optimizing production-level LLM applications. LangSmith transforms experimental AI prototypes into robust, scalable, and reliable production systems.

## What is LangSmith?

**LangSmith** is LangChain's comprehensive DevOps platform specifically designed for Large Language Model applications. It bridges the gap between AI experimentation and production deployment by providing enterprise-grade tools for LLM application lifecycle management.

### Core Capabilities

#### 🔍 **Observability & Tracing**
- **Real-time monitoring** of every LLM call, chain execution, and agent action
- **Distributed tracing** across complex multi-step workflows
- **Performance metrics** including latency, token usage, and cost tracking
- **Error tracking** with detailed stack traces and context

#### 📊 **Evaluation & Testing**
- **Automated testing** with custom evaluation datasets
- **A/B testing** for prompt variations and model comparisons
- **Regression testing** to ensure model updates don't break existing functionality
- **Custom metrics** for domain-specific evaluation criteria

#### 🐛 **Debugging & Optimization**
- **Step-by-step execution** visibility for complex chains
- **Input/output inspection** at every stage of processing
- **Bottleneck identification** for performance optimization
- **Cost analysis** and optimization recommendations

#### 🚀 **Production Deployment**
- **Version control** for prompts, chains, and configurations
- **Rollback capabilities** for quick recovery from issues
- **Environment management** (dev, staging, production)
- **Team collaboration** with shared workspaces and access controls

## Why LangSmith for Production Applications?

### Traditional LLM Development Challenges
- **Black box behavior**: Difficult to understand why models produce specific outputs
- **Inconsistent performance**: Models work in testing but fail in production
- **Cost management**: Unexpected token usage and API costs
- **Quality assurance**: No systematic way to test and validate LLM applications
- **Debugging complexity**: Hard to trace issues in multi-step AI workflows

### LangSmith Solutions
- **Complete visibility** into every aspect of your LLM application
- **Systematic evaluation** with quantitative metrics and human feedback
- **Cost optimization** through detailed usage analytics and recommendations
- **Quality gates** with automated testing and validation pipelines
- **Production monitoring** with alerts and performance dashboards

## LangSmith Integration Examples

This repository showcases LangSmith's capabilities across different LLM application patterns:

### Current Examples

#### 📝 **Basic LLM Monitoring** (`1_simple_llm_call.py`)
- **Automatic tracing** of simple LLM calls
- **Token usage tracking** and cost monitoring
- **Response time measurement**
- **Error logging** and debugging

#### 🔗 **Sequential Chain Observability** (`2_sequential_chain.py`)
- **Multi-step workflow tracing** with detailed execution paths
- **Model comparison** (GPT-4o vs GPT-4o-mini performance)
- **Custom run configuration** with tags and metadata
- **Production-ready monitoring** setup

**Key LangSmith Features Demonstrated:**
```python
# Production monitoring configuration
config = {
    "run_name": "Sequential Chain",
    "tags": ["LLM App", "Report Generation", "Summarization"],
    "metadata": {
        "Model1": "gpt-4o",
        "Model1_Temperature": 0.7,
        "Model2": "gpt-4o-mini",
        "Model2_Temperature": 0.5,
        "Parser": "StrOutputParser"
    }
}
```

### Planned Advanced Examples

#### 🧠 **RAG (Retrieval-Augmented Generation) with LangSmith**
- **Document retrieval tracing** with vector database queries
- **Context relevance evaluation** and scoring
- **Retrieval performance optimization**
- **Knowledge base version control**

#### 🤖 **AI Agents with LangSmith**
- **Agent decision-making transparency** with tool usage tracking
- **Multi-agent conversation monitoring**
- **Tool execution tracing** and performance analysis
- **Agent behavior evaluation** and optimization

#### 🕸️ **LangGraph Workflows with LangSmith**
- **Complex workflow visualization** with node-by-node execution
- **State management tracking** across graph nodes
- **Conditional logic monitoring** and debugging
- **Workflow performance optimization**

## LangSmith Setup & Configuration

### Prerequisites
- **LangSmith Account**: Sign up at [smith.langchain.com](https://smith.langchain.com)
- **API Keys**: OpenAI API key and LangSmith API key
- **Python 3.8+**: Required for LangChain and LangSmith

### Installation

1. **Clone and setup environment**
   ```bash
   git clone <repository-url>
   cd LangSmith
   python -m venv langsmith
   source langsmith/bin/activate  # Windows: langsmith\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Configure LangSmith Integration**
   Create a `.env` file with your credentials:
   ```env
   # OpenAI Configuration
   OPENAI_API_KEY=your_openai_api_key_here

   # LangSmith Configuration
   LANGCHAIN_API_KEY=your_langsmith_api_key_here
   LANGCHAIN_TRACING_V2=true
   LANGCHAIN_PROJECT=your_project_name
   LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
   ```

3. **Verify LangSmith Connection**
   ```bash
   python -c "from langsmith import Client; print('LangSmith connected:', Client().info())"
   ```

### Key Dependencies
- **LangSmith** (`langsmith==0.4.13`) - Production monitoring and evaluation
- **LangChain** (`langchain==0.3.27`) - LLM application framework
- **LangChain-OpenAI** (`langchain-openai==0.3.29`) - OpenAI model integration
- **LangGraph** (planned) - Complex workflow orchestration

## Production Best Practices with LangSmith

### 🎯 **Evaluation Strategies**
- **Baseline establishment** with initial model performance metrics
- **Continuous evaluation** with automated test suites
- **Human-in-the-loop** feedback integration
- **Custom scoring** for domain-specific requirements

### 📈 **Monitoring & Alerting**
- **Performance thresholds** for response time and accuracy
- **Cost monitoring** with budget alerts and optimization recommendations
- **Error rate tracking** with automatic incident detection
- **Usage analytics** for scaling decisions

### 🔄 **Deployment Workflows**
- **Staged deployments** (dev → staging → production)
- **A/B testing** for prompt and model variations
- **Rollback strategies** for quick issue resolution
- **Version control** for prompts, chains, and configurations

## Learning Path

### Phase 1: Foundation ✅
- [x] Basic LLM call monitoring
- [x] Sequential chain tracing
- [x] LangSmith configuration and setup

### Phase 2: Advanced Patterns (Coming Soon)
- [ ] **RAG Implementation** with retrieval tracing
- [ ] **Agent Development** with tool usage monitoring
- [ ] **LangGraph Workflows** with complex state management

### Phase 3: Production Deployment
- [ ] Custom evaluation metrics
- [ ] Automated testing pipelines
- [ ] Performance optimization
- [ ] Cost management strategies

## Resources & Documentation

### LangSmith Specific
- [LangSmith Platform](https://smith.langchain.com) - Main platform
- [LangSmith Documentation](https://docs.smith.langchain.com/) - Complete guide
- [LangSmith Python SDK](https://python.langchain.com/docs/langsmith/) - Integration docs

### Related Technologies
- [LangChain Documentation](https://python.langchain.com/) - Core framework
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/) - Workflow orchestration
- [OpenAI API Documentation](https://platform.openai.com/docs/) - Model integration

---

**🚀 Building Production-Ready LLM Applications with LangSmith**

*This repository demonstrates the journey from prototype to production using LangSmith's comprehensive monitoring, evaluation, and optimization capabilities.*