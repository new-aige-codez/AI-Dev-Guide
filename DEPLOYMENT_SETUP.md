# GitHub Auto-Deployment Setup

## Setup Instructions

### 1. Authenticate GitHub CLI
Run this command and follow the prompts:
```bash
gh auth login
```

### 2. Create GitHub Repository
```bash
# Create a new repository
gh repo create ai-consulting-framework --private --source=. --remote=origin --push

# Or if you already have a repository:
# git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

### 3. Configure GitHub Secrets
Go to your repository on GitHub:
1. Navigate to Settings > Secrets and variables > Actions
2. Add these repository secrets:

- **FTP_SERVER**: Your MochaHost FTP server (e.g., `ftp.yourdomain.com`)
- **FTP_USERNAME**: Your FTP username
- **FTP_PASSWORD**: Your FTP password  
- **FTP_SERVER_DIR**: The directory path on your server (e.g., `/public_html/` or `/public_html/ai-framework/`)

### 4. Initial Commit and Push
```bash
git add .
git commit -m "Initial commit with auto-deployment"
git push -u origin main
```

## How It Works

1. **Automatic Deployment**: Every time you push to the `main` branch, GitHub Actions will automatically deploy your files to MochaHost
2. **Manual Deployment**: You can also trigger deployment manually from GitHub Actions tab
3. **Excluded Files**: Development files like CLAUDE.md, .git, and workspace files won't be uploaded

## Workflow Commands

After setup, use these commands:

```bash
# Make changes locally
# Then commit and push to trigger deployment:
git add .
git commit -m "Your commit message"
git push

# Check deployment status:
gh run list --workflow=deploy-to-mochahost.yml
gh run view
```

## Troubleshooting

- **FTP Connection Issues**: Verify your FTP credentials and server address
- **Wrong Directory**: Check the FTP_SERVER_DIR path (use `/` for root, `/public_html/` for subdomain)
- **Files Not Updating**: Clear browser cache or check GitHub Actions logs