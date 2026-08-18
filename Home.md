
# ### # # 🚀 Welcome to the Sthlm-AI-agentcofounder Wiki!

## > An open-source, multi-agent AI system for autonomous startup execution. Built at the Stockholm AI Hackathon 2026.

---

**## 📋 Table of Contents**

- [About AgentCofounder](#about-agentcofounder)
- [Key Features](#key-features)
- [Quick Start](#quick-start)
- [Project Architecture](#project-architecture)
- [Technology Stack](#technology-stack)
- [Directory Structure](#directory-structure)
- [Core Concepts](#core-concepts)
- [Development Guide](#development-guide)
- [Testing & Quality](#testing--quality)
- [Contributing](#contributing)
- [Resources](#resources)

---

**## 💡 About AgentCofounder**

**AgentCofounder** is an innovative multi-agent AI system designed to autonomously execute all critical functions of a startup, from ideation to execution. Starting with a raw business idea, the system orchestrates specialized AI agents to handle:

- **Product Development** - Concept refinement, architecture design, and implementation
- **MVP Building** - Rapid prototyping and feature prioritization using the MVP Builder agent
- **Marketing Strategy** - Go-to-market planning and positioning
- **Sales Execution** - Customer outreach and conversion strategies
- **Financial Management** - Bookkeeping, budgeting, and financial forecasting

**### Vision**
Transform how startups are built by removing barriers to execution through autonomous, intelligent agent coordination.

---

**## ✨ Key Features**

**### 🤖 Multi-Agent Architecture**
- **Google Jules** - Principal engineering agent responsible for technical architecture and code implementation
- **MVP Builder** - Specialized agent for rapid product development and prototyping
- **Organizer Agent** - Coordinates workflows and manages project progression
- Additional specialized agents for marketing, sales, and finance domains

**### 🔄 Deterministic & Idempotent Operations**
- Explicit boundaries over implicit "magic"
- Reproducible builds and deployments
- Clear state management and error handling

**### 📦 Production-Ready TypeScript**
- Strict type checking enabled
- Comprehensive test coverage with Vitest
- Modern ES modules and build tooling

**### 🛠️ Developer-Friendly**
- Well-documented code structure
- Clear operational boundaries
- Extensive test suites for all components

---

**## 🚀 Quick Start**

**### Prerequisites**
- Node.js (v18 or higher)
- npm v9+

**### Installation**

```bash
# Clone the repository
git clone https://github.com/Pelle-AI/Sthlm-AI-agentcofounder.git
cd Sthlm-AI-agentcofounder

# Install root dependencies
npm install

# Install dependencies for specific sub-projects
cd solution && npm install
cd ../app-template && npm install

**Running Tests**

# Test root project
npm run test

# Test solution subdirectory
cd solution && npm run test

# Test app-template
cd app-template && npm run test

Type Checking

npx tsc --noEmit

**🏗️ Project Architecture**

AgentCofounder
├── Root Project (orchestration & core logic)
├── /solution (main business logic & agents)
│   ├── MVP Builder Agent
│   ├── Processing pipeline
│   └── Skill definitions
├── /app-template (React + TypeScript frontend)
│   └── Vite-powered development
└── /contract-public (output schemas & validation)

**Agent Execution Flow**

User Prompt
    ↓
Google Jules (Technical Agent)
    ↓
Specialized Agents (MVP Builder, Organizer, etc.)
    ↓
Processing & Validation
    ↓
Output Generation & Verification
    ↓
Deliverables


**🛠️ Technology Stack**

Core Runtime & Language
Node.js - JavaScript runtime environment
TypeScript - Strict type checking (strict: true)
ESM - Modern ES modules
Development & Build
Vite - Next-generation build tool & dev server
Vitest - Unit testing framework
TSConfig - Strict TypeScript configuration
Frontend
React 18+ - UI component framework
TypeScript React (TSX) - Type-safe components
Package Management
npm - Official Node.js package manager
⚠️ Do NOT use pnpm, yarn, bun, or uv
Code Quality
Strict TypeScript compilation
Comprehensive unit tests
Test coverage for all utilities

**📁 Directory Structure**

Sthlm-AI-agentcofounder/
├── AGENTS.md                    # Strategic agent instructions
├── README.md                    # Project overview
├── package.json                 # Root dependencies
├── tsconfig.json                # TypeScript configuration
├── vitest.config.ts             # Testing configuration
│
├── src/                         # Core utilities
│   ├── types.ts                 # Shared type definitions
│   ├── result.ts                # Result handling
│   ├── process-tree.ts          # Tree processing logic
│   ├── validate-result.ts       # Result validation
│   ├── run-challenge.ts         # Challenge execution
│   ├── usage.ts                 # Usage tracking
│   ├── prepare-output.ts        # Output preparation
│   ├── verify-app.ts            # App verification
│   └── port-owner.ts            # Port management
│
├── test/                        # Root-level tests
│   ├── process-tree.test.ts
│   ├── result.test.ts
│   ├── validate-result.test.ts
│   └── [more tests...]
│
├── solution/                    # Main application
│   ├── system-prompt.md         # AI system prompt
│   ├── package.json             # Solution dependencies
│   ├── skills/
│   │   └── mvp-builder/
│   │       ├── SKILL.md         # MVP Builder documentation
│   │       └── system-prompt.md
│   └── extensions/
│       └── protected-paths.ts   # Security rules
│
├── app-template/                # React frontend
│   ├── package.json
│   ├── vite.config.ts
│   ├── vitest.config.ts
│   ├── tsconfig.json
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       └── styles.css
│
├── docs/                        # Documentation
│   └── organizer-checklist.md   # Task management guide
│
├── contract-public/             # Output contracts & schemas
│   ├── result.schema.json
│   ├── development-idea.txt
│   ├── journeys.md
│   └── tests/
│
├── artifacts/                   # Generated outputs
└── output/                      # Final deliverables

**🔑 Core Concepts**

Result Pattern
All operations follow a consistent Result<T> pattern for error handling:

interface Result<T> {
  success: boolean;
  data?: T;
  error?: string;
}

**Agent Boundaries**

Deterministic execution - Same inputs → Same outputs
Explicit dependencies - No hidden state or side effects
Clear error handling - Structured error reporting
Idempotency
Operations can be safely re-executed without adverse effects.

**📚 Development Guide**

Before You Code:
Read AGENTS.md for operational guidelines
Review the specific skill documentation if working on agent features
Check existing tests to understand patterns
Making Changes
Navigate to the correct directory (solution, app-template, or root)
Make your changes following TypeScript best practices
Run tests: npm run test or npx vitest run
Verify type safety: npx tsc --noEmit
Commit using Conventional Commits

**Important Rules**

✅ Always run tests before committing
✅ Maintain strict TypeScript typing
✅ Document public APIs with JSDoc
❌ Never add undeclared dependencies without approval
❌ Never modify workflows or CI configuration without authorization
❌ Never expose API keys or secrets in code

**✅ Testing & Quality**

Running Tests

# All tests in current directory
npm run test

# Watch mode
npx vitest

# Run with coverage
npx vitest --coverage

**Code Quality Checklist**

 TypeScript compiles without errors
 All tests pass
 No any types without justification
 Functions have JSDoc comments
 Commit messages follow Conventional Commits

**🤝 Contributing**

We follow the Conventional Commits specification for all changes:

<type>(<scope>): <subject>

feat(solution): add new agent capability
fix(app-template): resolve routing issue
docs(wiki): update installation guide
test(src): improve validation coverage

**Scope Examples**

solution - Main application logic
app-template - Frontend application
src - Core utilities
wiki - Documentation
Before Creating a PR
Ensure all tests pass
Run TypeScript type check
Keep PR scope focused on a single feature/fix
Update documentation if needed

**📖 Resources**

Key Documentation Files
AGENTS.md - Agent system guidelines
solution/system-prompt.md - Agent system prompt
docs/organizer-checklist.md - Workflow management
contract-public/ - Output schemas
Learn More
[Vitest Documentation](https://vitest.dev/)
[TypeScript Handbook](https://www.typescriptlang.org/docs/)
[Vite Guide](https://vitejs.dev/guide/)

**📞 Getting Help**

Found an issue? [Open a GitHub Issue](https://github.com/Pelle-AI/Sthlm-AI-agentcofounder/issues)
Have a question? Check the documentation or existing discussions
Want to contribute? See Contributing section

**📄 License**

AgentCofounder is open source and available under the MIT License.

Last Updated: 2026-08-18