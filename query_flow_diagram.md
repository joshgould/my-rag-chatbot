# Course Materials RAG System - Query Flow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (JS)
    participant API as FastAPI App
    participant RAG as RAG System
    participant SM as Session Manager
    participant AI as AI Generator
    participant TM as Tool Manager
    participant CST as Course Search Tool
    participant VS as Vector Store
    participant DB as ChromaDB

    %% User initiates query
    U->>FE: Types query & clicks send
    FE->>FE: Disable input, show loading
    
    %% Frontend to Backend
    FE->>+API: POST /api/query<br/>{query, session_id}
    API->>API: Create session if needed
    API->>+RAG: query(query, session_id)
    
    %% RAG System processing
    RAG->>SM: Get conversation history
    SM-->>RAG: Previous messages (if any)
    RAG->>RAG: Build prompt with query
    RAG->>+AI: generate_response(prompt, history, tools, tool_manager)
    
    %% AI decides to use tools
    AI->>AI: Claude analyzes query<br/>Decides to search course content
    AI->>+TM: execute_tool("search_course_content", query, filters)
    
    %% Tool execution
    TM->>+CST: execute(query, course_name, lesson_number)
    CST->>+VS: search(query, course_name, lesson_number)
    
    %% Vector search process
    VS->>DB: Resolve course name (if provided)
    DB-->>VS: Matching course titles
    VS->>DB: Semantic search on course content
    DB-->>VS: Similar document chunks + metadata
    VS-->>-CST: SearchResults(documents, metadata, distances)
    
    %% Format and return results
    CST->>CST: Format results with course/lesson headers
    CST->>CST: Track sources for UI
    CST-->>-TM: Formatted search results text
    TM-->>-AI: Tool execution results
    
    %% AI synthesizes response
    AI->>AI: Claude synthesizes search results<br/>into coherent answer
    AI-->>-RAG: Final response text
    
    %% Complete RAG processing
    RAG->>TM: Get sources from last search
    TM-->>RAG: Source list for UI
    RAG->>SM: Update conversation history
    RAG-->>-API: (response, sources)
    
    %% API response
    API->>API: Build QueryResponse object
    API-->>-FE: JSON{answer, sources, session_id}
    
    %% Frontend rendering
    FE->>FE: Update session_id (if new)
    FE->>FE: Remove loading message
    FE->>FE: Convert markdown to HTML
    FE->>FE: Add sources collapsible section
    FE->>FE: Append to chat, scroll down
    FE->>FE: Re-enable input
    FE->>U: Display answer with sources
```

## Key Components and Data Flow

### Frontend Layer
- **User Interface**: HTML chat interface with input field and message display
- **JavaScript**: Handles user interactions, API calls, and UI updates
- **Session Management**: Tracks conversation sessions for context

### Backend Layer
- **FastAPI**: Web framework providing REST API endpoints
- **RAG System**: Main orchestrator coordinating all components
- **Session Manager**: Maintains conversation history for context

### AI Processing Layer
- **AI Generator**: Interfaces with Anthropic's Claude API
- **Tool System**: Extensible tool framework for enhanced capabilities
- **Smart Tool Usage**: Claude decides when to search vs use general knowledge

### Search & Storage Layer
- **Vector Store**: Manages semantic search operations
- **ChromaDB**: Vector database storing embedded course content
- **Course Search Tool**: Specialized tool for course content retrieval

### Data Processing Pipeline
1. **Document Ingestion**: Course files → Chunks → Embeddings → ChromaDB
2. **Query Processing**: User query → AI analysis → Tool selection
3. **Semantic Search**: Query embedding → Similarity search → Ranked results
4. **Response Synthesis**: Search results → AI synthesis → Final answer

### Key Features
- **Context-Aware**: Maintains conversation history across queries
- **Source Tracking**: Provides transparent source attribution
- **Intelligent Search**: AI decides when course search is needed
- **Responsive UI**: Real-time loading states and smooth interactions