# SonarQube Pro Agent Installer

This prompt will guide you through installing the SonarQube Pro agent for Claude Code. This agent provides comprehensive SonarQube expertise including code quality analysis, coverage reporting, security vulnerability detection, and direct API access.

## What This Installer Does

This installer will help you set up:
1. A global SonarQube Pro agent file with full API documentation
2. Global tools for coverage prediction and analysis
3. Environment configuration for SonarQube access
4. Validation of your SonarQube API token and permissions

## Prerequisites

Before starting, please have ready:
- Your SonarQube/SonarCloud API token
- Your SonarQube organization name/key
- (Optional) Base URL if using self-hosted SonarQube

## Installation Steps

### Step 1: Create Global Agent Directory

First, create the global Claude agents directory if it doesn't exist:

```bash
mkdir -p ~/.claude/agents
```

### Step 2: Gather Configuration Information

I'll need the following information from you to configure the agent:

1. **SonarQube API Token**: Your authentication token for SonarQube/SonarCloud
   - Generate at: https://sonarcloud.io/account/security/ (for SonarCloud)
   - Or your SonarQube instance settings

2. **Organization Key**: Your SonarQube organization identifier
   - Example: `open-cluster-management`
   - Find at: https://sonarcloud.io/organizations

3. **Base URL** (optional):
   - Default: `https://sonarcloud.io`
   - For self-hosted: Your SonarQube instance URL

Please provide this information when ready, or type "skip" to use placeholder values that you'll update later.

### Step 3: Create the Agent File

Once I have your configuration, I'll create `~/.claude/agents/sonarqube-pro.md` with:
- Complete SonarQube API documentation
- MCP server integration details
- Coverage calculation formulas and best practices
- Common workflows and examples
- Troubleshooting guides

### Step 4: Set Up Global Tools (Optional)

I can also install these global tools to `~/.claude/tools/`:

- `predict-sonar-coverage.sh` - Accurate SonarQube coverage prediction
- `calculate-coverage-correctly.sh` - Calculate coverage with proper formula (lines + conditions)
- `compare-coverage-methods.sh` - Compare Jest vs SonarQube coverage
- `test-sonarqube-access.sh` - Verify API token and permissions
- `COVERAGE-PREDICTION.md` - Complete tool documentation

Would you like me to install these tools? (yes/no)

### Step 5: Validate Installation

After installation, I'll:
1. Verify the agent file was created correctly
2. Test your SonarQube API token (if provided)
3. Confirm organization access
4. List available projects (if accessible)
5. Run a test coverage calculation

### Step 6: Usage Instructions

I'll provide you with:
- How to activate the agent in Claude Code
- Quick reference commands
- Example workflows
- Integration with existing projects

## Expected Outcomes

After completing this installation, you will have:

✅ **Global SonarQube Pro Agent**
- Available in any project via `~/.claude/agents/sonarqube-pro.md`
- Activate by saying "Activate SonarQube Pro agent" or "Use SonarQube expertise"
- 700+ lines of comprehensive documentation and examples

✅ **Code Quality Analysis Capabilities**
- Search and analyze code quality issues
- Filter by severity (BLOCKER, CRITICAL, MAJOR, etc.)
- Check quality gate status
- View security vulnerabilities and hotspots

✅ **Coverage Analysis**
- Get line-by-line coverage data for any file
- Calculate accurate coverage percentages (lines + conditions)
- Compare Jest coverage vs SonarQube coverage
- Identify uncovered lines and branches
- Analyze coverage trends over time

✅ **Direct API Access**
- Pre-configured curl commands for all major endpoints
- Proper authentication handling
- JQ examples for data parsing
- Coverage calculation helpers

✅ **Global Tools** (if installed)
- Work from any project directory
- No per-project configuration needed
- Project-specific overrides supported
- Automated coverage prediction that matches SonarQube UI exactly

✅ **Common Workflows Ready to Use**
- Find uncovered lines in a file
- Get coverage summary for a project
- Find all critical issues
- Check quality gate before merge
- Analyze code coverage trends

## Post-Installation

After installation, you can:

1. **Test the agent immediately**:
   ```bash
   # Validate your token
   ~/.claude/tools/test-sonarqube-access.sh

   # Predict coverage for a file
   ~/.claude/tools/predict-sonar-coverage.sh "org_repo:path/to/file.tsx" PR_NUMBER
   ```

2. **Activate in Claude Code**:
   - Open any project in Claude Code
   - Say: "Activate SonarQube Pro agent"
   - Ask: "What's the coverage for file X in PR Y?"

3. **Customize per-project** (optional):
   - Create `<project>/.claude/sonarqube.env`
   - Override token/organization for specific projects

## Security Notes

⚠️ **Important Security Considerations**:

1. **Token Storage**: Your API token will be stored in `~/.claude/agents/sonarqube-pro.md`
2. **Permissions**: Ensure `~/.claude/` directory has restricted permissions
3. **Git Ignore**: If you sync your .claude folder, add `agents/` to `.gitignore`
4. **Token Scope**: Use tokens with minimum required permissions (Browse, Execute Analysis)
5. **Token Rotation**: Consider rotating tokens periodically

Recommended permissions:
```bash
chmod 700 ~/.claude
chmod 600 ~/.claude/agents/sonarqube-pro.md
```

## Troubleshooting

If you encounter issues during installation, I can help with:

- **Permission Errors**: Setting correct directory/file permissions
- **API Access Issues**: Validating token and organization access
- **Tool Installation**: Setting up bash scripts with correct paths
- **Integration Problems**: Connecting with existing SonarQube MCP servers

## Ready to Begin?

To start the installation, please provide:

1. Your SonarQube API token (or type "placeholder" to configure later)
2. Your organization key (or type "placeholder")
3. Whether you want global tools installed (yes/no)

Or, if you prefer, I can create the agent file with placeholders and you can edit it manually afterward.

What would you like to do?

---

## Alternative: Manual Installation

If you prefer to install manually, you can:

1. Copy the complete agent file from: https://github.com/[your-repo]/installer-prompts/templates/sonarqube-pro.md
2. Place it at: `~/.claude/agents/sonarqube-pro.md`
3. Edit the file to update:
   - Line 26: Your API token
   - Line 24: Your organization key
   - Line 25: Your base URL (if self-hosted)
4. Set permissions: `chmod 600 ~/.claude/agents/sonarqube-pro.md`

Then use the agent by saying: "Activate SonarQube Pro agent" in any Claude Code session.

---

**Note**: This installer assumes you're using Claude Code CLI and have bash available. For other environments, the agent will still work but the global tools may need adjustments.
