# AATRAL Code Walkthrough

**Last Updated:** January 19, 2026  
**Version:** 1.0  
**Owner:** Vijis

---

## Entry Points & Application Flow

### Frontend Entry Point
**File:** `apps/web/src/main.tsx`
```typescript
// IMMUTABLE - Never modify per rulebook §1.3
ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```
- **Purpose:** Single entry point that mounts `<App />` only
- **Rules:** No routing, providers, or feature imports allowed
- **Integration:** All complexity handled in `App.tsx` layer

### Frontend Integration Layer
**File:** `apps/web/src/app/App.tsx`
```typescript
// Feature wiring & routing ONLY
function AppRoutes() {
  return (
    <Routes>
      <Route path="/auth/*" element={<AuthRouter />} />
      <Route path="/" element={<ProtectedRoute><DostDashboard /></ProtectedRoute>} />
      <Route path="/defects" element={<ProtectedRoute><DefectDashboard /></ProtectedRoute>} />
      <Route path="/*" element={<ProtectedRoute><DocumentAnnotationRouter /></ProtectedRoute>} />
    </Routes>
  );
}
```
- **Purpose:** Central routing and feature integration
- **Rules:** Only integrator/lead modifies this file
- **Pattern:** Each feature exposes single `<FeatureApp />` component

**File:** `apps/web/src/app/AppProviders.tsx`
```typescript
// ALL global providers ONLY
export const AppProviders = ({ children }) => (
  <BrowserRouter>
    <AuthProvider>
      <ChatProvider>
        {children}
      </ChatProvider>
    </AuthProvider>
  </BrowserRouter>
);
```
- **Purpose:** Global state and context providers
- **Rules:** Features consume context, never register it

### Backend Entry Point
**File:** `apps/api-python/main.py`
```python
# FastAPI application initialization
app = FastAPI(title="Document Annotation System API")

# Middleware & CORS
app.add_middleware(CORSMiddleware, allow_origins=["*"])

# Route inclusion
app.include_router(api_router, prefix="/api")
app.include_router(defects.router, prefix="/api", tags=["defects"])
```
- **Purpose:** API server initialization and route mounting
- **Pattern:** All routes mounted under `/api` prefix
- **Health:** Provides `/health` and `/` endpoints

## Key Modules & Packages

### 1. Authentication System (`auth/`)

**Frontend Hook:** `apps/web/src/auth/hooks/useAuth.ts`
```typescript
export function useAuth() {
  const context = useContext(AuthContext);
  return {
    user: context.user,
    isAuthenticated: !!context.user,
    login: context.login,
    logout: context.logout,
    isLoading: context.isLoading
  };
}
```

**Backend Service:** `modules/auth/service.py`
```python
class AuthService:
    def authenticate_user(self, username: str, password: str) -> Optional[User]:
        # Password verification with bcrypt
        # JWT token generation
        # User session management
```

**Key Features:**
- JWT-based authentication
- Password hashing with bcrypt
- Session persistence in localStorage
- Route protection with `ProtectedRoute` wrapper

### 2. RAG Chat System (`chat/`)

**Frontend Component:** `apps/web/src/chat/components/RAGChatWorkspace.tsx`
- Main chat interface with message bubbles
- Real-time status indicators ("thinking" → "searching" → "generating")
- Auto-scroll and message history
- Integration with `useRAGChat` hook

**Frontend Hook:** `apps/web/src/chat/hooks/useRAGChat.ts`
```typescript
export function useRAGChat() {
  const sendMessage = async (content: string) => {
    // Create user message
    // Set loading states
    // Call RAG API
    // Process response
    // Update UI
  };
}
```

**Backend Route:** `apps/api-python/routes/rag.py`
```python
@router.post("/query", response_model=RAGQueryResponse)
async def query_rag(request: RAGQueryRequest):
    # Intent classification
    # Dependency health check
    # RAG service orchestration
    # Response formatting
```

### 3. Document Processing (`document-annotation/`)

**Upload Flow:**
1. `DocumentUpload.tsx` → File selection & validation
2. `POST /api/documents/upload` → Backend processing
3. `modules/document-annotation/service.py` → File storage
4. `core/rag/ingestion/` → Text extraction & indexing
5. Frontend polling → Status updates

**Annotation System:**
- Text selection in PDF viewer
- Annotation CRUD operations
- Metadata storage with document references

### 4. Defect Log System (`defect/`)

**Frontend:** `apps/web/src/defect/pages/DefectDashboard.tsx`
- CRUD interface for defect entries
- Image upload and display
- CSV import/export functionality
- Filtering and search

**Backend:** `modules/defect/service.py`
```python
class DefectService:
    def create_defect(self, defect_data: DefectCreate) -> Defect:
        # Validation
        # Database insertion
        # Image processing
        # Return created defect
```

## Core Business Logic Flow

### RAG Pipeline (`core/rag/`)

**Main Orchestrator:** `core/rag/service.py`
```python
class RAGService:
    def query(self, question: str, **kwargs) -> RAGResponse:
        # 1. Query preprocessing
        # 2. Embedding generation
        # 3. Vector search
        # 4. Context reranking
        # 5. LLM generation
        # 6. Response assembly
```

**Document Ingestion Pipeline:**
```python
# 1. Text Extraction
pdf_extractor = PDFExtractor()
text = pdf_extractor.extract(file_path)

# 2. Text Cleaning
cleaner = TextCleaner()
cleaned_text = cleaner.clean(text)

# 3. Chunking
chunker = Chunker(chunk_size=300, overlap=30)
chunks = chunker.chunk(cleaned_text)

# 4. Embedding
embedder = Embedder()
embeddings = embedder.embed_batch(chunks)

# 5. Vector Storage
vectorstore = QdrantStore()
vectorstore.index_chunks(chunks, embeddings)
```

**Query Processing Pipeline:**
```python
# 1. Query Embedding
query_embedding = embedder.embed(question)

# 2. Vector Search (top-50)
candidates = vectorstore.search(query_embedding, top_k=50)

# 3. Reranking (top-20)
reranked = retriever.rerank(question, candidates, top_k=20)

# 4. MMR Selection (top-5)
final_chunks = retriever.mmr_select(reranked, top_k=5)

# 5. LLM Generation
context = format_context(final_chunks)
response = llm_client.generate(question, context)
```

## Complex & Risky Sections

### 1. RAG Service Initialization (`core/rag/service.py`)
**Risk:** Lazy loading can fail silently
```python
@property
def vectorstore(self) -> QdrantStore:
    if self._vectorstore is None:
        try:
            self._vectorstore = QdrantStore(self.config)
        except Exception as e:
            logger.error(f"Vectorstore init failed: {e}")
            raise RuntimeError(f"Cannot initialize vectorstore: {e}")
    return self._vectorstore
```
**Mitigation:** Explicit error handling and logging

### 2. File Upload Processing (`routes/documents.py`)
**Risk:** Large file handling and memory usage
```python
async def upload_document(file: UploadFile):
    # File size validation
    if file.size > MAX_FILE_SIZE:
        raise HTTPException(413, "File too large")
    
    # Async file processing to prevent blocking
    content = await file.read()
    # Process in background task
```

### 3. Vector Search Performance (`core/rag/vectorstore/qdrant.py`)
**Risk:** Query performance degradation with large collections
```python
def search(self, query_vector, top_k=50):
    # Use search_params for performance tuning
    search_params = SearchParams(
        hnsw_ef=128,  # Higher = more accurate, slower
        exact=False   # Approximate search for speed
    )
```

### 4. LLM Response Streaming (`core/rag/llm/ollama.py`)
**Risk:** Connection timeouts and partial responses
```python
def generate_stream(self, prompt):
    try:
        response = requests.post(
            f"{self.base_url}/api/generate",
            json={"model": self.model, "prompt": prompt, "stream": True},
            stream=True,
            timeout=30  # Prevent hanging
        )
        # Handle streaming response chunks
    except requests.Timeout:
        raise RuntimeError("LLM request timeout")
```

## Known Technical Debt & Shortcuts

### 1. Error Handling
**Issue:** Inconsistent error handling across modules
**Location:** Various service files
**Impact:** Difficult debugging and poor user experience
**Fix:** Implement standardized error classes and handling

### 2. Configuration Management
**Issue:** Hardcoded configuration values
**Location:** `core/rag/config.py`, various service files
**Impact:** Difficult environment management
**Fix:** Centralized configuration with environment overrides

### 3. Database Connection Pooling
**Issue:** No connection pooling implemented
**Location:** `shared/config/database.py`
**Impact:** Performance bottleneck under load
**Fix:** Implement SQLAlchemy connection pooling

### 4. Caching Layer
**Issue:** No caching for expensive operations
**Location:** RAG pipeline, embedding generation
**Impact:** Repeated expensive computations
**Fix:** Implement Redis caching for embeddings and results

### 5. Input Validation
**Issue:** Inconsistent validation between frontend and backend
**Location:** Various API endpoints
**Impact:** Data integrity issues
**Fix:** Shared validation schemas

### 6. File Storage
**Issue:** Local file storage only
**Location:** `apps/api-python/uploads/`
**Impact:** Not scalable, no backup
**Fix:** Implement cloud storage (S3, etc.)

### 7. Monitoring & Logging
**Issue:** Basic logging, no metrics
**Location:** System-wide
**Impact:** Difficult troubleshooting
**Fix:** Implement structured logging and metrics

## Development Patterns & Conventions

### Frontend Patterns
```typescript
// Feature structure
src/<feature>/
├── pages/          # Page components
├── components/     # Reusable components
├── hooks/          # Custom hooks
├── api/           # API client functions
├── context/       # Feature context (consumed only)
└── styles/        # Feature-scoped styles
```

### Backend Patterns
```python
# Module structure
modules/<feature>/
├── model.py       # SQLAlchemy models
├── schema.py      # Pydantic schemas
├── service.py     # Business logic
├── utils.py       # Helper functions
└── __init__.py    # Exports
```

### API Design Patterns
- RESTful endpoints with consistent naming
- Pydantic models for request/response validation
- Standardized error responses
- Async/await for I/O operations

### Database Patterns
- SQLAlchemy ORM with declarative models
- Relationship definitions with lazy loading
- Migration scripts (manual)
- Connection management via dependency injection

## Testing Strategy (Current State)

### Frontend Testing
- **Status:** Minimal testing implemented
- **Tools:** Not configured
- **Coverage:** <10%
- **Priority:** High - needs comprehensive test suite

### Backend Testing
- **Status:** Basic unit tests for some modules
- **Tools:** pytest (configured but limited)
- **Coverage:** ~20%
- **Priority:** High - needs integration tests

### RAG System Testing
- **Status:** Manual testing only
- **Tools:** None
- **Coverage:** 0%
- **Priority:** Critical - needs automated testing

---

**Next Steps:**
1. Implement comprehensive error handling
2. Add caching layer (Redis)
3. Set up proper testing framework
4. Implement monitoring & logging
5. Refactor configuration management
6. Add database connection pooling