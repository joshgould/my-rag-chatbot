# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
# Quick start - runs the full application
./run.sh

# Manual start - run from backend directory
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Environment Setup
```bash
# Install dependencies
uv sync

# Set up environment variables
# Create .env file with: ANTHROPIC_API_KEY=your_key_here
```

### Accessing the Application
- Web Interface: `http://localhost:8000`
- API Documentation: `http://localhost:8000/docs`

## Architecture Overview

This is a **Course Materials RAG (Retrieval-Augmented Generation) System** with a tool-based search architecture.

### Core Architecture Pattern

The system follows a **Tool-Augmented RAG** pattern where:
1. **AI Generator** (Claude) intelligently decides when to search course materials vs. use general knowledge
2. **Tool Manager** provides extensible tool framework for enhanced capabilities  
3. **Vector Store** enables semantic search across embedded course content
4. **Session Manager** maintains conversation context across queries

### Key Components & Data Flow

```
Frontend (HTML/JS) ←→ FastAPI ←→ RAG System
                                      ↓
                              AI Generator (Claude)
                                      ↓
                              Tool Manager
                                      ↓
                            Course Search Tool
                                      ↓
                             Vector Store (ChromaDB)
```

**RAG System** (`rag_system.py`) - Main orchestrator that coordinates:
- Document processing and chunking (800 char chunks, 100 char overlap)
- AI generation with tool integration
- Session management for conversation context
- Course analytics and statistics

**AI Generator** (`ai_generator.py`) - Handles Claude API interactions:
- System prompt emphasizes direct, concise responses without meta-commentary
- Tool execution workflow with result synthesis
- Temperature: 0, Max tokens: 800 for consistent responses

**Tool Architecture** (`search_tools.py`) - Extensible tool system:
- `CourseSearchTool` provides semantic search with course/lesson filtering
- `ToolManager` handles registration and execution of tools
- Source tracking for UI attribution

**Vector Store** (`vector_store.py`) - ChromaDB integration:
- Dual collections: `course_catalog` (metadata) and `course_content` (chunks)
- `all-MiniLM-L6-v2` embeddings for semantic similarity
- Smart course name resolution and filtering

### Document Processing Pipeline

1. **Structured Parsing** - Expects course files with format:
   ```
   Course Title: [title]
   Course Link: [url] 
   Course Instructor: [instructor]
   
   Lesson 0: Introduction
   Lesson Link: [lesson-url]
   [content...]
   ```

2. **Smart Chunking** - Sentence-based splitting with overlap preservation
3. **Context Enhancement** - Chunks prefixed with course/lesson context
4. **Vector Embedding** - Stored in ChromaDB with metadata for filtering

### Session Management

**Session Manager** (`session_manager.py`) maintains conversation state:
- In-memory session storage with configurable history limits (default: 2 exchanges)
- Session IDs format: `session_{counter}`
- Automatic history truncation to prevent context bloat

### Configuration

**Config** (`config.py`) centralizes settings:
- Anthropic model: `claude-sonnet-4-20250514`
- Embedding model: `all-MiniLM-L6-v2`
- Chunk size: 800 chars, overlap: 100 chars
- Max search results: 5, max history: 2

### Data Models

**Pydantic Models** (`models.py`) define structure:
- `Course`: Title, instructor, lessons list, course link
- `Lesson`: Number, title, optional lesson link  
- `CourseChunk`: Content with course/lesson metadata for vector storage

### Frontend Integration

**JavaScript** (`script.js`) handles:
- Session-based chat interface with loading states
- Markdown rendering for AI responses
- Collapsible source attribution
- Course statistics display

### Key Implementation Details

- **Tool Decision Logic**: Claude autonomously chooses when to search vs. use general knowledge
- **Source Attribution**: Search results automatically tracked and displayed in UI
- **Context Preservation**: Chunks include course/lesson context for better retrieval
- **Error Resilience**: Graceful fallbacks for encoding issues and missing metadata
- **Performance**: Single search per query maximum, efficient vector operations
- always use uv to run the server do not use pip directly
- make sure to use uv to manage all dependencies