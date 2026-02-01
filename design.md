# Design Document: ContentCraft AI MVP

## Overview

ContentCraft AI is a serverless, AI-powered content creation and management platform built entirely on AWS infrastructure. The system leverages AWS CDK for infrastructure as code, AWS Bedrock and OpenAI for AI capabilities, and a comprehensive serverless architecture to deliver scalable, cost-effective content generation and management.

### Architecture Philosophy

The design follows these core principles:

1. **Serverless-First**: All compute is Lambda-based, eliminating server management and enabling automatic scaling
2. **Single-Table Design**: DynamoDB uses a single-table pattern with GSIs for efficient queries and cost optimization
3. **Event-Driven**: EventBridge and SQS enable asynchronous processing and scheduled operations
4. **API-Centric**: REST and WebSocket APIs provide clear separation between frontend and backend
5. **Security by Default**: IAM roles, encryption at rest/transit, and JWT-based authentication
6. **Performance Optimized**: ElastiCache for hot data, CloudFront CDN for static assets, optimized DynamoDB queries

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React + Vite App]
        CDN[CloudFront CDN]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway REST]
        WSAPI[API Gateway WebSocket]
    end
    
    subgraph "Compute Layer"
        AUTH[Auth Lambda]
        CONTENT[Content Lambda]
        AI[AI Generation Lambda]
        SOCIAL[Social Integration Lambda]
        SCHEDULE[Scheduler Lambda]
    end
    
    subgraph "Data Layer"
        DDB[(DynamoDB)]
        CACHE[(ElastiCache Redis)]
        S3[(S3 Storage)]
    end
    
    subgraph "AI Services"
        BEDROCK[AWS Bedrock]
        OPENAI[OpenAI API]
        TRANSLATE[AWS Translate]
    end
    
    subgraph "Integration Layer"
        EB[EventBridge]
        SQS[SQS Queue]
    end
    
    UI --> CDN
    CDN --> APIGW
    CDN --> WSAPI
    APIGW --> AUTH
    APIGW --> CONTENT
    APIGW --> AI
    APIGW --> SOCIAL
    WSAPI --> CONTENT
    EB --> SCHEDULE
    SCHEDULE --> SOCIAL
    AUTH --> DDB
    CONTENT --> DDB
    CONTENT --> CACHE
    CONTENT --> S3
    AI --> BEDROCK
    AI --> OPENAI
    AI --> TRANSLATE
    AI --> DDB
    SOCIAL --> DDB
    SOCIAL --> SQS
```

### Technology Stack Summary

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Zustand, TanStack Query
- **Backend**: Node.js 20.x Lambda (primary), Python 3.11 Lambda (AI/ML)
- **Database**: DynamoDB (single-table), ElastiCache Serverless (Redis)
- **Storage**: S3 with lifecycle policies
- **API**: API Gateway (REST + WebSocket)
- **Auth**: Cognito User Pools + Identity Pools
- **AI/ML**: AWS Bedrock (Claude 3, Stable Diffusion), OpenAI GPT-4, AWS Translate, AWS Polly
- **Events**: EventBridge, SQS (Standard + FIFO)
- **Monitoring**: CloudWatch, X-Ray
- **IaC**: AWS CDK v2 (TypeScript)

## Architecture

### System Components

#### 1. Frontend Application

**Technology**: React 18 + Vite + TypeScript

**Key Features**:
- Single-page application (SPA) with client-side routing
- Component-based architecture using shadcn/ui
- State management with Zustand for local state, TanStack Query for server state
- Real-time collaboration via WebSocket connections
- Responsive design with Tailwind CSS
- Code splitting and lazy loading for performance

**Deployment**:
- Built artifacts stored in S3
- Distributed via CloudFront CDN with Route53 DNS
- HTTPS enforced with ACM certificates
- Cache invalidation on deployment

#### 2. Authentication Service

**Technology**: AWS Cognito + Lambda

**Components**:
- **Cognito User Pool**: Manages user identities, passwords, MFA
- **Cognito Identity Pool**: Provides temporary AWS credentials for S3 access
- **Auth Lambda**: Custom authentication flows, token validation
- **OAuth Integration**: Google OAuth provider for social login

**Authentication Flow**:
1. User submits credentials to Cognito User Pool
2. Cognito validates and returns JWT tokens (ID token, Access token, Refresh token)
3. Frontend stores tokens in secure storage (httpOnly cookies)
4. API Gateway validates JWT on each request
5. Lambda functions receive user context from validated token

#### 3. Content Management Service

**Technology**: Node.js Lambda + DynamoDB + S3

**Responsibilities**:
- CRUD operations for content pieces
- Version history management
- Search and filtering with DynamoDB GSIs
- Asset upload/download to S3
- Content categorization and tagging

**Lambda Functions**:
- `content-create`: Creates new content pieces
- `content-update`: Updates existing content with versioning
- `content-delete`: Soft deletes content
- `content-list`: Paginated content listing with filters
- `content-search`: Full-text search using GSI
- `asset-upload`: Handles S3 presigned URL generation
- `asset-delete`: Removes assets from S3

#### 4. AI Generation Service

**Technology**: Python 3.11 Lambda + AWS Bedrock + OpenAI

**Responsibilities**:
- Text generation using Claude 3 and GPT-4
- Image generation using Stable Diffusion
- Content translation using AWS Translate
- Brand voice application
- Template-based generation

**Lambda Functions**:
- `ai-generate-text`: Invokes Claude 3 or GPT-4 for text generation
- `ai-generate-image`: Invokes Stable Diffusion via Bedrock
- `ai-translate`: Uses AWS Translate for multilingual support
- `ai-repurpose`: Transforms content between formats

**AI Engine Selection Logic**:
```typescript
function selectAIEngine(contentType: string, requirements: GenerationRequirements): AIEngine {
  if (contentType === 'text') {
    if (requirements.creativity === 'high') return 'claude-3-opus';
    if (requirements.speed === 'priority') return 'claude-3-haiku';
    return 'gpt-4-turbo';
  }
  if (contentType === 'image') {
    return 'stable-diffusion-xl';
  }
  throw new Error('Unsupported content type');
}
```

#### 5. Content Repurposing Engine

**Technology**: Node.js Lambda + AI Services

**Responsibilities**:
- Analyze source content structure
- Transform content to target platform format
- Apply platform-specific constraints
- Maintain brand voice consistency

**Transformation Rules**:
- **Blog → Twitter**: Extract key points, create thread, add hashtags, limit to 280 chars per tweet
- **Blog → LinkedIn**: Professional tone, add industry hashtags, 3000 char limit
- **Blog → Instagram**: Visual focus, emoji-rich captions, 2200 char limit
- **Long-form → Short-form**: Summarize key points, maintain core message

#### 6. Scheduling Service

**Technology**: EventBridge + Lambda + SQS

**Responsibilities**:
- Schedule content for future publication
- AI-powered optimal time suggestions
- Queue management for concurrent posts
- Retry logic for failed publications

**Scheduling Flow**:
1. User schedules content via API
2. Lambda creates EventBridge rule with cron expression
3. At scheduled time, EventBridge triggers scheduler Lambda
4. Scheduler Lambda enqueues publish job to SQS
5. Social integration Lambda processes queue
6. Status updated in DynamoDB

#### 7. Social Media Integration Service

**Technology**: Node.js Lambda + OAuth

**Supported Platforms**:
- Twitter (X) API v2
- LinkedIn API
- Instagram Graph API
- Facebook Graph API
- YouTube Data API

**Responsibilities**:
- OAuth token management
- Platform-specific API calls
- Content publishing
- Analytics data retrieval
- Token refresh handling

**OAuth Flow**:
1. User initiates connection
2. Frontend redirects to platform OAuth URL
3. Platform redirects back with authorization code
4. Lambda exchanges code for access/refresh tokens
5. Tokens encrypted and stored in DynamoDB

#### 8. Analytics Service

**Technology**: Node.js Lambda + DynamoDB

**Responsibilities**:
- Fetch engagement metrics from social platforms
- Store metrics in DynamoDB
- Aggregate data for dashboard
- AI-powered insights generation

**Metrics Tracked**:
- Views, impressions, reach
- Likes, reactions, favorites
- Shares, retweets, reposts
- Comments, replies
- Click-through rates
- Follower growth

#### 9. Team Collaboration Service

**Technology**: Node.js Lambda + WebSocket API + DynamoDB

**Responsibilities**:
- Team member management
- Role-based access control
- Real-time collaboration
- Invitation system
- Activity logging

**Roles and Permissions**:
- **Admin**: Full access, team management, billing
- **Editor**: Create, edit, publish content
- **Viewer**: Read-only access to content


### Infrastructure Architecture

#### CDK Stack Organization

```typescript
// bin/app.ts - Stack orchestration
const app = new cdk.App();

// Core infrastructure
const databaseStack = new DatabaseStack(app, 'Database');
const storageStack = new StorageStack(app, 'Storage');
const authStack = new AuthStack(app, 'Auth');

// Application services
const apiStack = new ApiStack(app, 'Api', {
  userPool: authStack.userPool,
  table: databaseStack.table,
  cache: databaseStack.cache,
  bucket: storageStack.contentBucket
});

const websocketStack = new WebSocketStack(app, 'WebSocket', {
  userPool: authStack.userPool,
  table: databaseStack.table
});

const aiStack = new AiStack(app, 'Ai', {
  table: databaseStack.table,
  bucket: storageStack.contentBucket
});

// Frontend
const frontendStack = new FrontendStack(app, 'Frontend', {
  apiUrl: apiStack.apiUrl,
  wsUrl: websocketStack.wsUrl,
  userPoolId: authStack.userPool.userPoolId,
  userPoolClientId: authStack.userPoolClient.userPoolClientId
});

// Monitoring
const monitoringStack = new MonitoringStack(app, 'Monitoring', {
  apiGateway: apiStack.api,
  lambdaFunctions: [...apiStack.functions, ...aiStack.functions]
});
```

#### Database Stack

**DynamoDB Single-Table Design**:

```typescript
// Primary table structure
const table = new dynamodb.Table(this, 'ContentCraftTable', {
  partitionKey: { name: 'PK', type: dynamodb.AttributeType.STRING },
  sortKey: { name: 'SK', type: dynamodb.AttributeType.STRING },
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
  pointInTimeRecovery: true,
  encryption: dynamodb.TableEncryption.AWS_MANAGED,
  stream: dynamodb.StreamViewType.NEW_AND_OLD_IMAGES
});

// GSI for user content queries
table.addGlobalSecondaryIndex({
  indexName: 'GSI1',
  partitionKey: { name: 'GSI1PK', type: dynamodb.AttributeType.STRING },
  sortKey: { name: 'GSI1SK', type: dynamodb.AttributeType.STRING },
  projectionType: dynamodb.ProjectionType.ALL
});

// GSI for search and filtering
table.addGlobalSecondaryIndex({
  indexName: 'GSI2',
  partitionKey: { name: 'GSI2PK', type: dynamodb.AttributeType.STRING },
  sortKey: { name: 'GSI2SK', type: dynamodb.AttributeType.STRING },
  projectionType: dynamodb.ProjectionType.ALL
});

// ElastiCache for performance
const cache = new elasticache.CfnServerlessCache(this, 'ContentCache', {
  engine: 'redis',
  serverlessCacheName: 'contentcraft-cache',
  cacheUsageLimits: {
    dataStorage: { maximum: 10, unit: 'GB' },
    ecpuPerSecond: { maximum: 5000 }
  }
});
```

#### Storage Stack

**S3 Buckets**:

```typescript
// Content assets bucket
const contentBucket = new s3.Bucket(this, 'ContentBucket', {
  encryption: s3.BucketEncryption.S3_MANAGED,
  cors: [{
    allowedMethods: [s3.HttpMethods.GET, s3.HttpMethods.PUT, s3.HttpMethods.POST],
    allowedOrigins: ['*'],
    allowedHeaders: ['*']
  }],
  lifecycleRules: [{
    id: 'DeleteOldVersions',
    noncurrentVersionExpiration: cdk.Duration.days(90)
  }],
  versioned: true
});

// Frontend hosting bucket
const websiteBucket = new s3.Bucket(this, 'WebsiteBucket', {
  websiteIndexDocument: 'index.html',
  websiteErrorDocument: 'index.html',
  publicReadAccess: false,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL
});
```

#### API Stack

**REST API Gateway**:

```typescript
const api = new apigateway.RestApi(this, 'ContentCraftApi', {
  restApiName: 'ContentCraft API',
  defaultCorsPreflightOptions: {
    allowOrigins: apigateway.Cors.ALL_ORIGINS,
    allowMethods: apigateway.Cors.ALL_METHODS
  },
  deployOptions: {
    stageName: 'prod',
    tracingEnabled: true,
    loggingLevel: apigateway.MethodLoggingLevel.INFO,
    throttlingRateLimit: 1000,
    throttlingBurstLimit: 2000
  }
});

// Cognito authorizer
const authorizer = new apigateway.CognitoUserPoolsAuthorizer(this, 'Authorizer', {
  cognitoUserPools: [props.userPool]
});

// API resources
const content = api.root.addResource('content');
content.addMethod('POST', contentCreateIntegration, { authorizer });
content.addMethod('GET', contentListIntegration, { authorizer });

const contentItem = content.addResource('{id}');
contentItem.addMethod('GET', contentGetIntegration, { authorizer });
contentItem.addMethod('PUT', contentUpdateIntegration, { authorizer });
contentItem.addMethod('DELETE', contentDeleteIntegration, { authorizer });
```

#### WebSocket Stack

**WebSocket API for Real-Time Collaboration**:

```typescript
const webSocketApi = new apigatewayv2.WebSocketApi(this, 'CollaborationWS', {
  connectRouteOptions: {
    integration: new WebSocketLambdaIntegration('ConnectIntegration', connectHandler)
  },
  disconnectRouteOptions: {
    integration: new WebSocketLambdaIntegration('DisconnectIntegration', disconnectHandler)
  },
  defaultRouteOptions: {
    integration: new WebSocketLambdaIntegration('DefaultIntegration', messageHandler)
  }
});

const stage = new apigatewayv2.WebSocketStage(this, 'ProdStage', {
  webSocketApi,
  stageName: 'prod',
  autoDeploy: true
});
```

## Components and Interfaces

### Frontend Components

#### Core Application Structure

```typescript
// App.tsx - Main application component
interface AppProps {
  userPool: CognitoUserPool;
  apiClient: ApiClient;
}

function App({ userPool, apiClient }: AppProps) {
  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider userPool={userPool}>
        <Router>
          <Routes>
            <Route path="/" element={<Dashboard />} />
            <Route path="/content" element={<ContentLibrary />} />
            <Route path="/generate" element={<GenerationStudio />} />
            <Route path="/schedule" element={<ContentCalendar />} />
            <Route path="/analytics" element={<AnalyticsDashboard />} />
            <Route path="/settings" element={<Settings />} />
          </Routes>
        </Router>
      </AuthProvider>
    </QueryClientProvider>
  );
}
```

#### State Management

```typescript
// stores/contentStore.ts - Zustand store for content state
interface ContentStore {
  selectedContent: ContentPiece | null;
  filters: ContentFilters;
  setSelectedContent: (content: ContentPiece | null) => void;
  setFilters: (filters: ContentFilters) => void;
  clearFilters: () => void;
}

const useContentStore = create<ContentStore>((set) => ({
  selectedContent: null,
  filters: {},
  setSelectedContent: (content) => set({ selectedContent: content }),
  setFilters: (filters) => set({ filters }),
  clearFilters: () => set({ filters: {} })
}));
```

#### API Client

```typescript
// services/apiClient.ts - API communication layer
class ApiClient {
  private baseUrl: string;
  private authToken: string | null = null;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  setAuthToken(token: string) {
    this.authToken = token;
  }

  async request<T>(
    endpoint: string,
    options: RequestOptions = {}
  ): Promise<T> {
    const headers = {
      'Content-Type': 'application/json',
      ...(this.authToken && { Authorization: `Bearer ${this.authToken}` }),
      ...options.headers
    };

    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      headers
    });

    if (!response.ok) {
      throw new ApiError(response.status, await response.text());
    }

    return response.json();
  }

  // Content operations
  async createContent(data: CreateContentRequest): Promise<ContentPiece> {
    return this.request('/content', { method: 'POST', body: JSON.stringify(data) });
  }

  async listContent(filters: ContentFilters): Promise<ContentListResponse> {
    const params = new URLSearchParams(filters as any);
    return this.request(`/content?${params}`);
  }

  // AI generation
  async generateText(prompt: GenerateTextRequest): Promise<GeneratedContent> {
    return this.request('/ai/generate-text', { method: 'POST', body: JSON.stringify(prompt) });
  }

  async generateImage(prompt: GenerateImageRequest): Promise<GeneratedImage> {
    return this.request('/ai/generate-image', { method: 'POST', body: JSON.stringify(prompt) });
  }
}
```

### Backend Interfaces

#### Lambda Handler Pattern

```typescript
// lambda/shared/handler.ts - Base handler with error handling
interface LambdaContext {
  userId: string;
  teamId?: string;
  role: UserRole;
}

type LambdaHandler<TEvent, TResponse> = (
  event: TEvent,
  context: LambdaContext
) => Promise<TResponse>;

function createHandler<TEvent, TResponse>(
  handler: LambdaHandler<TEvent, TResponse>
) {
  return async (event: APIGatewayProxyEvent): Promise<APIGatewayProxyResult> => {
    try {
      // Extract user context from JWT
      const context = extractUserContext(event);
      
      // Parse event body
      const parsedEvent = JSON.parse(event.body || '{}') as TEvent;
      
      // Execute handler
      const result = await handler(parsedEvent, context);
      
      return {
        statusCode: 200,
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(result)
      };
    } catch (error) {
      console.error('Handler error:', error);
      return {
        statusCode: error instanceof ApiError ? error.statusCode : 500,
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ error: error.message })
      };
    }
  };
}
```

#### DynamoDB Access Layer

```typescript
// lambda/shared/dynamodb.ts - DynamoDB operations
class DynamoDBClient {
  private client: DynamoDBDocumentClient;
  private tableName: string;

  constructor(tableName: string) {
    this.tableName = tableName;
    this.client = DynamoDBDocumentClient.from(new DynamoDBClient({}));
  }

  async putItem(item: Record<string, any>): Promise<void> {
    await this.client.send(new PutCommand({
      TableName: this.tableName,
      Item: item
    }));
  }

  async getItem(pk: string, sk: string): Promise<Record<string, any> | null> {
    const result = await this.client.send(new GetCommand({
      TableName: this.tableName,
      Key: { PK: pk, SK: sk }
    }));
    return result.Item || null;
  }

  async queryByPK(pk: string, options: QueryOptions = {}): Promise<Record<string, any>[]> {
    const result = await this.client.send(new QueryCommand({
      TableName: this.tableName,
      KeyConditionExpression: 'PK = :pk',
      ExpressionAttributeValues: { ':pk': pk },
      ...options
    }));
    return result.Items || [];
  }

  async queryGSI(
    indexName: string,
    gsiPK: string,
    options: QueryOptions = {}
  ): Promise<Record<string, any>[]> {
    const result = await this.client.send(new QueryCommand({
      TableName: this.tableName,
      IndexName: indexName,
      KeyConditionExpression: 'GSI1PK = :gsiPK',
      ExpressionAttributeValues: { ':gsiPK': gsiPK },
      ...options
    }));
    return result.Items || [];
  }
}
```

#### AI Service Interface

```typescript
// lambda/ai/aiService.ts - AI generation abstraction
interface AIService {
  generateText(prompt: string, options: TextGenerationOptions): Promise<string>;
  generateImage(prompt: string, options: ImageGenerationOptions): Promise<string>;
  translate(text: string, targetLanguage: string): Promise<string>;
}

class BedrockService implements AIService {
  private client: BedrockRuntimeClient;

  constructor() {
    this.client = new BedrockRuntimeClient({});
  }

  async generateText(prompt: string, options: TextGenerationOptions): Promise<string> {
    const modelId = options.model || 'anthropic.claude-3-sonnet-20240229-v1:0';
    
    const response = await this.client.send(new InvokeModelCommand({
      modelId,
      body: JSON.stringify({
        anthropic_version: 'bedrock-2023-05-31',
        max_tokens: options.maxTokens || 2048,
        messages: [{
          role: 'user',
          content: prompt
        }],
        temperature: options.temperature || 0.7
      })
    }));

    const result = JSON.parse(new TextDecoder().decode(response.body));
    return result.content[0].text;
  }

  async generateImage(prompt: string, options: ImageGenerationOptions): Promise<string> {
    const response = await this.client.send(new InvokeModelCommand({
      modelId: 'stability.stable-diffusion-xl-v1',
      body: JSON.stringify({
        text_prompts: [{ text: prompt }],
        cfg_scale: options.cfgScale || 7,
        steps: options.steps || 50,
        width: options.width || 1024,
        height: options.height || 1024
      })
    }));

    const result = JSON.parse(new TextDecoder().decode(response.body));
    const imageData = result.artifacts[0].base64;
    
    // Upload to S3
    const s3Key = `generated/${Date.now()}.png`;
    await uploadToS3(imageData, s3Key);
    
    return s3Key;
  }

  async translate(text: string, targetLanguage: string): Promise<string> {
    const translateClient = new TranslateClient({});
    const response = await translateClient.send(new TranslateTextCommand({
      Text: text,
      SourceLanguageCode: 'auto',
      TargetLanguageCode: targetLanguage
    }));
    return response.TranslatedText || text;
  }
}
```


## Data Models

### DynamoDB Single-Table Design

The system uses a single DynamoDB table with the following access patterns:

#### Entity Types and Key Patterns

```typescript
// User Profile
{
  PK: "USER#<userId>",
  SK: "PROFILE",
  GSI1PK: "USER#<userId>",
  GSI1SK: "PROFILE",
  email: string,
  name: string,
  brandVoice: BrandVoiceConfig,
  createdAt: string,
  updatedAt: string
}

// Content Piece
{
  PK: "USER#<userId>",
  SK: "CONTENT#<contentId>",
  GSI1PK: "CONTENT#<contentId>",
  GSI1SK: "VERSION#<timestamp>",
  GSI2PK: "USER#<userId>#TYPE#<contentType>",
  GSI2SK: "CREATED#<timestamp>",
  title: string,
  body: string,
  contentType: 'text' | 'image' | 'video',
  platform: string[],
  tags: string[],
  status: 'draft' | 'published' | 'scheduled',
  metadata: ContentMetadata,
  createdAt: string,
  updatedAt: string
}

// Content Version
{
  PK: "CONTENT#<contentId>",
  SK: "VERSION#<versionId>",
  GSI1PK: "CONTENT#<contentId>",
  GSI1SK: "VERSION#<timestamp>",
  body: string,
  changes: string,
  createdBy: string,
  createdAt: string
}

// Asset
{
  PK: "USER#<userId>",
  SK: "ASSET#<assetId>",
  GSI1PK: "ASSET#<assetId>",
  GSI1SK: "CREATED#<timestamp>",
  GSI2PK: "USER#<userId>#ASSETTYPE#<type>",
  GSI2SK: "CREATED#<timestamp>",
  s3Key: string,
  s3Url: string,
  fileName: string,
  fileSize: number,
  mimeType: string,
  tags: string[],
  usageCount: number,
  createdAt: string
}

// Team
{
  PK: "TEAM#<teamId>",
  SK: "METADATA",
  GSI1PK: "TEAM#<teamId>",
  GSI1SK: "METADATA",
  name: string,
  ownerId: string,
  settings: TeamSettings,
  createdAt: string,
  updatedAt: string
}

// Team Member
{
  PK: "TEAM#<teamId>",
  SK: "MEMBER#<userId>",
  GSI1PK: "USER#<userId>",
  GSI1SK: "TEAM#<teamId>",
  role: 'admin' | 'editor' | 'viewer',
  joinedAt: string,
  invitedBy: string
}

// Social Account Connection
{
  PK: "USER#<userId>",
  SK: "SOCIAL#<platform>",
  GSI1PK: "SOCIAL#<platform>#<accountId>",
  GSI1SK: "USER#<userId>",
  platform: string,
  accountId: string,
  accountName: string,
  accessToken: string, // encrypted
  refreshToken: string, // encrypted
  expiresAt: string,
  connectedAt: string
}

// Scheduled Post
{
  PK: "USER#<userId>",
  SK: "SCHEDULE#<scheduleId>",
  GSI1PK: "SCHEDULE#<date>",
  GSI1SK: "TIME#<time>",
  GSI2PK: "CONTENT#<contentId>",
  GSI2SK: "SCHEDULE#<scheduleId>",
  contentId: string,
  platform: string,
  scheduledTime: string,
  status: 'pending' | 'published' | 'failed',
  eventBridgeRuleArn: string,
  createdAt: string
}

// Analytics Data
{
  PK: "CONTENT#<contentId>",
  SK: "ANALYTICS#<platform>#<date>",
  GSI1PK: "USER#<userId>#ANALYTICS",
  GSI1SK: "DATE#<date>",
  platform: string,
  metrics: EngagementMetrics,
  fetchedAt: string
}

// Template
{
  PK: "TEMPLATE#<templateId>",
  SK: "METADATA",
  GSI1PK: "TEMPLATE#CATEGORY#<category>",
  GSI1SK: "CREATED#<timestamp>",
  name: string,
  description: string,
  category: string,
  structure: TemplateStructure,
  isPublic: boolean,
  createdBy: string,
  usageCount: number,
  createdAt: string
}

// WebSocket Connection
{
  PK: "CONNECTION#<connectionId>",
  SK: "METADATA",
  GSI1PK: "USER#<userId>",
  GSI1SK: "CONNECTION#<connectionId>",
  userId: string,
  connectedAt: string,
  ttl: number // Auto-expire after 2 hours
}
```

#### Access Patterns

1. **Get user profile**: Query by PK="USER#<userId>", SK="PROFILE"
2. **List user's content**: Query by PK="USER#<userId>", SK begins_with "CONTENT#"
3. **Get content by ID**: Query by GSI1PK="CONTENT#<contentId>"
4. **List content by type**: Query GSI2 by GSI2PK="USER#<userId>#TYPE#<type>"
5. **Search content by date**: Query GSI2 by GSI2PK with SK filter
6. **Get content versions**: Query by PK="CONTENT#<contentId>", SK begins_with "VERSION#"
7. **List user's assets**: Query by PK="USER#<userId>", SK begins_with "ASSET#"
8. **Get team members**: Query by PK="TEAM#<teamId>", SK begins_with "MEMBER#"
9. **Get user's teams**: Query GSI1 by GSI1PK="USER#<userId>", GSI1SK begins_with "TEAM#"
10. **List scheduled posts by date**: Query GSI1 by GSI1PK="SCHEDULE#<date>"
11. **Get content analytics**: Query by PK="CONTENT#<contentId>", SK begins_with "ANALYTICS#"
12. **List templates by category**: Query GSI1 by GSI1PK="TEMPLATE#CATEGORY#<category>"

### TypeScript Type Definitions

```typescript
// Core domain types
interface User {
  userId: string;
  email: string;
  name: string;
  brandVoice?: BrandVoiceConfig;
  profilePictureUrl?: string;
  createdAt: string;
  updatedAt: string;
}

interface BrandVoiceConfig {
  tone: 'professional' | 'casual' | 'friendly' | 'authoritative' | 'playful';
  style: 'concise' | 'detailed' | 'storytelling' | 'technical';
  personality: string[];
  keywords: string[];
  avoidWords: string[];
}

interface ContentPiece {
  contentId: string;
  userId: string;
  title: string;
  body: string;
  contentType: 'text' | 'image' | 'video' | 'audio';
  platform: Platform[];
  tags: string[];
  status: 'draft' | 'published' | 'scheduled' | 'archived';
  metadata: ContentMetadata;
  assetIds: string[];
  parentContentId?: string; // For repurposed content
  createdAt: string;
  updatedAt: string;
}

interface ContentMetadata {
  wordCount?: number;
  characterCount?: number;
  readingTime?: number;
  language: string;
  aiModel?: string;
  generationPrompt?: string;
  brandVoiceApplied: boolean;
}

type Platform = 
  | 'twitter' 
  | 'linkedin' 
  | 'instagram' 
  | 'facebook' 
  | 'youtube' 
  | 'tiktok'
  | 'pinterest'
  | 'medium'
  | 'substack'
  | 'wordpress';

interface Asset {
  assetId: string;
  userId: string;
  s3Key: string;
  s3Url: string;
  fileName: string;
  fileSize: number;
  mimeType: string;
  tags: string[];
  usageCount: number;
  dimensions?: { width: number; height: number };
  duration?: number; // For video/audio
  createdAt: string;
}

interface Team {
  teamId: string;
  name: string;
  ownerId: string;
  settings: TeamSettings;
  memberCount: number;
  createdAt: string;
  updatedAt: string;
}

interface TeamSettings {
  approvalWorkflowEnabled: boolean;
  defaultBrandVoice?: BrandVoiceConfig;
  allowedPlatforms: Platform[];
}

interface TeamMember {
  teamId: string;
  userId: string;
  role: 'admin' | 'editor' | 'viewer';
  joinedAt: string;
  invitedBy: string;
}

interface SocialAccount {
  userId: string;
  platform: Platform;
  accountId: string;
  accountName: string;
  accessToken: string; // Encrypted
  refreshToken: string; // Encrypted
  expiresAt: string;
  connectedAt: string;
  isActive: boolean;
}

interface ScheduledPost {
  scheduleId: string;
  userId: string;
  contentId: string;
  platform: Platform;
  scheduledTime: string;
  status: 'pending' | 'published' | 'failed' | 'cancelled';
  eventBridgeRuleArn: string;
  publishedAt?: string;
  error?: string;
  createdAt: string;
}

interface EngagementMetrics {
  views: number;
  impressions: number;
  reach: number;
  likes: number;
  shares: number;
  comments: number;
  clicks: number;
  saves: number;
  engagementRate: number;
}

interface AnalyticsData {
  contentId: string;
  platform: Platform;
  date: string;
  metrics: EngagementMetrics;
  fetchedAt: string;
}

interface Template {
  templateId: string;
  name: string;
  description: string;
  category: string;
  structure: TemplateStructure;
  isPublic: boolean;
  createdBy: string;
  usageCount: number;
  tags: string[];
  createdAt: string;
}

interface TemplateStructure {
  sections: TemplateSection[];
  variables: TemplateVariable[];
  aiInstructions: string;
}

interface TemplateSection {
  name: string;
  placeholder: string;
  required: boolean;
  maxLength?: number;
}

interface TemplateVariable {
  name: string;
  type: 'text' | 'number' | 'select' | 'multiselect';
  options?: string[];
  defaultValue?: any;
}
```

### API Request/Response Types

```typescript
// Authentication
interface RegisterRequest {
  email: string;
  password: string;
  name: string;
}

interface LoginRequest {
  email: string;
  password: string;
}

interface AuthResponse {
  accessToken: string;
  refreshToken: string;
  expiresIn: number;
  user: User;
}

// Content Generation
interface GenerateTextRequest {
  prompt: string;
  contentType: 'blog' | 'social' | 'email' | 'ad' | 'custom';
  platform?: Platform;
  length: 'short' | 'medium' | 'long';
  tone?: string;
  language?: string;
  templateId?: string;
  brandVoiceOverride?: Partial<BrandVoiceConfig>;
}

interface GenerateTextResponse {
  contentId: string;
  content: string;
  metadata: ContentMetadata;
  suggestions: string[];
}

interface GenerateImageRequest {
  prompt: string;
  style: 'realistic' | 'artistic' | 'cartoon' | 'abstract';
  dimensions: { width: number; height: number };
  variations: number;
}

interface GenerateImageResponse {
  assetIds: string[];
  urls: string[];
}

// Content Management
interface CreateContentRequest {
  title: string;
  body: string;
  contentType: 'text' | 'image' | 'video';
  platform: Platform[];
  tags: string[];
  assetIds?: string[];
}

interface UpdateContentRequest {
  contentId: string;
  title?: string;
  body?: string;
  tags?: string[];
  status?: 'draft' | 'published' | 'archived';
}

interface ContentListRequest {
  page: number;
  pageSize: number;
  filters?: {
    contentType?: string;
    platform?: Platform;
    status?: string;
    tags?: string[];
    dateFrom?: string;
    dateTo?: string;
  };
  sortBy?: 'createdAt' | 'updatedAt' | 'title';
  sortOrder?: 'asc' | 'desc';
}

interface ContentListResponse {
  items: ContentPiece[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}

// Content Repurposing
interface RepurposeContentRequest {
  sourceContentId: string;
  targetPlatform: Platform;
  targetFormat: 'short' | 'medium' | 'long';
  customInstructions?: string;
}

interface RepurposeContentResponse {
  newContentId: string;
  content: string;
  platformOptimizations: {
    hashtags?: string[];
    mentions?: string[];
    characterCount: number;
    isThread?: boolean;
    threadParts?: string[];
  };
}

// Scheduling
interface SchedulePostRequest {
  contentId: string;
  platform: Platform;
  scheduledTime: string;
  useOptimalTime?: boolean;
}

interface SchedulePostResponse {
  scheduleId: string;
  scheduledTime: string;
  eventBridgeRuleArn: string;
}

interface OptimalTimeRequest {
  platform: Platform;
  contentType: string;
  targetAudience?: string;
}

interface OptimalTimeResponse {
  recommendedTimes: Array<{
    time: string;
    score: number;
    reason: string;
  }>;
}

// Social Integration
interface ConnectSocialAccountRequest {
  platform: Platform;
  authorizationCode: string;
  redirectUri: string;
}

interface PublishToSocialRequest {
  contentId: string;
  platform: Platform;
  customizations?: {
    caption?: string;
    hashtags?: string[];
    mentions?: string[];
  };
}

interface PublishToSocialResponse {
  platform: Platform;
  postId: string;
  postUrl: string;
  publishedAt: string;
}

// Analytics
interface AnalyticsRequest {
  contentIds?: string[];
  platforms?: Platform[];
  dateFrom: string;
  dateTo: string;
  metrics: string[];
}

interface AnalyticsResponse {
  data: AnalyticsData[];
  aggregated: {
    totalViews: number;
    totalEngagement: number;
    averageEngagementRate: number;
    topPerformingContent: ContentPiece[];
    platformBreakdown: Record<Platform, EngagementMetrics>;
  };
  insights: AIInsight[];
}

interface AIInsight {
  type: 'recommendation' | 'observation' | 'warning';
  title: string;
  description: string;
  actionable: boolean;
  suggestedAction?: string;
}
```

### ElastiCache Data Structures

```typescript
// Cache keys and TTLs
const CACHE_KEYS = {
  USER_PROFILE: (userId: string) => `user:${userId}:profile`,
  CONTENT_LIST: (userId: string, filters: string) => `user:${userId}:content:${filters}`,
  TEMPLATES: (category: string) => `templates:${category}`,
  ANALYTICS: (contentId: string, platform: string) => `analytics:${contentId}:${platform}`,
  SOCIAL_TOKEN: (userId: string, platform: string) => `social:${userId}:${platform}:token`
};

const CACHE_TTL = {
  USER_PROFILE: 3600, // 1 hour
  CONTENT_LIST: 300, // 5 minutes
  TEMPLATES: 7200, // 2 hours
  ANALYTICS: 21600, // 6 hours
  SOCIAL_TOKEN: 1800 // 30 minutes
};

// Cache operations
class CacheService {
  private redis: RedisClient;

  async get<T>(key: string): Promise<T | null> {
    const value = await this.redis.get(key);
    return value ? JSON.parse(value) : null;
  }

  async set(key: string, value: any, ttl: number): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async delete(key: string): Promise<void> {
    await this.redis.del(key);
  }

  async invalidatePattern(pattern: string): Promise<void> {
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(...keys);
    }
  }
}
```


### S3 Storage Organization

```typescript
// S3 bucket structure
const S3_STRUCTURE = {
  // User-uploaded assets
  'user-assets/': {
    pattern: 'user-assets/{userId}/{assetId}/{filename}',
    lifecycle: 'retain',
    encryption: 'AES256'
  },
  
  // AI-generated images
  'generated/': {
    pattern: 'generated/{userId}/{timestamp}/{imageId}.png',
    lifecycle: '90-days-archive',
    encryption: 'AES256'
  },
  
  // Content exports
  'exports/': {
    pattern: 'exports/{userId}/{exportId}.{format}',
    lifecycle: '7-days-delete',
    encryption: 'AES256'
  },
  
  // Temporary uploads
  'temp/': {
    pattern: 'temp/{uploadId}/{filename}',
    lifecycle: '1-day-delete',
    encryption: 'AES256'
  }
};

// Presigned URL generation
async function generateUploadUrl(
  userId: string,
  fileName: string,
  contentType: string
): Promise<PresignedUploadUrl> {
  const assetId = generateId();
  const key = `user-assets/${userId}/${assetId}/${fileName}`;
  
  const command = new PutObjectCommand({
    Bucket: CONTENT_BUCKET,
    Key: key,
    ContentType: contentType
  });
  
  const url = await getSignedUrl(s3Client, command, { expiresIn: 3600 });
  
  return {
    uploadUrl: url,
    assetId,
    s3Key: key,
    expiresIn: 3600
  };
}
```

## API Design

### REST API Endpoints

#### Authentication Endpoints

```typescript
// POST /auth/register
// Register a new user
Request: RegisterRequest
Response: AuthResponse

// POST /auth/login
// Authenticate user
Request: LoginRequest
Response: AuthResponse

// POST /auth/refresh
// Refresh access token
Request: { refreshToken: string }
Response: { accessToken: string, expiresIn: number }

// POST /auth/forgot-password
// Initiate password reset
Request: { email: string }
Response: { message: string }

// POST /auth/reset-password
// Complete password reset
Request: { email: string, code: string, newPassword: string }
Response: { message: string }

// POST /auth/google
// Google OAuth callback
Request: { authorizationCode: string, redirectUri: string }
Response: AuthResponse
```

#### User Profile Endpoints

```typescript
// GET /users/me
// Get current user profile
Response: User

// PUT /users/me
// Update user profile
Request: Partial<User>
Response: User

// PUT /users/me/brand-voice
// Update brand voice settings
Request: BrandVoiceConfig
Response: BrandVoiceConfig

// POST /users/me/profile-picture
// Upload profile picture
Request: multipart/form-data
Response: { url: string }
```

#### Content Endpoints

```typescript
// POST /content
// Create new content
Request: CreateContentRequest
Response: ContentPiece

// GET /content
// List user's content with filters
Query: ContentListRequest
Response: ContentListResponse

// GET /content/{id}
// Get specific content
Response: ContentPiece

// PUT /content/{id}
// Update content
Request: UpdateContentRequest
Response: ContentPiece

// DELETE /content/{id}
// Delete content (soft delete)
Response: { message: string }

// GET /content/{id}/versions
// Get content version history
Response: ContentVersion[]

// POST /content/{id}/restore
// Restore previous version
Request: { versionId: string }
Response: ContentPiece

// POST /content/batch
// Batch operations on content
Request: { contentIds: string[], action: 'delete' | 'archive' | 'tag', params?: any }
Response: { success: string[], failed: string[] }
```

#### AI Generation Endpoints

```typescript
// POST /ai/generate-text
// Generate text content
Request: GenerateTextRequest
Response: GenerateTextResponse

// POST /ai/generate-image
// Generate image content
Request: GenerateImageRequest
Response: GenerateImageResponse

// POST /ai/translate
// Translate content
Request: { contentId: string, targetLanguage: string }
Response: { translatedContent: string, language: string }

// POST /ai/repurpose
// Repurpose content for different platform
Request: RepurposeContentRequest
Response: RepurposeContentResponse

// POST /ai/optimize
// Get AI suggestions for content improvement
Request: { contentId: string }
Response: { suggestions: string[], optimizedContent?: string }
```

#### Asset Endpoints

```typescript
// POST /assets/upload-url
// Get presigned URL for upload
Request: { fileName: string, contentType: string, fileSize: number }
Response: PresignedUploadUrl

// POST /assets
// Create asset record after upload
Request: { assetId: string, s3Key: string, metadata: AssetMetadata }
Response: Asset

// GET /assets
// List user's assets
Query: { page: number, pageSize: number, type?: string, tags?: string[] }
Response: { items: Asset[], total: number, hasMore: boolean }

// GET /assets/{id}
// Get specific asset
Response: Asset

// DELETE /assets/{id}
// Delete asset
Response: { message: string }

// PUT /assets/{id}/tags
// Update asset tags
Request: { tags: string[] }
Response: Asset
```

#### Scheduling Endpoints

```typescript
// POST /schedule
// Schedule content for publication
Request: SchedulePostRequest
Response: SchedulePostResponse

// GET /schedule
// Get scheduled posts
Query: { dateFrom?: string, dateTo?: string, platform?: Platform }
Response: ScheduledPost[]

// GET /schedule/calendar
// Get calendar view of scheduled posts
Query: { month: string, year: string }
Response: { [date: string]: ScheduledPost[] }

// PUT /schedule/{id}
// Update scheduled post
Request: { scheduledTime?: string, platform?: Platform }
Response: ScheduledPost

// DELETE /schedule/{id}
// Cancel scheduled post
Response: { message: string }

// POST /schedule/optimal-time
// Get AI-recommended posting times
Request: OptimalTimeRequest
Response: OptimalTimeResponse
```

#### Social Integration Endpoints

```typescript
// POST /social/connect
// Connect social media account
Request: ConnectSocialAccountRequest
Response: SocialAccount

// GET /social/accounts
// List connected accounts
Response: SocialAccount[]

// DELETE /social/accounts/{platform}
// Disconnect social account
Response: { message: string }

// POST /social/publish
// Publish content to social platform
Request: PublishToSocialRequest
Response: PublishToSocialResponse

// GET /social/oauth/{platform}
// Get OAuth URL for platform
Response: { authUrl: string, state: string }

// GET /social/callback/{platform}
// OAuth callback handler
Query: { code: string, state: string }
Response: Redirect to frontend with success/error
```

#### Analytics Endpoints

```typescript
// GET /analytics/content/{id}
// Get analytics for specific content
Query: { platforms?: Platform[], dateFrom?: string, dateTo?: string }
Response: AnalyticsData[]

// GET /analytics/dashboard
// Get dashboard analytics
Query: AnalyticsRequest
Response: AnalyticsResponse

// GET /analytics/insights
// Get AI-powered insights
Query: { dateFrom: string, dateTo: string }
Response: { insights: AIInsight[] }

// POST /analytics/refresh
// Trigger analytics refresh from platforms
Request: { contentIds?: string[], platforms?: Platform[] }
Response: { message: string, jobId: string }
```

#### Template Endpoints

```typescript
// GET /templates
// List available templates
Query: { category?: string, page: number, pageSize: number }
Response: { items: Template[], total: number }

// GET /templates/{id}
// Get specific template
Response: Template

// POST /templates
// Create custom template (admin/team owner)
Request: Omit<Template, 'templateId' | 'createdAt'>
Response: Template

// PUT /templates/{id}
// Update template
Request: Partial<Template>
Response: Template

// DELETE /templates/{id}
// Delete template
Response: { message: string }
```

#### Team Endpoints

```typescript
// POST /teams
// Create new team
Request: { name: string, settings: TeamSettings }
Response: Team

// GET /teams
// List user's teams
Response: Team[]

// GET /teams/{id}
// Get team details
Response: Team & { members: TeamMember[] }

// PUT /teams/{id}
// Update team settings
Request: Partial<Team>
Response: Team

// POST /teams/{id}/invite
// Invite team member
Request: { email: string, role: 'admin' | 'editor' | 'viewer' }
Response: { invitationId: string, expiresAt: string }

// POST /teams/accept-invitation
// Accept team invitation
Request: { invitationToken: string }
Response: TeamMember

// DELETE /teams/{id}/members/{userId}
// Remove team member
Response: { message: string }

// PUT /teams/{id}/members/{userId}/role
// Update member role
Request: { role: 'admin' | 'editor' | 'viewer' }
Response: TeamMember
```

### WebSocket API

#### Connection Management

```typescript
// Connection event
{
  action: 'connect',
  connectionId: string,
  userId: string
}

// Disconnection event
{
  action: 'disconnect',
  connectionId: string
}
```

#### Real-Time Messages

```typescript
// Content update notification
{
  type: 'content.updated',
  contentId: string,
  userId: string,
  changes: {
    field: string,
    oldValue: any,
    newValue: any
  }[]
}

// Collaboration cursor position
{
  type: 'cursor.move',
  userId: string,
  userName: string,
  position: { line: number, column: number }
}

// Content lock/unlock
{
  type: 'content.lock',
  contentId: string,
  userId: string,
  userName: string,
  locked: boolean
}

// Generation progress
{
  type: 'generation.progress',
  jobId: string,
  status: 'started' | 'processing' | 'completed' | 'failed',
  progress: number,
  result?: any
}

// Notification
{
  type: 'notification',
  title: string,
  message: string,
  severity: 'info' | 'success' | 'warning' | 'error',
  actionUrl?: string
}
```

### API Error Responses

```typescript
// Standard error response format
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: any;
    requestId: string;
  };
}

// Common error codes
const ERROR_CODES = {
  // Authentication errors (401)
  INVALID_TOKEN: 'INVALID_TOKEN',
  TOKEN_EXPIRED: 'TOKEN_EXPIRED',
  UNAUTHORIZED: 'UNAUTHORIZED',
  
  // Authorization errors (403)
  FORBIDDEN: 'FORBIDDEN',
  INSUFFICIENT_PERMISSIONS: 'INSUFFICIENT_PERMISSIONS',
  
  // Validation errors (400)
  INVALID_REQUEST: 'INVALID_REQUEST',
  MISSING_REQUIRED_FIELD: 'MISSING_REQUIRED_FIELD',
  INVALID_FORMAT: 'INVALID_FORMAT',
  
  // Resource errors (404)
  RESOURCE_NOT_FOUND: 'RESOURCE_NOT_FOUND',
  
  // Conflict errors (409)
  RESOURCE_ALREADY_EXISTS: 'RESOURCE_ALREADY_EXISTS',
  CONCURRENT_MODIFICATION: 'CONCURRENT_MODIFICATION',
  
  // Rate limiting (429)
  RATE_LIMIT_EXCEEDED: 'RATE_LIMIT_EXCEEDED',
  
  // Server errors (500)
  INTERNAL_ERROR: 'INTERNAL_ERROR',
  SERVICE_UNAVAILABLE: 'SERVICE_UNAVAILABLE',
  AI_SERVICE_ERROR: 'AI_SERVICE_ERROR'
};
```

### Rate Limiting Strategy

```typescript
// Rate limits by endpoint category
const RATE_LIMITS = {
  // Authentication endpoints
  auth: {
    windowMs: 60000, // 1 minute
    maxRequests: 5
  },
  
  // Content CRUD operations
  content: {
    windowMs: 60000,
    maxRequests: 100
  },
  
  // AI generation (more restrictive)
  aiGeneration: {
    windowMs: 60000,
    maxRequests: 10
  },
  
  // Analytics and read operations
  analytics: {
    windowMs: 60000,
    maxRequests: 50
  },
  
  // Social publishing
  socialPublish: {
    windowMs: 60000,
    maxRequests: 20
  }
};

// Implementation in API Gateway
const rateLimitKey = (userId: string, category: string) => 
  `ratelimit:${category}:${userId}`;

async function checkRateLimit(
  userId: string,
  category: keyof typeof RATE_LIMITS
): Promise<boolean> {
  const key = rateLimitKey(userId, category);
  const limit = RATE_LIMITS[category];
  
  const current = await redis.incr(key);
  if (current === 1) {
    await redis.expire(key, Math.ceil(limit.windowMs / 1000));
  }
  
  return current <= limit.maxRequests;
}
```

## Error Handling

### Error Handling Strategy

```typescript
// Custom error classes
class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
    public details?: any
  ) {
    super(message);
    this.name = 'AppError';
  }
}

class ValidationError extends AppError {
  constructor(message: string, details?: any) {
    super(400, 'VALIDATION_ERROR', message, details);
  }
}

class AuthenticationError extends AppError {
  constructor(message: string = 'Authentication failed') {
    super(401, 'AUTHENTICATION_ERROR', message);
  }
}

class AuthorizationError extends AppError {
  constructor(message: string = 'Insufficient permissions') {
    super(403, 'AUTHORIZATION_ERROR', message);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(404, 'NOT_FOUND', `${resource} not found`);
  }
}

class RateLimitError extends AppError {
  constructor(retryAfter: number) {
    super(429, 'RATE_LIMIT_EXCEEDED', 'Rate limit exceeded', { retryAfter });
  }
}

class AIServiceError extends AppError {
  constructor(message: string, details?: any) {
    super(500, 'AI_SERVICE_ERROR', message, details);
  }
}
```

### Lambda Error Handler

```typescript
// Centralized error handling middleware
function errorHandler(error: Error): APIGatewayProxyResult {
  // Log error with context
  console.error('Error occurred:', {
    name: error.name,
    message: error.message,
    stack: error.stack,
    ...(error instanceof AppError && { code: error.code, details: error.details })
  });

  // Send to CloudWatch for monitoring
  if (!(error instanceof AppError) || error.statusCode >= 500) {
    // Log to CloudWatch Insights for alerting
    console.error('CRITICAL_ERROR', JSON.stringify({
      error: error.message,
      stack: error.stack
    }));
  }

  // Return appropriate response
  if (error instanceof AppError) {
    return {
      statusCode: error.statusCode,
      headers: {
        'Content-Type': 'application/json',
        ...(error instanceof RateLimitError && {
          'Retry-After': error.details.retryAfter.toString()
        })
      },
      body: JSON.stringify({
        error: {
          code: error.code,
          message: error.message,
          ...(error.details && { details: error.details })
        }
      })
    };
  }

  // Unknown error - return generic 500
  return {
    statusCode: 500,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      error: {
        code: 'INTERNAL_ERROR',
        message: 'An unexpected error occurred'
      }
    })
  };
}
```

### Retry Logic

```typescript
// Exponential backoff retry for external services
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  let lastError: Error;
  
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error as Error;
      
      // Don't retry on client errors
      if (error instanceof AppError && error.statusCode < 500) {
        throw error;
      }
      
      // Calculate delay with exponential backoff and jitter
      const delay = baseDelay * Math.pow(2, attempt) + Math.random() * 1000;
      
      console.log(`Retry attempt ${attempt + 1}/${maxRetries} after ${delay}ms`);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  
  throw lastError!;
}

// Usage in AI service calls
async function generateTextWithRetry(prompt: string): Promise<string> {
  return retryWithBackoff(async () => {
    const response = await bedrockClient.send(new InvokeModelCommand({
      modelId: 'anthropic.claude-3-sonnet-20240229-v1:0',
      body: JSON.stringify({ prompt })
    }));
    return parseBedrockResponse(response);
  });
}
```

### Circuit Breaker Pattern

```typescript
// Circuit breaker for external service calls
class CircuitBreaker {
  private failureCount: number = 0;
  private lastFailureTime: number = 0;
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  
  constructor(
    private threshold: number = 5,
    private timeout: number = 60000,
    private halfOpenRequests: number = 3
  ) {}
  
  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.timeout) {
        this.state = 'HALF_OPEN';
        this.failureCount = 0;
      } else {
        throw new AppError(503, 'SERVICE_UNAVAILABLE', 'Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess() {
    this.failureCount = 0;
    if (this.state === 'HALF_OPEN') {
      this.state = 'CLOSED';
    }
  }
  
  private onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN';
      console.error('Circuit breaker opened due to failures');
    }
  }
}

// Usage for AI services
const bedrockCircuitBreaker = new CircuitBreaker(5, 60000);

async function callBedrockWithCircuitBreaker(prompt: string): Promise<string> {
  return bedrockCircuitBreaker.execute(() => generateText(prompt));
}
```


### Validation and Input Sanitization

```typescript
// Input validation using Zod schemas
import { z } from 'zod';

// Content validation schemas
const CreateContentSchema = z.object({
  title: z.string().min(1).max(200),
  body: z.string().min(1).max(50000),
  contentType: z.enum(['text', 'image', 'video', 'audio']),
  platform: z.array(z.enum([
    'twitter', 'linkedin', 'instagram', 'facebook', 
    'youtube', 'tiktok', 'pinterest', 'medium'
  ])).min(1),
  tags: z.array(z.string().max(50)).max(20).optional(),
  assetIds: z.array(z.string().uuid()).max(10).optional()
});

const GenerateTextSchema = z.object({
  prompt: z.string().min(10).max(2000),
  contentType: z.enum(['blog', 'social', 'email', 'ad', 'custom']),
  platform: z.enum([
    'twitter', 'linkedin', 'instagram', 'facebook', 
    'youtube', 'tiktok', 'pinterest', 'medium'
  ]).optional(),
  length: z.enum(['short', 'medium', 'long']),
  tone: z.string().max(50).optional(),
  language: z.string().length(2).optional(),
  templateId: z.string().uuid().optional()
});

// Validation middleware
function validateRequest<T>(schema: z.ZodSchema<T>) {
  return (data: unknown): T => {
    try {
      return schema.parse(data);
    } catch (error) {
      if (error instanceof z.ZodError) {
        throw new ValidationError('Invalid request data', {
          errors: error.errors.map(e => ({
            path: e.path.join('.'),
            message: e.message
          }))
        });
      }
      throw error;
    }
  };
}

// Usage in Lambda handlers
export const handler = createHandler(async (event, context) => {
  const validatedData = validateRequest(CreateContentSchema)(event);
  
  // Process validated data
  const content = await createContent(validatedData, context.userId);
  return content;
});
```

## Testing Strategy

### Testing Approach

The ContentCraft AI MVP will employ a comprehensive dual testing strategy combining traditional unit/integration tests with property-based testing to ensure correctness across all system components.

#### Unit Testing

**Framework**: Jest for TypeScript/JavaScript, pytest for Python

**Coverage Areas**:
- Individual Lambda function logic
- Data transformation utilities
- Validation functions
- API response formatting
- Error handling paths

**Example Unit Tests**:
```typescript
// lambda/content/create.test.ts
describe('Content Creation', () => {
  it('should create content with valid data', async () => {
    const request = {
      title: 'Test Content',
      body: 'Test body',
      contentType: 'text',
      platform: ['twitter'],
      tags: ['test']
    };
    
    const result = await createContent(request, 'user-123');
    
    expect(result.contentId).toBeDefined();
    expect(result.title).toBe('Test Content');
    expect(result.userId).toBe('user-123');
  });
  
  it('should reject content with empty title', async () => {
    const request = {
      title: '',
      body: 'Test body',
      contentType: 'text',
      platform: ['twitter']
    };
    
    await expect(createContent(request, 'user-123'))
      .rejects.toThrow(ValidationError);
  });
  
  it('should apply brand voice when configured', async () => {
    const user = await getUser('user-123');
    user.brandVoice = {
      tone: 'professional',
      style: 'concise',
      keywords: ['innovation']
    };
    
    const request = {
      title: 'Test',
      body: 'Test body',
      contentType: 'text',
      platform: ['linkedin']
    };
    
    const result = await createContent(request, 'user-123');
    expect(result.metadata.brandVoiceApplied).toBe(true);
  });
});
```

#### Integration Testing

**Framework**: Jest with AWS SDK mocks, LocalStack for local AWS services

**Coverage Areas**:
- End-to-end API flows
- DynamoDB query patterns
- S3 upload/download operations
- EventBridge scheduling
- SQS message processing
- WebSocket connections

**Example Integration Tests**:
```typescript
// integration/content-workflow.test.ts
describe('Content Workflow Integration', () => {
  beforeAll(async () => {
    // Setup test DynamoDB table and S3 bucket
    await setupTestInfrastructure();
  });
  
  it('should complete full content creation and publishing flow', async () => {
    // 1. Create user
    const user = await createTestUser();
    
    // 2. Generate content
    const generated = await generateText({
      prompt: 'Write a tweet about AI',
      contentType: 'social',
      platform: 'twitter',
      length: 'short'
    }, user.userId);
    
    // 3. Save content
    const content = await createContent({
      title: 'AI Tweet',
      body: generated.content,
      contentType: 'text',
      platform: ['twitter']
    }, user.userId);
    
    // 4. Schedule post
    const scheduled = await schedulePost({
      contentId: content.contentId,
      platform: 'twitter',
      scheduledTime: new Date(Date.now() + 3600000).toISOString()
    }, user.userId);
    
    // 5. Verify EventBridge rule created
    const rules = await eventBridge.listRules({
      NamePrefix: `content-${content.contentId}`
    });
    expect(rules.Rules).toHaveLength(1);
    
    // 6. Verify DynamoDB records
    const dbContent = await dynamodb.getItem({
      PK: `USER#${user.userId}`,
      SK: `CONTENT#${content.contentId}`
    });
    expect(dbContent).toBeDefined();
    
    const dbSchedule = await dynamodb.getItem({
      PK: `USER#${user.userId}`,
      SK: `SCHEDULE#${scheduled.scheduleId}`
    });
    expect(dbSchedule).toBeDefined();
  });
});
```

#### Property-Based Testing

**Framework**: fast-check for TypeScript/JavaScript, Hypothesis for Python

**Configuration**: Minimum 100 iterations per property test

**Coverage Areas**:
- Content transformation invariants
- Data serialization round-trips
- API input validation
- Brand voice consistency
- Platform-specific constraints

**Property Test Examples**:

```typescript
// lambda/ai/repurpose.property.test.ts
import fc from 'fast-check';

describe('Content Repurposing Properties', () => {
  /**
   * Feature: contentcraft-ai-mvp, Property 1: Content length constraint preservation
   * Validates: Requirements 7.4, 7.5
   */
  it('should maintain platform character limits for all content', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.string({ minLength: 100, maxLength: 5000 }), // Source content
        fc.constantFrom('twitter', 'instagram', 'linkedin'), // Target platform
        async (sourceContent, targetPlatform) => {
          const result = await repurposeContent({
            sourceContentId: 'test-content',
            targetPlatform,
            targetFormat: 'short'
          });
          
          const limits = {
            twitter: 280,
            instagram: 2200,
            linkedin: 3000
          };
          
          expect(result.content.length).toBeLessThanOrEqual(limits[targetPlatform]);
        }
      ),
      { numRuns: 100 }
    );
  });
  
  /**
   * Feature: contentcraft-ai-mvp, Property 2: Brand voice preservation
   * Validates: Requirements 2.5, 7.7
   */
  it('should preserve brand voice keywords across all repurposing operations', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.string({ minLength: 100, maxLength: 1000 }),
        fc.array(fc.string({ minLength: 3, maxLength: 20 }), { minLength: 1, maxLength: 5 }),
        fc.constantFrom('twitter', 'linkedin', 'instagram'),
        async (content, brandKeywords, targetPlatform) => {
          // Setup brand voice with keywords
          const brandVoice = {
            tone: 'professional',
            style: 'concise',
            keywords: brandKeywords
          };
          
          const result = await repurposeContentWithBrandVoice(
            content,
            targetPlatform,
            brandVoice
          );
          
          // At least one brand keyword should appear in repurposed content
          const hasKeyword = brandKeywords.some(keyword =>
            result.content.toLowerCase().includes(keyword.toLowerCase())
          );
          
          expect(hasKeyword).toBe(true);
        }
      ),
      { numRuns: 100 }
    );
  });
  
  /**
   * Feature: contentcraft-ai-mvp, Property 3: Content type consistency
   * Validates: Requirements 6.1, 6.8
   */
  it('should maintain content type metadata for all operations', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          title: fc.string({ minLength: 1, maxLength: 200 }),
          body: fc.string({ minLength: 1, maxLength: 5000 }),
          contentType: fc.constantFrom('text', 'image', 'video'),
          platform: fc.array(fc.constantFrom('twitter', 'linkedin'), { minLength: 1 }),
          tags: fc.array(fc.string({ maxLength: 50 }), { maxLength: 10 })
        }),
        async (contentData) => {
          const created = await createContent(contentData, 'test-user');
          const retrieved = await getContent(created.contentId);
          
          expect(retrieved.contentType).toBe(contentData.contentType);
          expect(retrieved.platform).toEqual(contentData.platform);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

```python
# lambda/ai/generate-text.property.test.py
from hypothesis import given, strategies as st
import pytest

class TestTextGenerationProperties:
    """
    Feature: contentcraft-ai-mvp, Property 4: Text generation output validity
    Validates: Requirements 4.2, 4.6
    """
    @given(
        prompt=st.text(min_size=10, max_size=500),
        length=st.sampled_from(['short', 'medium', 'long']),
        language=st.sampled_from(['en', 'hi', 'ta', 'te', 'bn'])
    )
    @pytest.mark.asyncio
    async def test_generated_text_is_non_empty(self, prompt, length, language):
        """For any valid prompt, length, and language, generated text should be non-empty"""
        result = await generate_text({
            'prompt': prompt,
            'contentType': 'blog',
            'length': length,
            'language': language
        })
        
        assert len(result['content']) > 0
        assert result['metadata']['language'] == language
    
    """
    Feature: contentcraft-ai-mvp, Property 5: Token limit enforcement
    Validates: Requirements 4.5
    """
    @given(
        prompt=st.text(min_size=10, max_size=500),
        length=st.sampled_from(['short', 'medium', 'long'])
    )
    @pytest.mark.asyncio
    async def test_generated_text_respects_length_constraints(self, prompt, length):
        """For any prompt and length setting, output should respect token limits"""
        result = await generate_text({
            'prompt': prompt,
            'contentType': 'blog',
            'length': length
        })
        
        token_limits = {
            'short': 500,
            'medium': 1500,
            'long': 4000
        }
        
        # Approximate token count (1 token ≈ 4 characters)
        estimated_tokens = len(result['content']) / 4
        assert estimated_tokens <= token_limits[length]
```

#### End-to-End Testing

**Framework**: Playwright for frontend E2E tests

**Coverage Areas**:
- User authentication flows
- Content creation workflows
- AI generation UI interactions
- Scheduling and calendar operations
- Social media connection flows

**Example E2E Tests**:
```typescript
// e2e/content-creation.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Content Creation Flow', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'TestPassword123!');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/dashboard');
  });
  
  test('should create and save text content', async ({ page }) => {
    // Navigate to generation studio
    await page.click('text=Generate Content');
    await expect(page).toHaveURL('/generate');
    
    // Fill in generation form
    await page.fill('[name="prompt"]', 'Write a blog post about AI in healthcare');
    await page.selectOption('[name="contentType"]', 'blog');
    await page.selectOption('[name="length"]', 'medium');
    await page.click('button:has-text("Generate")');
    
    // Wait for generation
    await expect(page.locator('.generation-progress')).toBeVisible();
    await expect(page.locator('.generated-content')).toBeVisible({ timeout: 10000 });
    
    // Save content
    await page.fill('[name="title"]', 'AI in Healthcare');
    await page.click('button:has-text("Save")');
    
    // Verify saved
    await expect(page.locator('.success-message')).toContainText('Content saved');
    
    // Navigate to library and verify
    await page.click('text=Content Library');
    await expect(page.locator('text=AI in Healthcare')).toBeVisible();
  });
});
```

#### Performance Testing

**Framework**: Artillery for load testing, k6 for stress testing

**Test Scenarios**:
- Concurrent user load (100, 500, 1000 users)
- AI generation throughput
- API response times under load
- Database query performance
- Cache hit rates

**Example Load Test**:
```yaml
# artillery-config.yml
config:
  target: 'https://api.contentcraft.ai'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 300
      arrivalRate: 50
      name: "Sustained load"
    - duration: 120
      arrivalRate: 100
      name: "Peak load"
  processor: "./auth-processor.js"

scenarios:
  - name: "Content Creation Flow"
    flow:
      - post:
          url: "/auth/login"
          json:
            email: "{{ $randomEmail() }}"
            password: "TestPassword123!"
          capture:
            - json: "$.accessToken"
              as: "token"
      - post:
          url: "/ai/generate-text"
          headers:
            Authorization: "Bearer {{ token }}"
          json:
            prompt: "Write a social media post about {{ $randomWord() }}"
            contentType: "social"
            platform: "twitter"
            length: "short"
      - post:
          url: "/content"
          headers:
            Authorization: "Bearer {{ token }}"
          json:
            title: "Generated Content"
            body: "{{ $randomString(100) }}"
            contentType: "text"
            platform: ["twitter"]
```

### Test Coverage Goals

- **Unit Test Coverage**: 80% minimum for business logic
- **Integration Test Coverage**: All critical API endpoints
- **Property Test Coverage**: All data transformation and validation logic
- **E2E Test Coverage**: All primary user workflows
- **Performance Benchmarks**:
  - API response time: p95 < 500ms (excluding AI generation)
  - AI text generation: p95 < 5 seconds
  - AI image generation: p95 < 10 seconds
  - Database queries: p95 < 200ms
  - Cache hit rate: > 80% for frequently accessed data


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection Analysis

After analyzing all acceptance criteria, I identified the following redundancies and consolidations:

**Consolidated Properties**:
- Multiple criteria about storing data in DynamoDB with proper keys → Single property about data persistence with correct key structure
- Multiple criteria about Brand_Voice application across different features → Single property about brand voice consistency
- Multiple criteria about error logging to CloudWatch → Single property about error logging
- Multiple criteria about role-based permissions → Consolidated into role permission properties
- Multiple criteria about EventBridge rule management → Consolidated into scheduling properties

**Eliminated Redundancies**:
- Separate properties for each platform's repurposing constraints → Combined into platform constraint property
- Individual properties for each social platform connection → Combined into OAuth integration property
- Separate version history properties → Combined into version management property

### Core System Properties

#### Property 1: Authentication Token Validity
*For any* user who successfully authenticates with valid credentials, the system should issue a JWT token that remains valid for exactly 24 hours and contains the correct user identity claims.

**Validates: Requirements 1.1, 1.5**

#### Property 2: Input Validation Consistency
*For any* invalid input (malformed email, weak password, oversized file, invalid format), the system should reject the request with a specific validation error and not persist any data.

**Validates: Requirements 1.3, 13.1**

#### Property 3: Password Reset Round Trip
*For any* valid verification code and new password, completing the password reset flow should allow the user to authenticate with the new password and fail with the old password.

**Validates: Requirements 1.8**

### Data Persistence Properties

#### Property 4: DynamoDB Key Structure Consistency
*For any* entity stored in DynamoDB (User, Content, Asset, Team, etc.), the partition key (PK) and sort key (SK) should follow the documented pattern for that entity type, and retrieval using those keys should return the exact data that was stored.

**Validates: Requirements 2.1, 6.1, 13.3**

#### Property 5: Profile Update Version History
*For any* profile update operation, the system should create a version record with timestamp, and retrieving version history should return all previous versions in chronological order.

**Validates: Requirements 2.3, 16.1, 16.2**

#### Property 6: S3 Storage and Reference Consistency
*For any* file upload (profile picture, asset, generated image), the system should store the file in S3 with a unique key, create a database reference with the S3 URL, and subsequent retrieval using that URL should return the original file.

**Validates: Requirements 2.6, 5.6, 6.7, 13.2, 13.3**

#### Property 7: Soft Delete Preservation
*For any* content or asset deletion, the system should mark the item as deleted in the database, remove it from active listings, but preserve the data for the specified retention period (30 days for content, immediate for assets in use).

**Validates: Requirements 6.6, 13.6, 16.6**

### Brand Voice Properties

#### Property 8: Brand Voice Application Consistency
*For any* user with configured brand voice settings and any content generation request (text, image, repurposing), the system should include the brand voice parameters in the AI prompt and the generated content should reflect those parameters.

**Validates: Requirements 2.5, 4.3, 5.5, 7.7**

#### Property 9: Brand Voice Persistence
*For any* brand voice configuration, storing it and then retrieving it should return an equivalent configuration with all tone, style, personality, and keyword settings preserved.

**Validates: Requirements 2.2**

### AI Generation Properties

#### Property 10: AI Service Invocation Completeness
*For any* content generation request (text or image), the system should invoke the appropriate AI service with all required parameters (prompt, model, length/dimensions, language, brand voice) and store the result with complete metadata (timestamp, model used, prompt, language).

**Validates: Requirements 4.1, 4.6, 4.8, 5.1, 5.3, 5.4**

#### Property 11: Content Length Configuration
*For any* text generation request with specified length (short, medium, long), the AI engine should be configured with appropriate token limits, and the generated content should not exceed those limits.

**Validates: Requirements 4.5**

#### Property 12: Template Structure Application
*For any* template-based content generation, the system should merge user inputs with the template structure, and the resulting AI prompt should contain all template sections and user-provided values.

**Validates: Requirements 4.4, 12.4**

#### Property 13: Multi-Image Generation
*For any* image generation request with variations count N (where 1 ≤ N ≤ 4), the system should generate exactly N images, store all in S3, and create content records linking to all generated images.

**Validates: Requirements 5.8**

### Content Repurposing Properties

#### Property 14: Platform Constraint Enforcement
*For any* content repurposing operation to a target platform, the output should satisfy that platform's constraints:
- Twitter: ≤ 280 characters per tweet or create thread
- Instagram: ≤ 2200 characters with hashtags and emoji
- LinkedIn: ≤ 3000 characters with professional tone

**Validates: Requirements 7.3, 7.4, 7.5, 7.6**

#### Property 15: Repurposing Linkage
*For any* completed repurposing operation, the system should create a new content piece that is linked to the original content piece in the database, allowing bidirectional traversal.

**Validates: Requirements 7.8**

#### Property 16: Source Content Preservation
*For any* repurposing operation (successful or failed), the original content should remain unchanged and accessible.

**Validates: Requirements 7.9**

### Content Management Properties

#### Property 17: Pagination Consistency
*For any* content listing request with page size N, the system should return exactly N items (or fewer if fewer exist), and iterating through all pages should return each content piece exactly once.

**Validates: Requirements 6.2, 13.4**

#### Property 18: Filter Application Correctness
*For any* content search with filters (category, tag, date range, content type, platform), all returned results should match all specified filter criteria.

**Validates: Requirements 6.4, 18.3**

#### Property 19: Content Metadata Completeness
*For any* content piece retrieval, the returned data should include all metadata fields: contentId, userId, title, body, contentType, platform, tags, status, creation date, update date, version, and associated asset IDs.

**Validates: Requirements 6.8**

#### Property 20: Search Cross-Entity Coverage
*For any* search query, the system should search across all entity types (Content_Pieces, Assets, Templates) and return matching results from all types.

**Validates: Requirements 18.1**

#### Property 21: Search Result Highlighting
*For any* search query with results, each result should have matching keywords highlighted in the displayed text.

**Validates: Requirements 18.4**

#### Property 22: Sort Order Correctness
*For any* content listing with sort parameter (date, relevance, engagement), the returned results should be ordered according to that parameter in the specified direction (ascending or descending).

**Validates: Requirements 18.5**

### Team Collaboration Properties

#### Property 23: Team Invitation Expiration
*For any* team invitation created, the invitation should be valid for exactly 7 days from creation, and acceptance attempts after expiration should be rejected.

**Validates: Requirements 3.1**

#### Property 24: Role Permission Enforcement
*For any* user action, the system should verify the user's role permissions before execution:
- Admin: all operations allowed
- Editor: content operations allowed, team management denied
- Viewer: only read operations allowed

**Validates: Requirements 3.3, 3.4, 3.5, 3.6**

#### Property 25: Team Member Addition
*For any* accepted invitation, the system should add the user to the team with the specified role, and subsequent team member queries should include that user.

**Validates: Requirements 3.2**

#### Property 26: Access Revocation Immediacy
*For any* team member removal, the system should immediately revoke access, and subsequent action attempts by that user should be denied with authorization error.

**Validates: Requirements 3.7**

### Scheduling Properties

#### Property 27: EventBridge Rule Creation
*For any* content scheduling operation, the system should create an EventBridge rule with the specified schedule time, and querying EventBridge should return a rule matching that schedule.

**Validates: Requirements 8.1**

#### Property 28: Schedule Update Propagation
*For any* rescheduling operation, the system should update the EventBridge rule with the new time, and the rule should reflect the updated schedule.

**Validates: Requirements 8.5**

#### Property 29: Schedule Cancellation Cleanup
*For any* schedule cancellation, the system should delete the EventBridge rule and update the database status, and the rule should no longer exist in EventBridge.

**Validates: Requirements 8.6**

#### Property 30: Concurrent Schedule Queueing
*For any* set of content pieces scheduled for the same time, the system should enqueue all of them in SQS for sequential processing.

**Validates: Requirements 8.7**

#### Property 31: Calendar Organization
*For any* calendar view request, all scheduled content should be organized by date, and each date should contain only content scheduled for that date.

**Validates: Requirements 8.2**

### Social Integration Properties

#### Property 32: OAuth Token Encryption
*For any* successful OAuth authentication, the system should store access and refresh tokens encrypted in DynamoDB, and direct database queries should not reveal plaintext tokens.

**Validates: Requirements 9.2, 14.6**

#### Property 33: Token Usage for Publishing
*For any* content publishing operation to a social platform, the system should use the stored access token for authentication, and the API request should include valid authorization headers.

**Validates: Requirements 9.3**

#### Property 34: Social Account Disconnection Cleanup
*For any* social account disconnection, the system should revoke tokens, remove credentials from the database, and subsequent publishing attempts to that platform should fail with authentication error.

**Validates: Requirements 9.7**

#### Property 35: Publication Status Update
*For any* successful content publication, the system should update the content status to "published" and record the publication timestamp.

**Validates: Requirements 9.5**

#### Property 36: Connected Account Listing
*For any* user, listing connected accounts should return all active social platform connections with current status (active, expired, error).

**Validates: Requirements 9.8**

### Multilingual Properties

#### Property 37: Language Parameter Configuration
*For any* content generation or translation request with a specified language, the system should configure the AI engine with that language parameter.

**Validates: Requirements 10.1, 10.2**

#### Property 38: Translation Content Creation
*For any* completed translation, the system should create a new content piece with language metadata indicating the target language.

**Validates: Requirements 10.5**

#### Property 39: Native Language Generation
*For any* content generation request in a regional language, the AI should generate native content in that language (not English translated to that language).

**Validates: Requirements 10.6**

### Analytics Properties

#### Property 40: Metrics Tracking Initiation
*For any* content published to a social platform, the system should begin tracking engagement metrics and create an analytics record in the database.

**Validates: Requirements 11.1**

#### Property 41: Analytics Dashboard Completeness
*For any* analytics dashboard request, the displayed metrics should include all tracked metrics (views, likes, shares, comments) for the specified content and time period.

**Validates: Requirements 11.2**

#### Property 42: Date Range Filtering
*For any* analytics request with date range filter, all returned data should fall within the specified date range (inclusive).

**Validates: Requirements 11.5**

#### Property 43: Performance Comparison Accuracy
*For any* content performance comparison request, the system should return metrics for all specified content pieces, allowing side-by-side comparison.

**Validates: Requirements 11.6**

### Template Properties

#### Property 44: Template Categorization
*For any* template browsing request, templates should be organized by category, and each category should contain only templates belonging to that category.

**Validates: Requirements 12.1**

#### Property 45: Template Form Pre-population
*For any* template selection, the content generation form should be pre-populated with the template structure, including all sections and placeholders.

**Validates: Requirements 12.2**

#### Property 46: Required Input Prompting
*For any* template with required input fields, the system should prompt the user for those values before allowing content generation.

**Validates: Requirements 12.3**

#### Property 47: Template Validation and Storage
*For any* custom template creation, the system should validate the template structure (sections, variables, AI instructions) and only store valid templates.

**Validates: Requirements 12.5**

#### Property 48: Template Favorite Persistence
*For any* template marked as favorite, the user's profile should be updated to include that template in favorites, and subsequent profile retrievals should include it.

**Validates: Requirements 12.6**

### Asset Management Properties

#### Property 49: Asset Upload Validation
*For any* asset upload, the system should validate file type and size (max 50MB), rejecting invalid uploads before S3 storage.

**Validates: Requirements 13.1**

#### Property 50: Asset Unique Key Generation
*For any* valid asset upload, the system should generate a unique S3 key, and no two assets should have the same key.

**Validates: Requirements 13.2**

#### Property 51: Asset Search Accuracy
*For any* asset search by name or tag, all returned results should match the search criteria.

**Validates: Requirements 13.5**

#### Property 52: Asset-Content Relationship
*For any* asset associated with a content piece, the system should create a relationship record, and querying content should return associated assets.

**Validates: Requirements 13.7**

#### Property 53: Asset Deletion Protection
*For any* asset used in one or more content pieces, deletion attempts should be prevented, and the system should display the usage count.

**Validates: Requirements 13.8**

### Security Properties

#### Property 54: Rate Limit Enforcement
*For any* user making API requests, the system should enforce rate limits (100 requests per minute), and exceeding the limit should result in HTTP 429 responses.

**Validates: Requirements 14.1**

#### Property 55: JWT Validation on All Requests
*For any* API request, the system should validate the JWT token before processing, and invalid/expired tokens should result in HTTP 401 responses.

**Validates: Requirements 14.3, 14.4**

#### Property 56: Sensitive Data Encryption
*For any* sensitive data storage (OAuth tokens, passwords, API keys), the data should be encrypted using AWS KMS, and plaintext should never be stored.

**Validates: Requirements 14.6**

#### Property 57: Log Sanitization
*For any* API request logged to CloudWatch, sensitive data (passwords, tokens, API keys) should be excluded or redacted from the logs.

**Validates: Requirements 14.7**

### Error Handling Properties

#### Property 58: Error Logging Completeness
*For any* error that occurs in the system, detailed error information (message, stack trace, context) should be logged to CloudWatch.

**Validates: Requirements 4.7, 5.7, 10.7, 15.8**

#### Property 59: Retry Logic with Exponential Backoff
*For any* transient failure (network error, service timeout), the system should retry up to 3 times with exponential backoff before returning an error.

**Validates: Requirements 8.8, 15.6**

### Version Control Properties

#### Property 60: Version History Completeness
*For any* content piece with updates, viewing version history should return all versions in chronological order with timestamps and change summaries.

**Validates: Requirements 16.2**

#### Property 61: Version Comparison Diff
*For any* two versions of the same content, the comparison should highlight all differences between them (additions, deletions, modifications).

**Validates: Requirements 16.3**

#### Property 62: Version Restoration
*For any* version restoration operation, the system should create a new current version with the content from the selected historical version, and the restored content should match the historical version exactly.

**Validates: Requirements 16.4**

#### Property 63: Version Archival
*For any* content with more than 10 versions, the system should archive older versions beyond the 10 most recent.

**Validates: Requirements 16.5**

### Notification Properties

#### Property 64: In-App Notification Display
*For any* content generation completion, the system should display an in-app notification to the user.

**Validates: Requirements 17.5**

#### Property 65: Notification Preference Storage
*For any* notification preference update, the system should store the preferences in the database, and subsequent notifications should respect those preferences.

**Validates: Requirements 17.6**

#### Property 66: Notification Routing by Preference
*For any* user with email notifications disabled, the system should only display in-app notifications and not send emails.

**Validates: Requirements 17.7**

### Batch Operations Properties

#### Property 67: Batch Operation UI State
*For any* selection of multiple content pieces, the system should enable batch operation options (delete, schedule, tag update).

**Validates: Requirements 19.1**

#### Property 68: Batch Delete Atomicity
*For any* batch delete operation, all selected items should be marked as deleted, and the operation should either complete fully or fail with clear indication of which items failed.

**Validates: Requirements 19.2**

#### Property 69: Batch Schedule Creation
*For any* batch schedule operation, the system should create EventBridge rules for all selected items with the specified schedule time.

**Validates: Requirements 19.3**

#### Property 70: Batch Tag Update Consistency
*For any* batch tag update operation, all selected items should have their tags updated to the specified values.

**Validates: Requirements 19.4**

#### Property 71: Batch Operation Summary
*For any* completed batch operation, the system should display a summary showing successful and failed operations with reasons for failures.

**Validates: Requirements 19.6**

#### Property 72: Large Batch Async Processing
*For any* batch operation exceeding 100 items, the system should process them asynchronously using SQS, and the user should be notified upon completion.

**Validates: Requirements 19.7**

### Approval Workflow Properties

#### Property 73: Approval Requirement Enforcement
*For any* team with approval workflow enabled, content publishing should require admin approval, and direct publishing attempts should be blocked.

**Validates: Requirements 20.1**

#### Property 74: Approval Submission Status Update
*For any* content submitted for approval, the system should update the status to "pending" and prevent modifications until reviewed.

**Validates: Requirements 20.2**

#### Property 75: Approval Status Transition
*For any* admin approval action, the system should update content status to "approved" and allow publishing, or update to "rejected" with reason.

**Validates: Requirements 20.4, 20.5**

#### Property 76: Direct Publishing Without Workflow
*For any* team with approval workflow disabled, content should be publishable directly without approval steps.

**Validates: Requirements 20.7**

