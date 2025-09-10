
## 🔄 **End-to-End Workflow of the RAG Chatbot**

### **1. System Initialization & Document Ingestion**

```
📁 Document Loading → 📄 Processing → 🧩 Chunking → 🔍 Embedding → 💾 Storage
```

**A. Startup Phase:**
- FastAPI app starts and loads the RAG system components
- System automatically scans docs folder for course documents
- Supported formats: PDF, DOCX, TXT files

**B. Document Processing Pipeline:**
- **Document Processor** reads each file with UTF-8 encoding
- Extracts structured course information (title, lessons, content)
- **Text Chunking**: Breaks documents into 800-character chunks with 100-character overlap using sentence-based splitting
- Creates `Course`, `Lesson`, and `CourseChunk` objects

**C. Vector Store Creation:**
- **Sentence Transformers** (all-MiniLM-L6-v2) converts text chunks into embeddings
- **ChromaDB** stores vectors with metadata (course titles, lesson numbers, chunk IDs)
- Avoids duplicate processing by checking existing course titles

### **2. User Query Processing**

```
💬 User Input → 🎯 Query Analysis → 🔍 Tool Selection → 📊 Vector Search → 🤖 AI Response
```

**A. Frontend Interaction:**
- User types query in web interface (index.html)
- JavaScript sends POST request to `/api/query` endpoint
- Session management maintains conversation context

**B. Query Routing & Tool Selection:**
- **RAG System** analyzes query to determine if course-specific search is needed
- Keywords like "course", "lesson", "anthropic", "chroma" trigger search tool usage
- **AI Generator** decides between direct response or tool-augmented response

**C. Tool-Based Search (if needed):**
- **Course Search Tool** performs semantic search in ChromaDB
- Smart course name matching (partial matches like "MCP" → "MCP: Build Rich-Context AI Apps")
- Optional lesson number filtering for specific lesson queries
- Returns top 5 most relevant chunks with sources

### **3. AI Response Generation**

```
🧠 Claude API → 🔧 Tool Integration → 📝 Response Synthesis → 📋 Source Attribution
```

**A. Anthropic Claude Integration:**
- **AI Generator** uses Claude-3.5-Sonnet model via Anthropic API
- System prompt optimized for educational content and tool usage
- Conversation history provides context for follow-up questions

**B. Tool-Augmented Generation:**
- If search tool was used, Claude receives both query and search results
- Claude synthesizes information from multiple document chunks
- Generates educational, concise responses with examples

**C. Source Tracking:**
- **Tool Manager** tracks sources from vector search results
- Returns document names and chunk references for transparency

### **4. Response Delivery & Session Management**

```
📤 Response → 🎨 Markdown Rendering → 💾 Session Update → 📊 Analytics
```

**A. Response Formatting:**
- FastAPI returns JSON with `answer`, `sources`, and `session_id`
- Frontend renders response using Marked.js for Markdown support
- Sources displayed as clickable references

**B. Session Persistence:**
- **Session Manager** maintains conversation history (max 2 exchanges)
- Each user gets unique session ID for context continuity
- Memory enables follow-up questions and clarifications

**C. Analytics & Monitoring:**
- System tracks course statistics (total courses, titles)
- Error handling for API limits, network issues, malformed queries
- Detailed logging for debugging and optimization

### **5. Key System Components**

| Component | Purpose | Technology |
|-----------|---------|------------|
| **Frontend** | User interface | HTML/CSS/JavaScript + Marked.js |
| **FastAPI Backend** | API server | Python FastAPI with CORS |
| **RAG System** | Main orchestrator | Custom Python classes |
| **Document Processor** | Text extraction & chunking | Python text processing |
| **Vector Store** | Semantic search | ChromaDB + SentenceTransformers |
| **AI Generator** | Response generation | Anthropic Claude API |
| **Tool Manager** | Search tool coordination | Custom tool framework |
| **Session Manager** | Conversation state | In-memory session storage |

### **6. Data Flow Architecture**

```
📚 Course Documents (PDF/DOCX/TXT)
    ↓
📄 Document Processor (chunking + structuring)
    ↓
🔍 Embedding Model (all-MiniLM-L6-v2)
    ↓
💾 ChromaDB Vector Store
    ↓
🤖 Claude API (query + context)
    ↓
📱 Web Interface (chat + sources)
```

### **7. Example Query Flows**

**Course-Specific Query:**
1. User asks: "What is covered in lesson 5 of the MCP course?"
2. System detects course keywords → triggers search tool
3. Tool searches for "lesson 5" + course name matching "MCP"
4. Returns relevant chunks from MCP course lesson 5
5. Claude synthesizes response with lesson content
6. User receives structured answer with document sources

**General Knowledge Query:**
1. User asks: "What is machine learning?"
2. System detects no course-specific keywords
3. Claude responds directly using general knowledge
4. No vector search performed → faster response

This architecture provides a robust, scalable RAG system that efficiently handles both course-specific and general educational queries while maintaining conversation context and source transparency.