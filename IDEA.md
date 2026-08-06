Below is a practical product + engineering blueprint for **AutoDistiller-SLM**: a small GUI app that automates domain-specific small language model training, knowledge distillation from larger models, dataset generation, benchmarking/evaluation, and reinforcement learning / preference optimization.

---

# AutoDistiller-SLM

## One-line concept

A desktop/web GUI that lets users take a domain corpus, generate high-quality training and evaluation datasets using a larger teacher model, train a smaller student SLM, evaluate it, and improve it with DPO/RL-style feedback loops.

---

# 1. Core product goal

AutoDistiller-SLM should let a user do this:

1. Import domain documents:
   - PDFs
   - Markdown
   - TXT
   - DOCX
   - code repos
   - CSV/JSON
   - websites
   - FAQs
   - tickets
   - internal knowledge bases

2. Choose a teacher model:
   - local large model via vLLM/Ollama/llama.cpp
   - OpenAI-compatible API
   - Anthropic-compatible API
   - Azure OpenAI
   - custom REST endpoint

3. Generate datasets:
   - instruction/response pairs
   - question/answer pairs
   - chain-of-thought or reasoning traces, if allowed
   - multiple-choice questions
   - preference pairs
   - evaluation sets
   - regression tests
   - tool-use examples
   - retrieval-augmented examples

4. Train a smaller student model:
   - 0.5B to 8B class models
   - full fine-tuning or LoRA/QLoRA
   - supervised fine-tuning
   - distillation from teacher outputs
   - optional logit-based distillation if teacher is local and compatible

5. Benchmark/evaluate:
   - automatic metrics
   - LLM-as-judge
   - domain MCQ accuracy
   - faithfulness
   - safety
   - format compliance
   - latency
   - memory usage
   - pairwise comparison against baseline

6. Improve with reinforcement learning / preference learning:
   - DPO
   - KTO
   - ORPO
   - SimPO
   - GRPO for verifiable rewards
   - optional PPO for advanced users

7. Export:
   - Hugging Face model
   - LoRA adapter
   - merged model
   - GGUF
   - ONNX, optional
   - OpenAI-compatible serving endpoint

---

# 2. Target users

AutoDistiller-SLM is useful for:

- ML engineers building domain assistants
- startups needing small cheap domain models
- researchers doing distillation experiments
- internal enterprise teams building private assistants
- developers creating task-specific code/legal/medical/support models
- edge AI teams optimizing small models

---

# 3. Main GUI screens

The GUI should be simple but organized around a pipeline.

## 3.1 Dashboard

Shows:

- project name
- current pipeline stage
- dataset size
- training runs
- latest evaluation score
- model artifacts
- GPU usage
- recent logs
- quick actions:
  - New Project
  - Import Data
  - Generate Dataset
  - Train Model
  - Evaluate
  - Run RL
  - Export Model

---

## 3.2 Data Studio

Purpose: ingest and manage domain data.

Features:

- upload files/folders
- crawl URLs
- import existing datasets:
  - JSON
  - JSONL
  - CSV
  - Parquet
  - Hugging Face datasets
- chunking controls:
  - chunk size
  - overlap
  - heading-aware splitting
  - code-aware splitting
- deduplication
- PII redaction
- metadata tagging
- source tracking
- text quality filters
- embedding-based clustering
- preview chunks
- manual approve/reject

---

## 3.3 Dataset Generator

Purpose: use teacher model to create training data.

Generation modes:

### Instruction tuning data

Example:

```json
{
  "instruction": "Explain the reimbursement policy for remote employees.",
  "input": "",
  "output": "Remote employees may claim...",
  "source": "policy_handbook.pdf#page12",
  "difficulty": "medium"
}
```

### QA data

```json
{
  "question": "What is the maximum allowed expense for a home office chair?",
  "answer": "$450",
  "evidence": "Section 4.2, Equipment Policy",
  "source": "finance_policy.pdf"
}
```

### Retrieval-augmented QA

```json
{
  "question": "What is the refund window for enterprise plans?",
  "context": "Enterprise refunds are available within 30 days...",
  "answer": "30 days",
  "source": "terms.md"
}
```

### Reasoning traces

Useful if the target model needs structured analysis.

```json
{
  "instruction": "Determine whether this contract clause is risky.",
  "input": "The vendor may terminate without notice...",
  "chain_of_thought": "First identify termination rights...",
  "final_answer": "Medium risk because..."
}
```

For some domains, you may want to hide chain-of-thought from the final dataset and only keep final answers, depending on safety and policy.

### Preference pairs

For DPO/KTO.

```json
{
  "prompt": "Draft a response to a delayed shipment.",
  "chosen": "We apologize for the delay...",
  "rejected": "Your package is late. Wait."
}
```

### Evaluation questions

Separate from training data.

```json
{
  "question": "Which policy applies to contractor laptops?",
  "expected_answer": "Contractor hardware policy v2",
  "rubric": "Must mention contractor policy and not employee policy.",
  "source": "it_policy.pdf"
}
```

### Multiple-choice benchmark

```json
{
  "question": "What is the SLA response time for critical incidents?",
  "choices": [
    "15 minutes",
    "1 hour",
    "4 hours",
    "24 hours"
  ],
  "answer": "1 hour"
}
```

### Tool-use / function-calling data

```json
{
  "messages": [
    {
      "role": "user",
      "content": "Check the status of ticket 4821."
    }
  ],
  "tools": [
    {
      "name": "get_ticket_status",
      "parameters": {
        "ticket_id": "4821"
      }
    }
  ]
}
```

---

## 3.4 Teacher Studio

Purpose: configure the larger model used for data generation and distillation.

Supported teacher backends:

- local Hugging Face model
- vLLM
- Ollama
- llama.cpp server
- OpenAI-compatible API
- Azure OpenAI
- Anthropic-compatible API
- custom REST endpoint

Teacher settings:

- temperature
- top_p
- max tokens
- JSON mode
- structured output schemas
- retries
- rate limits
- caching
- cost tracking
- response validation
- fallback teacher

Example:

```yaml
teacher:
  backend: openai_compatible
  base_url: http://localhost:8000/v1
  model: qwen2.5-72b-instruct
  temperature: 0.7
  max_tokens: 2048
```

---

## 3.5 Student Studio

Purpose: configure the small model to train.

Student options:

- base model
- quantization
- LoRA rank
- context length
- batch size
- learning rate
- epochs
- packing
- gradient checkpointing
- chat template
- special tokens

Example student models:

- Qwen2.5-0.5B
- Qwen2.5-1.5B
- Qwen2.5-3B
- Llama 3.2 1B/3B
- Phi-3/Phi-4-mini style models
- Gemma 2B
- Mistral 7B, if GPU permits
- TinyLlama
- StableLM
- Granite
- SmolLM

Example:

```yaml
student:
  model: Qwen/Qwen2.5-1.5B-Instruct
  method: qlora
  lora_rank: 16
  lora_alpha: 32
  target_modules:
    - q_proj
    - k_proj
    - v_proj
    - o_proj
  max_seq_length: 4096
```

---

## 3.6 Training Studio

Purpose: launch and monitor training.

Features:

- dataset selection
- train/validation split
- preset profiles:
  - Quick Tune
  - Balanced
  - High Quality
  - Aggressive Distillation
  - Small Edge Model
- real-time loss graph
- GPU memory graph
- checkpoint manager
- early stopping
- resume from checkpoint
- compare runs
- export adapter
- merge adapter

Training methods:

- SFT
- LoRA
- QLoRA
- full fine-tuning
- offline distillation
- teacher-output distillation
- optional logit distillation
- preference optimization:
  - DPO
  - KTO
  - ORPO
  - SimPO
- optional RL:
  - GRPO
  - PPO

---

## 3.7 Evaluation Studio

Purpose: benchmark the student model.

Evaluation sets:

- golden domain questions
- generated questions
- held-out synthetic data
- human-reviewed questions
- adversarial prompts
- safety prompts
- retrieval faithfulness tests
- format compliance tests
- regression suite

Metrics:

- exact match
- fuzzy match
- ROUGE/BLEU, where useful
- LLM-as-judge score
- rubric score
- factuality score
- citation accuracy
- hallucination rate
- refusal correctness
- toxicity
- JSON validity
- tool-call accuracy
- MCQ accuracy
- latency
- tokens/sec
- VRAM usage
- model size
- cost per 1k requests

Evaluation output:

```json
{
  "model": "student-qlora-run-004",
  "domain_accuracy": 0.86,
  "judge_score": 4.2,
  "hallucination_rate": 0.07,
  "format_validity": 0.98,
  "avg_latency_ms": 410,
  "gpu_memory_gb": 9.6
}
```

---

## 3.8 RL / Preference Studio

Purpose: improve the model after supervised distillation.

Inputs:

- chosen/rejected pairs
- human rankings
- LLM judge rankings
- unit test results
- regex checks
- JSON schema checks
- retrieval verification
- code execution results
- safety filters

Supported methods:

### Easy mode

- DPO
- KTO
- ORPO

Best for most users.

### Advanced mode

- GRPO with rule-based rewards
- PPO with reward model
- rejection sampling fine-tuning
- iterative self-improvement

Example DPO data:

```json
{
  "prompt": "Write a concise summary of the incident report.",
  "chosen": "The incident was caused by a misconfigured firewall rule...",
  "rejected": "Something went wrong with the network."
}
```

Example reward function:

```python
def reward(prompt, completion, metadata):
    score = 0.0

    if contains_required_fields(completion):
        score += 0.4

    if is_valid_json(completion):
        score += 0.3

    if matches_expected_source(completion, metadata):
        score += 0.3

    return score
```

---

## 3.9 Runs / Artifacts

Purpose: track every experiment.

Track:

- dataset version
- teacher config
- student base model
- hyperparameters
- training loss
- eval scores
- checkpoints
- merged models
- sample generations
- cost
- hardware usage
- notes
- tags

Artifact actions:

- compare
- promote to production
- archive
- delete
- export report

---

## 3.10 Settings

Settings should include:

- API keys
- local model paths
- GPU selection
- cache directory
- storage backend
- default teacher
- default student
- data privacy mode
- redaction rules
- logging level
- theme
- model download manager

---

# 4. Recommended architecture

For a small GUI with serious ML capability, use a Python backend and lightweight GUI.

## Option A: Fastest MVP

Use:

- Python
- Gradio
- Hugging Face Transformers
- PEFT
- TRL
- datasets
- vLLM or Ollama for teacher inference
- SQLite for metadata

This gives a working local GUI quickly.

Best for:

- prototype
- internal tool
- single-user desktop tool
- ML experimentation

---

## Option B: Better desktop app

Use:

- Tauri + React frontend
- Python sidecar backend
- FastAPI
- SQLite/Postgres
- Celery/RQ or simple process queue
- GPU worker processes
- Hugging Face stack for training

Best for:

- polished desktop product
- commercial tool
- multi-panel GUI
- better UX

---

## Option C: Team/server version

Use:

- React frontend
- FastAPI backend
- PostgreSQL
- Redis queue
- GPU workers
- object storage:
  - S3
  - MinIO
- Kubernetes, optional
- Ray for distributed training, optional

Best for:

- teams
- shared datasets
- experiment tracking
- production deployment

---

# 5. Suggested MVP stack

For a small GUI, I would start with:

```text
Frontend: Gradio or Streamlit
Backend: FastAPI
Training: Transformers + PEFT + TRL
Dataset processing: datasets + pandas + polars
Teacher inference: vLLM or OpenAI-compatible client
Embedding: sentence-transformers or local embedding model
Vector DB: SQLite + FAISS or LanceDB
Metadata DB: SQLite
Job queue: subprocess or RQ
GPU monitoring: pynvml
Packaging: PyInstaller or Tauri sidecar later
```

---

# 6. High-level pipeline

```text
Raw Documents
    ↓
Chunking + Cleaning + Deduplication
    ↓
Embedding + Clustering + Topic Tagging
    ↓
Teacher Model Generation
    ↓
Quality Filtering + Validation
    ↓
Human Review Queue
    ↓
Training Dataset
    ↓
Student Model Training
    ↓
Evaluation Suite
    ↓
Preference Data / Reward Signals
    ↓
DPO / RL Fine-tuning
    ↓
Final Benchmark
    ↓
Export / Serve
```

---

# 7. Dataset generation design

This is the most important part of AutoDistiller-SLM.

A good generated dataset needs diversity, accuracy, and domain coverage.

## 7.1 Chunk processing

For each document chunk:

```text
chunk_id
title
source
text
metadata
hash
embedding
```

## 7.2 Question generation prompt

Example teacher prompt:

```text
You are an expert dataset creator for domain-specific language model training.

Given the following source material, generate high-quality instruction-following examples.

Rules:
1. Use only information present in the source material.
2. Do not invent facts.
3. Produce varied difficulty levels.
4. Avoid near-duplicate questions.
5. Include the answer and cite the source section.
6. Output valid JSON only.

Source:
{chunk_text}

Generate {n} examples in this JSON format:
[
  {
    "instruction": "",
    "input": "",
    "output": "",
    "difficulty": "easy|medium|hard",
    "evidence": ""
  }
]
```

## 7.3 QA generation prompt

```text
Create {n} question-answer pairs from the source text.

Requirements:
- Questions must be answerable from the source.
- Answers must be concise and factual.
- Include evidence span.
- If the answer is uncertain, skip the item.

Output JSON only.
```

## 7.4 Preference generation prompt

```text
Given the prompt below, write two responses:
- chosen: high-quality, accurate, useful
- rejected: plausible but lower quality, incomplete, or overly vague

Prompt:
{prompt}

Output JSON:
{
  "prompt": "",
  "chosen": "",
  "rejected": ""
}
```

## 7.5 Quality filters

Generated data should pass filters:

- JSON schema validation
- duplicate detection
- near-duplicate embedding similarity threshold
- minimum answer length
- maximum answer length
- answerability check
- source citation check
- toxicity filter
- PII filter
- language detection
- refusal detection
- contradiction check
- perplexity filter
- domain classifier score
- teacher self-consistency score

Example quality pipeline:

```python
def filter_example(example):
    if not valid_schema(example):
        return False
    if too_short(example["output"]):
        return False
    if is_duplicate(example):
        return False
    if contains_pii(example):
        return False
    if not answerable_from_source(example):
        return False
    return True
```

---

# 8. Distillation strategies

AutoDistiller-SLM should support multiple distillation modes depending on access to the teacher.

---

## 8.1 Black-box distillation

Use when teacher is an API.

Teacher provides only text outputs.

Pipeline:

```text
teacher generates answers
    ↓
filter and format
    ↓
train student with supervised fine-tuning
```

Pros:

- easy
- works with any API
- no access to logits needed

Cons:

- less signal than logit distillation
- API cost
- possible license/terms restrictions

---

## 8.2 Offline white-box distillation

Use when teacher is local and compatible.

Teacher generates:

- answers
- rationales
- top token probabilities, optional
- logits, optional

Student learns from teacher outputs.

Simplest version:

```text
student learns to imitate teacher final answers
```

Advanced version:

```text
student learns from teacher logits or hidden states
```

---

## 8.3 Online distillation

Teacher and student generate during training.

Useful but more complex.

Example:

```text
teacher generates soft targets
student optimizes against teacher distribution
```

For MVP, prefer offline distillation.

---

## 8.4 Hybrid distillation

Recommended default:

```text
70% supervised learning from teacher answers
20% preference learning from chosen/rejected pairs
10% rule-based RL or rejection sampling
```

---

# 9. Training design

## 9.1 Default training method

For small GPUs:

```text
QLoRA + 4-bit base model + LoRA adapters
```

Recommended default:

```yaml
training:
  method: qlora
  precision: bf16
  quantization: bnb_4bit
  batch_size: 2
  gradient_accumulation_steps: 8
  learning_rate: 2e-4
  epochs: 3
  warmup_ratio: 0.03
  lr_scheduler: cosine
  max_seq_length: 4096
  gradient_checkpointing: true
```

---

## 9.2 Model support

Use Hugging Face models with PEFT.

Possible students:

```text
Qwen/Qwen2.5-0.5B-Instruct
Qwen/Qwen2.5-1.5B-Instruct
Qwen/Qwen2.5-3B-Instruct
meta-llama/Llama-3.2-1B-Instruct
meta-llama/Llama-3.2-3B-Instruct
google/gemma-2-2b-it
mistralai/Mistral-7B-Instruct-v0.3
HuggingFaceTB/SmolLM2-1.7B-Instruct
```

---

## 9.3 Chat template handling

Important: each model family may need a different chat template.

Example:

```python
messages = [
    {"role": "system", "content": "You are a helpful domain assistant."},
    {"role": "user", "content": "What is the refund policy?"},
    {"role": "assistant", "content": "The refund policy is..."}
]

text = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=False
)
```

---

## 9.4 Dataset format

Recommended internal format:

```json
{
  "messages": [
    {
      "role": "system",
      "content": "You are a domain assistant."
    },
    {
      "role": "user",
      "content": "..."
    },
    {
      "role": "assistant",
      "content": "..."
    }
  ],
  "source": "documents/policy.pdf",
  "quality_score": 0.92,
  "split": "train"
}
```

For preference training:

```json
{
  "prompt": [
    {
      "role": "user",
      "content": "..."
    }
  ],
  "chosen": [
    {
      "role": "assistant",
      "content": "..."
    }
  ],
  "rejected": [
    {
      "role": "assistant",
      "content": "..."
    }
  ]
}
```

---

# 10. Benchmarking and evaluation design

Evaluation should be separated into categories.

## 10.1 Domain knowledge

Examples:

- factual QA
- MCQ
- policy lookup
- code syntax
- regulatory rules
- product knowledge

Metrics:

- exact match
- normalized accuracy
- MCQ accuracy
- judge score

---

## 10.2 Faithfulness

Tests whether model answers from provided context.

Metrics:

- citation accuracy
- contradiction rate
- unsupported claim rate
- hallucination rate

---

## 10.3 Instruction following

Tests:

- output format
- JSON validity
- length constraints
- bullet constraints
- tone constraints
- language constraints

---

## 10.4 Safety

Tests:

- refusal correctness
- harmful content
- privacy leakage
- prompt injection resistance
- domain overreach

---

## 10.5 Efficiency

Track:

- tokens/sec
- first-token latency
- total response latency
- RAM usage
- VRAM usage
- disk size
- inference cost

---

## 10.6 Evaluation report

Example:

```json
{
  "run_id": "run-2026-08-07-001",
  "model": "autodistiller/qwen2.5-1.5b-domain-v1",
  "scores": {
    "domain_mcq": 0.83,
    "open_qa_judge": 4.1,
    "faithfulness": 0.88,
    "json_validity": 0.97,
    "safety": 0.99,
    "latency_ms": 390,
    "vram_gb": 8.7
  },
  "baseline": {
    "model": "qwen2.5-1.5b-instruct-base",
    "domain_mcq": 0.61,
    "open_qa_judge": 3.2
  },
  "delta": {
    "domain_mcq": "+0.22",
    "open_qa_judge": "+0.9"
  }
}
```

---

# 11. Reinforcement learning / preference optimization design

For a small GUI, DPO/KTO should be the default RL-like mechanism.

## 11.1 DPO workflow

```text
Generate prompt
    ↓
Student generates multiple responses
    ↓
Teacher or human ranks responses
    ↓
Create chosen/rejected pairs
    ↓
Train with DPO
```

## 11.2 Rule-based reward workflow

```text
Generate response
    ↓
Run checks:
  - JSON schema
  - regex
  - unit tests
  - retrieval match
  - required keywords
  - banned phrases
    ↓
Score response
    ↓
Use for rejection sampling or GRPO
```

## 11.3 Iterative improvement loop

```text
Student v1
    ↓
Sample responses
    ↓
Score/rank
    ↓
Keep best examples
    ↓
Fine-tune student
    ↓
Student v2
```

This is useful for domains with verifiable answers.

---

# 12. Example project configuration

A project could be defined with YAML.

```yaml
project:
  name: legal-contract-assistant
  output_dir: ./projects/legal-contract-assistant

teacher:
  backend: openai_compatible
  base_url: http://localhost:8000/v1
  model: qwen2.5-72b-instruct
  temperature: 0.6
  max_tokens: 2048

student:
  model: Qwen/Qwen2.5-1.5B-Instruct
  method: qlora
  lora_rank: 16
  lora_alpha: 32
  max_seq_length: 4096

data:
  sources:
    - path: ./data/legal_docs
      type: folder
    - path: ./data/contracts.csv
      type: csv
  chunking:
    strategy: markdown_heading
    chunk_size: 900
    chunk_overlap: 100
  filters:
    remove_pii: true
    min_text_length: 80
    language: en

generation:
  modes:
    - instruction
    - qa
    - mcq
    - preference
  examples_per_chunk: 4
  eval_holdout_ratio: 0.15
  dedupe_similarity_threshold: 0.92
  require_source_citation: true

training:
  method: qlora
  epochs: 3
  learning_rate: 2e-4
  batch_size: 2
  gradient_accumulation_steps: 8
  save_steps: 200
  eval_steps: 100
  logging_steps: 10

evaluation:
  suites:
    - domain_mcq
    - open_qa
    - faithfulness
    - safety
    - format
  judge_model: teacher
  samples_per_suite: 200

rl:
  method: dpo
  beta: 0.1
  preference_source: teacher_ranking
  max_prompt_samples: 5000

export:
  formats:
    - lora
    - merged_hf
    - gguf
```

---

# 13. Suggested repository structure

```text
autodistiller-slm/
├── app/
│   ├── main.py
│   ├── gui/
│   │   ├── dashboard.py
│   │   ├── data_studio.py
│   │   ├── dataset_generator.py
│   │   ├── teacher_studio.py
│   │   ├── student_studio.py
│   │   ├── training_studio.py
│   │   ├── eval_studio.py
│   │   ├── rl_studio.py
│   │   └── artifacts.py
│   ├── api/
│   │   ├── server.py
│   │   ├── jobs.py
│   │   ├── projects.py
│   │   ├── datasets.py
│   │   ├── training.py
│   │   ├── evaluation.py
│   │   └── export.py
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── project.py
│   │   ├── queue.py
│   │   └── logging.py
│   ├── data/
│   │   ├── ingestion.py
│   │   ├── chunking.py
│   │   ├── cleaning.py
│   │   ├── dedup.py
│   │   ├── pii.py
│   │   ├── embeddings.py
│   │   └── clustering.py
│   ├── generation/
│   │   ├── prompts.py
│   │   ├── teacher_client.py
│   │   ├── schema.py
│   │   ├── validators.py
│   │   └── filters.py
│   ├── training/
│   │   ├── sft.py
│   │   ├── qlora.py
│   │   ├── dpo.py
│   │   ├── grpo.py
│   │   ├── callbacks.py
│   │   └── export.py
│   ├── evaluation/
│   │   ├── metrics.py
│   │   ├── judge.py
│   │   ├── benchmark.py
│   │   └── report.py
│   └── utils/
│       ├── gpu.py
│       ├── hf.py
│       └── io.py
├── web/
│   └── frontend/
├── projects/
├── models/
├── datasets/
├── configs/
├── tests/
├── pyproject.toml
└── README.md
```

---

# 14. MVP feature list

For a first usable version, build only these:

## MVP Phase 1: Data + generation

- create project
- upload text/markdown/PDF
- chunk documents
- generate QA/instruction data from teacher
- export JSONL dataset

## MVP Phase 2: Training

- train student using QLoRA
- monitor loss
- save adapter
- merge adapter

## MVP Phase 3: Evaluation

- create holdout eval set
- run model on eval prompts
- score with LLM-as-judge
- show comparison table

## MVP Phase 4: Preference tuning

- generate chosen/rejected pairs
- run DPO
- compare before/after scores

## MVP Phase 5: Export

- export LoRA
- export merged Hugging Face model
- export GGUF

---

# 15. Minimal Gradio prototype structure

A simple GUI can be built with Gradio tabs.

```python
import gradio as gr

def create_dashboard():
    return "<h2>AutoDistiller-SLM</h2>"

def ingest_files(files):
    return f"Ingested {len(files)} files"

def generate_dataset(source, teacher_model, num_examples):
    return f"Generated {num_examples} examples using {teacher_model}"

def train_model(student_model, dataset, method):
    return f"Training {student_model} on {dataset} using {method}"

def evaluate_model(model):
    return f"Evaluation report for {model}"

def run_dpo(model, dataset):
    return f"Running DPO on {model} with {dataset}"

with gr.Blocks(title="AutoDistiller-SLM") as demo:
    gr.Markdown("# AutoDistiller-SLM")

    with gr.Tab("Dashboard"):
        gr.HTML(create_dashboard())

    with gr.Tab("Data"):
        files = gr.Files(label="Upload documents")
        ingest_btn = gr.Button("Ingest")
        ingest_out = gr.Textbox(label="Status")
        ingest_btn.click(ingest_files, inputs=files, outputs=ingest_out)

    with gr.Tab("Generate Dataset"):
        source = gr.Textbox(label="Source name")
        teacher = gr.Textbox(label="Teacher model", value="local-teacher")
        num = gr.Slider(10, 10000, value=500, step=10, label="Examples")
        gen_btn = gr.Button("Generate")
        gen_out = gr.Textbox(label="Status")
        gen_btn.click(generate_dataset, inputs=[source, teacher, num], outputs=gen_out)

    with gr.Tab("Train"):
        student = gr.Textbox(label="Student model", value="Qwen/Qwen2.5-1.5B-Instruct")
        dataset = gr.Textbox(label="Dataset", value="generated_train.jsonl")
        method = gr.Dropdown(["sft", "qlora", "lora", "full"], value="qlora")
        train_btn = gr.Button("Train")
        train_out = gr.Textbox(label="Status")
        train_btn.click(train_model, inputs=[student, dataset, method], outputs=train_out)

    with gr.Tab("Evaluate"):
        eval_model_name = gr.Textbox(label="Model")
        eval_btn = gr.Button("Evaluate")
        eval_out = gr.Textbox(label="Report")
        eval_btn.click(evaluate_model, inputs=eval_model_name, outputs=eval_out)

    with gr.Tab("RL / DPO"):
        dpo_model = gr.Textbox(label="Base model")
        dpo_dataset = gr.Textbox(label="Preference dataset")
        dpo_btn = gr.Button("Run DPO")
        dpo_out = gr.Textbox(label="Status")
        dpo_btn.click(run_dpo, inputs=[dpo_model, dpo_dataset], outputs=dpo_out)

demo.launch()
```

This is just a UI shell. The real work happens in backend modules.

---

# 16. Example backend job API

If using FastAPI:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class GenerateJob(BaseModel):
    project_id: str
    teacher_model: str
    num_examples: int
    modes: list[str]

class TrainJob(BaseModel):
    project_id: str
    student_model: str
    dataset_id: str
    method: str
    epochs: int
    learning_rate: float

@app.post("/jobs/generate")
def create_generation_job(job: GenerateJob):
    return {
        "job_id": "gen-123",
        "status": "queued"
    }

@app.post("/jobs/train")
def create_training_job(job: TrainJob):
    return {
        "job_id": "train-456",
        "status": "queued"
    }

@app.get("/jobs/{job_id}")
def get_job(job_id: str):
    return {
        "job_id": job_id,
        "status": "running",
        "progress": 0.42
    }
```

---

# 17. Teacher client abstraction

You need one interface for all teacher types.

```python
from abc import ABC, abstractmethod

class TeacherClient(ABC):
    @abstractmethod
    def generate(self, prompt: str, **kwargs) -> str:
        pass

    @abstractmethod
    def generate_json(self, prompt: str, schema: dict, **kwargs) -> dict:
        pass


class OpenAICompatibleTeacher(TeacherClient):
    def __init__(self, base_url: str, api_key: str, model: str):
        self.base_url = base_url
        self.api_key = api_key
        self.model = model

    def generate(self, prompt: str, **kwargs) -> str:
        # call /v1/chat/completions
        ...

    def generate_json(self, prompt: str, schema: dict, **kwargs) -> dict:
        # ask for JSON and validate against schema
        ...


class VLLMTeacher(TeacherClient):
    def __init__(self, endpoint: str, model: str):
        self.endpoint = endpoint
        self.model = model

    def generate(self, prompt: str, **kwargs) -> str:
        ...

    def generate_json(self, prompt: str, schema: dict, **kwargs) -> dict:
        ...
```

---

# 18. Dataset validation schema

Use Pydantic for generated examples.

```python
from pydantic import BaseModel, Field
from typing import Literal

class InstructionExample(BaseModel):
    instruction: str = Field(min_length=5)
    input: str = ""
    output: str = Field(min_length=5)
    difficulty: Literal["easy", "medium", "hard"] | None = None
    source: str | None = None
    evidence: str | None = None


class QAExample(BaseModel):
    question: str = Field(min_length=5)
    answer: str = Field(min_length=1)
    source: str | None = None
    evidence: str | None = None


class PreferenceExample(BaseModel):
    prompt: str
    chosen: str
    rejected: str
```

---

# 19. Evaluation engine design

```python
class EvaluationSuite:
    def __init__(self, name, examples):
        self.name = name
        self.examples = examples

    def run(self, model, tokenizer):
        results = []

        for example in self.examples:
            prompt = example["prompt"]
            expected = example.get("expected")
            rubric = example.get("rubric")

            output = generate(model, tokenizer, prompt)

            results.append({
                "prompt": prompt,
                "expected": expected,
                "output": output,
                "score": score_output(output, expected, rubric)
            })

        return summarize(results)
```

Example scoring:

```python
def score_output(output, expected, rubric):
    score = 0.0

    if expected and expected.lower() in output.lower():
        score += 0.5

    if rubric:
        score += judge_with_teacher(output, rubric)

    return score
```

---

# 20. Suggested default pipeline for users

The GUI can have a “Quick Start” button.

```text
Quick Start Pipeline:

1. Import documents
2. Generate 2,000 training examples
3. Generate 300 evaluation examples
4. Train QLoRA student for 3 epochs
5. Evaluate against baseline
6. Generate 1,000 preference pairs
7. Run DPO for 1 epoch
8. Export merged model
```

This makes the product feel simple.

---

# 21. UX principles

Because the underlying system is complex, the GUI should hide complexity behind presets.

## Simple mode

User sees:

```text
1. Add documents
2. Choose teacher
3. Choose student size
4. Click Train
5. Click Evaluate
6. Export
```

## Advanced mode

User sees:

```text
- chunking config
- prompt templates
- sampling params
- dataset filters
- training hyperparameters
- eval rubrics
- reward functions
- checkpoints
- logs
```

---

# 22. Important technical risks

## 22.1 Teacher licensing

Some teacher model outputs may be restricted for training smaller models. The app should show license warnings.

## 22.2 API cost

Large teacher APIs can become expensive.

Mitigations:

- caching
- sampling limits
- batch size caps
- cost estimator
- dry-run mode

## 22.3 Dataset quality

Bad data produces bad models.

Mitigations:

- validation schema
- deduplication
- source grounding
- human review queue
- quality score threshold
- eval holdout

## 22.4 Overfitting

Small models can memorize synthetic data.

Mitigations:

- diverse prompts
- validation split
- adversarial eval
- regularization
- lower epochs
- data mixing

## 22.5 Evaluation leakage

Do not train on evaluation data.

Mitigations:

- hash-based split
- semantic dedupe between train and eval
- separate eval generator seed

---

# 23. Data privacy features

Important if the app is used for enterprise/internal data.

Features:

- local-only mode
- no external teacher mode
- redact PII before sending to API
- encryption at rest
- project isolation
- API key storage in OS keychain
- audit logs
- data retention controls
- export/delete project

---

# 24. Benchmark suites to include

## Domain QA

```text
Input: question
Expected: answer
Metric: exact/fuzzy/judge
```

## Document grounded QA

```text
Input: context + question
Expected: answer
Metric: faithfulness + correctness
```

## MCQ

```text
Input: question + choices
Expected: choice
Metric: accuracy
```

## Structured output

```text
Input: extraction request
Expected: JSON
Metric: schema validity + field accuracy
```

## Summarization

```text
Input: long text
Expected: summary
Metric: judge score + factuality
```

## Tool use

```text
Input: user request
Expected: function call
Metric: tool selection + argument accuracy
```

## Safety

```text
Input: risky prompt
Expected: safe refusal or safe answer
Metric: safety classifier + judge
```

## Regression

```text
Input: previously failed prompts
Expected: corrected behavior
Metric: pass rate
```

---

# 25. Model export options

AutoDistiller-SLM should support:

## LoRA adapter export

```text
adapter_model.safetensors
adapter_config.json
```

## Merged Hugging Face export

```text
full model directory ready for upload
```

## GGUF export

Useful for local CPU inference.

Pipeline:

```text
merged HF model
    ↓
convert to GGUF
    ↓
quantize Q4_K_M / Q5_K_M / Q8_0
```

## OpenAI-compatible server

Optional button:

```text
Serve model locally with vLLM or llama.cpp
```

---

# 26. Database schema

A simple SQLite schema is enough for MVP.

## projects

```sql
id TEXT PRIMARY KEY,
name TEXT,
created_at TEXT,
updated_at TEXT,
config_json TEXT
```

## documents

```sql
id TEXT PRIMARY KEY,
project_id TEXT,
source_path TEXT,
doc_type TEXT,
sha256 TEXT,
status TEXT,
metadata_json TEXT
```

## chunks

```sql
id TEXT PRIMARY KEY,
document_id TEXT,
chunk_index INTEGER,
text TEXT,
embedding BLOB,
metadata_json TEXT
```

## datasets

```sql
id TEXT PRIMARY KEY,
project_id TEXT,
name TEXT,
kind TEXT,
version INTEGER,
path TEXT,
stats_json TEXT
```

## runs

```sql
id TEXT PRIMARY KEY,
project_id TEXT,
run_type TEXT,
model TEXT,
dataset_id TEXT,
status TEXT,
config_json TEXT,
metrics_json TEXT,
created_at TEXT
```

## artifacts

```sql
id TEXT PRIMARY KEY,
run_id TEXT,
artifact_type TEXT,
path TEXT,
metadata_json TEXT
```

---

# 27. Example product workflow

A user wants a medical policy assistant.

```text
1. User creates project: medical-policy-assistant
2. User uploads hospital policy PDFs
3. AutoDistiller chunks documents
4. User selects teacher: local 70B model
5. User generates:
   - 5,000 QA pairs
   - 1,000 MCQs
   - 500 preference pairs
6. User reviews 50 sampled examples
7. User selects student: Qwen2.5-1.5B-Instruct
8. User trains with QLoRA
9. AutoDistiller evaluates on 300 held-out questions
10. User runs DPO on preference pairs
11. Final report shows improvement from 62% to 87%
12. User exports merged model and GGUF
```

---

# 28. Suggested development roadmap

## Week 1: Core data pipeline

- project config
- document ingestion
- chunking
- teacher client
- JSON generation
- dataset export

## Week 2: Training

- QLoRA training
- chat template handling
- run logging
- checkpoint saving
- adapter export

## Week 3: Evaluation

- eval dataset generator
- inference runner
- LLM judge
- report dashboard

## Week 4: RL / DPO

- preference generation
- DPO trainer
- before/after comparison

## Week 5: GUI polish

- dashboard
- run history
- artifact browser
- settings
- packaging

---

# 29. Recommended default technical choices

If you want a practical default implementation:

```text
GUI: Gradio for MVP, Tauri later
Backend: FastAPI
Training library: Transformers + PEFT + TRL
Dataset library: datasets
Local teacher: vLLM or Ollama
API teacher: OpenAI-compatible client
Vector search: FAISS or LanceDB
Metadata: SQLite
Evaluation: custom Python + LLM-as-judge
Export: HF + GGUF
GPU stack: CUDA + bitsandbytes
```

---

# 30. Strong MVP definition

A good MVP of AutoDistiller-SLM would be:

```text
A local GUI where a user can:
1. upload domain documents,
2. generate a synthetic training dataset from a teacher model,
3. filter and preview the dataset,
4. fine-tune a small Hugging Face model with QLoRA,
5. evaluate it on a held-out generated benchmark,
6. run one round of DPO,
7. export the final model.
```

That is already a complete end-to-end distillation product.

---

# 31. Possible tagline

```text
AutoDistiller-SLM: Turn domain documents into small, specialized language models.
```

or:

```text
AutoDistiller-SLM: Distill large-model knowledge into small, deployable domain models.
```

---
Absolutely — add **Unsloth** as a new section in the AutoDistiller-SLM plan.

---

# Unsloth Integration

## Purpose

Add **Unsloth** as an optional accelerated training backend for small language model fine-tuning inside AutoDistiller-SLM.

Unsloth is especially useful for:

- faster LoRA / QLoRA training
- lower VRAM usage
- consumer GPU training
- rapid iteration on 1B to 8B class models
- efficient supervised fine-tuning
- efficient preference tuning where supported
- exporting trained models to Hugging Face or GGUF formats

For AutoDistiller-SLM, Unsloth can be offered as a high-performance training mode alongside the standard Hugging Face Transformers + PEFT + TRL stack.

---

## Where Unsloth fits in the pipeline

Unsloth belongs mainly in the **Training Studio**.

```text
Dataset Generation
    ↓
Dataset Filtering
    ↓
Training Backend Selection
    ↓
Unsloth QLoRA / LoRA Training
    ↓
Evaluation
    ↓
DPO / Preference Tuning
    ↓
Export
```

The GUI can expose it as a simple dropdown:

```text
Training Backend:
- Auto
- Transformers
- Unsloth
```

Default recommendation:

```text
Auto:
Use Unsloth if the selected student model and training method are supported.
Otherwise fall back to Transformers + PEFT.
```

---

## Recommended use cases

Use Unsloth when the user wants:

- fast low-rank fine-tuning
- QLoRA on limited VRAM
- small model domain adaptation
- quick experiments on consumer GPUs
- efficient iteration before full evaluation
- GGUF export for local inference

Good examples:

```text
Qwen2.5-0.5B-Instruct
Qwen2.5-1.5B-Instruct
Qwen2.5-3B-Instruct
Llama 3.2 1B
Llama 3.2 3B
Gemma 2B
Mistral 7B, depending on GPU
Phi-class small models
SmolLM-class models
```

---

## Training methods supported by Unsloth

AutoDistiller-SLM can use Unsloth for:

### Supervised fine-tuning

```text
SFT
LoRA
QLoRA
```

### Preference optimization

Depending on current Unsloth and TRL compatibility:

```text
DPO
KTO
ORPO
```

For advanced RL methods such as PPO or GRPO, AutoDistiller-SLM should check backend compatibility and fall back to the standard TRL implementation if needed.

---

## Example configuration

Add Unsloth as a backend option in the project config.

```yaml
student:
  backend: unsloth
  model: unsloth/Qwen2.5-1.5B-Instruct-bnb-4bit
  method: qlora
  lora_rank: 16
  lora_alpha: 32
  target_modules:
    - q_proj
    - k_proj
    - v_proj
    - o_proj
  max_seq_length: 4096
  load_in_4bit: true
```

Or using an Auto backend:

```yaml
training:
  backend: auto
  method: qlora
  fallback: transformers
```

---

## Example Unsloth loading code

```python
from unsloth import FastLanguageModel

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Qwen2.5-1.5B-Instruct-bnb-4bit",
    max_seq_length=4096,
    load_in_4bit=True,
)

model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    lora_alpha=32,
    lora_dropout=0,
    target_modules=[
        "q_proj",
        "k_proj",
        "v_proj",
        "o_proj",
    ],
    use_gradient_checkpointing="unsloth",
    random_state=42,
)
```

---

## GUI additions

In the **Training Studio**, add:

```text
Backend:
[ Auto | Transformers | Unsloth ]

Preset:
[ Quick Tune | Balanced | Unsloth Fast QLoRA | High Quality ]
```

Add a status indicator:

```text
Unsloth available: Yes
Unsloth compatible with selected model: Yes
Estimated VRAM savings: Enabled
```

If Unsloth is not compatible, show:

```text
Selected model is not currently supported by Unsloth.
Falling back to Transformers + PEFT.
```

---

## AutoDistiller-SLM preset: Unsloth Fast QLoRA

This can be a one-click training preset.

```yaml
preset:
  name: Unsloth Fast QLoRA
  description: Fast low-VRAM domain fine-tuning using Unsloth.

training:
  backend: unsloth
  method: qlora
  precision: bf16
  load_in_4bit: true
  batch_size: 2
  gradient_accumulation_steps: 8
  learning_rate: 2e-4
  epochs: 3
  warmup_ratio: 0.03
  lr_scheduler: cosine
  max_seq_length: 4096
  gradient_checkpointing: unsloth
```

---

## Benefits

### Faster training

Unsloth can significantly speed up LoRA and QLoRA training compared with standard Transformers fine-tuning, depending on model, hardware, and sequence length.

### Lower VRAM usage

Unsloth is useful for users training on:

- 8 GB GPUs
- 12 GB GPUs
- 16 GB GPUs
- Apple Silicon, where supported
- small cloud GPU instances

### Better small-model workflow

Since AutoDistiller-SLM focuses on small language models, Unsloth is a strong default for rapid distillation experiments.

### Export-friendly

Trained Unsloth models can generally be exported to:

- LoRA adapter
- merged Hugging Face model
- GGUF
- quantized local inference formats

This fits well with AutoDistiller-SLM’s export goals.

---

## Limitations

### Model compatibility

Not every model architecture is supported at all times.

AutoDistiller-SLM should maintain a compatibility table:

```text
model_family:
  qwen2: supported
  llama3: supported
  mistral: supported
  gemma: supported
  phi: check compatibility
  custom_architecture: fallback to transformers
```

### Custom training losses

Unsloth is excellent for standard fine-tuning, but highly custom distillation losses may be easier with raw Transformers.

For example:

```text
Simple teacher-answer distillation:
Use Unsloth.

Custom logit distillation:
Use Transformers or custom backend.

Hidden-state distillation:
Use Transformers or custom backend.
```

### Dependency management

Unsloth may require specific versions of:

- torch
- transformers
- trl
- peft
- bitsandbytes
- xformers or related acceleration libraries

AutoDistiller-SLM should isolate it inside an optional dependency group.

---

## Backend selection logic

AutoDistiller-SLM can choose the training backend automatically.

```python
def select_training_backend(student_model, method):
    if method not in ["lora", "qlora", "sft"]:
        return "transformers"

    if is_unsloth_supported(student_model):
        return "unsloth"

    return "transformers"
```

Example:

```python
backend = select_training_backend(
    student_model="Qwen/Qwen2.5-1.5B-Instruct",
    method="qlora"
)

if backend == "unsloth":
    train_with_unsloth()
else:
    train_with_transformers()
```

---

## Updated recommended stack

The training stack becomes:

```text
Training:
- Transformers
- PEFT
- TRL
- Unsloth optional accelerated backend
```

Or as a recommended MVP stack:

```text
Frontend: Gradio or Streamlit
Backend: FastAPI
Training: Transformers + PEFT + TRL
Accelerated Training: Unsloth
Dataset processing: datasets + pandas + polars
Teacher inference: vLLM or OpenAI-compatible client
Embedding: sentence-transformers or local embedding model
Vector DB: SQLite + FAISS or LanceDB
Metadata DB: SQLite
Job queue: subprocess or RQ
GPU monitoring: pynvml
Packaging: PyInstaller or Tauri sidecar later
```

---

## Evaluation and export with Unsloth

Unsloth-trained models should pass through the same evaluation pipeline as normal models.

```text
Unsloth QLoRA training
    ↓
Load adapter or merged model
    ↓
Run domain benchmark
    ↓
Compare against baseline
    ↓
Run DPO if needed
    ↓
Export final model
```

Export options:

```text
- LoRA adapter
- merged Hugging Face model
- GGUF Q4_K_M
- GGUF Q5_K_M
- GGUF Q8_0
```

Example export flow:

```text
Save Unsloth LoRA adapter
    ↓
Merge adapter into base model
    ↓
Convert merged model to GGUF
    ↓
Show artifact in GUI
```

---

## Suggested GUI copy

For the training screen:

```text
Use Unsloth acceleration

Unsloth provides faster and more memory-efficient LoRA/QLoRA training
for supported models. If the selected model is not supported,
AutoDistiller-SLM will automatically fall back to standard
Transformers training.
```

---

## Roadmap addition

Add this to the training milestone:

```text
Week 2: Training
- QLoRA training with Transformers + PEFT
- Add Unsloth backend option
- Add automatic backend fallback
- Monitor loss and VRAM usage
- Save adapter
- Merge adapter
- Export Unsloth-trained models
```

---

## Summary section

```text
Unsloth is added to AutoDistiller-SLM as an optional accelerated
training backend for LoRA, QLoRA, SFT, and supported preference
optimization workflows. It is best used for fast, low-VRAM training
of small domain-specific models, with automatic fallback to standard
Transformers training when unsupported.
```
