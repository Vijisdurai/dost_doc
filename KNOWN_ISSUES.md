# AATRAL Known Issues & Limitations

**Last Updated:** January 19, 2026  
**Version:** 1.0  
**Owner:** Vijis

---

## Critical Issues

### 1. RAG Service Initialization Failures
**Severity:** High  
**Impact:** System unusable for queries  
**Status:** Open

**Description:**
RAG service fails to initialize when external dependencies (Qdrant/Ollama) are unavailable during startup.

**Symptoms:**
- 503 Service Unavailable errors on `/api/rag/query`
- "RAG module not available" error messages
- Backend starts but RAG functionality broken

**Root Cause:**
Lazy loading of RAG components doesn't handle dependency failures gracefully.

**Workaround:**
1. Ensure Qdrant is running: `docker-compose -f tools/docker/docker-compose.rag.yml up -d`
2. Ensure Ollama is running: `ollama serve`
3. Restart backend service

**Permanent Fix (Needed):**
- Implement proper dependency health checks
- Add retry mechanisms for service initialization
- Provide graceful degradation when services unavailable

---

### 2. File Upload Memory Issues
**Severity:** High  
**Impact:** Server crashes with large files  
**Status:** Open

**Description:**
Large PDF uploads (>50MB) cause memory exhaustion and server crashes.

**Symptoms:**
- Server becomes unresponsive during upload
- Memory usage spikes to 100%
- Connection timeouts
- Process crashes

**Root Cause:**
- Entire file loaded into memory during processing
- No streaming upload implementation
- No file size validation

**Workaround:**
- Limit uploads to <20MB files
- Restart server if memory issues occur
- Monitor memory usage during uploads

**Permanent Fix (Needed):**
- Implement streaming file upload
- Add file size validation (client & server)
- Implement chunked processing
- Add memory usage monitoring

---

### 3. Database Connection Pool Exhaustion
**Severity:** Medium  
**Impact:** API becomes unresponsive under load  
**Status:** Open

**Description:**
Under concurrent load, database connections are exhausted causing API timeouts.

**Symptoms:**
- Slow API responses
- Connection timeout errors
- "Too many connections" database errors

**Root Cause:**
No connection pooling configured in SQLAlchemy.

**Workaround:**
- Restart backend service to reset connections
- Limit concurrent users

**Permanent Fix (Needed):**
```python
# shared/config/database.py
engine = create_engine(
    DATABASE_URL,
    pool_size=20,
    max_overflow=30,
    pool_pre_ping=True,
    pool_recycle=3600
)
```

---

## Performance Issues

### 1. RAG Query Response Times
**Severity:** Medium  
**Impact:** Poor user experience  
**Status:** Open

**Description:**
RAG queries take 5-10 seconds to respond, causing user frustration.

**Current Performance:**
- Query embedding: ~200ms
- Vector search: ~100ms
- Reranking: ~300ms
- LLM generation: ~3-8s (varies by query complexity)
- **Total: 4-9 seconds**

**Bottlenecks:**
1. **LLM Generation (Primary):** Ollama inference is slow
2. **Reranking:** Cross-encoder processing
3. **Context Assembly:** Large context preparation

**Optimizations Needed:**
- Implement response streaming
- Cache frequent queries
- Optimize LLM parameters (temperature, max_tokens)
- Consider faster embedding models
- Implement query result caching

---

### 2. Vector Search Performance Degradation
**Severity:** Medium  
**Impact:** Slower queries as document collection grows  
**Status:** Open

**Description:**
Vector search performance degrades significantly with large document collections (>10,000 chunks).

**Current Limits:**
- Good performance: <5,000 chunks
- Degraded performance: 5,000-20,000 chunks
- Poor performance: >20,000 chunks

**Root Cause:**
- Default Qdrant HNSW parameters not optimized
- No index optimization strategy

**Optimization Needed:**
```python
# Optimize HNSW parameters
search_params = SearchParams(
    hnsw_ef=64,  # Reduce from default 128
    exact=False
)

# Implement collection optimization
collection_config = {
    "hnsw_config": {
        "m": 16,
        "ef_construct": 200,
        "full_scan_threshold": 10000
    }
}
```

---

### 3. Frontend Bundle Size
**Severity:** Low  
**Impact:** Slow initial page load  
**Status:** Open

**Description:**
Frontend bundle size is larger than optimal, causing slow initial loads.

**Current Size:**
- Main bundle: ~2.5MB
- Vendor bundle: ~1.8MB
- **Total: ~4.3MB**

**Causes:**
- Large dependencies (React, Tailwind)
- No code splitting implemented
- Unused code not tree-shaken

**Optimization Needed:**
- Implement route-based code splitting
- Optimize Tailwind CSS purging
- Analyze and remove unused dependencies
- Implement lazy loading for heavy components

---

## Data & Storage Issues

### 1. No Backup Strategy
**Severity:** High  
**Impact:** Data loss risk  
**Status:** Open

**Description:**
No automated backup system for database or uploaded files.

**Risks:**
- Complete data loss if hardware fails
- No point-in-time recovery
- No disaster recovery plan

**Immediate Actions Needed:**
1. Implement daily database backups
2. Set up file storage backups
3. Test recovery procedures
4. Document backup/restore process

---

### 2. Unlimited File Storage Growth
**Severity:** Medium  
**Impact:** Disk space exhaustion  
**Status:** Open

**Description:**
No limits on file uploads or storage cleanup policies.

**Current State:**
- No file size limits enforced
- No storage quotas per user
- No cleanup of deleted documents
- Qdrant data grows indefinitely

**Mitigation Needed:**
- Implement storage quotas
- Add file cleanup procedures
- Monitor disk usage
- Implement data retention policies

---

### 3. Vector Database Corruption Risk
**Severity:** Medium  
**Impact:** Search functionality failure  
**Status:** Open

**Description:**
Qdrant data can become corrupted if container stops unexpectedly during writes.

**Symptoms:**
- Search returns no results
- Collection appears empty
- Indexing fails silently

**Prevention:**
- Implement proper shutdown procedures
- Add data integrity checks
- Regular collection backups
- Monitor Qdrant health

---

## Security Vulnerabilities

### 1. No Rate Limiting
**Severity:** Medium  
**Impact:** DoS vulnerability  
**Status:** Open

**Description:**
API endpoints have no rate limiting, allowing potential abuse.

**Vulnerable Endpoints:**
- `/api/auth/login` - Brute force attacks
- `/api/rag/query` - Resource exhaustion
- `/api/documents/upload` - Storage abuse

**Implementation Needed:**
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.post("/api/auth/login")
@limiter.limit("5/minute")
async def login(request: Request, ...):
    ...
```

---

### 2. Insufficient Input Validation
**Severity:** Medium  
**Impact:** Data integrity issues  
**Status:** Open

**Description:**
Some endpoints lack comprehensive input validation.

**Issues:**
- File upload type validation incomplete
- SQL injection potential in raw queries
- XSS potential in user-generated content

**Fixes Needed:**
- Strengthen Pydantic validation schemas
- Implement file type validation
- Add content sanitization
- Use parameterized queries only

---

### 3. No HTTPS/TLS
**Severity:** Medium  
**Impact:** Data transmission vulnerability  
**Status:** Open

**Description:**
All communication is over HTTP, exposing sensitive data.

**Risks:**
- Authentication tokens transmitted in clear text
- User data exposed in transit
- Man-in-the-middle attacks possible

**Implementation Needed:**
- SSL certificate setup
- HTTPS redirect configuration
- Secure cookie settings
- HSTS headers

---

## Integration Issues

### 1. Ollama Model Loading Delays
**Severity:** Medium  
**Impact:** First query timeout  
**Status:** Open

**Description:**
First RAG query after Ollama restart takes 30+ seconds due to model loading.

**Symptoms:**
- First query times out
- Subsequent queries work normally
- No indication of model loading status

**Workaround:**
- Warm up Ollama with test query after restart
- Increase client timeout for first query

**Fix Needed:**
- Implement model preloading
- Add loading status indicators
- Implement query queuing during model load

---

### 2. Qdrant Collection Management
**Severity:** Low  
**Impact:** Manual collection management required  
**Status:** Open

**Description:**
No automated collection creation or management in Qdrant.

**Issues:**
- Collections must be created manually
- No collection versioning
- No migration strategy for schema changes

**Improvement Needed:**
- Automatic collection creation
- Collection versioning system
- Migration scripts for schema updates

---

## Browser Compatibility Issues

### 1. Safari PDF Viewer Issues
**Severity:** Low  
**Impact:** Limited functionality on Safari  
**Status:** Open

**Description:**
PDF annotation features don't work properly in Safari browser.

**Symptoms:**
- PDF doesn't render correctly
- Annotation selection fails
- Text extraction incomplete

**Workaround:**
- Use Chrome or Firefox for PDF features
- Provide browser compatibility warning

**Fix Needed:**
- Implement Safari-compatible PDF viewer
- Add browser detection and warnings

---

### 2. Mobile Responsiveness
**Severity:** Low  
**Impact:** Poor mobile experience  
**Status:** Open

**Description:**
Interface not optimized for mobile devices.

**Issues:**
- Chat interface cramped on mobile
- PDF viewer unusable on small screens
- Touch interactions not optimized

**Improvement Needed:**
- Responsive design implementation
- Mobile-specific UI components
- Touch gesture support

---

## Edge Cases & Limitations

### 1. Empty Document Handling
**Severity:** Low  
**Impact:** Poor user experience  
**Status:** Open

**Description:**
System doesn't handle empty or corrupted PDF files gracefully.

**Symptoms:**
- Upload succeeds but indexing fails silently
- No error message to user
- Document appears in list but isn't searchable

**Fix Needed:**
- Validate PDF content during upload
- Provide clear error messages
- Implement file validation pipeline

---

### 2. Special Character Handling
**Severity:** Low  
**Impact:** Search accuracy issues  
**Status:** Open

**Description:**
Text with special characters, equations, or non-English content may not be processed correctly.

**Issues:**
- Mathematical equations not recognized
- Non-ASCII characters cause encoding issues
- Technical symbols lost during processing

**Improvement Needed:**
- Better text extraction for technical documents
- Unicode handling improvements
- Equation recognition and preservation

---

### 3. Large Context Handling
**Severity:** Low  
**Impact:** Query failures with large contexts  
**Status:** Open

**Description:**
Very long documents or queries with large context may exceed LLM token limits.

**Symptoms:**
- Query fails with token limit error
- Truncated responses
- Context overflow warnings

**Mitigation:**
- Implement intelligent context truncation
- Prioritize most relevant chunks
- Add context size warnings

---

## Monitoring & Observability Gaps

### 1. No Application Monitoring
**Severity:** Medium  
**Impact:** Difficult troubleshooting  
**Status:** Open

**Description:**
No monitoring or alerting system for application health.

**Missing Metrics:**
- Response times
- Error rates
- Resource usage
- User activity

**Implementation Needed:**
- Application performance monitoring (APM)
- Health check endpoints
- Alerting system
- Log aggregation

---

### 2. Limited Error Logging
**Severity:** Medium  
**Impact:** Difficult debugging  
**Status:** Open

**Description:**
Error logging is inconsistent and lacks context.

**Issues:**
- No structured logging
- Missing request correlation IDs
- Insufficient error context
- No centralized log management

**Improvement Needed:**
- Structured logging implementation
- Request tracing
- Error context enhancement
- Log aggregation system

---

## Workaround Summary

### Immediate Actions for Stability
1. **Monitor Qdrant/Ollama services** - Ensure always running
2. **Limit file uploads** - Keep under 20MB
3. **Restart services regularly** - Prevent memory leaks
4. **Monitor disk space** - Prevent storage exhaustion
5. **Use Chrome/Firefox** - For best compatibility

### Quick Fixes (High Priority)
1. Implement file size validation
2. Add database connection pooling
3. Set up basic monitoring
4. Implement rate limiting
5. Add backup procedures

### Long-term Improvements (Medium Priority)
1. Implement caching layer
2. Add comprehensive testing
3. Set up CI/CD pipeline
4. Implement HTTPS/TLS
5. Add mobile responsiveness

---

**Next Steps:**
1. Prioritize critical issues for immediate fixing
2. Implement monitoring to track issue frequency
3. Set up automated testing to catch regressions
4. Create incident response procedures
5. Document troubleshooting guides for common issues