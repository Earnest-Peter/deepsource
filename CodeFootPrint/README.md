# CodeFootPrint 🔍

> Analyze any GitHub user's contribution to a repository — powered by AI.

CodeFootPrint takes a GitHub repository URL and a username, then generates a detailed, interview-ready contribution report using real commit data, diff analysis, and AI — without ever cloning the repo.

---

## What It Does

- Fetches **all commits** made by a user in any public GitHub repository
- Parses every **git diff** to extract files changed, lines added/removed, and functions written
- Reads **actual file contents** the user touched — not the entire repo
- Automatically **filters out initial setup commits** to avoid false analysis
- Sends structured data to **AI** for a professional contribution report
- Supports **multiple AI providers** with automatic fallback if one goes down

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| AI Providers | Groq (Llama 3.3), Gemini (Flash 2.0), Cohere (Command R+) |
| Data Source | GitHub REST API |
| Module System | ES Modules |
| Dev Server | Nodemon |

---

## Folder Structure

```
backend/
│
├── controllers/
│   └── analysisController.js     # Handles HTTP requests and responses
│
├── services/
│   ├── gitService.js             # All GitHub API interactions
│   ├── aiService.js              # AI providers with fallback chain
│   └── analysisService.js        # Core orchestration logic
│
├── routes/
│   └── analysisRoutes.js         # Route definitions
│
├── utils/
│   ├── helpers.js                # Filter utilities
│   ├── diffParser.js             # Parses raw git diffs into structured data
│   └── diffAggregator.js         # Aggregates all diffs into one summary
│
├── .env                          # Environment variables (never commit this)
├── app.js                        # Express app setup
├── package.json
└── server.js                     # Entry point
```

---

## Getting Started

### Prerequisites

- Node.js v18 or higher
- A GitHub Personal Access Token
- At least one AI provider API key

### Installation

```bash
# Clone the repository
git clone https://github.com/LearnwithPeter/CodeFootPrint.git

# Navigate to backend
cd CodeFootPrint/backend

# Install dependencies
npm install
```

### Environment Setup

Create a `.env` file in the `backend/` directory:

```env
PORT=8080
GITHUB_TOKEN=your_github_token_here
GROQ_API_KEY=your_groq_key_here
GEMINI_API_KEY=your_gemini_key_here
COHERE_API_KEY=your_cohere_key_here
```

### Getting API Keys

| Service | URL | Free Tier |
|---|---|---|
| GitHub Token | github.com → Settings → Developer Settings → Personal Access Tokens | 5000 req/hour |
| Groq | console.groq.com | Generous free tier |
| Gemini | aistudio.google.com | Limited free tier |
| Cohere | dashboard.cohere.com | 1000 req/month |

### Start the Server

```bash
npm start
```

You should see:
```
Server running on port 8080
```

---

## API Reference

### Analyze a User's Contribution

```
POST /api/analyze
```

**Request Body:**
```json
{
  "repoUrl": "https://github.com/expressjs/cors",
  "username": "troygoode"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "candidateOverview": {
      "name": "troygoode",
      "level": "Senior",
      "primaryExpertise": "Backend Node.js Development",
      "summary": "troygoode is a senior backend engineer who built and maintained the Express.js CORS middleware from the ground up..."
    },
    "stats": {
      "totalCommits": 120,
      "realWorkCommits": 118,
      "setupCommitsFiltered": 2,
      "totalLinesAdded": 3175,
      "totalLinesRemoved": 1923,
      "uniqueFilesTouched": 18,
      "functionsWritten": 9
    },
    "technicalSkills": [
      {
        "skill": "Node.js",
        "proficiency": "Expert",
        "evidence": "Built entire CORS middleware in lib/index.js"
      }
    ],
    "keyContributions": [
      {
        "title": "CORS Middleware Core",
        "description": "Built the entire cors() middleware function",
        "files": ["lib/index.js"],
        "complexity": "High"
      }
    ],
    "codeQuality": {
      "score": "8",
      "structure": "Clean modular structure",
      "errorHandling": "Proper error propagation",
      "namingConventions": "Clear and descriptive",
      "modularity": "Well separated concerns",
      "testingPractices": "Comprehensive test coverage"
    },
    "workBreakdown": {
      "backend": "75%",
      "frontend": "0%",
      "testing": "20%",
      "configuration": "5%"
    },
    "interviewQuestions": [
      {
        "question": "Walk me through how configureOrigin() handles dynamic origins",
        "context": "They wrote this function — probes depth of understanding",
        "expectedAnswer": "Should explain string match, regex test, and function callback patterns"
      }
    ],
    "hiringRecommendation": {
      "verdict": "Strong Hire",
      "justification": "Demonstrates expert-level Node.js and HTTP knowledge...",
      "bestFitRole": "Senior Backend Node.js Engineer",
      "salaryRange": "$130,000 - $160,000"
    },
    "meta": {
      "filesAnalyzed": ["lib/index.js", "test/cors.js"],
      "realWorkCommits": 118,
      "setupCommitsFiltered": 2,
      "totalCommits": 120,
      "providerUsed": "groq"
    }
  }
}
```

---

### Get All Contributors

```
GET /api/analyze/contributors?repoUrl=https://github.com/expressjs/cors&username=troygoode
```

**Response:**
```json
{
  "success": true,
  "data": {
    "targetUser": "troygoode",
    "totalContributors": 10,
    "contributors": [
      {
        "username": "troygoode",
        "totalCommits": 120,
        "avatarUrl": "https://avatars.github.com/...",
        "isTargetUser": true
      },
      {
        "username": "nicedoc",
        "totalCommits": 45,
        "avatarUrl": "https://avatars.github.com/...",
        "isTargetUser": false
      }
    ]
  }
}
```

---

### Health Check

```
GET /api/analyze/health
```

**Response:**
```json
{
  "success": true,
  "providers": [
    { "provider": "groq",   "available": true, "failedAt": null },
    { "provider": "gemini", "available": true, "failedAt": null },
    { "provider": "cohere", "available": true, "failedAt": null }
  ]
}
```

---

## How It Works

```
POST /api/analyze { repoUrl, username }
          │
          ▼
  Validate inputs
          │
          ▼
  Fetch ALL commits via GitHub API (paginated)
          │
          ▼
  Fetch ALL diffs in batches of 10 (parallel)
          │
          ▼
  Parse each diff
  (files changed, lines added/removed, functions written)
          │
          ▼
  Detect & filter setup/initial commits
          │
          ▼
  Aggregate all diffs into one compact summary
          │
          ▼
  Fetch actual file contents (only files user touched)
          │
          ▼
  Categorize files → backend / frontend / config
          │
          ▼
  Send structured data to AI (Groq → Gemini → Cohere)
          │
          ▼
  Return professional JSON report
```

---

## AI Fallback Chain

If any provider fails due to rate limits or downtime, the system automatically falls back to the next provider:

```
Try Groq
  ✅ Success → return result
  ❌ Fail    → mark as unavailable for 5 minutes
       │
       ▼
  Try Gemini
    ✅ Success → return result
    ❌ Fail    → mark as unavailable for 5 minutes
         │
         ▼
    Try Cohere
      ✅ Success → return result
      ❌ Fail    → return error to client
```

Failed providers are automatically retried after a 5 minute cooldown.

---

## Smart Commit Filtering

CodeFootPrint automatically detects and skips **initial setup commits** to prevent false analysis:

A commit is flagged as a setup commit if:
- It touches more than 20 files at once
- More than 70% of files are config/boilerplate (package.json, .eslintrc, .gitignore, etc.)

This prevents scenarios where a developer commits an entire folder structure (including frontend they didn't write) from polluting the analysis.

---

## Sample Test Cases

```json
// Small repo — fast response
{ "repoUrl": "https://github.com/expressjs/cors", "username": "troygoode" }

// Medium repo
{ "repoUrl": "https://github.com/axios/axios", "username": "jasonsaayman" }

// Large repo — stress test
{ "repoUrl": "https://github.com/lodash/lodash", "username": "jdalton" }

// No commits found
{ "repoUrl": "https://github.com/expressjs/express", "username": "unknownuser123" }
```

---

## Error Handling

| Status | Meaning |
|---|---|
| `400` | Missing `repoUrl` or `username` |
| `500` | Server error — check terminal logs |
| `503` | All AI providers are down |

---

## Limitations

- Only works with **public** GitHub repositories (unless a token with private repo access is provided)
- GitHub API rate limit: **5000 requests/hour** with a token
- Analysis of large repos (1000+ commits) may take **30-60 seconds**
- AI response quality depends on which provider is used

---

## License

MIT License — free to use, modify and distribute.

---

## Author

Built by [@LearnwithPeter](https://github.com/LearnwithPeter)