# Claude Code Agent Installer Prompts

This directory contains installation prompts that guide Claude Code instances through setting up specialized agents and tools. Each installer prompt provides step-by-step instructions, validation, and configuration assistance.

## What Are Installer Prompts?

Installer prompts are interactive guides designed to be used by Claude Code to:
- Set up complex agent configurations
- Install global tools and scripts
- Validate API access and permissions
- Configure environment variables
- Provide post-installation testing and usage examples

Think of them as "installation wizards" for Claude that can be run conversationally.

## Available Installers

### 🔍 SonarQube Pro Agent Installer

**File**: `sonarqube-pro-agent-installer.md`

**Purpose**: Install a comprehensive SonarQube/SonarCloud integration agent with full API access and coverage analysis capabilities.

**What It Installs**:
- Global SonarQube Pro agent (`~/.claude/agents/sonarqube-pro.md`)
- Optional global tools for coverage prediction and analysis
- API token configuration and validation
- Environment setup for multi-project use

**Capabilities You'll Get**:
- ✅ Line-by-line code coverage analysis
- ✅ Accurate coverage calculations (lines + conditions formula)
- ✅ Security vulnerability detection
- ✅ Quality gate status checking
- ✅ Issue search and filtering
- ✅ Technical debt analysis
- ✅ Direct SonarQube API access with pre-built commands
- ✅ Coverage trend analysis
- ✅ Jest vs SonarQube coverage comparison

**Use Cases**:
- Code quality enforcement in CI/CD pipelines
- Pre-merge PR analysis
- Technical debt tracking
- Security vulnerability scanning
- Test coverage improvement
- Quality gate validation

**Expected Installation Time**: 5-10 minutes (interactive)

**Prerequisites**:
- SonarQube or SonarCloud account
- API token with Browse permissions
- Organization access

**Post-Installation**:
- Activate with: "Activate SonarQube Pro agent"
- Test with: `~/.claude/tools/test-sonarqube-access.sh`
- Use globally across all projects

**Recommended User Prompts (Post-Install)**:

After installation, try these prompts with Claude Code to get started:

**Getting Started**:
- "Activate the SonarQube Pro agent and show me what you can do"
- "Test my SonarQube access and list my available projects"
- "Help me understand how to use the SonarQube Pro agent"

**Coverage Analysis**:
- "What's the test coverage for [file-path] in PR [number]?"
- "Show me all uncovered lines in [file-path]"
- "Calculate the SonarQube coverage for [file-path] in PR [number]"
- "Compare Jest coverage vs SonarQube coverage for [file-path]"
- "What's the overall coverage for project [project-key]?"

**Quality & Issues**:
- "Check the quality gate status for PR [number]"
- "Find all critical and blocker issues in project [project-key]"
- "Show me security vulnerabilities in [project-key]"
- "What code smells exist in [file-path]?"
- "List all unresolved bugs in [project-key]"

**Detailed Analysis**:
- "Why is the coverage for [file-path] lower in SonarQube than in Jest?"
- "Which branches are untested in [file-path]?"
- "Show me the coverage breakdown (lines vs conditions) for [file-path]"
- "What are the most complex functions in [file-path]?"
- "Analyze the technical debt in [project-key]"

**Workflow Integration**:
- "Can we merge PR [number]? Check the quality gate"
- "What needs to be fixed before merging PR [number]?"
- "Show me coverage trends for [project-key] over the last month"
- "Which files have the lowest coverage in [project-key]?"
- "Help me improve coverage for [file-path]"

**Troubleshooting**:
- "My SonarQube coverage doesn't match my Jest coverage. Why?"
- "Verify my SonarQube API token is working"
- "Why can't I see project [project-key]?"
- "Test the coverage prediction tools"

---

## How to Use These Installers

### Method 1: Copy-Paste the Entire Installer Prompt

1. Open Claude Code in any project
2. Read the installer file you want to use:
   ```bash
   cat installer-prompts/sonarqube-pro-agent-installer.md
   ```
3. Copy the entire contents
4. Paste into a new Claude Code conversation
5. Follow the interactive prompts

### Method 2: Ask Claude to Read and Execute

1. Start a Claude Code session
2. Say: "Please read and execute the installer at `installer-prompts/sonarqube-pro-agent-installer.md`"
3. Claude will read the file and guide you through the installation

### Method 3: Direct Reference

```bash
claude
> Read the sonarqube-pro-agent-installer.md file in installer-prompts and help me install it
```

## General Installation Pattern

Most installers follow this pattern:

1. **Prerequisites Check**: Verify you have required accounts, tokens, permissions
2. **Information Gathering**: Collect API tokens, organization names, URLs
3. **Directory Creation**: Set up `~/.claude/agents/` and `~/.claude/tools/`
4. **File Generation**: Create agent files with your configuration
5. **Validation**: Test API access, permissions, and functionality
6. **Documentation**: Provide usage instructions and examples

## Expected Outcomes

After using an installer, you should have:

### ✅ Global Agent Installed
- Agent file in `~/.claude/agents/`
- Available in any project
- Properly configured with your credentials
- Ready to activate on-demand

### ✅ Tools Installed (if applicable)
- Scripts in `~/.claude/tools/`
- Executable from any directory
- Documented with usage examples
- Tested and validated

### ✅ Configuration Validated
- API tokens tested
- Permissions verified
- Access to required resources confirmed
- Example queries successful

### ✅ Usage Documentation
- Activation instructions
- Quick reference commands
- Common workflows
- Troubleshooting guides

## Security Considerations

⚠️ **Important**: These installers may store sensitive information (API tokens, credentials) in your `~/.claude/` directory.

**Best Practices**:
- Set restrictive permissions: `chmod 700 ~/.claude`
- Protect agent files: `chmod 600 ~/.claude/agents/*`
- Don't commit `~/.claude/` to git repositories
- Use tokens with minimal required permissions
- Rotate tokens periodically
- Review what's stored before syncing any dotfiles

**Directory Permissions**:
```bash
# Recommended setup
chmod 700 ~/.claude
chmod 700 ~/.claude/agents
chmod 700 ~/.claude/tools
chmod 600 ~/.claude/agents/*.md
chmod 700 ~/.claude/tools/*.sh
```

## Troubleshooting Installers

If an installer fails or encounters issues:

### Common Issues

**"Permission Denied" Errors**:
```bash
# Fix directory permissions
chmod 700 ~/.claude
mkdir -p ~/.claude/agents ~/.claude/tools
```

**"API Token Invalid" Errors**:
- Verify token hasn't expired
- Check token permissions/scopes
- Ensure organization access is granted
- Test token manually with curl

**"Command Not Found" for Tools**:
```bash
# Ensure tools are executable
chmod +x ~/.claude/tools/*.sh

# Or use absolute paths
~/.claude/tools/script-name.sh
```

**Agent Not Activating**:
- Verify file exists: `ls -la ~/.claude/agents/`
- Check file permissions: `chmod 600 ~/.claude/agents/*.md`
- Ensure Claude Code can read the directory
- Try absolute path: "Use ~/.claude/agents/sonarqube-pro.md"

## Creating Your Own Installer Prompts

Want to create an installer for your own agent? Follow this template:

1. **Introduction**: Describe what the installer does
2. **Prerequisites**: List requirements
3. **Installation Steps**: Number each step clearly
4. **Configuration**: Gather user inputs
5. **Validation**: Test the setup
6. **Usage Instructions**: Show how to use what was installed
7. **Expected Outcomes**: List what should work
8. **Troubleshooting**: Common issues and fixes

See `sonarqube-pro-agent-installer.md` as a reference implementation.

## Contributing

To add a new installer prompt to this repository:

1. Create your installer markdown file
2. Follow the naming convention: `[agent-name]-installer.md`
3. Include all sections from the template above
4. Test the installer with a fresh Claude Code session
5. Update this README with your installer's details
6. Submit a pull request

## Support

If you encounter issues with any installer:

1. Check the troubleshooting section in the specific installer
2. Verify prerequisites are met
3. Review security permissions
4. Test API access manually
5. Create an issue in this repository with details

## Future Installers

Planned installer prompts:

- **Jira Administrator Agent** - Project management and issue tracking
- **GitHub Power User Agent** - Advanced GitHub operations
- **Testing & QA Agent** - Test generation and quality assurance
- **Documentation Agent** - Technical documentation generation
- **DevOps Agent** - CI/CD and deployment automation

---

**Repository**: [convenient-code/claude](https://github.com/Randy424/convenient-code)

**Maintainer**: Randy424

**Last Updated**: 2026-01-29

**License**: MIT (or your preferred license)
