# Technology Stack

## Architecture

**AWS Serverless** architecture managed entirely through **AWS CDK (TypeScript)**

## Frontend

- **Framework**: React 18 + Vite + TypeScript
- **UI**: Tailwind CSS + shadcn/ui components
- **State**: Zustand + TanStack Query (React Query)
- **Editor**: TipTap (ProseMirror-based rich text)
- **Auth**: AWS Amplify Auth (Cognito integration)
- **Hosting**: S3 + CloudFront CDN with Route53

## Backend

- **Runtime**: Node.js 20.x (primary), Python 3.11 (AI/ML)
- **API**: AWS API Gateway (REST + WebSocket)
- **Compute**: AWS Lambda functions
- **Auth**: AWS Cognito User Pools + Identity Pools
- **Database**: DynamoDB (single-table design with GSIs)
- **Cache**: ElastiCache Serverless (Redis)
- **Storage**: S3 with lifecycle policies
- **Queue**: SQS (Standard + FIFO)
- **Events**: EventBridge for scheduling

## AI/ML Stack

- **Text Generation**: AWS Bedrock (Claude 3, Titan), OpenAI GPT-4
- **Image Generation**: AWS Bedrock (Stable Diffusion), DALL-E 3
- **Image Analysis**: AWS Rekognition
- **NLP**: AWS Comprehend
- **Translation**: AWS Translate
- **Voice**: AWS Polly (text-to-speech)
- **Custom Models**: SageMaker Serverless Inference

## Infrastructure as Code

- **Tool**: AWS CDK v2 (TypeScript)
- **Stacks**: Frontend, Auth, Database, Storage, API, WebSocket, Monitoring
- **Deployment**: CodePipeline + CodeBuild + GitHub

## Monitoring & Operations

- **Logs**: CloudWatch Logs + Insights
- **Tracing**: AWS X-Ray
- **Metrics**: CloudWatch Metrics + Dashboards
- **Security**: WAF + Shield + Secrets Manager
- **Alarms**: CloudWatch Alarms + SNS

## Common Commands

### CDK Deployment
```bash
cd cdk
npm install
cdk bootstrap  # First time only
cdk synth      # Preview CloudFormation
cdk diff       # Show changes
cdk deploy --all  # Deploy all stacks
```

### Frontend Development
```bash
cd frontend
npm install
npm run dev    # Start dev server (localhost:5173)
npm run build  # Production build
```

### Lambda Development
```bash
cd lambda
npm install
npm test       # Run tests
```

### View Logs
```bash
aws logs tail /aws/lambda/FUNCTION_NAME --follow
```

## Code Style

- **TypeScript**: Strict mode enabled, explicit types preferred
- **Formatting**: Prettier with 2-space indentation
- **Linting**: ESLint with recommended rules
- **Naming**: camelCase for variables/functions, PascalCase for classes/components
- **Async**: Use async/await over promises, handle errors explicitly
