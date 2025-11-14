# 文档对话业务逻辑详细说明

## 📋 目录

1. [系统概述](#系统概述)
2. [核心流程](#核心流程)
3. [意图识别](#意图识别)
4. [意图处理](#意图处理)
5. [辅助服务](#辅助服务)
6. [配置参数](#配置参数)
7. [数据模型](#数据模型)
8. [业务规则](#业务规则)

---

## 系统概述

### 功能定位

文档对话系统是一个基于RAG(检索增强生成)的智能文档助手,支持:
- 📚 **文档问答**: 基于文档内容回答用户问题
- 📝 **文档摘要**: 生成文档的结构化摘要
- 📥 **文档下载**: 提供文档下载链接
- 📊 **文档对比**: 对比多个文档的异同
- 🔍 **文档搜索**: 在文档库中搜索相关文档

### 技术架构

```
用户请求
    ↓
DocumentLibraryChatService (主服务)
    ↓
意图识别 (IntentDetectionService)
    ↓
根据意图分发处理:
    ├─ 文档摘要 → DocumentSummaryService
    ├─ 文档下载 → 直接处理
    ├─ 文档对比 → DocumentComparisonService
    ├─ 文档搜索 → DocumentSearchService
    └─ RAG问答 → 向量检索 + LLM生成
```

### 核心依赖

- **AI服务**: DashScope (阿里云)
  - LLM模型: `qwen-turbo`
  - Embedding模型: `text-embedding-v4` (1536维)
- **向量数据库**: DashVector (阿里云)
- **关系数据库**: MySQL
- **文件存储**: 阿里云OSS

---

## 核心流程

### 主流程: `chat_with_documents()`

**入口方法**: `DocumentLibraryChatService.chat_with_documents()`

**输入参数**:
```python
{
    "user_id": 1,                    # 必填: 用户ID
    "space_id": 4,                   # 可选: 空间ID
    "document_ids": [52, 53],        # 可选: 文档ID列表
    "message": "这个文档讲了什么?",   # 必填: 用户消息
    "session_id": 112,               # 可选: 会话ID(不传则创建新会话)
    "session_title": "文档对话",      # 可选: 会话标题
    "auto_detect_intent": true       # 可选: 是否自动识别意图(默认true)
}
```

**处理步骤**:

#### 步骤1: 获取或创建会话

**逻辑**:
```python
if session_id:
    # 查找已有会话
    session = ChatSession.objects.get(id=session_id, user_id=user_id)
    # 更新会话时间
    session.updated_at = now()
else:
    # 创建新会话
    session = ChatSession.objects.create(
        user_id=user_id,
        title=session_title or "文档对话",
        model=llm_model
    )
```

**规则**:
- 会话必须属于当前用户
- 会话不能是已删除状态 (`deleted_at__isnull=True`)
- 每次访问会话都更新 `updated_at` 时间戳

#### 步骤2: 意图识别

**逻辑**:
```python
if auto_detect_intent:
    intent_result = intent_service.detect(message, document_ids)
    # 返回: {
    #     'intent': 'summary',
    #     'confidence': 0.95,
    #     'method': 'hybrid',
    #     'reason': '判断理由'
    # }
```

**支持的意图类型**:
1. `summary` - 文档摘要
2. `download` - 文档下载
3. `comparison` - 文档对比
4. `search` - 文档搜索
5. `rag_answer` - RAG问答(默认)

**识别方法**: 详见 [意图识别](#意图识别) 章节

#### 步骤3: 根据意图分发处理

**分发逻辑**:
```python
if intent == 'summary':
    return _handle_summary_intent(...)
elif intent == 'download':
    return _handle_download_intent(...)
elif intent == 'comparison':
    return _handle_comparison_intent(...)
elif intent == 'search':
    return _handle_search_intent(...)
else:  # 默认: rag_answer
    return _handle_rag_intent(...)
```

---

## 意图识别

### IntentDetectionService

**初始化配置**:
```python
{
    "method": "hybrid",              # 识别方法: rule | llm | hybrid
    "llm_model": "qwen-turbo",       # LLM模型
    "confidence_threshold": 0.8      # 置信度阈值
}
```

### 识别方法

#### 1. 规则匹配 (Rule-based)

**优先级顺序**:
1. **下载** (最高优先级)
2. **对比** (需要多个文档)
3. **摘要** (需要文档)
4. **搜索** (无文档或明确搜索意图)
5. **RAG问答** (默认)

**关键词定义**:
```python
keywords = {
    'summary': ['总结', '概括', '摘要', '主要讲', '要点', '提炼',
                '完整文档', '全文', '整个文档', '所有内容'],
    'download': ['下载', '下载链接', '给我链接', '原始文件', '导出'],
    'comparison': ['对比', '比较', '差异', '区别', '哪个更好', '有什么不同'],
    'search': ['搜索', '查找', '哪些文档', '找一下', '包含'],
    'rag_answer': ['是什么', '如何', '怎么', '为什么', '什么是',
                   '介绍', '解释', '说明', '讲解', '原理']
}
```

**匹配规则**:
```python
def _detect_by_rules(message, document_ids):
    message_lower = message.lower()

    # 1. 下载 (最高优先级)
    if match_keywords(message_lower, keywords['download']):
        if document_ids:
            return {'intent': 'download', 'confidence': 1.0}

    # 2. 对比 (需要多个文档)
    if match_keywords(message_lower, keywords['comparison']):
        if len(document_ids) >= 2:
            return {'intent': 'comparison', 'confidence': 1.0}

    # 3. 摘要 (需要文档)
    if match_keywords(message_lower, keywords['summary']):
        if document_ids:
            return {'intent': 'summary', 'confidence': 1.0}

    # 4. 搜索 (无文档或明确搜索意图)
    if match_keywords(message_lower, keywords['search']):
        return {'intent': 'search', 'confidence': 0.9}

    if not document_ids:
        return {'intent': 'search', 'confidence': 0.7}

    # 5. RAG问答 (默认)
    return {'intent': 'rag_answer', 'confidence': 0.8}
```

#### 2. LLM识别

**提示词模板**:
```python
prompt = f"""你是一个意图识别专家,判断用户的意图类型。

## 意图类型:
1. summary - 文档摘要: 用户想要文档的总结、概括、摘要
2. download - 文档下载: 用户想要下载文档
3. comparison - 文档对比: 用户想要对比多个文档
4. search - 文档搜索: 用户想要搜索或查找文档
5. rag_answer - 文档问答: 用户想要基于文档内容回答问题

## 上下文:
- 已选择文档数: {len(document_ids)}
- 用户消息: {message}

请判断用户意图,返回JSON格式:
{{"intent": "summary", "confidence": 0.95, "reason": "用户明确要求总结文档"}}
"""
```

**调用逻辑**:
```python
response = Generation.call(
    model='qwen-turbo',
    messages=[{"role": "user", "content": prompt}],
    result_format='message'
)

# 解析JSON响应
result = json.loads(response.output.choices[0].message.content)
```

#### 3. 混合方案 (Hybrid) - **推荐**

**逻辑**:
```python
def _detect_hybrid(message, document_ids):
    # 1. 先用规则匹配
    rule_result = _detect_by_rules(message, document_ids)

    # 2. 如果规则置信度高,直接返回
    if rule_result['confidence'] >= 0.9:
        return rule_result

    # 3. 否则用LLM识别
    llm_result = _detect_by_llm(message, document_ids)

    # 4. 如果LLM置信度高,返回LLM结果
    if llm_result['confidence'] >= confidence_threshold:
        return llm_result

    # 5. 否则返回规则结果
    return rule_result
```

**优势**:
- 规则快速处理明确意图
- LLM处理复杂模糊意图
- 兼顾准确性和性能

---

## 意图处理

### 1. 文档摘要 (`_handle_summary_intent`)

**触发条件**:
- 意图识别为 `summary`
- 必须有文档ID

**处理流程**:

#### 步骤1: 验证文档
```python
# 只支持单文档摘要
if not document_ids or len(document_ids) != 1:
    raise ValueError("文档摘要只支持单个文档")

document_id = document_ids[0]
document = document_repo.get_document(document_id)

# 验证文档所有权
if document.user_id != user_id:
    raise PermissionError("无权访问此文档")

# 验证文档内容
if not document.parsed_content:
    raise ValueError("文档内容为空,无法生成摘要")
```

#### 步骤2: 调用摘要服务
```python
summary = summary_service.generate_summary(
    content=document.parsed_content,
    document_name=document.file_name,
    file_type=document.file_type
)

# 返回结构:
# {
#     'brief': '一句话总结',
#     'key_points': ['要点1', '要点2', '要点3'],
#     'detailed': '详细摘要(Markdown格式)',
#     'word_count': 15000,
#     'estimated_reading_time': '5分钟'
# }
```

#### 步骤3: 构建AI回复
```python
ai_response = f"""📄 **文档摘要**: {document.file_name}

**一句话总结**:
{summary['brief']}

**核心要点**:
{format_key_points(summary['key_points'])}

**详细摘要**:
{summary['detailed']}

**文档信息**:
- 字数: {summary['word_count']}
- 预计阅读时间: {summary['estimated_reading_time']}
"""
```

#### 步骤4: 保存消息
```python
_save_messages(session_id, user_message, ai_response)
```

#### 步骤5: 获取下载链接
```python
download_url = oss_service.get_download_url(
    document.oss_path,
    expire_seconds=7*24*3600  # 7天
)
```

**返回结构**:
```python
{
    "type": "summary",
    "session_id": 112,
    "response": ai_response,
    "summary": summary,
    "document": {
        "id": 52,
        "name": "report.docx",
        "download_url": "https://..."
    }
}
```

**业务规则**:
- ✅ 只支持单文档摘要
- ✅ 文档必须有解析内容 (`parsed_content`)
- ✅ 文档必须属于当前用户
- ✅ 摘要包含: 简要、要点、详细、字数、阅读时间
- ✅ 自动提供7天有效期的下载链接

---

### 2. 文档下载 (`_handle_download_intent`)

**触发条件**:
- 意图识别为 `download`
- 必须有文档ID

**处理流程**:

#### 步骤1: 验证文档
```python
# 只支持单文档下载
if not document_ids or len(document_ids) != 1:
    raise ValueError("一次只能下载一个文档")

document_id = document_ids[0]
document = document_repo.get_document(document_id)

# 验证文档所有权
if document.user_id != user_id:
    raise PermissionError("无权访问此文档")
```

#### 步骤2: 获取OSS下载链接
```python
download_url = oss_service.get_download_url(
    document.oss_path,
    expire_seconds=7*24*3600  # 7天有效期
)
```

#### 步骤3: 构建AI回复
```python
ai_response = f"""📥 **文档下载链接**

文件名: {document.file_name}
文件大小: {format_file_size(document.file_size)}
文件类型: {document.file_type}

下载链接: {download_url}

⏰ 链接有效期: 7天
💡 提示: 请在有效期内下载,过期后可重新获取链接
"""
```

#### 步骤4: 保存消息
```python
_save_messages(session_id, user_message, ai_response)
```

**返回结构**:
```python
{
    "type": "download",
    "session_id": 112,
    "response": ai_response,
    "document": {
        "id": 52,
        "name": "report.docx",
        "size": 25600,
        "type": "docx",
        "download_url": "https://...",
        "expires_in": 604800  # 7天(秒)
    }
}
```

**业务规则**:
- ✅ 只支持单文档下载
- ✅ 文档必须属于当前用户
- ✅ 下载链接有效期7天
- ✅ 链接过期后可重新获取

---

### 3. 文档对比 (`_handle_comparison_intent`)

**触发条件**:
- 意图识别为 `comparison`
- 必须有2个或以上文档ID

**处理流程**:

#### 步骤1: 验证文档数量
```python
if not document_ids or len(document_ids) < 2:
    raise ValueError("文档对比至少需要2个文档")

if len(document_ids) > 5:
    raise ValueError("文档对比最多支持5个文档")
```

#### 步骤2: 获取文档内容
```python
documents = []
for doc_id in document_ids:
    document = document_repo.get_document(doc_id)

    # 验证所有权
    if document.user_id != user_id:
        continue

    # 验证内容
    if not document.parsed_content:
        continue

    documents.append({
        'id': document.id,
        'name': document.file_name,
        'content': document.parsed_content[:10000]  # 限制长度
    })

if len(documents) < 2:
    raise ValueError("有效文档不足2个")
```

#### 步骤3: 调用对比服务
```python
comparison = comparison_service.compare_documents(
    documents=documents,
    user_question=message
)

# 返回结构:
# {
#     'documents': [{'id': 52, 'name': 'doc1.txt'}, ...],
#     'similarities': ['相似点1', '相似点2'],
#     'differences': ['差异点1', '差异点2'],
#     'summary': '对比总结',
#     'recommendation': '推荐建议'
# }
```

#### 步骤4: 构建AI回复
```python
ai_response = f"""📊 **文档对比结果**

**对比文档**:
{format_document_list(comparison['documents'])}

**相似之处**:
{format_list(comparison['similarities'])}

**差异之处**:
{format_list(comparison['differences'])}

**对比总结**:
{comparison['summary']}

**推荐建议**:
{comparison.get('recommendation', '无')}
"""
```

#### 步骤5: 保存消息
```python
_save_messages(session_id, user_message, ai_response)
```

**返回结构**:
```python
{
    "type": "comparison",
    "session_id": 112,
    "response": ai_response,
    "comparison": comparison
}
```

**业务规则**:
- ✅ 至少需要2个文档,最多5个文档
- ✅ 所有文档必须属于当前用户
- ✅ 所有文档必须有解析内容
- ✅ 每个文档内容限制10000字符
- ✅ 对比结果包含: 相似点、差异点、总结、建议

---

### 4. 文档搜索 (`_handle_search_intent`)

**触发条件**:
- 意图识别为 `search`
- 或者没有选择文档

**处理流程**:

#### 步骤1: 提取搜索关键词
```python
# 直接使用用户消息作为搜索关键词
# 可以进一步优化: 使用LLM提取关键词
search_query = message
```

#### 步骤2: 调用搜索服务
```python
search_result = search_service.search_documents(
    user_id=user_id,
    query=search_query,
    space_id=space_id,
    search_type='hybrid'  # 混合搜索: 向量+全文
)

# 返回结构:
# {
#     'query': '搜索关键词',
#     'results': [
#         {
#             'document_id': 52,
#             'document_name': 'test.txt',
#             'matches': [{'position': 1250, 'context': '...关键词...'}],
#             'relevance_score': 0.92,
#             'match_count': 3
#         }
#     ],
#     'total': 5,
#     'search_type': 'hybrid'
# }
```

#### 步骤3: 构建AI回复
```python
if search_result['total'] == 0:
    ai_response = f"""🔍 **搜索结果**

未找到与 "{search_query}" 相关的文档。

💡 建议:
- 尝试使用不同的关键词
- 检查关键词拼写
- 使用更通用的词语
"""
else:
    ai_response = f"""🔍 **搜索结果**

找到 {search_result['total']} 个相关文档:

{format_search_results(search_result['results'])}

💡 提示: 点击文档可查看详情或进行问答
"""
```

#### 步骤4: 保存消息
```python
_save_messages(session_id, user_message, ai_response)
```

**返回结构**:
```python
{
    "type": "search",
    "session_id": 112,
    "response": ai_response,
    "search_result": search_result
}
```

**业务规则**:
- ✅ 支持混合搜索 (向量+全文)
- ✅ 只搜索当前用户的文档
- ✅ 如果指定空间,只搜索该空间
- ✅ 返回Top 10相关文档
- ✅ 每个结果包含: 文档信息、匹配位置、相关度分数

---

### 5. RAG问答 (`_handle_rag_intent`)

**触发条件**:
- 意图识别为 `rag_answer`
- 或者其他意图都不匹配(默认)

**处理流程**:

#### 步骤1: 获取对话历史
```python
history = _get_chat_history(session_id)

# 返回格式:
# [
#     {"role": "user", "content": "问题1"},
#     {"role": "assistant", "content": "回答1"},
#     {"role": "user", "content": "问题2"},
#     {"role": "assistant", "content": "回答2"}
# ]

# 限制: 最多10条历史消息
```

#### 步骤2: 检索相关文档chunks
```python
relevant_chunks = []
context_used = False

if space_id or document_ids:
    relevant_chunks = _retrieve_relevant_chunks(
        user_id, space_id, document_ids, message
    )
    context_used = len(relevant_chunks) > 0

# 返回格式:
# [
#     {
#         'chunk': ChunkModel,
#         'document': DocumentModel,
#         'score': 0.85,
#         'content': 'chunk内容...'
#     }
# ]
```

**检索逻辑** (`_retrieve_relevant_chunks`):

##### 2.1 生成查询向量
```python
query_vector = ai_service.generate_embedding(message)
# 返回: 1536维向量
```

##### 2.2 向量检索
```python
if document_ids:
    # 在指定文档内检索
    all_results = []
    for doc_id in document_ids:
        document = document_repo.get_document(doc_id)
        if document and document.user_id == user_id:
            results = vector_service.query(
                query_vector, user_id, document.space_id, top_k=5
            )
            # 过滤: 只保留当前文档的chunks
            doc_results = [r for r in results
                          if r['fields'].get('document_id') == str(doc_id)]
            all_results.extend(doc_results)

    # 按分数排序,取Top K
    all_results.sort(key=lambda x: x['score'], reverse=True)
    results = all_results[:top_k]

elif space_id:
    # 在整个空间内检索
    results = vector_service.query(
        query_vector, user_id, space_id, top_k=5
    )
else:
    results = []
```

##### 2.3 获取chunk详情
```python
chunks = []
for result in results:
    fields = result.get('fields', {})
    chunk_db_id = fields.get('chunk_id')

    if not chunk_db_id:
        continue

    chunk = chunk_repo.get_chunk(int(chunk_db_id))
    if chunk:
        document = document_repo.get_document(chunk.document_id)
        chunks.append({
            'chunk': chunk,
            'document': document,
            'score': result['score'],
            'content': fields.get('chunk_content', chunk.chunk_content)
        })

return chunks
```

#### 步骤3: 构建系统提示词
```python
system_prompt = _build_system_prompt(relevant_chunks, context_used)
```

**无上下文提示词**:
```
你是一个智能文档助手,帮助用户管理和理解他们的文档库。

你的职责:
1. 文档管理建议: 帮助用户组织、分类和管理文档
2. 内容理解: 虽然当前没有提供文档上下文,但你可以根据用户的描述提供一般性建议
3. 功能引导: 提醒用户可以选择文档空间或具体文档,从实际文档内容中获取更准确的信息
4. 友好互动: 保持专业、有帮助的语气,理解用户需求

注意:
- 如果用户询问具体文档内容,建议他们选择相关文档以获取准确信息
- 提供的建议应该是通用的、有价值的
- 保持对话的连贯性和上下文理解
```

**有上下文提示词**:
```
你是一个智能文档助手,帮助用户理解和分析他们的文档库内容。

你的能力:
1. 文档内容理解: 基于用户提供的文档内容回答问题
2. 信息提取: 从文档中提取关键信息
3. 内容总结: 总结文档的核心要点
4. 问题解答: 基于文档内容回答用户的问题

重要规则:
1. 仅基于提供的文档内容回答: 不要编造或推测文档中没有的信息
2. 引用来源: 回答时可以提及信息来自哪个文档
3. 承认不知道: 如果文档中没有相关信息,诚实地告诉用户
4. 保持准确: 确保回答与文档内容一致

当前可用的文档内容:
【文档1】
文件名: report.docx
相关度: 85.23%
内容片段:
这是文档内容...
---
【文档2】
...

请基于以上文档内容回答用户的问题。
```

#### 步骤4: 调用LLM生成回答
```python
ai_response = _call_llm(message, history, system_prompt)
```

**LLM调用逻辑** (`_call_llm`):
```python
# 1. 构建消息列表
messages = [{"role": "system", "content": system_prompt}]

# 2. 添加历史消息
messages.extend(history)

# 3. 添加当前消息
messages.append({"role": "user", "content": message})

# 4. 调用API
response = Generation.call(
    model='qwen-turbo',
    messages=messages,
    result_format='message'
)

# 5. 提取回答
if response.status_code == 200:
    return response.output.choices[0].message.content
else:
    raise Exception(f"LLM调用失败: {response.message}")
```

#### 步骤5: 保存消息
```python
_save_messages(session_id, user_message, ai_response)
```

**保存逻辑** (`_save_messages`):
```python
# 保存用户消息
ChatMessage.objects.create(
    session_id=session_id,
    role='user',
    content=user_message,
    created_at=now(),
    updated_at=now()
)

# 保存AI回复
ChatMessage.objects.create(
    session_id=session_id,
    role='assistant',
    content=ai_response,
    created_at=now(),
    updated_at=now()
)
```

#### 步骤6: 格式化来源信息
```python
sources = _format_sources(relevant_chunks)

# 返回格式:
# [
#     {
#         'document_id': 52,
#         'document_name': 'report.docx',
#         'chunk_id': 1250,
#         'score': 0.85,
#         'content_preview': '内容预览...'
#     }
# ]
```

**返回结构**:
```python
{
    "type": "rag_answer",
    "session_id": 112,
    "response": ai_response,
    "sources": sources,
    "context_used": True,
    "intent": intent_result
}
```

**业务规则**:
- ✅ 支持多轮对话 (最多10轮历史)
- ✅ 支持向量检索 (Top 5 chunks)
- ✅ 支持空间级和文档级检索
- ✅ 无上下文时提供通用建议
- ✅ 有上下文时基于文档回答
- ✅ 返回来源信息供用户验证

---

## 辅助服务

### 1. DocumentSummaryService (文档摘要服务)

**功能**: 生成文档的结构化摘要

**方法**: `generate_summary(content, document_name, file_type)`

**处理流程**:

#### 1.1 计算文档统计信息
```python
word_count = len(content)
reading_time = _estimate_reading_time(word_count)

# 阅读时间估算规则:
# - 中文: 300字/分钟
# - 英文: 200词/分钟
```

#### 1.2 构建摘要提示词
```python
prompt = f"""请为以下文档生成结构化摘要:

文档名称: {document_name}
文件类型: {file_type}
字数: {word_count}

文档内容:
{content[:8000]}  # 限制8000字符

请按以下格式输出:

## 一句话总结
[用一句话概括文档核心内容]

## 核心要点
1. [要点1]
2. [要点2]
3. [要点3]

## 详细摘要
[详细的摘要内容,使用Markdown格式]
"""
```

#### 1.3 调用LLM生成摘要
```python
messages = [{"role": "user", "content": prompt}]
response = Generation.call(
    model='qwen-turbo',
    messages=messages,
    result_format='message',
    temperature=0.3,  # 低温度保证稳定性
    max_tokens=1500
)

summary_text = response.output.choices[0].message.content
```

#### 1.4 解析摘要结构
```python
# 从LLM响应中提取各部分
brief = extract_section(summary_text, "一句话总结")
key_points = extract_list(summary_text, "核心要点")
detailed = extract_section(summary_text, "详细摘要")

return {
    'brief': brief,
    'key_points': key_points,
    'detailed': detailed,
    'word_count': word_count,
    'estimated_reading_time': reading_time
}
```

**配置参数**:
- `DOC_LIB_SUMMARY_MODEL`: LLM模型 (默认: `qwen-turbo`)
- `DOC_LIB_SUMMARY_MAX_LENGTH`: 最大摘要长度 (默认: 500)
- `DOC_LIB_SUMMARY_TEMPERATURE`: 温度参数 (默认: 0.3)

**业务规则**:
- ✅ 内容限制8000字符
- ✅ 温度0.3保证稳定性
- ✅ 最多生成1500 tokens
- ✅ 返回结构化摘要

---

### 2. DocumentComparisonService (文档对比服务)

**功能**: 对比多个文档的异同

**方法**: `compare_documents(documents, user_question)`

**处理流程**:

#### 2.1 验证文档数量
```python
if len(documents) < 2:
    raise ValueError("至少需要2个文档")

if len(documents) > 5:
    # 只对比前5个
    documents = documents[:5]
```

#### 2.2 构建对比提示词
```python
# 构建文档列表
doc_list = []
for i, doc in enumerate(documents, 1):
    doc_list.append(f"""
【文档{i}】
文件名: {doc['name']}
内容:
{doc['content'][:5000]}  # 每个文档限制5000字符
---
""")

prompt = f"""请对比以下{len(documents)}个文档:

{'\n'.join(doc_list)}

用户问题: {user_question or '请对比这些文档的异同'}

请按以下格式输出:

## 相似之处
1. [相似点1]
2. [相似点2]

## 差异之处
1. [差异点1]
2. [差异点2]

## 对比总结
[总结性描述]

## 推荐建议
[根据对比结果给出建议]
"""
```

#### 2.3 调用LLM生成对比
```python
messages = [{"role": "user", "content": prompt}]
response = Generation.call(
    model='qwen-turbo',
    messages=messages,
    result_format='message',
    max_tokens=2000
)

comparison_text = response.output.choices[0].message.content
```

#### 2.4 解析对比结果
```python
similarities = extract_list(comparison_text, "相似之处")
differences = extract_list(comparison_text, "差异之处")
summary = extract_section(comparison_text, "对比总结")
recommendation = extract_section(comparison_text, "推荐建议")

return {
    'documents': [{'id': d['id'], 'name': d['name']} for d in documents],
    'similarities': similarities,
    'differences': differences,
    'summary': summary,
    'recommendation': recommendation
}
```

**配置参数**:
- `DOC_LIB_COMPARISON_MODEL`: LLM模型 (默认: `qwen-turbo`)
- `DOC_LIB_COMPARISON_MAX_DOCS`: 最大文档数 (默认: 5)

**业务规则**:
- ✅ 最少2个文档,最多5个文档
- ✅ 每个文档内容限制5000字符
- ✅ 最多生成2000 tokens
- ✅ 返回结构化对比结果

---

### 3. DocumentSearchService (文档搜索服务)

**功能**: 在文档库中搜索相关文档

**方法**: `search_documents(user_id, query, space_id, search_type)`

**搜索类型**:

#### 3.1 全文搜索 (fulltext)
```python
# 使用MySQL全文索引
documents = Document.objects.filter(
    user_id=user_id,
    space_id=space_id if space_id else Q(),
    deleted_at__isnull=True
).filter(
    Q(file_name__icontains=query) |
    Q(parsed_content__icontains=query)
).order_by('-updated_at')[:top_k]

# 计算匹配信息
for doc in documents:
    matches = find_matches(doc.parsed_content, query)
    relevance_score = calculate_relevance(matches, query)
```

#### 3.2 向量搜索 (vector)
```python
# 生成查询向量
query_vector = ai_service.generate_embedding(query)

# 向量检索
results = vector_service.query(
    query_vector, user_id, space_id, top_k
)

# 获取文档信息
documents = []
for result in results:
    doc_id = result['fields'].get('document_id')
    document = document_repo.get_document(int(doc_id))
    if document:
        documents.append({
            'document': document,
            'score': result['score']
        })
```

#### 3.3 混合搜索 (hybrid) - **推荐**
```python
# 1. 全文搜索
fulltext_results = _fulltext_search(user_id, query, space_id)

# 2. 向量搜索
vector_results = _vector_search(user_id, query, space_id)

# 3. 合并结果 (加权融合)
merged_results = {}
for doc in fulltext_results:
    merged_results[doc.id] = {
        'document': doc,
        'fulltext_score': doc.relevance_score,
        'vector_score': 0
    }

for item in vector_results:
    doc_id = item['document'].id
    if doc_id in merged_results:
        merged_results[doc_id]['vector_score'] = item['score']
    else:
        merged_results[doc_id] = {
            'document': item['document'],
            'fulltext_score': 0,
            'vector_score': item['score']
        }

# 4. 计算综合分数 (全文0.4 + 向量0.6)
for doc_id, data in merged_results.items():
    data['relevance_score'] = (
        data['fulltext_score'] * 0.4 +
        data['vector_score'] * 0.6
    )

# 5. 排序并返回Top K
sorted_results = sorted(
    merged_results.values(),
    key=lambda x: x['relevance_score'],
    reverse=True
)[:top_k]
```

**配置参数**:
- `DOC_LIB_SEARCH_MIN_SCORE`: 最小相关度分数 (默认: 0.3)
- `DOC_LIB_SEARCH_TOP_K`: 返回结果数 (默认: 10)

**业务规则**:
- ✅ 支持3种搜索类型
- ✅ 混合搜索权重: 全文0.4 + 向量0.6
- ✅ 只搜索当前用户的文档
- ✅ 过滤已删除文档
- ✅ 返回Top 10结果

---

## 配置参数

### 环境变量配置 (.env)

#### 1. LLM配置
```bash
# 默认LLM模型
DEFAULT_LLM_MODEL=qwen-turbo

# DashScope API Key
DASHSCOPE_API_KEY=sk-xxxxx
```

#### 2. 文档对话配置
```bash
# 最大上下文长度
DOC_LIB_CHAT_MAX_CONTEXT_LENGTH=4000

# 最大历史消息数
DOC_LIB_CHAT_MAX_HISTORY_MESSAGES=10

# Top K chunks
DOC_LIB_CHAT_TOP_K_CHUNKS=5
```

#### 3. 意图识别配置
```bash
# 识别方法: rule | llm | hybrid
DOC_LIB_INTENT_DETECTION_METHOD=hybrid

# LLM模型
DOC_LIB_INTENT_LLM_MODEL=qwen-turbo

# 置信度阈值
DOC_LIB_INTENT_CONFIDENCE_THRESHOLD=0.8
```

#### 4. 文档摘要配置
```bash
# LLM模型
DOC_LIB_SUMMARY_MODEL=qwen-turbo

# 最大摘要长度
DOC_LIB_SUMMARY_MAX_LENGTH=500

# 温度参数
DOC_LIB_SUMMARY_TEMPERATURE=0.3
```

#### 5. 文档对比配置
```bash
# LLM模型
DOC_LIB_COMPARISON_MODEL=qwen-turbo

# 最大文档数
DOC_LIB_COMPARISON_MAX_DOCS=5
```

#### 6. 文档搜索配置
```bash
# 最小相关度分数
DOC_LIB_SEARCH_MIN_SCORE=0.3

# Top K结果
DOC_LIB_SEARCH_TOP_K=10
```

#### 7. 向量配置
```bash
# Embedding模型
DOC_LIB_EMBEDDING_MODEL=text-embedding-v4

# 向量维度
DOC_LIB_EMBEDDING_DIMENSION=1536

# DashVector配置
DASHVECTOR_API_KEY=xxxxx
DASHVECTOR_ENDPOINT=xxxxx
DASHVECTOR_COLLECTION=document_library
```

#### 8. OSS配置
```bash
# 阿里云OSS
OSS_ACCESS_KEY_ID=xxxxx
OSS_ACCESS_KEY_SECRET=xxxxx
OSS_BUCKET_NAME=xxxxx
OSS_ENDPOINT=xxxxx

# 下载链接有效期(秒)
OSS_DOWNLOAD_EXPIRE_SECONDS=604800  # 7天
```

### 配置参数汇总表

| 参数名 | 默认值 | 说明 | 范围 |
|--------|--------|------|------|
| `DEFAULT_LLM_MODEL` | `qwen-turbo` | 默认LLM模型 | - |
| `DOC_LIB_CHAT_MAX_CONTEXT_LENGTH` | `4000` | 最大上下文长度 | 1000-8000 |
| `DOC_LIB_CHAT_MAX_HISTORY_MESSAGES` | `10` | 最大历史消息数 | 5-20 |
| `DOC_LIB_CHAT_TOP_K_CHUNKS` | `5` | Top K chunks | 3-10 |
| `DOC_LIB_INTENT_DETECTION_METHOD` | `hybrid` | 意图识别方法 | rule/llm/hybrid |
| `DOC_LIB_INTENT_CONFIDENCE_THRESHOLD` | `0.8` | 置信度阈值 | 0.5-1.0 |
| `DOC_LIB_SUMMARY_MAX_LENGTH` | `500` | 最大摘要长度 | 200-1000 |
| `DOC_LIB_SUMMARY_TEMPERATURE` | `0.3` | 摘要温度参数 | 0.0-1.0 |
| `DOC_LIB_COMPARISON_MAX_DOCS` | `5` | 最大对比文档数 | 2-10 |
| `DOC_LIB_SEARCH_MIN_SCORE` | `0.3` | 最小相关度分数 | 0.0-1.0 |
| `DOC_LIB_SEARCH_TOP_K` | `10` | 搜索结果数 | 5-50 |
| `DOC_LIB_EMBEDDING_DIMENSION` | `1536` | 向量维度 | 固定 |
| `OSS_DOWNLOAD_EXPIRE_SECONDS` | `604800` | 下载链接有效期 | 3600-2592000 |

---

## 数据模型

### 1. ChatSession (会话表)

**表名**: `chat_session`

**字段**:
```python
{
    "id": 112,                    # 主键
    "user_id": 1,                 # 用户ID
    "title": "文档对话",           # 会话标题
    "model": "qwen-turbo",        # 使用的模型
    "created_at": "2025-11-13",   # 创建时间
    "updated_at": "2025-11-13",   # 更新时间
    "deleted_at": null            # 删除时间(软删除)
}
```

**索引**:
- `user_id` - 用户查询
- `deleted_at` - 软删除过滤

---

### 2. ChatMessage (消息表)

**表名**: `chat_message`

**字段**:
```python
{
    "id": 225,                    # 主键
    "session_id": 112,            # 会话ID
    "role": "user",               # 角色: user | assistant
    "content": "这个文档讲了什么?", # 消息内容
    "created_at": "2025-11-13",   # 创建时间
    "updated_at": "2025-11-13",   # 更新时间
    "deleted_at": null            # 删除时间(软删除)
}
```

**索引**:
- `session_id` - 会话查询
- `created_at` - 时间排序
- `deleted_at` - 软删除过滤

---

### 3. Document (文档表)

**表名**: `document_library_document`

**字段**:
```python
{
    "id": 52,                     # 主键
    "user_id": 1,                 # 用户ID
    "space_id": 4,                # 空间ID
    "file_name": "report.docx",   # 文件名
    "file_type": "docx",          # 文件类型
    "file_size": 25600,           # 文件大小(字节)
    "oss_path": "doc_lib/...",    # OSS路径
    "parsed_content": "...",      # 解析后的文本内容
    "status": "completed",        # 状态: pending | processing | completed | failed
    "created_at": "2025-11-13",   # 创建时间
    "updated_at": "2025-11-13",   # 更新时间
    "deleted_at": null            # 删除时间(软删除)
}
```

**索引**:
- `user_id` - 用户查询
- `space_id` - 空间查询
- `status` - 状态过滤
- `deleted_at` - 软删除过滤

---

### 4. DocumentChunk (文档片段表)

**表名**: `document_library_chunk`

**字段**:
```python
{
    "id": 1250,                   # 主键
    "document_id": 52,            # 文档ID
    "chunk_index": 0,             # 片段索引
    "chunk_content": "...",       # 片段内容
    "chunk_length": 500,          # 片段长度
    "vector_id": "vec_xxx",       # 向量ID(DashVector)
    "created_at": "2025-11-13",   # 创建时间
    "updated_at": "2025-11-13"    # 更新时间
}
```

**索引**:
- `document_id` - 文档查询
- `chunk_index` - 顺序查询

---

## 业务规则

### 1. 权限控制

#### 1.1 文档访问权限
```python
# 规则: 用户只能访问自己的文档
if document.user_id != current_user_id:
    raise PermissionError("无权访问此文档")
```

#### 1.2 会话访问权限
```python
# 规则: 用户只能访问自己的会话
if session.user_id != current_user_id:
    raise PermissionError("无权访问此会话")
```

#### 1.3 空间访问权限
```python
# 规则: 用户只能访问自己的空间
if space.user_id != current_user_id:
    raise PermissionError("无权访问此空间")
```

---

### 2. 数据验证

#### 2.1 文档验证
```python
# 规则1: 文档必须存在
if not document:
    raise ValueError("文档不存在")

# 规则2: 文档不能是已删除状态
if document.deleted_at:
    raise ValueError("文档已删除")

# 规则3: 文档必须处理完成
if document.status != 'completed':
    raise ValueError("文档尚未处理完成")

# 规则4: 文档必须有内容
if not document.parsed_content:
    raise ValueError("文档内容为空")
```

#### 2.2 消息验证
```python
# 规则1: 消息不能为空
if not message or not message.strip():
    raise ValueError("消息不能为空")

# 规则2: 消息长度限制
if len(message) > 10000:
    raise ValueError("消息长度不能超过10000字符")
```

---

### 3. 数量限制

#### 3.1 文档数量限制
```python
# 摘要: 只支持单文档
if len(document_ids) != 1:
    raise ValueError("文档摘要只支持单个文档")

# 下载: 只支持单文档
if len(document_ids) != 1:
    raise ValueError("一次只能下载一个文档")

# 对比: 2-5个文档
if len(document_ids) < 2:
    raise ValueError("文档对比至少需要2个文档")
if len(document_ids) > 5:
    raise ValueError("文档对比最多支持5个文档")
```

#### 3.2 历史消息限制
```python
# 规则: 最多保留10条历史消息
max_history = 10
history = ChatMessage.objects.filter(
    session_id=session_id
).order_by('-created_at')[:max_history]
```

#### 3.3 检索结果限制
```python
# 规则: 最多返回5个相关chunks
top_k_chunks = 5

# 规则: 最多返回10个搜索结果
top_k_search = 10
```

---

### 4. 内容限制

#### 4.1 文档内容限制
```python
# 摘要: 限制8000字符
content = document.parsed_content[:8000]

# 对比: 每个文档限制5000字符
content = document.parsed_content[:5000]

# RAG: 每个chunk限制1000字符
chunk_content = chunk.chunk_content[:1000]
```

#### 4.2 上下文长度限制
```python
# 规则: 总上下文不超过4000字符
max_context_length = 4000

# 计算当前上下文长度
total_length = (
    len(system_prompt) +
    sum(len(msg['content']) for msg in history) +
    len(user_message)
)

# 如果超长,裁剪历史消息
while total_length > max_context_length and history:
    removed = history.pop(0)
    total_length -= len(removed['content'])
```

---

### 5. 时效性规则

#### 5.1 下载链接有效期
```python
# 规则: 下载链接有效期7天
expire_seconds = 7 * 24 * 3600  # 604800秒

download_url = oss_service.get_download_url(
    oss_path,
    expire_seconds=expire_seconds
)
```

#### 5.2 会话更新时间
```python
# 规则: 每次访问会话都更新updated_at
session.updated_at = timezone.now()
session.save()
```

---

### 6. 错误处理

#### 6.1 LLM调用失败
```python
# 规则: LLM调用失败时抛出异常
if response.status_code != 200:
    logger.error(f"LLM调用失败: {response.code} - {response.message}")
    raise Exception(f"LLM调用失败: {response.message}")
```

#### 6.2 向量检索失败
```python
# 规则: 向量检索失败时返回空列表
try:
    results = vector_service.query(...)
except Exception as e:
    logger.error(f"向量检索失败: {str(e)}")
    results = []
```

#### 6.3 文档解析失败
```python
# 规则: 文档解析失败时标记状态
try:
    parsed_content = parse_document(file_path)
    document.status = 'completed'
except Exception as e:
    logger.error(f"文档解析失败: {str(e)}")
    document.status = 'failed'
    document.error_message = str(e)
```

---

## 总结

### 核心特性

1. **智能意图识别**: 混合方案(规则+LLM),准确率高
2. **多种对话模式**: 摘要、下载、对比、搜索、问答
3. **RAG增强**: 向量检索+LLM生成,回答准确
4. **多轮对话**: 支持上下文理解,对话连贯
5. **权限控制**: 严格的用户隔离和权限验证
6. **完整日志**: 每个操作都有详细日志记录

### 技术亮点

1. **向量检索**: DashVector高性能向量数据库
2. **混合搜索**: 全文+向量,召回率高
3. **提示词优化**: 针对不同场景优化提示词
4. **配置灵活**: 38个配置参数,高度可定制
5. **降级策略**: LLM失败时有降级方案
6. **性能优化**: 单例模式,连接复用

### 使用建议

1. **意图识别**: 推荐使用 `hybrid` 方法
2. **搜索类型**: 推荐使用 `hybrid` 搜索
3. **历史消息**: 保持在10条以内
4. **文档数量**: 对比不超过5个文档
5. **内容长度**: 注意各场景的长度限制
6. **错误处理**: 捕获异常并记录日志

---

**文档版本**: v1.0
**更新时间**: 2025-11-13
**维护者**: AI Service Team
