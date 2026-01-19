# AATRAL Testing Guide

**Last Updated:** January 19, 2026  
**Version:** 1.0  
**Owner:** Vijis

---

## Testing Overview

### Current Testing Status
- **Frontend Testing:** Minimal (needs implementation)
- **Backend Testing:** Basic unit tests (~20% coverage)
- **Integration Testing:** Manual only
- **E2E Testing:** Not implemented
- **RAG System Testing:** Manual only

### Testing Strategy
```
┌─────────────────────────────────────────────────────────────────┐
│                        TESTING PYRAMID                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌─────────────────┐                         │
│                    │   E2E Tests     │                         │
│                    │   (Planned)     │                         │
│                    └─────────────────┘                         │
│                                                                 │
│              ┌─────────────────────────────────┐               │
│              │      Integration Tests          │               │
│              │      (Partial)                  │               │
│              └─────────────────────────────────┘               │
│                                                                 │
│        ┌─────────────────────────────────────────────┐         │
│        │              Unit Tests                     │         │
│        │              (Basic)                        │         │
│        └─────────────────────────────────────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Frontend Testing

### Current Setup
**Status:** Not configured
**Framework:** None (Vitest recommended)
**Coverage:** 0%

### Recommended Setup

**Install Testing Dependencies:**
```bash
cd apps/web
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**Vitest Configuration (`vite.config.ts`):**
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/test/',
      ],
    },
  },
})
```

**Test Setup (`src/test/setup.ts`):**
```typescript
import '@testing-library/jest-dom'
import { vi } from 'vitest'

// Mock environment variables
vi.mock('../../env', () => ({
  VITE_API_BASE_URL: 'http://localhost:8000',
}))

// Mock fetch
global.fetch = vi.fn()
```

### Component Testing Examples

**Auth Hook Test:**
```typescript
// src/auth/hooks/__tests__/useAuth.test.tsx
import { renderHook, act } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import { useAuth } from '../useAuth'
import { AuthProvider } from '../AuthProvider'

const wrapper = ({ children }: { children: React.ReactNode }) => (
  <AuthProvider>{children}</AuthProvider>
)

describe('useAuth', () => {
  it('should login successfully', async () => {
    const { result } = renderHook(() => useAuth(), { wrapper })
    
    // Mock successful login response
    global.fetch = vi.fn().mockResolvedValueOnce({
      ok: true,
      json: async () => ({
        access_token: 'test-token',
        user: { id: 1, username: 'test' }
      })
    })

    await act(async () => {
      await result.current.login('test', 'password')
    })

    expect(result.current.isAuthenticated).toBe(true)
    expect(result.current.user?.username).toBe('test')
  })

  it('should handle login failure', async () => {
    const { result } = renderHook(() => useAuth(), { wrapper })
    
    global.fetch = vi.fn().mockResolvedValueOnce({
      ok: false,
      status: 401
    })

    await act(async () => {
      await expect(result.current.login('test', 'wrong')).rejects.toThrow()
    })

    expect(result.current.isAuthenticated).toBe(false)
  })
})
```

**RAG Chat Component Test:**
```typescript
// src/chat/components/__tests__/RAGChatWorkspace.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import { RAGChatWorkspace } from '../RAGChatWorkspace'
import { ChatProvider } from '../../context/ChatContext'

const mockSendMessage = vi.fn()

vi.mock('../../hooks/useRAGChat', () => ({
  useRAGChat: () => ({
    messages: [],
    isLoading: false,
    sendMessage: mockSendMessage,
    clearMessages: vi.fn()
  })
}))

describe('RAGChatWorkspace', () => {
  it('should render welcome screen when no messages', () => {
    render(
      <ChatProvider>
        <RAGChatWorkspace isSidebarOpen={false} />
      </ChatProvider>
    )

    expect(screen.getByText('Welcome to DOST')).toBeInTheDocument()
    expect(screen.getByPlaceholderText('Ask anything about your documents...')).toBeInTheDocument()
  })

  it('should send message when form is submitted', async () => {
    render(
      <ChatProvider>
        <RAGChatWorkspace isSidebarOpen={false} />
      </ChatProvider>
    )

    const input = screen.getByPlaceholderText('Ask anything about your documents...')
    const submitButton = screen.getByLabelText('Send message')

    fireEvent.change(input, { target: { value: 'Test question' } })
    fireEvent.click(submitButton)

    await waitFor(() => {
      expect(mockSendMessage).toHaveBeenCalledWith('Test question')
    })
  })
})
```

### Running Frontend Tests
```bash
cd apps/web

# Run tests
npm run test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test:watch

# Run specific test file
npm run test -- useAuth.test.tsx
```

## Backend Testing

### Current Setup
**Framework:** pytest
**Coverage:** ~20%
**Location:** `apps/api-python/tests/`

### Test Structure
```
apps/api-python/tests/
├── conftest.py              # Test configuration
├── test_auth.py            # Authentication tests
├── test_documents.py       # Document management tests
├── test_rag.py            # RAG system tests (basic)
├── test_defects.py        # Defect management tests
└── fixtures/              # Test data fixtures
    ├── sample.pdf
    └── test_data.json
```

### Test Configuration (`conftest.py`)
```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from main import app
from shared.config.database import get_db, Base

# Test database setup
SQLALCHEMY_DATABASE_URL = "sqlite:///./test.db"
engine = create_engine(
    SQLALCHEMY_DATABASE_URL,
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def override_get_db():
    try:
        db = TestingSessionLocal()
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db

@pytest.fixture
def client():
    Base.metadata.create_all(bind=engine)
    with TestClient(app) as c:
        yield c
    Base.metadata.drop_all(bind=engine)

@pytest.fixture
def test_user(client):
    """Create a test user and return auth token"""
    user_data = {
        "username": "testuser",
        "email": "test@example.com",
        "password": "testpassword",
        "full_name": "Test User"
    }
    response = client.post("/api/auth/register", json=user_data)
    assert response.status_code == 201
    
    # Login to get token
    login_response = client.post("/api/auth/login", json={
        "username": "testuser",
        "password": "testpassword"
    })
    assert login_response.status_code == 200
    token = login_response.json()["access_token"]
    
    return {
        "token": token,
        "headers": {"Authorization": f"Bearer {token}"},
        "user_data": user_data
    }
```

### Unit Test Examples

**Authentication Tests (`test_auth.py`):**
```python
import pytest
from fastapi.testclient import TestClient

def test_register_user(client: TestClient):
    """Test user registration"""
    user_data = {
        "username": "newuser",
        "email": "new@example.com",
        "password": "newpassword",
        "full_name": "New User"
    }
    response = client.post("/api/auth/register", json=user_data)
    
    assert response.status_code == 201
    data = response.json()
    assert data["username"] == "newuser"
    assert data["email"] == "new@example.com"
    assert "password" not in data  # Password should not be returned

def test_register_duplicate_user(client: TestClient, test_user):
    """Test registration with duplicate username"""
    user_data = {
        "username": "testuser",  # Same as test_user
        "email": "different@example.com",
        "password": "password",
        "full_name": "Different User"
    }
    response = client.post("/api/auth/register", json=user_data)
    
    assert response.status_code == 409
    assert "already exists" in response.json()["detail"]

def test_login_success(client: TestClient, test_user):
    """Test successful login"""
    response = client.post("/api/auth/login", json={
        "username": "testuser",
        "password": "testpassword"
    })
    
    assert response.status_code == 200
    data = response.json()
    assert "access_token" in data
    assert data["token_type"] == "bearer"
    assert data["user"]["username"] == "testuser"

def test_login_invalid_credentials(client: TestClient, test_user):
    """Test login with invalid credentials"""
    response = client.post("/api/auth/login", json={
        "username": "testuser",
        "password": "wrongpassword"
    })
    
    assert response.status_code == 401
    assert "Invalid credentials" in response.json()["detail"]

def test_protected_route_without_token(client: TestClient):
    """Test accessing protected route without token"""
    response = client.get("/api/user/profile")
    
    assert response.status_code == 401

def test_protected_route_with_token(client: TestClient, test_user):
    """Test accessing protected route with valid token"""
    response = client.get("/api/user/profile", headers=test_user["headers"])
    
    assert response.status_code == 200
    data = response.json()
    assert data["username"] == "testuser"
```

**RAG System Tests (`test_rag.py`):**
```python
import pytest
from unittest.mock import patch, MagicMock
from fastapi.testclient import TestClient

def test_rag_query_without_auth(client: TestClient):
    """Test RAG query without authentication"""
    response = client.post("/api/rag/query", json={
        "question": "Test question"
    })
    
    assert response.status_code == 401

@patch('routes.rag.get_rag_service')
def test_rag_query_success(mock_rag_service, client: TestClient, test_user):
    """Test successful RAG query"""
    # Mock RAG service response
    mock_service = MagicMock()
    mock_service.query.return_value = MagicMock(
        answer="Test answer",
        sources=[{
            "document_id": "doc-123",
            "page_number": 1,
            "chunk_index": 0,
            "score": 0.9,
            "text_preview": "Test preview"
        }],
        query="Test question",
        total_chunks_searched=10
    )
    mock_rag_service.return_value = mock_service
    
    response = client.post("/api/rag/query", 
        headers=test_user["headers"],
        json={"question": "Test question"}
    )
    
    assert response.status_code == 200
    data = response.json()
    assert data["answer"] == "Test answer"
    assert len(data["sources"]) == 1
    assert data["total_chunks_searched"] == 10

@patch('routes.rag.check_rag_dependencies')
def test_rag_query_service_unavailable(mock_deps, client: TestClient, test_user):
    """Test RAG query when services are unavailable"""
    mock_deps.return_value = {
        "healthy": False,
        "issues": ["Qdrant not reachable"]
    }
    
    response = client.post("/api/rag/query",
        headers=test_user["headers"],
        json={"question": "Test question"}
    )
    
    assert response.status_code == 503
    assert "Qdrant not reachable" in response.json()["detail"]

def test_rag_health_check(client: TestClient):
    """Test RAG health check endpoint"""
    with patch('routes.rag.check_rag_dependencies') as mock_deps:
        mock_deps.return_value = {"healthy": True, "issues": []}
        
        with patch('routes.rag.get_rag_service') as mock_service:
            mock_rag = MagicMock()
            mock_rag.health_check.return_value = {
                "vectorstore": {"status": "connected"},
                "llm": {"status": "connected", "model": "gemma3:4b"},
                "embedding_model": "all-mpnet-base-v2",
                "collection": "documents"
            }
            mock_service.return_value = mock_rag
            
            response = client.get("/api/rag/health")
            
            assert response.status_code == 200
            data = response.json()
            assert data["status"] == "healthy"
            assert data["embedding_model"] == "all-mpnet-base-v2"
```

**Document Tests (`test_documents.py`):**
```python
import pytest
from fastapi.testclient import TestClient
from io import BytesIO

def test_upload_document(client: TestClient, test_user):
    """Test document upload"""
    # Create a fake PDF file
    fake_pdf = BytesIO(b"fake pdf content")
    
    response = client.post("/api/documents/upload",
        headers=test_user["headers"],
        files={"file": ("test.pdf", fake_pdf, "application/pdf")},
        data={"title": "Test Document"}
    )
    
    assert response.status_code == 201
    data = response.json()
    assert data["title"] == "Test Document"
    assert data["file_type"] == "application/pdf"
    assert data["user_id"] == 1

def test_list_documents(client: TestClient, test_user):
    """Test listing user documents"""
    # First upload a document
    fake_pdf = BytesIO(b"fake pdf content")
    client.post("/api/documents/upload",
        headers=test_user["headers"],
        files={"file": ("test.pdf", fake_pdf, "application/pdf")},
        data={"title": "Test Document"}
    )
    
    # Then list documents
    response = client.get("/api/documents/", headers=test_user["headers"])
    
    assert response.status_code == 200
    data = response.json()
    assert data["total"] == 1
    assert len(data["documents"]) == 1
    assert data["documents"][0]["title"] == "Test Document"

def test_upload_invalid_file_type(client: TestClient, test_user):
    """Test uploading invalid file type"""
    fake_txt = BytesIO(b"text content")
    
    response = client.post("/api/documents/upload",
        headers=test_user["headers"],
        files={"file": ("test.txt", fake_txt, "text/plain")}
    )
    
    assert response.status_code == 400
    assert "Invalid file type" in response.json()["detail"]
```

### Running Backend Tests

**Option 1: Using ended)**
`bash
cd apps/api-python


uv sync --group
# OR aml:
roups]
# test = ["pytest",cio"]


uv run pytest


uv run pytest --covhtml

st file
uv run pytest tests/test_y


uv run pytest tests/tescess

# R



uv run pytest -n a
```

**Option 2: Using pip (Tr*

cd apps/api-python

# Install test dependencies
pip insta

# Run all tes
pytest

# Run with ge
l

# Run specific test file
pyte

# Run specific test
pytest tests/test_auth.py::test_login_success

# Run with verbose output
pytest -v

# Rul
pytest -n auto
```aralle pinn tests pyt_auth.tests/st tes=htmov-report --cov=. --cestpytcoveratsiopytest-asyncov est-c pytll pytesth```basal)*itionadutolelts in paraln tes# Rupytest -vrun uv e outputos verbn withu

## Integration Testing

### Current Status
**Implementation:** Manual testing only
**Coverage:** Limited
**Tools:** None automated

### Recommended Integration Tests

**API Integration Test:**
```python
# tests/integration/test_document_workflow.py
import pytest
from fastapi.testclient import TestClient
from io import BytesIO
import time

def test_complete_document_workflow(client: TestClient, test_user):
    """Test complete document upload and query workflow"""
    
    # 1. Upload document
    fake_pdf = BytesIO(b"fake pdf with antenna theory content")
    upload_response = client.post("/api/documents/upload",
        headers=test_user["headers"],
        files={"file": ("antenna_theory.pdf", fake_pdf, "application/pdf")},
        data={"title": "Antenna Theory Guide"}
    )
    
    assert upload_response.status_code == 201
    document_id = upload_response.json()["id"]
    
    # 2. Check document appears in list
    list_response = client.get("/api/documents/", headers=test_user["headers"])
    assert list_response.status_code == 200
    assert len(list_response.json()["documents"]) == 1
    
    # 3. Mock document indexing (in real test, would wait for actual indexing)
    with patch('routes.rag.get_rag_service') as mock_rag:
        mock_service = MagicMock()
        mock_service.query.return_value = MagicMock(
            answer="Antenna theory involves electromagnetic principles...",
            sources=[{
                "document_id": str(document_id),
                "page_number": 1,
                "score": 0.95,
                "text_preview": "Antenna theory content..."
            }],
            query="What is antenna theory?",
            total_chunks_searched=5
        )
        mock_rag.return_value = mock_service
        
        # 4. Query the document
        query_response = client.post("/api/rag/query",
            headers=test_user["headers"],
            json={
                "question": "What is antenna theory?",
                "document_ids": [str(document_id)]
            }
        )
        
        assert query_response.status_code == 200
        query_data = query_response.json()
        assert "antenna theory" in query_data["answer"].lower()
        assert len(query_data["sources"]) > 0
        assert query_data["sources"][0]["document_id"] == str(document_id)
    
    # 5. Delete document
    delete_response = client.delete(f"/api/documents/{document_id}",
        headers=test_user["headers"]
    )
    assert delete_response.status_code == 204
    
    # 6. Verify document is deleted
    list_response_after = client.get("/api/documents/", headers=test_user["headers"])
    assert len(list_response_after.json()["documents"]) == 0
```

## RAG System Testing

### Current Status
**Testing:** Manual only
**Coverage:** 0%
**Challenges:** External dependencies (Qdrant, Ollama)

### RAG Component Tests

**Embedding Test:**
```python
# tests/rag/test_embedding.py
import pytest
from core.rag.embedding import Embedder

@pytest.fixture
def embedder():
    return Embedder()

def test_embed_single_text(embedder):
    """Test embedding single text"""
    text = "This is a test sentence about antennas."
    embedding = embedder.embed(text)
    
    assert len(embedding) == 768  # Expected dimension
    assert all(isinstance(x, float) for x in embedding)
    assert not all(x == 0 for x in embedding)  # Should not be all zeros

def test_embed_batch(embedder):
    """Test batch embedding"""
    texts = [
        "First test sentence about antennas.",
        "Second test sentence about radar.",
        "Third test sentence about communications."
    ]
    embeddings = embedder.embed_batch(texts)
    
    assert len(embeddings) == 3
    assert all(len(emb) == 768 for emb in embeddings)
    
    # Embeddings should be different
    assert embeddings[0] != embeddings[1]
    assert embeddings[1] != embeddings[2]

def test_embed_empty_text(embedder):
    """Test embedding empty text"""
    with pytest.raises(ValueError):
        embedder.embed("")
```

**Text Processing Test:**
```python
# tests/rag/test_text_processing.py
import pytest
from core.rag.ingestion import TextCleaner, Chunker

def test_text_cleaner():
    """Test text cleaning functionality"""
    cleaner = TextCleaner()
    
    dirty_text = """
    HEADER TEXT
    
    This is the main content with proper information.
    It contains multiple sentences and paragraphs.
    
    FOOTER TEXT
    Page 1 of 10
    """
    
    cleaned = cleaner.clean(dirty_text)
    
    assert "HEADER TEXT" not in cleaned
    assert "FOOTER TEXT" not in cleaned
    assert "Page 1 of 10" not in cleaned
    assert "main content" in cleaned

def test_chunker():
    """Test text chunking"""
    chunker = Chunker(chunk_size=50, overlap=10)
    
    text = "This is a long text that needs to be chunked into smaller pieces for processing. " * 10
    
    chunks = chunker.chunk(text)
    
    assert len(chunks) > 1
    assert all(len(chunk.split()) <= 50 for chunk in chunks)
    
    # Check overlap
    if len(chunks) > 1:
        # Should have some overlap between consecutive chunks
        words1 = chunks[0].split()[-5:]
        words2 = chunks[1].split()[:5:]
        overlap = set(words1) & set(words2)
        assert len(overlap) > 0
```

### Mock RAG Service for Testing
```python
# tests/mocks/mock_rag_service.py
from typing import List, Dict, Any, Optional
from dataclasses import dataclass

@dataclass
class MockRAGResponse:
    answer: str
    sources: List[Dict[str, Any]]
    query: str
    total_chunks_searched: int

class MockRAGService:
    """Mock RAG service for testing"""
    
    def __init__(self):
        self.indexed_documents = {}
        self.mock_responses = {
            "antenna": "Antennas are devices that transmit and receive electromagnetic waves...",
            "radar": "Radar systems use electromagnetic waves to detect objects...",
            "default": "I don't have specific information about that topic."
        }
    
    def query(self, question: str, **kwargs) -> MockRAGResponse:
        """Mock query method"""
        # Simple keyword matching for testing
        answer = self.mock_responses["default"]
        for keyword, response in self.mock_responses.items():
            if keyword in question.lower():
                answer = response
                break
        
        sources = [{
            "document_id": "mock-doc-1",
            "page_number": 1,
            "chunk_index": 0,
            "score": 0.9,
            "text_preview": f"Mock content related to {question[:50]}..."
        }]
        
        return MockRAGResponse(
            answer=answer,
            sources=sources,
            query=question,
            total_chunks_searched=10
        )
    
    def index_document(self, document_id: str, file_path: str, **kwargs):
        """Mock indexing method"""
        self.indexed_documents[document_id] = {
            "file_path": file_path,
            "chunks": 25,
            "status": "completed"
        }
        return {"success": True, "chunks_indexed": 25}
    
    def health_check(self):
        """Mock health check"""
        return {
            "status": "healthy",
            "vectorstore": {"status": "connected"},
            "llm": {"status": "connected", "model": "mock-model"},
            "embedding_model": "mock-embedder"
        }
```

## End-to-End Testing

### Current Status
**Implementation:** Not implemented
**Framework:** None selected
**Priority:** Medium

### Recommended E2E Testing Setup

**Playwright Configuration:**
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
})
```

**E2E Test Example:**
```typescript
// e2e/auth-flow.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Authentication Flow', () => {
  test('should login and access dashboard', async ({ page }) => {
    // Navigate to login page
    await page.goto('/auth/login')
    
    // Fill login form
    await page.fill('[data-testid="username"]', 'test_user')
    await page.fill('[data-testid="password"]', 'test_password')
    await page.click('[data-testid="login-button"]')
    
    // Should redirect to dashboard
    await expect(page).toHaveURL('/')
    await expect(page.locator('h1')).toContainText('DOST')
    
    // Should show welcome message
    await expect(page.locator('[data-testid="welcome-message"]')).toBeVisible()
  })
  
  test('should handle login failure', async ({ page }) => {
    await page.goto('/auth/login')
    
    await page.fill('[data-testid="username"]', 'invalid_user')
    await page.fill('[data-testid="password"]', 'wrong_password')
    await page.click('[data-testid="login-button"]')
    
    // Should show error message
    await expect(page.locator('[data-testid="error-message"]')).toBeVisible()
    await expect(page.locator('[data-testid="error-message"]')).toContainText('Invalid credentials')
  })
})
```

## Test Data Management

### Test Fixtures
```python
# tests/fixtures/test_data.py
import json
from pathlib import Path

def load_test_data(filename: str):
    """Load test data from JSON file"""
    fixtures_dir = Path(__file__).parent
    with open(fixtures_dir / filename) as f:
        return json.load(f)

# Sample test data
TEST_USERS = [
    {
        "username": "test_user_1",
        "email": "user1@test.com",
        "password": "password123",
        "full_name": "Test User One"
    },
    {
        "username": "test_user_2",
        "email": "user2@test.com",
        "password": "password456",
        "full_name": "Test User Two"
    }
]

TEST_DOCUMENTS = [
    {
        "title": "Antenna Theory Basics",
        "content": "This document covers fundamental antenna principles...",
        "file_type": "pdf",
        "pages": 50
    },
    {
        "title": "Radar Systems Overview",
        "content": "Comprehensive guide to radar technology...",
        "file_type": "pdf",
        "pages": 75
    }
]

TEST_DEFECTS = [
    {
        "title": "Antenna connector loose",
        "description": "Main antenna connector shows wear",
        "severity": "high",
        "category": "electrical",
        "location": "Bridge"
    },
    {
        "title": "Display flickering",
        "description": "Navigation display intermittent",
        "severity": "medium",
        "category": "electronics",
        "location": "Navigation Console"
    }
]
```

## Performance Testing

### Current Status
**Implementation:** Not implemented
**Tools:** None
**Metrics:** Not tracked

### Recommended Performance Tests
```python
# tests/performance/test_api_performance.py
import pytest
import time
from concurrent.futures import ThreadPoolExecutor
from fastapi.testclient import TestClient

def test_rag_query_performance(client: TestClient, test_user):
    """Test RAG query response time"""
    start_time = time.time()
    
    response = client.post("/api/rag/query",
        headers=test_user["headers"],
        json={"question": "What is antenna gain?"}
    )
    
    end_time = time.time()
    response_time = end_time - start_time
    
    assert response.status_code == 200
    assert response_time < 10.0  # Should respond within 10 seconds

def test_concurrent_rag_queries(client: TestClient, test_user):
    """Test handling concurrent RAG queries"""
    def make_query():
        return client.post("/api/rag/query",
            headers=test_user["headers"],
            json={"question": "Test concurrent query"}
        )
    
    # Make 5 concurrent requests
    with ThreadPoolExecutor(max_workers=5) as executor:
        futures = [executor.submit(make_query) for _ in range(5)]
        responses = [future.result() for future in futures]
    
    # All requests should succeed
    assert all(r.status_code == 200 for r in responses)
```

## Test Automation & CI/CD

### Current Status
**CI/CD:** Not implemented
**Automation:** Manual testing only

### Recommended GitHub Actions Workflow
```yaml
# .github/workflows/test.yml
name: Test Suite

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: |
          cd apps/web
          npm ci
      - name: Run tests
        run: |
          cd apps/web
          npm run test:coverage
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  backend-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: |
          cd apps/api-python
          pip install -r requirements.txt
          pip install pytest pytest-cov
      - name: Run tests
        run: |
          cd apps/api-python
          pytest --cov=. --cov-report=xml
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install Playwright
        run: |
          cd apps/web
          npm ci
          npx playwright install
      - name: Run E2E tests
        run: |
          cd apps/web
          npm run test:e2e
```

---

**Next Steps:**
1. Set up frontend testing framework (Vitest)
2. Expand backend test coverage to >80%
3. Implement integration tests
4. Add RAG system testing with mocks
5. Set up E2E testing with Playwright
6. Implement CI/CD pipeline
7. Add performance testing
8. Set up test data management