# Zone-Logic-Project
Hackathon submission
# ContentCraft AI

> Intelligent Multi-Format Content Creation & Management Platform

[![AI for Bharat Hackathon](https://img.shields.io/badge/AI%20for%20Bharat-Hackathon-orange)](https://aiforBharat.org)
[![AWS Serverless](https://img.shields.io/badge/AWS-Serverless-yellow)](https://aws.amazon.com/serverless/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**ContentCraft AI** is an AI-powered content creation and management platform built for the **AI for Bharat hackathon** under the "AI for Media, Content & Digital Experiences" track. It empowers content creators, digital marketers, and small businesses in India to transform their content workflows through intelligent automation.

## 🎯 Problem Statement

Content creators and digital marketers face significant challenges:
- ⏰ Time-consuming content creation across multiple platforms
- 🎨 Difficulty maintaining consistent brand voice and quality
- 📊 Lack of data-driven insights for content optimization
- 🔄 Manual content repurposing for different channels
- 🌐 Limited resources for multilingual and regional content
- 📅 Inefficient content planning and scheduling workflows

## ✨ Key Features

### 🤖 AI Content Generation Studio
- **Text Generation**: Blog posts, social media captions, email copy, ad copy
- **Image Generation**: AI-generated visuals using Stable Diffusion
- **Multi-format Support**: Short-form, long-form, platform-specific content
- **Brand Voice Engine**: Maintain consistent tone and style across all content

### 🔄 Intelligent Content Repurposing
- One-click transformation: Blog → Twitter thread → LinkedIn post → Instagram carousel
- Platform-specific optimization (character limits, hashtags, formatting)
- Automatic content summarization and expansion
- Preserve brand voice across all formats

### 📅 Smart Content Scheduler
- AI-powered optimal posting time recommendations
- Multi-platform scheduling (Twitter, LinkedIn, Instagram, Facebook, YouTube)
- Content calendar with drag-and-drop interface
- Automated queue management with EventBridge

### 🌍 Multilingual Support
- Support for 22+ Indian languages (Hindi, Tamil, Telugu, Bengali, Marathi, etc.)
- AWS Translate integration with cultural context awareness
- Native content generation (not just translation)
- Regional trend and festival integration

### 📊 Performance Analytics
- Real-time engagement tracking across platforms
- AI-driven content performance predictions
- Audience sentiment analysis
- Actionable insights and optimization suggestions

### 👥 Team Collaboration
- Role-based access control (Admin, Editor, Viewer)
- Team workspaces with shared brand voice
- Approval workflows for content review
- Real-time collaborative editing via WebSocket

## 🏗️ Architecture

**Serverless-First AWS Architecture** managed entirely through AWS CDK (TypeScript)

```
Frontend (React + Vite)
    ↓
CloudFront CDN + S3
    ↓
API Gateway (REST + WebSocket)
    ↓
Lambda Functions (Node.js 20.x + Python 3.11)
    ↓
┌─────────────┬──────────────┬─────────────┐
│  DynamoDB   │ ElastiCache  │     S3      │
│ (NoSQL DB)  │   (Redis)    │  (Storage)  │
└─────────────┴──────────────┴─────────────┘
    ↓
┌─────────────────────────────────────────┐
│  AI Services: Bedrock (Claude 3, SD),   │
│  OpenAI GPT-4, AWS Translate, Polly    │
└─────────────────────────────────────────┘
```

## 🛠️ Technology Stack

### Frontend
- **Framework**: React 18 + Vite + TypeScript
- **UI**: Tailwind CSS + shadcn/ui components
- **State**: Zustand + TanStack Query (React Query)
- **Editor**: TipTap (ProseMirror-based rich text)
- **Auth**: AWS Amplify Auth (Cognito integration)

### Backend
- **Runtime**: Node.js 20.x (primary), Python 3.11 (AI/ML)
- **API**: AWS API Gateway (REST + WebSocket)
- **Auth**: AWS Cognito User Pools + Identity Pools
- **Database**: DynamoDB (single-table design with GSIs)
- **Cache**: ElastiCache Serverless (Redis)
- **Storage**: S3 with lifecycle policies
- **Queue/Events**: SQS + EventBridge

### AI/ML Stack
- **Text Generation**: AWS Bedrock (Claude 3, Titan), OpenAI GPT-4
- **Image Generation**: AWS Bedrock (Stable Diffusion), DALL-E 3
- **Translation**: AWS Translate (22+ Indian languages)
- **NLP**: AWS Comprehend
- **Voice**: AWS Polly (text-to-speech)

### Infrastructure
- **IaC**: AWS CDK v2 (TypeScript)
- **Monitoring**: CloudWatch, X-Ray
- **Security**: WAF, Shield, Secrets Manager
- **CI/CD**: CodePipeline + CodeBuild + GitHub

## 📁 Project Structure

```
.
├── cdk/                           # AWS CDK infrastructure code
│   ├── bin/app.ts                # CDK app entry point
│   ├── lib/stacks/               # CDK stacks (Auth, API, Database, etc.)
│   └── lib/constructs/           # Reusable CDK constructs
├── lambda/                        # Lambda function implementations
│   ├── content/                  # Content CRUD operations
│   ├── ai/                       # AI generation (Python)
│   ├── social/                   # Social media integration
│   └── shared/                   # Shared utilities
├── frontend/                      # React web application
│   ├── src/components/           # React components
│   ├── src/pages/                # Page components
│   ├── src/services/             # API service layer
│   └── src/store/                # State management (Zustand)
├── .kiro/specs/contentcraft-ai-mvp/  # Complete MVP specification
│   ├── requirements.md           # Product requirements (20 requirements)
│   ├── design.md                 # Technical design (3000+ lines)
│   └── tasks.md                  # Implementation tasks (150+ tasks)
├── requirements.md                # High-level requirements
├── design.md                      # High-level design
├── README.md                      # This file
└── SETUP.md                       # Setup and deployment guide
```

## 🚀 Quick Start

### Prerequisites

- Node.js 20.x or later
- Python 3.11 or later
- AWS CLI configured with appropriate credentials
- AWS CDK CLI (`npm install -g aws-cdk`)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/contentcraft-ai.git
   cd contentcraft-ai
   ```

2. **Install dependencies**
   ```bash
   # CDK infrastructure
   cd cdk
   npm install
   
   # Lambda functions
   cd ../lambda
   npm install
   
   # Frontend
   cd ../frontend
   npm install
   ```

3. **Configure environment variables**
   ```bash
   # Copy example env file
   cp .env.example .env
   
   # Edit .env with your configuration
   # - AWS region
   # - OpenAI API key
   # - Google OAuth credentials
   # - Domain name (optional)
   ```

4. **Bootstrap AWS CDK** (first time only)
   ```bash
   cd cdk
   cdk bootstrap
   ```

5. **Deploy infrastructure**
   ```bash
   # Preview changes
   cdk synth
   cdk diff
   
   # Deploy all stacks
   cdk deploy --all
   ```

6. **Start frontend development server**
   ```bash
   cd frontend
   npm run dev
   ```

Visit `http://localhost:5173` to see the application.

## 📖 Documentation

- **[Requirements Document](requirements.md)** - High-level product requirements
- **[Design Document](design.md)** - High-level technical architecture
- **[MVP Specification](.kiro/specs/contentcraft-ai-mvp/)** - Complete MVP spec with detailed requirements, design, and tasks
- **[Setup Guide](SETUP.md)** - Detailed setup and deployment instructions
- **[API Documentation](docs/API.md)** - REST API endpoints and WebSocket events
- **[Contributing Guide](CONTRIBUTING.md)** - How to contribute to the project

## 🎯 Success Metrics

### User Engagement
- **Target**: 5,000+ beta users within 3 months
- **Content Creation**: 100,000+ content pieces in first 6 months
- **Retention**: 75% monthly retention rate
- **Session Duration**: Average 25 minutes per session

### Content Quality & Efficiency
- **Time Savings**: 70% reduction in content creation time
- **Brand Consistency**: 85% brand voice match score
- **Engagement**: 40% increase in social media engagement
- **Approval Rate**: 80% AI-generated content used with minimal edits

### Technical Performance
- **Uptime**: 99.9% platform availability
- **Response Time**: < 5 seconds for text generation, < 10 seconds for images
- **Scalability**: Support 50,000+ concurrent users
- **Languages**: 15+ Indian languages at launch

## 🧪 Testing

```bash
# Run all tests
npm test

# Run unit tests
npm run test:unit

# Run integration tests
npm run test:integration

# Run property-based tests
npm run test:property

# Run with coverage
npm run test:coverage
```

## 🚢 Deployment

### Development
```bash
cd cdk
cdk deploy --all --profile dev
```

### Staging
```bash
cd cdk
cdk deploy --all --profile staging --context env=staging
```

### Production
```bash
cd cdk
cdk deploy --all --profile prod --context env=production
```

## 🔒 Security

- **Authentication**: AWS Cognito with JWT tokens
- **Authorization**: IAM roles with least-privilege permissions
- **Encryption**: Data encrypted at rest (KMS) and in transit (TLS 1.2+)
- **API Security**: Rate limiting, CORS, input validation
- **Secrets Management**: AWS Secrets Manager for API keys
- **Compliance**: GDPR and Indian data protection standards

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

**Zone Logic Team** - AI for Bharat Hackathon 2024

- Project Lead: [Your Name]
- Backend Developer: [Name]
- Frontend Developer: [Name]
- AI/ML Engineer: [Name]
- DevOps Engineer: [Name]

## 🙏 Acknowledgments

- **AI for Bharat** for organizing the hackathon
- **AWS** for providing serverless infrastructure
- **OpenAI** and **Anthropic** for AI models
- Open source community for amazing tools and libraries

## 📞 Contact

- **Email**: team@contentcraft.ai
- **Website**: https://contentcraft.ai
- **Twitter**: [@ContentCraftAI](https://twitter.com/ContentCraftAI)
- **LinkedIn**: [ContentCraft AI](https://linkedin.com/company/contentcraft-ai)

## 🗺️ Roadmap

### Phase 1 (MVP - Months 1-6)
- ✅ Core content generation (text + images)
- ✅ Content repurposing engine
- ✅ Basic scheduling and social integration
- ✅ Multilingual support (15+ languages)
- ✅ Team collaboration features

### Phase 2 (Months 7-12)
- 🔄 AI video editing and production
- 🔄 Podcast creation and distribution
- 🔄 Advanced analytics with predictive insights
- 🔄 White-label solution for agencies
- 🔄 API for third-party integrations

### Phase 3 (Year 2+)
- 📋 AR/VR content creation tools
- 📋 Live streaming integration
- 📋 AI-powered influencer matching
- 📋 Blockchain-based content authentication
- 📋 Voice and video cloning

---

**Built with ❤️ for the AI for Bharat Hackathon 2024**
