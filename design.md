# AI for Learning & Developer Productivity - System Design

## 1. Executive Summary

This document outlines the system design for an AI-powered learning and developer productivity platform. The solution leverages AWS services and modern AI technologies to deliver adaptive learning experiences, intelligent code assistance, and workflow optimization.

### 1.1 Design Goals
- Scalable, cloud-native architecture supporting 10,000+ concurrent users
- Low-latency AI responses (<3 seconds for 95% of requests)
- Modular design enabling independent feature development
- Cost-effective operation with pay-per-use model
- High availability (99.9% uptime) with fault tolerance

### 1.2 Technology Stack
- **Cloud Platform**: AWS
- **AI/ML**: Amazon Bedrock (Claude, Titan), SageMaker
- **Backend**: Node.js/Python microservices
- **Frontend**: React/Next.js
- **Database**: Amazon DynamoDB, Amazon RDS (PostgreSQL)
- **Search**: Amazon OpenSearch
- **Cache**: Amazon ElastiCache (Redis)
- **Storage**: Amazon S3

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Web App  │  │ IDE Plugin│  │ Mobile   │  │   API    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                       │
│              Amazon API Gateway + AWS WAF                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer (ECS)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Learning   │  │  Developer   │  │  Knowledge   │     │
│  │   Service    │  │  Productivity│  │  Management  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │     User     │  │  Analytics   │  │    Auth      │     │
│  │   Service    │  │   Service    │  │   Service    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      AI/ML Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Amazon     │  │   Amazon     │  │  SageMaker   │     │
│  │   Bedrock    │  │  CodeWhisperer│ │   Endpoints  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   DynamoDB   │  │      RDS     │  │  OpenSearch  │     │
│  │  (NoSQL)     │  │ (PostgreSQL) │  │   (Search)   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │      S3      │  │ ElastiCache  │                        │
│  │   (Storage)  │  │   (Redis)    │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Architecture Patterns
- **Microservices**: Independent, loosely coupled services
- **Event-Driven**: Amazon EventBridge for async communication
- **CQRS**: Separate read/write models for scalability
- **API Gateway Pattern**: Centralized entry point with routing
- **Circuit Breaker**: Fault tolerance for external dependencies

---

## 3. Core Components Design

### 3.1 Learning Service

#### 3.1.1 Responsibilities
- Manage learning sessions and conversation context
- Adapt content difficulty based on user proficiency
- Generate explanations, examples, and practice problems
- Track learning progress and recommend next topics

#### 3.1.2 Key APIs
```
POST   /api/v1/learning/sessions          # Create learning session
GET    /api/v1/learning/sessions/{id}     # Get session details
POST   /api/v1/learning/explain            # Request explanation
POST   /api/v1/learning/practice           # Generate practice problems
GET    /api/v1/learning/progress           # Get learning progress
POST   /api/v1/learning/assess             # Assess knowledge level
```

#### 3.1.3 Data Model
```javascript
LearningSession {
  sessionId: string (PK)
  userId: string (GSI)
  topic: string
  difficultyLevel: enum [beginner, intermediate, advanced]
  conversationHistory: array
  knowledgeState: object
  createdAt: timestamp
  updatedAt: timestamp
}

LearningProgress {
  userId: string (PK)
  topic: string (SK)
  masteryLevel: number (0-100)
  completedExercises: number
  lastReviewDate: timestamp
  nextReviewDate: timestamp
}
```

#### 3.1.4 AI Integration
- **Primary Model**: Amazon Bedrock (Claude 3.5 Sonnet)
- **Prompt Engineering**: Context-aware prompts with user proficiency
- **Response Streaming**: Real-time token streaming for better UX
- **Fallback**: Multiple model support for availability

### 3.2 Developer Productivity Service

#### 3.2.1 Responsibilities
- Analyze and explain code
- Provide debugging assistance
- Generate documentation
- Suggest optimizations and best practices
- Integrate with IDEs and version control

#### 3.2.2 Key APIs
```
POST   /api/v1/dev/analyze-code            # Analyze code snippet
POST   /api/v1/dev/explain-error           # Explain error message
POST   /api/v1/dev/generate-docs           # Generate documentation
POST   /api/v1/dev/suggest-refactor        # Suggest refactoring
POST   /api/v1/dev/trace-execution         # Trace code execution
GET    /api/v1/dev/codebase/{id}/summary   # Get codebase summary
```

#### 3.2.3 Code Analysis Pipeline
```
Code Input → Syntax Parsing → AST Generation → 
Semantic Analysis → AI Processing → Response Generation
```

#### 3.2.4 Components
- **Code Parser**: Tree-sitter for multi-language parsing
- **AST Analyzer**: Extract structure and relationships
- **Context Builder**: Gather relevant code context
- **AI Explainer**: Amazon Bedrock for natural language explanation
- **Documentation Generator**: Template-based doc generation

### 3.3 Knowledge Management Service

#### 3.3.1 Responsibilities
- Organize and index learning content
- Maintain knowledge graphs
- Provide semantic search
- Summarize documentation
- Enable knowledge retrieval

#### 3.3.2 Key APIs
```
POST   /api/v1/knowledge/index             # Index new content
GET    /api/v1/knowledge/search            # Semantic search
POST   /api/v1/knowledge/summarize         # Summarize content
GET    /api/v1/knowledge/graph/{userId}    # Get knowledge graph
POST   /api/v1/knowledge/relate            # Find relationships
```

#### 3.3.3 Knowledge Graph Structure
```javascript
Concept {
  conceptId: string
  name: string
  description: string
  category: string
  difficulty: number
  prerequisites: array<conceptId>
  relatedConcepts: array<conceptId>
  resources: array<Resource>
}

UserKnowledge {
  userId: string
  conceptId: string
  understanding: number (0-100)
  lastAccessed: timestamp
  reviewCount: number
}
```

#### 3.3.4 Search Implementation
- **Vector Embeddings**: Amazon Bedrock Titan Embeddings
- **Vector Store**: Amazon OpenSearch with k-NN
- **Hybrid Search**: Combine keyword + semantic search
- **Ranking**: BM25 + vector similarity scoring

### 3.4 User Service

#### 3.4.1 Responsibilities
- User profile management
- Preferences and settings
- Learning history
- Subscription management

#### 3.4.2 Data Model
```javascript
User {
  userId: string (PK)
  email: string (GSI)
  profile: {
    name: string
    avatar: string
    timezone: string
    language: string
  }
  preferences: {
    learningStyle: enum
    difficultyPreference: enum
    notificationsEnabled: boolean
  }
  subscription: {
    tier: enum [free, pro, enterprise]
    status: enum
    expiresAt: timestamp
  }
  createdAt: timestamp
}
```

---

## 4. Data Architecture

### 4.1 Database Selection Strategy

| Data Type | Database | Rationale |
|-----------|----------|-----------|
| User profiles, sessions | DynamoDB | High throughput, low latency, flexible schema |
| Learning progress, analytics | RDS PostgreSQL | Complex queries, ACID transactions, reporting |
| Knowledge content, embeddings | OpenSearch | Full-text search, vector similarity, faceted search |
| Cached responses, session state | ElastiCache Redis | Sub-millisecond latency, TTL support |
| Code files, documents | S3 | Cost-effective object storage, versioning |

### 4.2 Data Flow Patterns

#### 4.2.1 Learning Session Flow
```
1. User initiates learning session
2. Create session record in DynamoDB
3. Load user profile and progress from cache/DB
4. Build context for AI model
5. Stream AI response to client
6. Update session history in DynamoDB
7. Async: Update progress metrics in RDS
8. Async: Index new concepts in OpenSearch
```

#### 4.2.2 Code Analysis Flow
```
1. User submits code for analysis
2. Upload code to S3 (if large)
3. Parse and generate AST
4. Query similar code patterns from OpenSearch
5. Build context with relevant documentation
6. Send to Amazon Bedrock for analysis
7. Cache response in Redis (TTL: 1 hour)
8. Return analysis to user
```

### 4.3 Caching Strategy

#### 4.3.1 Cache Layers
- **L1 - Application Cache**: In-memory LRU cache (5 min TTL)
- **L2 - Redis Cache**: Distributed cache (1 hour TTL)
- **L3 - CDN Cache**: CloudFront for static content (24 hour TTL)

#### 4.3.2 Cache Keys
```
learning:session:{sessionId}
user:profile:{userId}
code:analysis:{codeHash}
knowledge:summary:{contentId}
```

---

## 5. AI/ML Architecture

### 5.1 Model Selection

| Use Case | Model | Justification |
|----------|-------|---------------|
| General explanations | Claude 3.5 Sonnet | Superior reasoning, context understanding |
| Code generation | Amazon CodeWhisperer | Optimized for code, AWS integration |
| Embeddings | Titan Embeddings | Cost-effective, good performance |
| Summarization | Claude 3 Haiku | Fast, cost-effective for shorter tasks |
| Custom domain models | SageMaker | Fine-tuned models for specific domains |

### 5.2 Prompt Engineering Framework

#### 5.2.1 Prompt Template Structure
```
System Context:
- Role definition
- Behavioral guidelines
- Output format requirements

User Context:
- Proficiency level
- Learning history
- Preferences

Task Context:
- Current topic
- Specific question
- Related concepts

Examples (Few-shot):
- 2-3 relevant examples
- Desired output format
```

#### 5.2.2 Adaptive Prompting
```javascript
function buildPrompt(user, task) {
  const proficiency = user.proficiencyLevel;
  const systemPrompt = getSystemPrompt(proficiency);
  const examples = getFewShotExamples(task.topic, proficiency);
  const context = buildContext(user.learningHistory, task);
  
  return {
    system: systemPrompt,
    context: context,
    examples: examples,
    task: task.query
  };
}
```

### 5.3 Response Processing Pipeline

```
AI Response → Content Filter → Format Parser → 
Code Syntax Highlighter → Link Enrichment → 
Quality Validation → Client Delivery
```

### 5.4 Model Monitoring
- **Latency Tracking**: P50, P95, P99 response times
- **Cost Monitoring**: Token usage per request
- **Quality Metrics**: User feedback, thumbs up/down
- **Error Rates**: Model failures, timeout rates

---

## 6. Security Architecture

### 6.1 Authentication & Authorization

#### 6.1.1 Authentication Flow
```
1. User login → Amazon Cognito
2. Cognito returns JWT tokens (ID, Access, Refresh)
3. Client includes Access Token in API requests
4. API Gateway validates token with Cognito
5. Lambda authorizer extracts user claims
6. Request forwarded to backend services
```

#### 6.1.2 Authorization Model
- **RBAC**: Role-Based Access Control
  - Roles: Free User, Pro User, Enterprise User, Admin
  - Permissions: Read, Write, Delete, Admin
- **ABAC**: Attribute-Based (for fine-grained control)
  - User attributes: subscription tier, organization
  - Resource attributes: visibility, sensitivity

### 6.2 Data Security

#### 6.2.1 Encryption
- **At Rest**: 
  - DynamoDB: AWS managed keys (KMS)
  - RDS: Encrypted storage with KMS
  - S3: Server-side encryption (SSE-S3)
- **In Transit**: 
  - TLS 1.3 for all API communications
  - VPC endpoints for AWS service communication

#### 6.2.2 Data Privacy
- **PII Handling**: Detect and mask PII in code submissions
- **Data Retention**: Configurable retention policies
- **Right to Deletion**: Automated data purge workflows
- **Data Isolation**: Multi-tenant data segregation

### 6.3 API Security

#### 6.3.1 Rate Limiting
```javascript
Tier-based limits:
- Free: 100 requests/hour, 1000/day
- Pro: 1000 requests/hour, 10000/day
- Enterprise: Custom limits
```

#### 6.3.2 Input Validation
- Schema validation with JSON Schema
- Code injection prevention
- XSS protection
- SQL injection prevention (parameterized queries)

#### 6.3.3 AWS WAF Rules
- Rate-based rules for DDoS protection
- Geo-blocking for restricted regions
- Known bad inputs (OWASP Top 10)
- Bot detection and mitigation

---

## 7. Scalability & Performance

### 7.1 Horizontal Scaling

#### 7.1.1 Auto Scaling Configuration
```yaml
ECS Service Auto Scaling:
  Target Metric: CPU Utilization
  Target Value: 70%
  Min Capacity: 2 tasks
  Max Capacity: 50 tasks
  Scale Out Cooldown: 60s
  Scale In Cooldown: 300s

DynamoDB Auto Scaling:
  Target Utilization: 70%
  Min Capacity: 5 RCU/WCU
  Max Capacity: 1000 RCU/WCU
```

#### 7.1.2 Load Balancing
- **Application Load Balancer**: Layer 7 routing
- **Sticky Sessions**: Session affinity for WebSocket connections
- **Health Checks**: HTTP health endpoints every 30s
- **Connection Draining**: 300s timeout for graceful shutdown

### 7.2 Performance Optimization

#### 7.2.1 Response Time Targets
| Operation | Target | Strategy |
|-----------|--------|----------|
| API Gateway → Service | <50ms | Regional deployment, VPC endpoints |
| Database Query | <100ms | Indexes, query optimization, caching |
| AI Model Inference | <2s | Model selection, prompt optimization |
| End-to-End Response | <3s | Streaming, parallel processing |

#### 7.2.2 Optimization Techniques
- **Connection Pooling**: Reuse database connections
- **Batch Processing**: Aggregate similar requests
- **Lazy Loading**: Load data on-demand
- **Response Compression**: Gzip/Brotli compression
- **CDN Distribution**: CloudFront for global delivery

### 7.3 Asynchronous Processing

#### 7.3.1 Event-Driven Architecture
```
User Action → API Gateway → Service → EventBridge →
  ├─> Analytics Lambda (async)
  ├─> Notification Lambda (async)
  ├─> Index Update Lambda (async)
  └─> Metrics Lambda (async)
```

#### 7.3.2 Queue-Based Processing
- **SQS Standard**: Non-critical background tasks
- **SQS FIFO**: Order-dependent operations
- **Dead Letter Queue**: Failed message handling
- **Visibility Timeout**: 5 minutes with exponential backoff

---

## 8. Monitoring & Observability

### 8.1 Metrics Collection

#### 8.1.1 CloudWatch Metrics
```javascript
Application Metrics:
- Request count, latency (P50, P95, P99)
- Error rates (4xx, 5xx)
- AI model response times
- Cache hit/miss rates
- Active user sessions

Business Metrics:
- Learning sessions created
- Code analyses performed
- User engagement time
- Feature usage distribution
- Conversion rates (free → paid)

Infrastructure Metrics:
- CPU/Memory utilization
- Network throughput
- Database connections
- Queue depth
- Lambda invocations
```

#### 8.1.2 Custom Metrics
```javascript
// Example: Track AI model performance
cloudwatch.putMetric({
  namespace: 'LearningPlatform/AI',
  metricName: 'ModelResponseTime',
  value: responseTime,
  unit: 'Milliseconds',
  dimensions: [
    { name: 'Model', value: 'Claude-3.5' },
    { name: 'UseCase', value: 'CodeExplanation' }
  ]
});
```

### 8.2 Logging Strategy

#### 8.2.1 Log Levels
- **ERROR**: System failures, exceptions
- **WARN**: Degraded performance, fallback usage
- **INFO**: Key business events, user actions
- **DEBUG**: Detailed execution flow (dev/staging only)

#### 8.2.2 Structured Logging
```javascript
{
  timestamp: "2026-02-10T10:30:45Z",
  level: "INFO",
  service: "learning-service",
  traceId: "abc123",
  userId: "user-456",
  action: "explain_concept",
  topic: "async-await",
  duration: 1250,
  model: "claude-3.5-sonnet",
  tokens: 450
}
```

#### 8.2.3 Log Aggregation
- **CloudWatch Logs**: Centralized log storage
- **Log Groups**: Per-service organization
- **Retention**: 30 days (production), 7 days (dev)
- **Log Insights**: Query and analysis

### 8.3 Distributed Tracing

#### 8.3.1 AWS X-Ray Integration
```
Client Request → API Gateway → Service A → Service B → Database
     |              |              |           |           |
     └──────────────┴──────────────┴───────────┴───────────┘
                    X-Ray Trace
```

#### 8.3.2 Trace Annotations
```javascript
const segment = AWSXRay.getSegment();
segment.addAnnotation('userId', userId);
segment.addAnnotation('feature', 'code-analysis');
segment.addMetadata('codeSize', codeLength);
```

### 8.4 Alerting

#### 8.4.1 Alert Definitions
```yaml
Critical Alerts (PagerDuty):
  - Error rate > 5% for 5 minutes
  - API latency P95 > 5s for 5 minutes
  - Service health check failures
  - Database connection pool exhausted

Warning Alerts (Slack):
  - Error rate > 2% for 10 minutes
  - Cache hit rate < 70%
  - AI model latency > 3s
  - Queue depth > 1000 messages

Info Alerts (Email):
  - Daily usage reports
  - Cost anomalies
  - Capacity planning thresholds
```

#### 8.4.2 Alert Response Runbooks
- Automated remediation for common issues
- Escalation procedures
- On-call rotation schedule
- Incident response templates

---

## 9. Deployment Architecture

### 9.1 Environment Strategy

#### 9.1.1 Environments
```
Development → Staging → Production
    ↓           ↓           ↓
  Dev AWS    Stage AWS   Prod AWS
  Account    Account     Account
```

#### 9.1.2 Environment Configuration
| Aspect | Development | Staging | Production |
|--------|-------------|---------|------------|
| Instances | 1-2 | 2-4 | 10-50 (auto-scale) |
| Database | Single AZ | Multi-AZ | Multi-AZ + Read Replicas |
| Backups | Daily | Daily | Hourly + Point-in-time |
| Monitoring | Basic | Full | Full + Enhanced |
| Cost | ~$500/mo | ~$2000/mo | Variable |

### 9.2 CI/CD Pipeline

#### 9.2.1 Pipeline Stages
```
Code Commit → GitHub
    ↓
Build (GitHub Actions)
  - Lint & Format
  - Unit Tests
  - Security Scan
    ↓
Package
  - Docker Build
  - Push to ECR
    ↓
Deploy to Dev
  - Automated
    ↓
Integration Tests
    ↓
Deploy to Staging
  - Automated
    ↓
E2E Tests
  - Smoke Tests
  - Performance Tests
    ↓
Deploy to Production
  - Manual Approval
  - Blue/Green Deployment
    ↓
Post-Deploy Validation
  - Health Checks
  - Rollback if needed
```

#### 9.2.2 Deployment Strategy
- **Blue/Green Deployment**: Zero-downtime deployments
- **Canary Releases**: 10% → 50% → 100% traffic shift
- **Feature Flags**: LaunchDarkly for gradual rollouts
- **Rollback**: Automated rollback on health check failures

### 9.3 Infrastructure as Code

#### 9.3.1 IaC Tools
- **AWS CDK**: Primary IaC tool (TypeScript)
- **CloudFormation**: Generated from CDK
- **Terraform**: For multi-cloud resources (if needed)

#### 9.3.2 CDK Stack Organization
```
infrastructure/
├── lib/
│   ├── network-stack.ts        # VPC, subnets, security groups
│   ├── database-stack.ts       # RDS, DynamoDB, OpenSearch
│   ├── compute-stack.ts        # ECS, Lambda, auto-scaling
│   ├── api-stack.ts            # API Gateway, WAF
│   ├── ai-stack.ts             # Bedrock, SageMaker
│   ├── monitoring-stack.ts     # CloudWatch, X-Ray
│   └── storage-stack.ts        # S3, ElastiCache
├── bin/
│   └── app.ts                  # CDK app entry point
└── config/
    ├── dev.json
    ├── staging.json
    └── prod.json
```

---

## 10. Cost Optimization

### 10.1 Cost Breakdown (Estimated Monthly)

#### 10.1.1 Production Environment (10K users)
```
Compute (ECS Fargate):        $1,500
Database (RDS + DynamoDB):    $800
AI/ML (Bedrock):              $3,000
Storage (S3):                 $200
Cache (ElastiCache):          $300
Networking (Data Transfer):   $400
Monitoring:                   $150
Other Services:               $350
─────────────────────────────────
Total:                        $6,700/month
Per Active User:              $0.67/month
```

### 10.2 Cost Optimization Strategies

#### 10.2.1 Compute Optimization
- **Spot Instances**: Use for non-critical batch jobs (70% savings)
- **Fargate Spot**: For fault-tolerant workloads
- **Right-sizing**: Monitor and adjust task sizes
- **Reserved Capacity**: 1-year commitment for predictable workloads

#### 10.2.2 AI/ML Cost Optimization
- **Model Selection**: Use cheaper models for simple tasks
  - Haiku for summarization vs Sonnet for complex reasoning
- **Prompt Optimization**: Reduce token usage
- **Response Caching**: Cache common queries (Redis)
- **Batch Processing**: Aggregate similar requests

#### 10.2.3 Storage Optimization
- **S3 Lifecycle Policies**: 
  - Standard → IA after 30 days
  - IA → Glacier after 90 days
- **DynamoDB On-Demand**: For unpredictable workloads
- **Data Compression**: Compress large objects

#### 10.2.4 Monitoring & Alerts
- **Cost Anomaly Detection**: AWS Cost Anomaly Detection
- **Budget Alerts**: Set budgets with SNS notifications
- **Cost Allocation Tags**: Track costs by feature/team

---

## 11. Disaster Recovery & Business Continuity

### 11.1 Backup Strategy

#### 11.1.1 Database Backups
```yaml
RDS PostgreSQL:
  Automated Backups: Daily
  Retention: 7 days
  Point-in-Time Recovery: Enabled
  Backup Window: 02:00-03:00 UTC
  
DynamoDB:
  Point-in-Time Recovery: Enabled
  Retention: 35 days
  On-Demand Backups: Weekly
  Cross-Region Replication: Enabled (DR region)
```

#### 11.1.2 Application Backups
- **Configuration**: Version controlled in Git
- **Secrets**: AWS Secrets Manager with replication
- **User Data**: S3 versioning enabled
- **Code Artifacts**: ECR image retention (30 days)

### 11.2 Disaster Recovery Plan

#### 11.2.1 RTO/RPO Targets
| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| Critical (Auth, Core API) | 1 hour | 5 minutes | Multi-region active-active |
| Important (Learning, Dev Tools) | 4 hours | 15 minutes | Multi-region warm standby |
| Standard (Analytics) | 24 hours | 1 hour | Backup & restore |

#### 11.2.2 Multi-Region Architecture
```
Primary Region (us-east-1)          DR Region (us-west-2)
        ↓                                   ↓
   Active Services                    Warm Standby
        ↓                                   ↓
   Route 53 Health Checks
        ↓
   Automatic Failover (if primary fails)
```

#### 11.2.3 Failover Procedures
1. **Detection**: CloudWatch alarms trigger SNS
2. **Validation**: Automated health checks confirm outage
3. **Failover**: Route 53 updates DNS to DR region
4. **Notification**: Alert on-call team
5. **Recovery**: Restore primary region
6. **Failback**: Gradual traffic shift back to primary

---

## 12. API Design

### 12.1 RESTful API Standards

#### 12.1.1 Endpoint Conventions
```
Resource-based URLs:
GET    /api/v1/users/{userId}
POST   /api/v1/learning/sessions
PUT    /api/v1/users/{userId}/preferences
DELETE /api/v1/learning/sessions/{sessionId}

Query Parameters:
GET /api/v1/knowledge/search?q=async&limit=10&offset=0

Versioning:
/api/v1/...  (current)
/api/v2/...  (future)
```

#### 12.1.2 Response Format
```javascript
Success Response:
{
  "success": true,
  "data": { ... },
  "metadata": {
    "timestamp": "2026-02-10T10:30:45Z",
    "requestId": "req-123"
  }
}

Error Response:
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Topic parameter is required",
    "details": { ... }
  },
  "metadata": {
    "timestamp": "2026-02-10T10:30:45Z",
    "requestId": "req-123"
  }
}
```

#### 12.1.3 HTTP Status Codes
- **200 OK**: Successful GET, PUT, PATCH
- **201 Created**: Successful POST
- **204 No Content**: Successful DELETE
- **400 Bad Request**: Invalid input
- **401 Unauthorized**: Missing/invalid auth
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource doesn't exist
- **429 Too Many Requests**: Rate limit exceeded
- **500 Internal Server Error**: Server error
- **503 Service Unavailable**: Temporary outage

### 12.2 WebSocket API

#### 12.2.1 Real-Time Features
```javascript
// Connection
wss://api.example.com/v1/ws?token={jwt}

// Message Format
{
  "type": "learning.stream",
  "sessionId": "session-123",
  "data": {
    "token": "async",
    "complete": false
  }
}

// Events
- learning.stream: AI response streaming
- progress.update: Learning progress updates
- notification: System notifications
```

#### 12.2.2 Connection Management
- **API Gateway WebSocket**: Managed WebSocket connections
- **Connection Table**: DynamoDB for connection tracking
- **Heartbeat**: Ping/pong every 30s
- **Reconnection**: Exponential backoff (1s, 2s, 4s, 8s)

---

## 13. Frontend Architecture

### 13.1 Technology Stack
- **Framework**: React 18 with Next.js 14
- **State Management**: Zustand + React Query
- **Styling**: Tailwind CSS + shadcn/ui
- **Type Safety**: TypeScript
- **Testing**: Vitest + React Testing Library

### 13.2 Application Structure
```
frontend/
├── src/
│   ├── app/                    # Next.js app router
│   │   ├── (auth)/            # Auth pages
│   │   ├── (dashboard)/       # Main app
│   │   └── api/               # API routes
│   ├── components/
│   │   ├── ui/                # Reusable UI components
│   │   ├── learning/          # Learning features
│   │   ├── dev-tools/         # Developer tools
│   │   └── knowledge/         # Knowledge management
│   ├── hooks/                 # Custom React hooks
│   ├── lib/                   # Utilities
│   ├── services/              # API clients
│   └── stores/                # State management
├── public/
└── tests/
```

### 13.3 Performance Optimization
- **Code Splitting**: Dynamic imports for routes
- **Image Optimization**: Next.js Image component
- **Lazy Loading**: React.lazy for heavy components
- **Memoization**: useMemo, useCallback for expensive operations
- **Virtual Scrolling**: For long lists
- **Service Worker**: Offline support with PWA

### 13.4 IDE Plugin Architecture

#### 13.4.1 VS Code Extension
```
extension/
├── src/
│   ├── extension.ts           # Extension entry point
│   ├── providers/
│   │   ├── codeExplainer.ts   # Code explanation provider
│   │   ├── debugHelper.ts     # Debug assistance
│   │   └── docGenerator.ts    # Documentation generator
│   ├── views/
│   │   └── learningPanel.ts   # Webview panel
│   └── api/
│       └── client.ts          # API client
└── package.json
```

#### 13.4.2 Key Features
- **Inline Explanations**: Hover over code for explanations
- **Command Palette**: Quick access to AI features
- **Side Panel**: Learning assistant interface
- **Code Actions**: Quick fixes and refactoring suggestions
- **Status Bar**: Show learning progress

---

## 14. Testing Strategy

### 14.1 Testing Pyramid

```
        /\
       /E2E\          10% - End-to-End Tests
      /──────\
     /Integration\    20% - Integration Tests
    /────────────\
   /   Unit Tests  \  70% - Unit Tests
  /────────────────\
```

### 14.2 Test Types

#### 14.2.1 Unit Tests
- **Coverage Target**: 80%
- **Framework**: Jest/Vitest
- **Focus**: Business logic, utilities, pure functions
```javascript
describe('LearningService', () => {
  it('should adapt difficulty based on user level', () => {
    const service = new LearningService();
    const prompt = service.buildPrompt(beginnerUser, topic);
    expect(prompt.difficulty).toBe('beginner');
  });
});
```

#### 14.2.2 Integration Tests
- **Coverage**: API endpoints, database operations
- **Framework**: Supertest + Test Containers
```javascript
describe('POST /api/v1/learning/explain', () => {
  it('should return explanation for valid topic', async () => {
    const response = await request(app)
      .post('/api/v1/learning/explain')
      .send({ topic: 'async-await', level: 'beginner' })
      .expect(200);
    
    expect(response.body.data.explanation).toBeDefined();
  });
});
```

#### 14.2.3 E2E Tests
- **Framework**: Playwright
- **Scenarios**: Critical user journeys
```javascript
test('complete learning session flow', async ({ page }) => {
  await page.goto('/learning');
  await page.fill('[name="topic"]', 'promises');
  await page.click('button:has-text("Start Learning")');
  await expect(page.locator('.explanation')).toBeVisible();
});
```

### 14.3 AI Model Testing

#### 14.3.1 Prompt Testing
- **Regression Tests**: Ensure prompt changes don't degrade quality
- **A/B Testing**: Compare prompt variations
- **Human Evaluation**: Sample review by experts

#### 14.3.2 Response Quality Metrics
```javascript
{
  accuracy: 0.95,        // Factual correctness
  relevance: 0.92,       // Answers the question
  clarity: 0.88,         // Easy to understand
  completeness: 0.90,    // Covers all aspects
  toxicity: 0.01         // Harmful content (lower is better)
}
```

---

## 15. Migration & Rollout Plan

### 15.1 Phase 1: MVP (Months 1-3)

#### 15.1.1 Core Features
- User authentication and profiles
- Basic learning assistant (text explanations)
- Code explanation (single file)
- Simple knowledge search
- Web application only

#### 15.1.2 Infrastructure
- Single region deployment (us-east-1)
- Basic monitoring and logging
- Manual deployments
- Development + Production environments

### 15.2 Phase 2: Enhancement (Months 4-6)

#### 15.2.1 Additional Features
- Advanced learning paths
- Multi-file code analysis
- Documentation generation
- Knowledge graphs
- IDE plugin (VS Code)

#### 15.2.2 Infrastructure
- CI/CD pipeline automation
- Enhanced monitoring and alerting
- Staging environment
- Performance optimization

### 15.3 Phase 3: Scale (Months 7-12)

#### 15.3.1 Enterprise Features
- Team collaboration
- Custom model fine-tuning
- Advanced analytics
- Mobile applications
- API for third-party integrations

#### 15.3.2 Infrastructure
- Multi-region deployment
- Disaster recovery setup
- Advanced security features
- Cost optimization
- Enterprise SLAs

---

## 16. Appendix

### 16.1 Technology Decisions

#### 16.1.1 Why Amazon Bedrock?
- Managed service (no infrastructure management)
- Multiple model options (Claude, Titan, etc.)
- Pay-per-use pricing
- Built-in security and compliance
- Easy integration with AWS services

#### 16.1.2 Why DynamoDB + RDS?
- DynamoDB: High-throughput, low-latency for user sessions
- RDS: Complex queries and analytics
- Best tool for each use case

#### 16.1.3 Why Microservices?
- Independent scaling
- Technology flexibility
- Team autonomy
- Fault isolation
- Easier maintenance

### 16.2 Alternative Architectures Considered

#### 16.2.1 Serverless-First (Lambda)
**Pros**: Lower cost at low scale, no server management
**Cons**: Cold starts, complex orchestration, vendor lock-in
**Decision**: Use hybrid approach (ECS + Lambda)

#### 16.2.2 Monolithic Architecture
**Pros**: Simpler deployment, easier development initially
**Cons**: Scaling challenges, tight coupling, deployment risks
**Decision**: Microservices for long-term flexibility

#### 16.2.3 Self-Hosted AI Models
**Pros**: More control, potentially lower cost at scale
**Cons**: Infrastructure complexity, maintenance burden, expertise required
**Decision**: Managed services (Bedrock) for faster time-to-market

### 16.3 Glossary

- **AST**: Abstract Syntax Tree
- **CDK**: Cloud Development Kit
- **CQRS**: Command Query Responsibility Segregation
- **ECS**: Elastic Container Service
- **JWT**: JSON Web Token
- **RTO**: Recovery Time Objective
- **RPO**: Recovery Point Objective
- **SLA**: Service Level Agreement
- **TTL**: Time To Live
- **WAF**: Web Application Firewall

### 16.4 References

- AWS Well-Architected Framework
- Microservices Patterns (Chris Richardson)
- Designing Data-Intensive Applications (Martin Kleppmann)
- Amazon Bedrock Documentation
- React Best Practices Guide

---

## Document Control

**Version**: 1.0  
**Last Updated**: February 10, 2026  
**Author**: System Architecture Team  
**Status**: Draft  
**Next Review**: March 10, 2026

**Change Log**:
- v1.0 (2026-02-10): Initial design document
