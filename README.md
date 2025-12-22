# InvestWise

A modern, privacy-focused desktop investment portfolio tracker with local data storage.

![Screenshot](public/screenshot.webp)

## What is InvestWise?

Think of InvestWise as your personal financial diary that lives only on your computer. If you have stocks, mutual funds, ETFs, or any investments scattered across different brokers, this app helps you see everything in one place. You can track how much money you've made (or lost), see pretty charts of your progress, and plan your financial goals - all without sending your sensitive financial data to any company's servers. It's like having a smart spreadsheet that actually understands investments, but way easier to use and completely private.

## Overview

InvestWise is a beautiful and functional investment tracking application that keeps all your financial data local. No subscriptions, no cloud dependencies - just a powerful tool for managing your wealth.

## ✨ Key Features

- **📊 Portfolio Tracking** - Track investments across multiple accounts and asset types
- **📈 Performance Analytics** - Detailed performance metrics and historical analysis
- **💰 Activity Management** - Import and manage all trading activities
- **🎯 Goal Planning** - Set and track financial goals with allocation management
- **🔒 Local Data** - All data stored locally with no cloud dependencies
- **🧩 Extensible** - Powerful addon system for custom functionality
- **🌍 Multi-Currency** - Support for multiple currencies with exchange rate management
- **📱 Cross-Platform** - Available on Windows, macOS, and Linux

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/)
- [Rust](https://www.rust-lang.org/)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/investwise.git
cd investwise

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

### Running Modes

| Mode | Command | Description |
|------|---------|-------------|
| Frontend Only | `pnpm dev` | Vite dev server at localhost:1420 |
| Full Web Mode | `pnpm run dev:web` | Frontend + Axum backend |
| Desktop App | `pnpm tauri dev` | Native desktop application |
| Production Build | `pnpm tauri build` | Build for distribution |

## 📖 Documentation

### Core Documentation

- [Activity Types](docs/activities/activity-types.md) - Supported activity types and fields
- [Roadmap](ROADMAP.md) - Future plans and development roadmap

### Addon Development

- [Addon Documentation Hub](docs/addons/index.md) - Main entry point
- [Getting Started](docs/addons/addon-getting-started.md) - Start building addons
- [API Reference](docs/addons/addon-api-reference.md) - Complete API documentation
- [Architecture](docs/addons/addon-architecture.md) - Design patterns and best practices

## 🧩 Addon System

InvestWise features a powerful addon system for extending functionality:

```bash
# Create a new addon
npx @wealthfolio/addon-dev-tools create my-addon
cd my-addon
npm install

# Start development
npm run dev:server
```

### Addon Features

- 🎨 **UI Integration** - Add custom pages and navigation
- 📊 **Data Access** - Full access to portfolio and market data
- 📡 **Real-time Events** - React to portfolio updates
- 🔐 **Secure Storage** - Store API keys securely
- ⚡ **Hot Reload** - Seamless development experience

## 🛠️ Technology Stack

### Frontend
- React 19
- TypeScript
- Tailwind CSS v4
- TanStack Query
- Recharts

### Backend
- Rust
- Tauri (Desktop)
- Axum (Web Server)
- SQLite + Diesel ORM

### Development
- Vite
- pnpm
- ESLint + Prettier

## 📁 Project Structure

```
├── src/                    # React frontend application
│   ├── components/         # UI components
│   ├── pages/              # Application pages
│   ├── hooks/              # Custom React hooks
│   ├── addons/             # Addon system
│   └── lib/                # Utilities
├── src-core/               # Rust business logic
├── src-tauri/              # Tauri desktop app
├── src-server/             # Axum web server
├── packages/               # Shared packages
│   ├── addon-sdk/          # Addon SDK
│   ├── addon-dev-tools/    # Development tools
│   └── ui/                 # Shared UI components
├── addons/                 # Example addons
└── docs/                   # Documentation
```

## 🔐 Security & Privacy

### Local Data Storage
All financial data is stored locally using SQLite:
- Portfolio holdings and performance
- Trading activities and transactions
- Account information and settings

### Secure Secrets
API credentials are stored using the OS keyring:
- Never written to disk or config files
- Encrypted storage for sensitive data
- Addon-scoped secret management

## ⚙️ Configuration

### Environment Variables

Create a `.env.web` file for web mode configuration:

```bash
WF_LISTEN_ADDR=0.0.0.0:8080
WF_DB_PATH=./db/app.db
WF_SECRET_KEY=<your-secret-key>
WF_CORS_ALLOW_ORIGINS=http://localhost:1420
```

Generate a secret key:
```bash
openssl rand -base64 32
```

## 🐳 Docker

```bash
# Build image
docker build -t investwise .

# Run container
docker run -d \
  --name investwise \
  -e WF_LISTEN_ADDR=0.0.0.0:8088 \
  -e WF_DB_PATH=/data/app.db \
  -p 8088:8088 \
  -v "$(pwd)/data:/data" \
  investwise
```

Access at `http://localhost:8088`

## 🧪 Testing

```bash
# Run tests
pnpm test

# Watch mode
pnpm test:watch

# Coverage report
pnpm test:coverage
```

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for detailed guidelines.

## 📝 License

This project is licensed under the AGPL-3.0 License - see the [LICENSE](LICENSE) file for details.

---

**Enjoy tracking your investments with InvestWise!** 🚀
