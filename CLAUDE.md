# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a containerized AI agent system that transforms natural language prompts into production-ready code changes with automated testing, validation, and pull request creation. The system provides complete isolation through Docker containers and supports extensible AI model architectures.

## Architecture

The system uses a **multi-layer architecture** with clear separation of concerns:

### Agent Framework Layer
- **Extensible Design**: `/agents/` directory supports multiple AI model implementations
- **Current Implementation**: `/agents/claude/` using Anthropic's Claude models via Claude Code CLI
- **Isolation**: Each agent is a self-contained Docker environment with its own utilities
- **Future Expansion**: Framework ready for additional agents (e.g., `/agents/gemini/`)

### Configuration and Testing Layer
- **Sample Configurations**: `/samples/` provides templates and testing infrastructure
- **Build Automation**: Automated Docker build and execution scripts
- **Template System**: Customizable prompts, AI instructions, and environment configurations

## Core Components

### Docker Container (`agents/claude/`)
- **Dockerfile**: Ubuntu-based container with Node.js, GitHub CLI, and Claude Code CLI
- **entrypoint.sh**: Main orchestration script that handles the complete workflow
- **BASE_CLAUDE.md**: AI agent behavior and workflow instructions
- **BASE_claude_settings.json**: Claude Code CLI settings with bypass permissions
- **upsert-gitignore.js**: Node.js utility for intelligent .gitignore file management
- **json-stream-parser.js**: Node.js utility for parsing and formatting Claude Code CLI output

### Workflow (handled by entrypoint.sh)
1. Validates environment variables and authenticates with GitHub
2. Clones target repository into `/app/repo/`
3. Creates new branch with timestamp (format: `claude/run-YYYYMMDD-HHMMSS`)
4. Sets up AI context files (CLAUDE.md, .claude/settings.json)
5. Configures .gitignore handling based on environment variables
6. Executes Claude Code CLI with user prompt
7. Commits any remaining changes
8. Creates pull request with AI-generated title and description

## Common Commands

### Building the Agent
```bash
# From project root
./samples/test_docker_build.sh
```

### Running the Agent
```bash
# From project root - requires configuration of environment variables
./samples/test_docker_run.sh
```

### Manual Docker Commands
```bash
# Build image
docker build -t claude-code-runner agents/claude

# Run container with required environment variables
docker run --rm \
  -e GITHUB_TOKEN="your_token" \
  -e GITHUB_OWNER="owner" \
  -e GITHUB_REPOSITORY="repo" \
  -e GITHUB_BRANCH="main" \
  -e PROMPT="your prompt" \
  -e ANTHROPIC_API_KEY="your_key" \
  claude-code-runner
```

## Environment Variables

### Required
- `GITHUB_TOKEN`: GitHub Personal Access Token with repo scope
- `GITHUB_OWNER`: Repository owner username/organization
- `GITHUB_REPOSITORY`: Repository name
- `GITHUB_BRANCH`: Base branch to work from
- `PROMPT`: Task description for the AI agent

### Optional
- `CLAUDE_MODEL`: Specific Claude model to use
- `CLAUDE_MD`: Additional markdown content for CLAUDE.md
- `CLAUDE_SETTINGS_JSON`: JSON string to merge with base settings
- `GITIGNORE`: Content for .gitignore file
- `GITIGNORE_MODE`: How to handle .gitignore (`overwrite`, `append`, `merge`)
- `GITIGNORE_SORT`: Sort .gitignore lines (`true`/`false`)
- `GITIGNORE_DEDUP`: Remove duplicates from .gitignore (`true`/`false`)
- `BRANCH_PREFIX`: Branch name prefix (default: `claude`)

## AI Agent Behavior

The system uses an instruction file (`BASE_CLAUDE.md`) that defines:
- AI persona as a senior software engineer
- Safety-first principles (no destructive commands)
- Code quality standards (readability, minimal comments)
- Self-correction capabilities
- Progressive commit workflow with meaningful commit messages
- Automatic PR title and body generation

## Key Features

### Intelligent .gitignore Management
The `upsert-gitignore.js` utility provides three modes:
- **overwrite**: Replace entire file
- **append**: Add content to end with optional sorting/deduplication
- **merge**: Combine and automatically sort/deduplicate

### Structured Logging
The `json-stream-parser.js` parses Claude Code CLI's JSON stream output into human-readable logs showing tool calls, results, and assistant messages.

### Automatic Branch Management
Creates timestamped branches and handles the complete Git workflow from clone to PR creation.

## File Structure Notes

- AI context files (CLAUDE.md, .claude/settings.json) are automatically excluded from Git tracking via `.git/info/exclude`
- The container works in `/app/repo/` directory after cloning
- PR title and body are generated as files outside the Git repository (`../PULL_REQUEST_TITLE`, `../PULL_REQUEST_BODY`)

## Security Considerations

- Container runs as non-root `ubuntu` user
- GitHub token is unset after authentication setup
- Base settings use `bypassPermissions` mode for Claude Code CLI
- No package management or dependency installation - uses static container image

---