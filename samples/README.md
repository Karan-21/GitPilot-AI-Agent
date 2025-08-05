# 🧪 Sample Scripts & Configuration

This directory contains everything you need to test and experiment with the Remote Coding Agent. Use these files as templates to customize the agent for your specific needs.

## 🚀 Quick Test Scripts

### 🔨 `test_docker_build.sh`
**Purpose**: Builds the Claude agent Docker container

```bash
# From project root
bash samples/test_docker_build.sh
```

- Automatically finds and builds from `agents/claude/Dockerfile`
- Creates image tagged as `claude-code-runner`
- Includes progress indicators and success confirmation

### 🏃 `test_docker_run.sh`
**Purpose**: Runs a complete agent test with sample configuration

```bash
# From project root (after configuring credentials)
bash samples/test_docker_run.sh
```

**⚠️ Before Running**: Edit the script to add your credentials:
- `GITHUB_TOKEN`: Your GitHub Personal Access Token
- `ANTHROPIC_API_KEY`: Your Anthropic API key

**What it does**:
1. Uses all sample configuration files in this directory
2. Runs the agent on the configured test repository
3. Creates a timestamped branch and pull request
4. Provides detailed logging throughout the process

## 📋 Configuration Files

### `test_prompt.txt` - Task Definition
**Sample prompt**: Creates a modern React monorepo with Turborepo

**Key features demonstrated**:
- 🏗️ **Monorepo Setup**: pnpm workspace + Turborepo configuration
- ⚛️ **Modern React**: Vite + TypeScript + React 19
- 🎨 **UI Components**: Radix UI themes and components
- 🔍 **Data Fetching**: TanStack Query with Zod validation
- 🎯 **Best Practices**: Latest tooling and development patterns

### `test_CLAUDE.md` - Agent Persona & Environment
**AI instructions** defining:
- 👤 **Expert Persona**: Senior software engineer with cutting-edge knowledge
- 🛠️ **Tech Stack**: Node.js 24, pnpm, TypeScript, React 19
- 📏 **Code Style**: Prettier configuration and formatting rules
- 📝 **Workflow**: Changelog requirements and Git commit conventions
- 🔧 **Project Setup**: .gitignore generation and dependency management

### `test_claude_settings.json` - Claude Code CLI Settings
```json
{}  // Uses default settings with bypass permissions
```

### `test_gitignore` - Repository Ignore Rules
Comprehensive .gitignore template for modern web development:
- 📦 **Node.js**: node_modules, package manager logs
- ⚡ **Turborepo**: Cache directories
- 🏗️ **Build Tools**: dist, .next, build output
- 🔐 **Environment**: .env files and sensitive data
- 💻 **OS Files**: .DS_Store, Thumbs.db

## 🎯 Real Example

**See the agent in action!** 
Check out this actual PR created by the agent using these sample configurations:

🔗 **[Example Pull Request](https://github.com/gignac-cha/remote-claude-code-test/pull/1)**

This PR demonstrates:
- Complete monorepo setup from scratch
- Modern tooling integration (Turborepo, Vite, React)
- Proper TypeScript configuration
- Working UI components with data fetching
- Professional commit messages and documentation

## 🛠️ Customization Guide

### For Your Own Projects

1. **Copy and modify** these files:
   ```bash
   cp samples/test_prompt.txt my_prompt.txt
   cp samples/test_CLAUDE.md my_claude_instructions.md
   ```

2. **Update the run script** with your repository details:
   ```bash
   export GITHUB_OWNER='your-username'
   export GITHUB_REPOSITORY='your-repo'
   export PROMPT="$(cat my_prompt.txt)"
   ```

3. **Customize the prompt** for your specific task:
   - Web application features
   - Bug fixes and refactoring
   - Infrastructure setup
   - Documentation improvements

### Advanced Configuration

- **Custom AI Instructions**: Modify `test_CLAUDE.md` to change the agent's behavior, coding style, or technology preferences
- **Environment Settings**: Add custom Claude Code CLI settings in the JSON file
- **Repository Rules**: Extend `test_gitignore` for your specific technology stack

## 🔍 Testing Tips

1. **Start Small**: Test with simple prompts before complex tasks
2. **Monitor Logs**: Watch the agent's decision-making process
3. **Review PRs**: Check the generated code and commit messages
4. **Iterate**: Refine your prompts based on results

## 🚨 Safety Notes

- Always test on non-production repositories first
- Review generated code before merging
- Keep your API keys secure and never commit them
- The agent follows safety-first principles but human oversight is recommended

---

**Ready to customize?** Start by copying these sample files and adapting them to your needs!

---