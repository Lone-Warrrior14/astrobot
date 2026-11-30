# AstraTalk PWA / Desktop Web Architecture & Flow

This document details the system architecture, component hierarchy, data flow, autonomous tool execution, and interaction sequences for the **AstraTalk Progressive Web App (PWA) / Desktop Web application** located in `frontend/`.

---

## 1. High-Level Architecture Diagram

```mermaid
graph TD
    User([User / Browser])
    
    subgraph Frontend ["Frontend PWA (React + Vite + Tailwind + Framer Motion)"]
        UI[App.jsx & Glass Workspace]
        Mascot[AstraCompanion.jsx & Voice Engine]
        LiquidNav[LiquidGlassExpandableSidebar.tsx]
        AnimatedChat[AnimatedAIChat Component]
        SSEConsumer[SSE Stream Consumer]
    end

    subgraph BackendServer ["Local Backend Server (FastAPI :8000)"]
        Router[FastAPI API Router]
        ChatEngine[Chat & LLM Pipeline]
        ToolRegistry[Autonomous Tool Registry]
        RAGEngine[Isolated RAG & Qdrant Engine]
        MemoryEngine[Dual-Vector Memory Service]
        SDXLEngine[SDXL & Realistic Vision Studio]
        WebScraper[curl_cffi & Trafilatura Scraper]
        HardwareMon[Hardware Telemetry Service]
    end

    subgraph SearchServices ["Search & Scraping Stack"]
        OpenSERP["OpenSERP Headless Scraper (:7000)"]
        SearXNG["SearXNG Metasearch Engine (:8888)"]
        DDG["DuckDuckGo Direct Fallback"]
        YouTubePipe["YouTube Transcript API & yt-dlp"]
    end

    subgraph StorageAI ["Local Services & Inference"]
        Ollama[(Ollama LLMs Host :11434)]
        Qdrant[(Qdrant Vector DB :6333)]
        Postgres[(PostgreSQL 16 DB :5433)]
        LocalTorch[(PyTorch SDXL / RTX 3050 VRAM)]
    end

    User -->|Interact| UI
    UI <--> Mascot
    UI <--> LiquidNav
    UI --> AnimatedChat
    UI -->|HTTP POST / GET / SSE| Router
    Router --> ChatEngine
    Router --> ToolRegistry
    Router --> RAGEngine
    Router --> MemoryEngine
    Router --> SDXLEngine
    Router --> HardwareMon

    ToolRegistry --> OpenSERP
    ToolRegistry --> SearXNG
    ToolRegistry --> DDG
    ToolRegistry --> YouTubePipe
    ToolRegistry --> WebScraper

    ChatEngine -->|LLM Inference| Ollama
    RAGEngine -->|Dense Embeddings BAAI/bge| Qdrant
    MemoryEngine -->|Conversations & Metadata| Postgres
    MemoryEngine -->|Semantic Facts| Qdrant
    SDXLEngine -->|VRAM Handoff Denoising| LocalTorch
    ChatEngine -->|SSE Stream Response| SSEConsumer
    SSEConsumer --> UI
```

---

## 2. Component Hierarchy Diagram

```mermaid
classDiagram
    class App {
        +conversations: Array
        +activeConvId: String
        +messages: Array
        +models: Array
        +selectedModel: String
        +isStreaming: Boolean
        +isRailExpanded: Boolean
        +isHistoryExpanded: Boolean
        +activeTab: String
        +isAstraActive: Boolean
        +isAstraOnly: Boolean
        +handleSend()
        +fetchModels()
        +uploadDocument()
        +generateImage()
    }

    class AstraCompanion {
        +isThinking: Boolean
        +isStreaming: Boolean
        +latestReply: String
        +isAstraOnly: Boolean
        +mousePosition: Object
        +showCommandPalette: Boolean
        +commandSuggestions: Array
        +onClose()
        +onSendMessage()
        +speakAstra()
        +detectEmotion()
    }

    class LiquidGlassExpandableSidebar {
        +groups: Array
        +expanded: Boolean
        +activeId: String
        +distortion: Number
        +toggle()
        +useGSAP()
        +useNavigationRefraction()
    }

    class AnimatedAIChat {
        +value: String
        +attachments: Array
        +showCommandPalette: Boolean
        +mousePosition: Object
        +handleKeyDown()
        +adjustHeight()
    }

    class HistorySidebar {
        +historySearchQuery: String
        +getGroupedConversations()
        +deleteConversation()
        +toggleHistory()
    }

    class ChatWindow {
        +ChatHeader: ModelSelector, RagOnly, Incognito, Theme, SpeechBack, Export
        +MessageList: ReactMarkdown, RehypeHighlight, CodeBlock
        +InputDock: TextArea, DocUpload, ImageUpload, DictationMic, SendButton
    }

    class ToolRegistry {
        +tools: Map
        +list_tools()
        +execute_tool(name, args, offline_mode)
    }

    App *-- LiquidGlassExpandableSidebar
    App *-- HistorySidebar
    App *-- ChatWindow
    App *-- AstraCompanion
    App *-- AnimatedAIChat
    ChatWindow ..> ToolRegistry : triggers via chat or prefix
```

---

## 3. Autonomous Multi-Tier Research & Search Flow

This sequence depicts how queries trigger web research through OpenSERP, SearXNG, and DuckDuckGo with clickbait filtration and temporal recency grounding:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Chat Window (App.jsx)
    participant Engine as OllamaService (FastAPI)
    participant Tools as ToolRegistry
    participant OpenSERP as OpenSERP (:7000)
    participant SearXNG as SearXNG (:8888)
    participant DDG as DuckDuckGo (Fallback)
    participant LLM as Ollama / Gemma 3

    User->>UI: Prompt: "research current WWE champion"
    UI->>Engine: POST /api/chat/stream
    activate Engine
    Engine->>Engine: Detect recency query & extract query
    Engine->>Tools: execute_tool("web_search", {query})
    activate Tools

    alt Tier 1: OpenSERP Available
        Tools->>OpenSERP: GET /google/search?text=... (timeout 8s)
        OpenSERP-->>Tools: Google SERP cards + AI summary
    else Tier 2: OpenSERP Timeout / Rate-limit
        Tools->>SearXNG: GET /search?q=...&format=json (timeout 10s)
        SearXNG-->>Tools: Metasearch aggregated JSON
    else Tier 3: All Containers Down
        Tools->>DDG: Direct DDGS().text()
        DDG-->>Tools: Raw snippet results
    end

    Tools->>Tools: _clean_and_filter_results() (unwrap redirects, strip clickbait)
    Tools-->>Engine: Clean results [{title, url, content}]
    deactivate Tools

    Engine->>Engine: Inject STRICT GROUNDING system prompt with live snippets
    Engine->>LLM: Stream grounded prompt
    activate LLM
    loop Token Streaming
        LLM-->>Engine: Text delta
        Engine-->>UI: SSE data: {delta, sources: [...]}
        UI->>UI: Render live text & verified source links
    end
    deactivate LLM
    deactivate Engine
```

---

## 4. In-Chat & Dedicated Image Generation Flow (VRAM Handoff)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as App.jsx
    participant Engine as OllamaService
    participant Registry as ToolRegistry
    participant SDXL as SDXLService (PyTorch)
    participant Ollama as Ollama API (:11434)
    participant Storage as /storage/images

    User->>UI: Prompt: "create a image of futuristic neon cyberpunk city"
    UI->>Engine: POST /api/chat/stream
    Engine->>Registry: execute_tool("generate_sdxl_image", {prompt})
    activate Registry
    Registry->>SDXL: generate_image(prompt)
    activate SDXL

    SDXL->>Ollama: POST /api/ps (Check VRAM & release LLM models)
    Ollama-->>SDXL: VRAM free
    SDXL->>SDXL: Denoise via Realistic Vision v6 / SDXL (FP16, 20 steps)
    SDXL->>Storage: Save PNG image to disk (/storage/images/{id}.png)
    SDXL-->>Registry: {image_url: "/storage/images/{id}.png", status: "success"}
    deactivate SDXL
    Registry-->>Engine: Tool result
    deactivate Registry
    Engine-->>UI: Render markdown image: ![prompt](/storage/images/{id}.png)
```

---

## 5. Web Page Content Extraction & Anti-Bot Bypass Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as App.jsx
    participant Registry as ToolRegistry
    participant MediaWiki as MediaWiki API
    participant CurlCffi as curl_cffi (Chrome Impersonation)
    participant Trafilatura as Trafilatura / BeautifulSoup

    User->>UI: Paste URL: "https://en.wikipedia.org/wiki/..." or "https://..."
    UI->>Registry: execute_tool("extract_url_content", {url})
    activate Registry

    alt MediaWiki / Fandom URL
        Registry->>MediaWiki: Query parse action & extract infobox
        MediaWiki-->>Registry: Structured wiki data
    else Standard Web Site
        Registry->>CurlCffi: AsyncSession.get(url, impersonate="chrome120")
        CurlCffi-->>Registry: Clean HTTP 200 HTML (bypasses Cloudflare 403)
        Registry->>Trafilatura: Extract article body text & tables
        Trafilatura-->>Registry: Markdown text
    end

    Registry-->>UI: Return full readable page content (grounding context)
    deactivate Registry
```

---

## 6. Document Ingestion & Multimodal OCR Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as App.jsx
    participant UploadAPI as /api/documents/upload
    participant Parser as DocProcessor (PDF, DOCX, TXT, CSV)
    participant FastEmbed as FastEmbed (bge-small-en-v1.5)
    participant Qdrant as Qdrant Storage (Collection per conversation)

    User->>UI: Attach PDF / DOCX / TXT document
    UI->>UploadAPI: Multipart form upload (file, conversation_id)
    activate UploadAPI
    UploadAPI->>Parser: Extract text & structure tables
    Parser-->>UploadAPI: Clean text chunks
    UploadAPI->>UploadAPI: Recursive token chunking (500 tokens, 50 overlap)
    UploadAPI->>FastEmbed: Compute 384d dense vector embeddings
    FastEmbed-->>UploadAPI: Dense vectors
    UploadAPI->>Qdrant: Upsert points with payload metadata into isolated collection
    UploadAPI-->>UI: HTTP 200 {status: "indexed", chunks: N}
    deactivate UploadAPI
    UI->>UI: Refresh indexed documents badge
```


