# ContentCraft AI - Setup Guide

## Project Overview
**ContentCraft AI** is an intelligent content creation and management platform for the **AI for Media, Content & Digital Experiences** track of the AI for Bharat hackathon.

## Architecture
- **Frontend:** React + Vite + TypeScript hosted on S3 + CloudFront
- **Backend:** AWS Lambda (Node.js/Python) + API Gateway (REST + WebSocket)
- **Auth:** AWS Cognito with social login support
- **Database:** DynamoDB (serverless NoSQL) + ElastiCache (Redis)
- **AI/ML:** AWS Bedrock (Claude), Rekognition, Comprehend, Translate
- **Infrastructure:** AWS CDK (TypeScript)

## Prerequisites
- AWS Account with appropriate permissions
- Node.js 20.x
- Python 3.11
- AWS CLI configured
- AWS CDK CLI installed: `npm install -g aws-cdk`

## Quick Start

### 1. Clone and Install Dependencies
```bash
# Install CDK dependencies
cd cdk
npm install

# Install Lambda dependencies
cd ../lambda
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 2. Configure Environment Variables
```bash
# Create .env file in cdk directory
cd cdk
cat > .env << EOF
ENVIRONMENT=dev
DOMAIN_NAME=app.contentcraft.ai
ROOT_DOMAIN=contentcraft.ai
CERTIFICATE_ARN=arn:aws:acm:us-east-1:ACCOUNT:certificate/CERT_ID
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
EOF
```

### 3. Bootstrap CDK (First Time Only)
```bash
cd cdk
cdk bootstrap aws://ACCOUNT-NUMBER/us-east-1
```

### 4. Deploy Infrastructure
```bash
# Deploy all stacks
cd cdk
cdk deploy --all

# Or deploy specific stacks
cdk deploy ContentCraft-Database
cdk deploy ContentCraft-Auth
cdk deploy ContentCraft-API
cdk deploy ContentCraft-WebSocket
cdk deploy ContentCraft-Frontend
```

### 5. Configure Frontend
```bash
# Create frontend .env file
cd frontend
cat > .env << EOF
VITE_API_URL=https://your-api-id.execute-api.us-east-1.amazonaws.com/prod
VITE_WEBSOCKET_URL=wss://your-ws-id.execute-api.us-east-1.amazonaws.com/prod
VITE_USER_POOL_ID=us-east-1_XXXXXXXXX
VITE_USER_POOL_CLIENT_ID=your-client-id
VITE_IDENTITY_POOL_ID=us-east-1:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
VITE_AWS_REGION=us-east-1
VITE_COGNITO_DOMAIN=your-domain.auth.us-east-1.amazoncognito.com
EOF
```

### 6. Run Frontend Locally
```bash
cd frontend
npm run dev
# Open http://localhost:5173
```

### 7. Build and Deploy Frontend
```bash
cd frontend
npm run build

# Deploy to S3 (CDK handles this automatically)
cd ../cdk
cdk deploy ContentCraft-Frontend
```

## Project Structure
```
.
├── cdk/                      # AWS CDK infrastructure
│   ├── bin/
│   │   └── app.ts           # CDK app entry point
│   ├── lib/
│   │   └── stacks/          # CDK stack definitions
│   └── package.json
├── lambda/                   # Lambda function code
│   ├── content/             # Content management
│   ├── ai/                  # AI generation
│   ├── websocket/           # WebSocket handlers
│   └── social/              # Social media integration
├── frontend/                 # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── config/
│   ├── vite.config.ts
│   └── package.json
├── requirements.md           # Project requirements
├── design.md                 # Technical design document
└── README.md                 # Project overview
```

## Key Features
1. **AI Content Generation** - Text, images, video scripts using AWS Bedrock
2. **Content Repurposing** - Transform content across platforms (blog → social → video)
3. **Smart Scheduling** - AI-powered optimal posting time recommendations
4. **Brand Voice Engine** - Maintain consistent brand voice across all content
5. **Real-time Collaboration** - WebSocket-based live editing
6. **Multi-platform Publishing** - Instagram, Twitter, LinkedIn, Facebook, YouTube
7. **Analytics Dashboard** - Performance tracking and insights
8. **Multilingual Support** - 22+ Indian languages via AWS Translate

## Development Workflow

### Local Development
```bash
# Run frontend with hot reload
cd frontend
npm run dev

# Test Lambda functions locally (using SAM)
cd lambda
sam local start-api

# Run tests
npm test
```

### Deployment
```bash
# Deploy infrastructure changes
cd cdk
cdk diff                    # Preview changes
cdk deploy --all           # Deploy all stacks

# Deploy frontend only
cd frontend
npm run build
cd ../cdk
cdk deploy ContentCraft-Frontend
```

### Monitoring
```bash
# View CloudWatch logs
aws logs tail /aws/lambda/ContentCraft-CreateContent --follow

# Check API Gateway metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApiGateway \
  --metric-name Count \
  --dimensions Name=ApiName,Value=ContentCraftAPI \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Sum
```

## Cost Estimates
- **Development:** $50-100/month
- **Production (10K users):** $330-600/month
- **Production (50K users):** $800-1,300/month

## Security Best Practices
1. Enable MFA for AWS root account
2. Use IAM roles with least privilege
3. Enable CloudTrail for audit logging
4. Implement WAF rules for API Gateway
5. Use Secrets Manager for sensitive data
6. Enable encryption at rest and in transit
7. Regular security audits and updates

## Troubleshooting

### CDK Deployment Issues
```bash
# Clear CDK cache
rm -rf cdk.out

# Re-synthesize
cdk synth

# Check for errors
cdk doctor
```

### Lambda Function Errors
```bash
# View recent logs
aws logs tail /aws/lambda/FUNCTION_NAME --follow

# Invoke function directly
aws lambda invoke \
  --function-name ContentCraft-CreateContent \
  --payload '{"body": "{\"title\": \"test\"}"}' \
  response.json
```

### Frontend Build Issues
```bash
# Clear cache
rm -rf node_modules dist
npm install
npm run build
```

## Next Steps
1. Review `requirements.md` for detailed feature specifications
2. Review `design.md` for technical architecture
3. Set up AWS account and configure credentials
4. Deploy infrastructure using CDK
5. Configure social media API credentials
6. Test core features locally
7. Deploy to production
8. Create presentation deck for hackathon submission

## Resources
- [AWS CDK Documentation](https://docs.aws.amazon.com/cdk/)
- [AWS Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [React + Vite Documentation](https://vitejs.dev/)
- [AWS Amplify Auth](https://docs.amplify.aws/react/build-a-backend/auth/)

## Support
For questions or issues, refer to the design document or AWS documentation.

## License
MIT License - See LICENSE file for details
