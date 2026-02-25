# The Open Archive

A commercial AI-powered database agent that transforms natural language queries into SQL and executes them securely on your database.

## 🚀 Features

- **Natural Language to SQL**: Convert plain English questions into optimized SQL queries
- **Multi-LLM Support**: Ollama (offline) + OpenAI (cloud) integration
- **Enterprise Security**: Role-based access, audit logs, SQL injection prevention
- **Advanced Dashboard**: Real-time analytics, schema explorer, query history
- **Commercial Licensing**: Feature tiers, machine binding, expiration control
- **Easy Deployment**: Docker, Windows installer, Linux bundles

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React UI      │    │   FastAPI       │    │   Database      │
│   Dashboard     │◄──►│   Backend       │◄──►│   (Tant/SQL)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │   LLM Engine    │
                       │ (Ollama/OpenAI) │
                       └─────────────────┘
```

## 📦 Quick Start

### Docker Deployment (Recommended)

```bash
git clone <repository>
cd the-open-archive
cp .env.example .env
# Edit .env with your database credentials
docker-compose up -d
```

### Manual Installation

See [Installation Guide](docs/installation.md) for detailed setup instructions.

## 🔐 Security Features

- Encrypted database credentials
- Role-based permissions (Super Admin, Admin, Analyst, Viewer)
- SQL injection prevention
- Audit logging and activity tracking
- Confirmation required for destructive queries

## 💼 License Tiers

- **Basic**: Core AI querying functionality
- **Pro**: Advanced analytics + multi-database support  
- **Enterprise**: White-label + priority support + custom features

## 📚 Documentation

- [Installation Guide](docs/installation.md)
- [API Documentation](docs/api.md)
- [Security Guide](docs/security.md)
- [License Management](docs/licensing.md)

## 🤝 Support

For enterprise support and custom deployments, contact support@theopenarchive.com

---
© 2026 The Open Archive. All rights reserved.
# The-Open-Database
