# Project Structure

## Root Directory

```
.
├── cdk/                    # AWS CDK infrastructure code
├── lambda/                 # Lambda function implementations
├── frontend/               # React web application
├── requirements.md         # Product requirements document
├── design.md              # Technical design document
├── README.md              # Project overview
└── SETUP.md               # Setup and deployment guide
```

## CDK Infrastructure (`cdk/`)

```
cdk/
├── bin/
│   └── app.ts             # CDK app entry point, stack orchestration
├── lib/
│   ├── stacks/            # Individual CDK stacks
│   │   ├── frontend-stack.ts      # S3 + CloudFront
│   │   ├── auth-stack.ts          # Cognito
│   │   ├── api-stack.ts           # API Gateway + Lambda
│   │   ├── websocket-stack.ts     # WebSocket API
│   │   ├── database-stack.ts      # DynamoDB + ElastiCache
│   │   ├── storage-stack.ts       # S3 buckets
│   │   ├── ai-stack.ts            # Bedrock, SageMaker
│   │   └── monitoring-stack.ts    # CloudWatch, X-Ray
│   ├── constructs/        # Reusable CDK constructs
│   └── config/            # Environment-specific configs
├── cdk.json               # CDK configuration
└── package.json
```

## Lambda Functions (`lambda/`)

```
lambda/
├── content/               # Content CRUD operations
│   ├── create.ts
│   ├── update.ts
│   ├── delete.ts
│   └── list.ts
├── ai/                    # AI generation (Python)
│   ├── generate-text.py
│   ├── generate-image.py
│   └── repurpose.py
├── websocket/             # Real-time collaboration
│   ├── connect.ts
│   ├── disconnect.ts
│   └── message.ts
├── social/                # Social media integration
│   ├── publish.ts
│   └── analytics.ts
└── shared/                # Shared utilities
    ├── dynamodb.ts
    ├── s3.ts
    └── auth.ts
```

## Frontend Application (`frontend/`)

```
frontend/
├── src/
│   ├── components/        # React components
│   ├── pages/             # Page components
│   ├── hooks/             # Custom React hooks
│   ├── config/            # Configuration files
│   ├── services/          # API service layer
│   ├── store/             # State management (Zustand)
│   └── utils/             # Utility functions
├── public/                # Static assets
├── index.html
├── vite.config.ts         # Vite configuration
└── package.json
```

## Key Conventions

- **Stack Dependencies**: Database → Auth → API → Frontend
- **Lambda Naming**: `{service}-{action}` (e.g., `content-create`)
- **DynamoDB Design**: Single-table design with PK/SK pattern, GSIs for queries
- **Environment Variables**: Stored in CDK stacks, passed to Lambda functions
- **Shared Code**: Lambda layers for common dependencies
- **Testing**: Co-located with source files using `.test.ts` suffix
- **Configuration**: Environment-specific configs in `cdk/lib/config/`

## Important Files

- `cdk.json`: CDK configuration and feature flags
- `requirements.md`: Complete product requirements and user stories
- `design.md`: Detailed technical architecture (3000+ lines)
- `SETUP.md`: Step-by-step deployment instructions
