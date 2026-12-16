# Mildoc Enterprise Knowledge Base: An Event-Driven RAG System on Milvus and Object Storage

**English** | [中文](README.zh-CN.md)

## Overview

Mildoc is an enterprise knowledge base and Q&A project. When an administrator uploads a document, **object storage events** drive the system to parse, chunk and embed it automatically and write the vectors to a vector database; when a document is deleted, its vectors are cleaned up as well, keeping storage and index consistent. When an employee asks a question, the system runs **vector retrieval → rerank → LLM generation** to answer from company documents, with WeCom (WeChat Work) Customer Service as the chat entry point.

Two deployment modes are supported. The business code is identical and the mode is switched by configuration:

- **Local**: Milvus + etcd + MinIO all run in Docker Compose, and MinIO pushes bucket events directly
- **Cloud**: documents and Milvus data are stored in Alibaba Cloud OSS, and document change events are forwarded to the indexing service through the SMQ message queue

The project also runs a MinerU document parsing service on a GPU server, using a vision-language model to parse complex PDFs with tables, multi-column layouts and scanned pages.

## Tech Stack

| Stage | Tools |
|---|---|
| Object storage | MinIO (local) / Alibaba Cloud OSS (cloud), both accessed via the S3 protocol |
| Message queue | Alibaba Cloud SMQ (Simple Message Queue, formerly MNS), receives OSS event notifications |
| Vector database | Milvus 2.6 Standalone (etcd for metadata, MinIO / OSS for data), managed with Attu |
| Vector index | `IVF_FLAT` + `COSINE`, `nlist=1024`, search `nprobe=64` |
| Document parsing | Built-in PDF / Office / Markdown / Text parsers; MinerU 2.5 VLM (vLLM inference server) |
| Embedding | `text-embedding-v4` (768 dimensions) |
| Reranking | `gte-rerank-v2` |
| LLM | `qwen-plus` (OpenAI-compatible API) |
| Frameworks | Python 3.12, Flask, LangChain, pymilvus, minio-py |
| Chat entry | WeCom custom app + WeChat Customer Service API |
| Deployment | Alibaba Cloud ECS, Docker / Docker Compose, uv; MinerU on a GPU cloud server |

## Architecture

### Local deployment (MinIO)

```mermaid
flowchart LR
    Admin["Administrator"] --> AdminApp["mildoc_admin<br/>document admin console"]
    AdminApp -- "S3 API upload / delete" --> MinIO[("MinIO<br/>mildoc bucket")]
    MinIO -- "bucket event notification<br/>ObjectCreated / ObjectRemoved" --> Index["mildoc_index<br/>parse → chunk → embed"]
    Index -- "insert / delete vectors" --> Milvus[("Milvus<br/>vector database")]

    User["User"] --> WeCom["WeCom Customer Service"]
    WeCom -- "encrypted callback" --> Wxkf["mildoc_wxkf<br/>RAG Q&A service"]
    Wxkf -- "vector search Top-10" --> Milvus
    Wxkf --> Rerank["gte-rerank-v2<br/>rerank Top-5"]
    Rerank --> LLM["qwen-plus<br/>generate answer"]
    LLM -- "reply as the service account" --> WeCom
```

### Cloud deployment (Alibaba Cloud OSS + SMQ)

```mermaid
flowchart LR
    Admin["Administrator"] --> AdminApp["mildoc_admin"]
    AdminApp -- "S3 API upload / delete" --> DocBucket[("OSS document bucket")]
    DocBucket -- "event notification rule" --> Queue[["SMQ queue"]]
    Queue -- "pull messages" --> Index["mildoc_index<br/>--provider oss"]
    Index -- "download document" --> DocBucket
    Index -- "insert / delete vectors" --> Milvus["Milvus Standalone"]
    Milvus -- "metadata" --> Etcd[("etcd")]
    Milvus -- "vector data and index files" --> DataBucket[("OSS data bucket")]
```

Only etcd, Milvus and two Python services run on ECS. The two jobs MinIO used to do — **storage** and **event notification** — are handed to OSS and SMQ respectively.

### MinerU document parsing service

```mermaid
flowchart LR
    Client["Parsing client<br/>PDF → page images"] -- "HTTP request" --> Server["mineru-openai-server<br/>vLLM + MinerU 2.5 VLM (GPU)"]
    Server -- "layout, tables, formulas, reading order" --> Client
    Client --> MD["Structured Markdown"]
```

## Directory Structure

```
mildoc/
├── mildoc_milvus/
│   ├── milvus_local/        # Milvus + etcd + MinIO standalone deployment (Docker Compose)
│   ├── milvus_minio/        # Deployment against a separate MinIO cluster
│   ├── milvus_oss/          # Deployment against Alibaba Cloud OSS (keys read from .env)
│   └── run_attu             # Start the Attu console
├── mildoc_index/            # Document indexing service
│   ├── main.py              # Entry point; supports listen / backfill / full-refresh modes
│   ├── minio_event_handler.py   # MinIO bucket event listener
│   ├── oss_event_handler.py     # Alibaba Cloud OSS + SMQ event handling
│   ├── parser/              # PDF / Office / Markdown / Text parsers
│   ├── embedding.py         # Text embedding
│   └── milvus_api.py        # Collection and index creation, vector insert and delete
├── mildoc_admin/            # Document admin console (Flask)
│   ├── admin_app.py
│   ├── static/
│   └── templates/
├── mildoc_wxkf/             # Q&A service
│   ├── wxkf_callback_app.py # WeCom callback entry (signature check, message decryption)
│   ├── kf_message_handler.py    # Customer service message pulling, dedup and dispatch
│   ├── rag_service.py       # Retrieval and generation
│   ├── rerank_service.py    # Reranking
│   ├── wecom_api.py         # WeCom API wrapper
│   └── cursor_manager.py    # Persists the message cursor and processed message IDs
├── pyproject.toml
└── uv.lock
```

## Core Features

### 1. Event-driven document ingestion

1. A document uploaded to object storage triggers an `ObjectCreated` event
2. `mildoc_index` receives the event, downloads the document, picks a parser by file type and chunks it
3. It calls the embedding model and **deletes any existing records for a document of the same name before inserting**, so repeated uploads are idempotent
4. When a document is deleted, the `ObjectRemoved` event triggers cleanup of its vectors in Milvus by document path

The indexing service has three run modes:

- `listen`: listen for events in real time
- `backfill`: scan the bucket and build indexes missed while the service was down
- `full-refresh`: rebuild everything, e.g. after changing the embedding model or chunking strategy

The same business logic supports two event sources, switched with the `--provider` flag:

- `minio`: listen to MinIO bucket events over a long-lived connection
- `oss`: an OSS event notification rule delivers document changes to an SMQ queue, which the indexing service polls. Messages persist in the queue, so **events produced while the indexing service is stopped or restarting are not lost**; each message is deleted from the queue as soon as it is taken, to avoid duplicate processing

### 2. Document admin console

- Create folders, upload and delete documents
- View each document's MD5, size, index status and embedding model
- View all chunks of a document

Business users manage documents through the console and never touch the admin accounts for object storage or Milvus, which keeps permissions separated.

### 3. RAG Q&A

1. WeCom pushes an encrypted callback; the service performs **signature verification and AES decryption**, returns immediately, and processes the message in a background thread to avoid callback timeouts
2. Using the token from the callback and a persisted cursor, it pulls new messages, deduplicates by `msgid`, and only handles user messages from the last 10 minutes
3. It checks the session state: sessions being handled by a human agent are not answered by the bot, and when a user sends "转人工" ("transfer to a human"), the session is moved into the agent queue
4. The question is embedded and searched in Milvus for the Top-10, reranked to the Top-5, and the highest-scoring vector-search chunk is kept as a fallback
5. The chunks are passed as context to `qwen-plus`, and the answer is sent back to the user from the customer service account

### 4. High-accuracy parsing with MinerU

The built-in PDF parser extracts the text layer directly: tables lose their row and column structure, two-column layouts get the reading order scrambled, scanned pages yield no text at all, and noise such as headers and page numbers leaks into chunks.

MinerU 2.5 uses a vision-language model of about 1.2B parameters to understand each page as an image, and outputs Markdown with heading levels, tables (HTML / Markdown), formulas (LaTeX) and correct reading order. The model stays resident on the GPU behind vLLM's OpenAI-compatible API and the parsing client calls it over HTTP, so only the inference server needs a GPU — the ECS instance running the indexing service does not.

## Results

| Metric | Result |
|---|---|
| Sample document | A 24,109-character employee handbook PDF, split into 14 chunks |
| Ingestion time (MinIO) | ~**6 s** from receiving the upload event to all 14 chunks written to Milvus |
| Ingestion time (OSS + SMQ) | ~**5.5 s** from pulling the event message to 14 chunks written and the collection flushed |
| Vector query | ~**41 ms** to query collection data in Attu |
| Delete sync | After a document is deleted, its vectors are cleaned up automatically by the delete event (verified in both deployment modes) |
| Q&A pipeline | Callback verification → message pull → retrieval → rerank → generation → reply, working end to end |

## Quick Start

### 1. Deploy Milvus

**Local (MinIO)**

```bash
mkdir -p /docker_data_volume/milvus_local
cd mildoc_milvus/milvus_local
echo "DOCKER_VOLUME_DIRECTORY=/docker_data_volume/milvus_local" > .env
docker compose up -d
```

After startup, create a `mildoc` bucket in the MinIO console (port 9001).

**Cloud (Alibaba Cloud OSS)**

1. Create two OSS buckets (one for documents, one for Milvus data) and one SMQ queue, and configure an event notification rule on the document bucket that delivers `ObjectCreated` / `ObjectRemoved` events to the queue
2. Create a RAM sub-account and generate an AccessKey with OSS and SMQ permissions only
3. Start Milvus:

```bash
mkdir -p /docker_data_volume/milvus_oss
cd mildoc_milvus/milvus_oss
cat > .env <<EOF
DOCKER_VOLUME_DIRECTORY=/docker_data_volume/milvus_oss
OSS_AK_ID=<AccessKey ID>
OSS_AK_SECRET=<AccessKey Secret>
EOF
docker compose up -d
```

Change `MINIO_BUCKET_NAME` in `docker-compose.yml` to your own Milvus data bucket.

With either mode, create a `mildoc` database in Attu after startup.

### 2. Configure environment variables

Each service directory has a `.env.example`. Copy it to `.env` and fill in your own values:

```bash
cp mildoc_index/.env.example mildoc_index/.env
cp mildoc_admin/.env.example mildoc_admin/.env
cp mildoc_wxkf/.env.example mildoc_wxkf/.env
```

For cloud deployment, set the `MINIO_*` values to your OSS endpoint, bucket name and AccessKey, and add `MNS_ACCESS_KEY_ID`, `MNS_ACCESS_KEY_SECRET`, `MNS_ENDPOINT` and `MNS_QUEUE_NAME` to `mildoc_index/.env`.

### 3. Start the services

```bash
uv sync
cd mildoc_index && uv run main.py --provider minio --mode listen   # local
cd mildoc_index && uv run main.py --provider oss --mode listen     # cloud
cd mildoc_admin && uv run admin_app.py                             # admin console, port 8870
cd mildoc_wxkf  && uv run wxkf_callback_app.py                     # Q&A service, port 8890
```

## Problems Encountered and Solutions

### 1. Official MinIO image removed

While deploying Milvus, the `minio/minio` image could not be pulled from a mirror, from quay.io, or directly from Docker Hub overseas, failing with `manifest not found`, `unauthorized` and `repository does not exist` respectively. After ruling out network causes one by one, I confirmed that upstream had removed the image from Docker Hub and quay.io no longer allowed anonymous pulls. I completed the deployment with an offline image package via `docker save` / `docker load`.

### 2. Files without an extension silently skipped

During testing I uploaded a text file with no extension and a Content-Type of `application/octet-stream`. Parser selection relied only on the extension and Content-Type, so it fell through to an empty parser and the file was skipped with no warning; the console just showed "not indexed". Next step: validate file types at upload, or detect the real type from magic bytes, and show the failure reason in the console.

### 3. Wrong primary key type when deleting vectors

Deleting a document from the admin console by `id` raised an error: an Int64 primary key was passed in as a string. Because the indexing service also handles the delete event, the vectors were ultimately cleaned up correctly, which hid the bug. I found the swallowed exception in the logs; the cause was a large integer id converted to a string between front end and back end and never converted back. Next step: fix the type conversion and make the indexing service solely responsible for deleting vectors, so the two paths cannot diverge.

### 4. Key management in the cloud

When switching to OSS, Milvus needed an AccessKey to access OSS. I initially wrote the key straight into `docker-compose.yml`, and GitHub Push Protection detected and blocked the push. To fix it, I undid the commit with `git reset --soft`, changed the compose file to reference `${OSS_AK_ID}`, and moved the real values into an untracked `.env` that Docker Compose substitutes at startup. The services also use a RAM sub-account key with only OSS and SMQ permissions rather than the main account key, limiting the impact of any leak.
