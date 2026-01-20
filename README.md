# 基于本地知识库构建RAG应用
https://help.aliyun.com/zh/model-studio/build-rag-application-based-on-local-retrieval


## 安装依赖
```
pip install -r requirements.txt
```

## 配置API KEY
 - 先在阿里云百炼平台获取一个API Key。请参考[获取API Key](https://bailian.console.aliyun.com/?spm=a2c4g.11186623.0.0.2ecc2fcahcfASj&apiKey=1#/api-key)。

 - 在PowerShell中运行以下命令。
```powershell
# 用您的百炼API Key代替YOUR_DASHSCOPE_API_KEY
[Environment]::SetEnvironmentVariable("DASHSCOPE_API_KEY", "YOUR_DASHSCOPE_API_KEY", [EnvironmentVariableTarget]::User)
```
 - 打开新的powershell 窗口, 运行以下命令验证环境变量是否设置成功。
```powershell
echo $env:DASHSCOPE_API_KEY
```

## 修改嵌入的模型 (可选)
本应用默认使用阿里云百炼提供的嵌入模型API。如果您计划使用本地部署的嵌入模型，可以参考以下内容：

1. 请在local_rag_qwen目录下运行以下命令（以下载通义实验室提供的GTE文本向量-中文-通用领域-large模型为例），将嵌入模型下载到local_rag/modelscope文件夹中：
```
modelscope download --model iic/nlp_gte_sentence-embedding_chinese-large --local_dir modelscope/iic/nlp_gte_sentence-embedding_chinese-large
```

2. 更改chat.py与create_kb.py中的嵌入模型配置部分，将以下部分取消注释：
```python
# from langchain_community.embeddings import ModelScopeEmbeddings
# from llama_index.embeddings.langchain import LangchainEmbedding
# embeddings = ModelScopeEmbeddings(model_id="modelscope/iic/nlp_gte_sentence-embedding_chinese-large")
# EMBED_MODEL = LangchainEmbedding(embeddings)
```

## 运行应用
 - 新建一个终端会话窗口，在local_rag_qwen目录下运行以下命令启动应用：
```
uvicorn main:app --port 7866
```
 - 然后访问127.0.0.1:7866即可使用应用。