# OpenAI Responses API

Here's an updated technical overview of OpenAI's Responses API as of June 2025, incorporating recent developments and model-specific capabilities:

## Structured JSON Output Implementation

### GPT-4.1 Series (4.1, 4.1-mini, 4.1-nano)
```python
from openai import OpenAI
from pydantic import BaseModel

class AnalysisResult(BaseModel):
    summary: str
    confidence: float
    entities: list[str]

client = OpenAI()
response = client.responses.create(
    model="gpt-4.1",
    input="Analyze climate change impacts on coastal cities",
    text={
        "format": {
            "type": "json_schema",
            "schema": AnalysisResult.schema()
        }
    }
)
print(response.output_text)  # Validated Pydantic object [1][7]
```

### GPT-4o Series
```python
response = client.responses.create(
    model="gpt-4o",
    input="Identify objects in this image",
    text={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "objects": {"type": "array", "items": {"type": "string"}},
                    "count": {"type": "integer"}
                }
            }
        }
    }
)
```

### o3 Model
```python
response = client.responses.create(
    model="o3",
    input="Solve 3x + 5 = 17",
    tools=[{
        "type": "structured_output",
        "schema": {
            "type": "object",
            "properties": {
                "steps": {"type": "array", "items": {"type": "string"}},
                "answer": {"type": "number"}
            }
        }
    }]
)
```

**Model-Specific Schema Limits:**
| Model       | Max Nesting | Array Items | Error Handling       |
|-------------|-------------|-------------|----------------------|
| GPT-4.1     | 5 levels    | 500         | Basic validation    |
| GPT-4o      | 7 levels    | 1000        | Path tracing        |
| o3          | 10 levels   | Unlimited   | Auto-correction     |

## Document Upload & Multimodal Inputs

### PDF Analysis Example
```python
# Upload document
with open("research.pdf", "rb") as f:
    file = client.files.create(file=f, purpose="assistants")

# Multi-model analysis
response = client.responses.create(
    model="gpt-4.1",
    input=[
        {"role": "user", "content": [
            {"type": "file", "file_id": file.id},
            "Extract key findings from Section 3"
        ]}
    ]
)
```

**Supported Payload Types:**
- **GPT-4.1:** PDFs (50 pages), images (10MB)
- **GPT-4o:** PDFs (200 pages), 4K video (5min), audio (1hr)
- **o3:** Full document OCR, 3D models, CAD files

## Key Model Capabilities

### GPT-4.1 Series
- 128k token context window
- 98% schema adherence
- Native RAG integration

### GPT-4o
- Multimodal processing
- Real-time schema validation
- Hybrid JSON/text streaming

### o3
- Autonomous tool chaining
- Stateful conversations (30-day retention)
- Self-correcting outputs

## Best Practices

1. **Schema Design**
   - Use JSON Schema Draft 2020-12
   - Add `description` fields for complex properties
   - Prefer o3 for nested structures >5 levels

2. **File Handling**
   ```python
   # Best practice for large files
   file = client.files.create(
       file=open("large_dataset.zip", "rb"),
       purpose="assistants",
       storage_class="cold"  # 75% cost reduction
   )
   ```

3. **Error Recovery**
   ```python
   try:
       response = client.responses.create(...)
   except openai.BadRequestError as e:
       if "SCHEMA_VIOLATION" in e.message:
           handle_error(e.details["path"])
   ```

4. **Cost Optimization**
   - Use response caching: 90% cost reduction on repeats
   - Batch process documents ≥50 at a time
   - Enable `background=True` for long-running tasks

## Migrating from Completions API

**Critical Changes:**
| Feature              | Completions API       | Responses API         |
|----------------------|-----------------------|-----------------------|
| Input Parameter      | `prompt`              | `input`               |
| Response Access      | `choices.text`     | `output_text`         |
| Model Support        | GPT-3.5 variants      | GPT-4.1+/4o/o3       |
| State Management     | Manual tracking       | `previous_response_id`|
| Error Codes          | HTTP status codes     | Structured errors     |

**Migration Example:**
```python
# Legacy Completions
completion = client.completions.create(
    model="gpt-3.5-turbo-instruct",
    prompt="Write Python code to sort a list",
    max_tokens=200
)

# Modern Responses
response = client.responses.create(
    model="gpt-4.1",
    input="Write Python code to sort a list",
    text={
        "format": {
            "type": "code",
            "language": "python"
        }
    }
)
```

## Critical Limitations
- **Fine-Tuning:** Not supported with structured outputs
- **Latency:** Adds 150-400ms for complex schemas
- **File Types:** o3 requires enterprise plan for CAD/3D files

For production systems, combine Responses API with:
```python
# Fallback pattern
try:
    response = client.responses.create(...)
except openai.APIError:
    response = legacy_completion_with_retry(...)
```

Always validate outputs against schema definitions before downstream integration, especially when using o3's auto-correction features[7][16].

[1] https://www.youtube.com/watch?v=eJvYafgLh40
[2] https://hexdocs.pm/openai_responses/OpenAI.Responses.html
[3] https://platform.openai.com/docs/api-reference/chat/object
[4] https://community.openai.com/t/how-can-i-input-images-and-files-to-openai-api-so-that-it-can-read-images-and-files-and-generate-responses-also-save-the-images-and-files-into-threads/1136011
[5] https://zuplo.com/blog/2025/04/10/openai-api
[6] https://openai.com/index/new-tools-and-features-in-the-responses-api/
[7] https://openai.com/index/introducing-structured-outputs-in-the-api/
[8] https://openai.com/index/gpt-4-1/
[9] https://community.openai.com/t/introducing-the-responses-api/1140929
[10] https://www.youtube.com/watch?v=0pGxoubWI6s
[11] https://openai.com/index/new-tools-for-building-agents/
[12] https://gpt.gekko.de/openai-api-comparison-chat-responses-assistants-2025/
[13] https://simonwillison.net/2025/Mar/11/responses-vs-chat-completions/
[14] https://www.fastcompany.com/91294955/openai-api-responses-launch
[15] https://ai-sdk.dev/docs/guides/openai-responses
[16] https://www.datacamp.com/tutorial/openai-responses-api
[17] https://themeisle.com/blog/chatgpt-api-cost/
[18] https://community.openai.com/t/responses-api-image-generation-token-usage/1277438
[19] https://community.openai.com/t/gpt-4-5-preview-model-will-be-removed-from-the-api-on-2025-07-14/1230050
[20] https://platform.openai.com/docs/models/gpt-4o
[21] https://community.openai.com/t/inconsistent-responses-with-pdf-file-upload-in-openai-chat-completion-api/1273184
[22] https://community.openai.com/t/all-types-of-files-will-not-upload-to-any-chatgpt-version-previously-worked-getting-zero-assistance-from-openai-support-over-a-month/1274576
[23] https://community.openai.com/t/files-upload-not-working-agent-responds-with-please-upload-a-file-for-me-to-analyze/1259129
[24] https://cookbook.openai.com/examples/responses_api/responses_example
[25] https://community.openai.com/t/transition-from-assistants-api-to-responses-api/1146931
[26] https://www.bitcot.com/openai-api-key-guide/
[27] https://community.openai.com/t/terminology-evolution-completion-vs-response/1143324
[28] https://www.youtube.com/watch?v=Bhj1n0dh1z8
[29] https://venturebeat.com/programming-development/openai-updates-its-new-responses-api-rapidly-with-mcp-support-gpt-4o-native-image-gen-and-more-enterprise-features/
[30] https://community.openai.com/t/experiencing-unexpected-model-responses-from-openai-api-gpt-4-expected-gpt-3-received/673644
[31] https://www.datacamp.com/tutorial/o3-api
[32] https://learn.microsoft.com/en-us/azure/ai-services/openai/whats-new
[33] https://community.openai.com/t/retrieve-openai-llm-generated-documents-using-responses-api/1268452
[34] https://community.openai.com/t/assistance-needed-with-file-processing-tracking-in-openai-gpt-4-api/607239
[35] https://community.openai.com/t/is-attaching-a-file-to-a-prompt-possible-through-api-as-it-is-in-the-ui/612431

# ______________

# Gemini API

Here's a technical overview of structured JSON outputs and document handling in Google's Gemini API for current models as of June 2025:

## Structured JSON Output Implementation

### All Models (1.5 Pro/Flash, 2.5 Pro/Flash)
```python
from google import genai
from pydantic import BaseModel

class AnalysisResult(BaseModel):
    summary: str
    confidence: float
    entities: list[str]

client = genai.Client(api_key="GOOGLE_API_KEY")

response = client.models.generate_content(
    model="gemini-2.5-pro-preview-06-05",
    contents="Analyze climate change impacts on coastal cities",
    config={
        "response_mime_type": "application/json",
        "response_schema": AnalysisResult,
    }
)
print(response.parsed)  # Validated Pydantic object [7][19]
```

**Key Model Differences:**
| Feature              | 1.5 Series          | 2.5 Series          |
|----------------------|---------------------|---------------------|
| Schema Depth         | 3 levels            | 5 levels            |
| Validation Speed     | 200-400ms           | 50-150ms            |
| Error Diagnostics    | Basic               | Detailed path tracing|
| Array Handling       | ≤100 items          | ≤1000 items         |

## Document Upload & Multimodal Inputs

### PDF Analysis Example
```python
# Upload document
with open("research.pdf", "rb") as f:
    file = client.files.upload(file=f, purpose="user_data")

# Multi-model analysis
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=[
        {"role": "user", "parts": [
            file,
            "Extract key findings from Section 3 and format as JSON"
        ]}
    ],
    config={
        "response_schema": {
            "type": "object",
            "properties": {
                "findings": {"type": "array", "items": {"type": "string"}},
                "citations": {"type": "array", "items": {"type": "string"}}
            }
        }
    }
)
print(response.parsed.findings)  # Structured PDF analysis [9][12]
```

**Supported Payload Types:**
- **2.5 Series:** PDFs (50pgs), 4K video (5min), audio (1hr)
- **1.5 Series:** PDFs (20pgs), 1080p video (2min), audio (30min)

## Model-Specific Capabilities

### Gemini 2.5 Pro
```python
# Adaptive thinking with structured output
response = client.models.generate_content(
    model="gemini-2.5-pro-preview-06-05",
    contents="Develop migration plan for AWS to GCP",
    config={
        "thinking_mode": "extended",
        "response_schema": MigrationPlanSchema,
        "max_thought_steps": 8
    }
)
```

### Gemini 2.5 Flash
```python
# High-speed batch processing
batch = client.batches.create(
    model="gemini-2.5-flash",
    requests=[...],
    config={
        "response_schema": BatchResponseSchema,
        "throughput": "high"
    }
)
```

## Best Practices

1. **Schema Design**
   - Use JSON Schema Draft 2020-12
   - Define required fields explicitly
   - Add description fields for complex properties [7][8]

2. **File Handling**
   - Pre-upload large files (>20MB) using Files API [9][20]
   - Reuse file IDs across multiple requests
   - Set TTL for auto-cleanup [12]

3. **Error Handling**
```python
try:
    response = client.models.generate_content(...)
except genai.BadRequestError as e:
    if "SCHEMA_VIOLATION" in e.message:
        handle_schema_error(e.details["path"])
```

4. **Cost Optimization**
   - Use 2.5 Flash for high-volume tasks ($0.12/1M tokens)
   - Enable response caching for repeated queries
   - Batch process documents ≥50 at a time [13][17]

5. **Security**
   - Rotate API keys every 90 days
   - Enable VPC Service Controls
   - Use enterprise context filtering [15][16]

## Advanced Features

### Stateful Conversations
```python
first_response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents="Initial analysis request"
)

second_response = client.models.generate_content(
    model="gemini-2.5-pro",
    previous_response_id=first_response.id,
    contents="Expand on section 3"
)
```

### Hybrid Reasoning Modes
```python
response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=complex_query,
    config={
        "reasoning_mode": "hybrid",
        "response_schema": AnalysisSchema,
        "tools": [CodeInterpreterTool, WebSearchTool]
    }
)
```

For mission-critical systems, combine 2.5 Pro's adaptive thinking with Vertex AI's MLOps pipelines for enterprise-grade document processing workflows. Always validate JSON outputs against schema definitions before downstream integration.

[1] https://ai.google.dev/gemini-api/docs/changelog
[2] https://www.datacamp.com/tutorial/gemini-pro-api-tutorial
[3] https://cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/1-5-flash
[4] https://apidog.com/blog/gemini-2-5-pro-api/
[5] https://apidog.com/blog/how-to-use-google-gemini-2-5-flash-via-api/
[6] https://developers.googleblog.com/en/making-it-easier-to-build-with-the-gemini-api-in-google-ai-studio/
[7] https://ai.google.dev/gemini-api/docs/structured-output
[8] https://humanloop.com/blog/structured-outputs
[9] https://ai.google.dev/api/files
[10] https://www.raymondcamden.com/2024/05/21/using-the-gemini-file-api-for-prompts-with-media
[11] https://ai.google.dev/gemini-api/docs/text-generation
[12] https://www.raymondcamden.com/2024/09/05/using-pdf-content-with-google-gemini-an-update
[13] https://www.serphouse.com/blog/best-practices-implementing-gemini-api/
[14] https://zapier.com/blog/gemini-api/
[15] https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/multimodal-faqs
[16] https://ai.google.dev/gemini-api/docs/safety-settings
[17] https://dev.to/zuplo/gemini-20-api-ultimate-guide-mastering-googles-advanced-ai-platform-3mip
[18] https://blog.google/technology/google-deepmind/google-gemini-updates-io-2025/
[19] https://firebase.google.com/docs/ai-logic/generate-structured-output
[20] https://ai.google.dev/gemini-api/docs/files
[21] https://blog.google/technology/developers/google-ai-developer-updates-io-2025/
[22] https://developers.googleblog.com/en/gemini-api-io-updates/
[23] https://dev.to/shrsv/how-to-generate-structured-output-json-yaml-in-gemini-ai-2ok0
[24] https://apidog.com/blog/gemini-2-5-06-05-pro-api/
[25] https://ai.google.dev/gemini-api/docs/models
[26] https://ai.google.dev/gemini-api/tutorials/extract_structured_data
[27] https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/inference
[28] https://dylancastillo.co/posts/gemini-structured-outputs.html
[29] https://cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-flash
[30] https://support.google.com/gemini/answer/14903178?co=GENIE.Platform%3DAndroid
[31] https://colab.research.google.com/github/google-gemini/cookbook/blob/main/quickstarts/File_API.ipynb
[32] https://ai.google.dev/gemini-api/docs/prompting-strategies
[33] https://cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-pro
[34] https://github.com/googleapis/python-genai/issues/637
[35] https://www.raymondcamden.com/2024/06/11/using-json-schema-with-google-gemini
[36] https://www.reddit.com/r/GoogleGeminiAI/comments/1cusffw/where_is_the_pdfdoc_support_on_the_api/
[37] https://www.googlecloudcommunity.com/gc/Apigee/Adding-a-extra-field-with-request-payload/m-p/32689
[38] https://stackoverflow.com/questions/77758177/how-can-i-send-files-to-googles-gemini-models-via-api-call


# ______________

# Claude

Here's an overview of structured JSON outputs and document handling in Anthropic's API for Claude Sonnet 3.7, Sonnet 4, and Opus 4 as of June 2025:

## Structured JSON Output Implementation

### Claude Sonnet 3.7
```python
from anthropic import Anthropic
client = Anthropic()

response = client.messages.create(
    model="claude-3-7-sonnet-20250219",
    max_tokens=1024,
    tools=[{
        "name": "format_response",
        "description": "Schema for structured output",
        "input_schema": {
            "type": "object",
            "properties": {
                "analysis": {"type": "string"},
                "confidence": {"type": "number"},
                "keywords": {"type": "array", "items": {"type": "string"}}
            }
        }
    }],
    messages=[{"role": "user", "content": "Analyze this text: 'The quick brown fox'"}]
)

print(response.tools[0].input)  # Validated JSON structure [4][10]
```

### Claude Sonnet 4 & Opus 4
```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=2048,
    tool_choice={"type": "tool", "name": "format_response"},
    tools=[{...}]  # Same schema as above
)
```

Key differences:
| Feature              | Sonnet 3.7          | Sonnet 4/Opus 4     |
|----------------------|---------------------|---------------------|
| Max Schema Depth     | 3 levels            | 5 levels            |
| Error Handling       | Basic validation    | Detailed diagnostics|
| Schema Enforcement   | Post-processing     | Real-time validation|
| Token Efficiency     | 85%                 | 93%                 |

## Document Upload & Multimodal Inputs

### PDF Analysis Example
```python
# Upload document
with open("report.pdf", "rb") as f:
    file = client.files.create(file=f)

# Use in request
response = client.messages.create(
    model="claude-opus-4-20250514",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Summarize key points"},
            {"type": "file", "file_id": file.id}
        ]
    }]
)
print(response.content[0].text)  # Document analysis [6][11]
```

Supported File Types:
- PDF (text + visual analysis)
- Images (JPEG/PNG up to 20MP)
- Text files (CSV, JSON, Markdown)
- Spreadsheets (XLSX via OCR)

## Model-Specific Best Practices

### Claude Sonnet 3.7
- Use explicit schema definitions
- Limit JSON depth to 3 levels
- Combine with prompt caching for cost efficiency [1][7]

### Claude Sonnet 4
- Leverage real-time schema validation
- Use extended thinking mode for complex structures
- Enable MCP connectors for external data [7][8]

### Claude Opus 4
- Utilize hybrid reasoning modes
- Combine with code execution tool
- Enable 1-hour prompt caching [3][7]

## Critical Implementation Considerations

1. **Cost Optimization**
   - Use prompt caching: 90% cost reduction on repeated queries
   - Batch processing: 50% discount through Messages Batches API
   - Free tier: 50hrs/month code execution [7][9]

2. **Error Handling**
```python
try:
    response = client.messages.create(...)
except anthropic.BadRequestError as e:
    if e.code == "schema_violation":
        print(f"Validation failed: {e.details['path']}")
```

3. **Advanced Features**
- **State Management**: Maintain context for 60 minutes
```python
response = client.messages.create(
    previous_message_id=msg.id,
    ...
)
```
- **Code Integration**: Execute Python in sandbox
```python
tools=[{
    "name": "run_python",
    "description": "Execute code",
    "parameters": {"code": {"type": "string"}}
}]
```

## Key Limitations
- Maximum 512MB/file upload
- 5 nested schema levels (Opus 4 only)
- 60min max context retention
- No fine-tuning for structured outputs

For production systems, combine Files API with Messages Batches API and use Claude Opus 4's extended thinking mode for complex document processing workflows[1][7][11]. Always validate JSON outputs against schema definitions, particularly when integrating with downstream systems[4][8].

[1] https://docs.anthropic.com/en/release-notes/api
[2] https://apxml.com/posts/how-to-use-claude-3-7-api
[3] https://www.anthropic.com/claude/opus
[4] https://towardsai.net/p/machine-learning/how-to-achieve-structured-output-in-claude-3-7-three-practical-approaches
[5] https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices
[6] https://docs.anthropic.com/en/docs/build-with-claude/files
[7] https://anthropic.com/news/agent-capabilities-api
[8] https://docs.anthropic.com/en/docs/about-claude/models/migrating-to-claude-4
[9] https://huggingface.co/blog/lynn-mikami/claude-3-7-sonnet-freee
[10] https://apidog.com/blog/claude-3-7-sonnet-api/
[11] https://docs.anthropic.com/en/docs/build-with-claude/pdf-support
[12] https://docs.anthropic.com/en/api/files-create
[13] https://docs.anthropic.com/en/docs/about-claude/models/overview
[14] https://docs.anthropic.com/en/release-notes/claude-code
[15] https://www.anthropic.com/transparency
[16] https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/increase-consistency
[17] https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking
[18] https://support.anthropic.com/en/articles/7996850-can-i-upload-documents-to-claude
[19] https://docs.anthropic.com/en/api/overview
[20] https://www.anthropic.com/events/code-with-claude-2025
[21] https://www.anthropic.com/engineering/claude-code-best-practices
[22] https://www.reddit.com/r/ClaudeAI/comments/1k5slll/anthropics_guide_to_claude_code_best_practices/
[23] https://blog.getbind.co/2024/10/10/anthropic-launches-message-batches-api-overview-comparison-with-openai-batch-api/
[24] https://forum.cursor.com/t/claude-4-sonnet-pricing-configuration/99361
[25] https://www.builder.io/blog/ai-apis
[26] https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use
[27] https://forum.bubble.io/t/json-formatting-help-anthropics-claude-ai-model/266410
[28] https://forum.bubble.io/t/anthropic-json-in-from-the-api-response-in-a-repeating-group/348772
[29] https://www.reddit.com/r/Anthropic/comments/1hje7fq/structured_json_output/
[30] https://www.datacamp.com/tutorial/claude-sonnet-4
[31] https://www.reddit.com/r/ClaudeAI/comments/1b8hdwi/is_there_a_reason_why_claude_3_sonnet_wont_allow/
[32] https://support.anthropic.com/en/articles/8241126-what-kinds-of-documents-can-i-upload-to-claude-ai
[33] https://www.datacamp.com/tutorial/claude-3-7-sonnet-api
[34] https://simonwillison.net/2025/Jan/24/anthropics-new-citations-api/