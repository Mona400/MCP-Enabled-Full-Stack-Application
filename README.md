# 🤖 MCP Automation - Control Your PC with Claude

<div align="center">

![MCP](https://img.shields.io/badge/MCP-Enabled-00D9FF?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-Integrated-181717?style=flat-square&logo=github)
![Notion](https://img.shields.io/badge/Notion-Connected-000000?style=flat-square&logo=notion)

**Talk to Claude → Claude controls your PC, GitHub, and Notion**

[How It Works](#-how-it-works) • [Setup](#-setup-5-minutes) • [Examples](#-what-you-can-do)

</div>

---

## 💡 What is This?

This project connects **Claude AI** to your computer using **MCP (Model Context Protocol)**. 

Just talk to Claude normally, and it will:
- 📁 **Create/edit/search files** on your PC
- 🔀 **Push code to GitHub** automatically
- 📝 **Update Notion pages** with documentation
- ⚡ **Automate everything** through simple requests

**No manual work. Just ask Claude.**

---

## 🎯 How It Works

```
You say to Claude:
"Create a new API project at C:\Projects\MyApp with authentication"

Claude automatically:
1. Creates folder structure on your PC
2. Generates all code files
3. Commits to GitHub
4. Documents it in Notion

All done in seconds! ✨
```

### The Flow

```mermaid
graph LR
    A[You] -->|Request| B[Claude AI]
    B -->|MCP| C[Your PC Files]
    B -->|MCP| D[GitHub Repo]
    B -->|MCP| E[Notion Docs]
    
    style B fill:#00D9FF
    style C fill:#22c55e
    style D fill:#181717
    style E fill:#000000
```

---

## 🚀 Setup (5 Minutes)

### Step 1: Install Claude Desktop

Download from: [claude.ai/download](https://claude.ai/download)

### Step 2: Get API Tokens

**GitHub Token:**
1. Go to [GitHub Settings → Developer Settings → Personal Access Tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Select scopes: `repo`, `workflow`, `write:packages`
4. Copy the token

**Notion Integration:**
1. Go to [Notion Integrations](https://www.notion.so/my-integrations)
2. Click "New integration"
3. Give it a name, select workspace
4. Copy the "Internal Integration Token"
5. Share your Notion pages with this integration

### Step 3: Configure MCP

**Windows:** Open `%APPDATA%\Claude\claude_desktop_config.json`  
**Mac:** Open `~/Library/Application Support/Claude/claude_desktop_config.json`

Paste this (replace with your paths and tokens):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:/Projects",
        "C:/Work",
        "D:/Code"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    },
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "NOTION_API_KEY": "ntn_your_token_here"
      }
    }
  }
}
```

**Important:** 
- Add ALL folders you want Claude to access (Projects, Work, Documents, etc.)
- Use forward slashes `/` even on Windows
- Replace the tokens with your actual tokens

### Step 4: Restart Claude

Close and reopen Claude Desktop. Done! ✅

---

## 🎯 What You Can Do

### 📁 File Operations

**Create Files:**
```
"Create a file at C:\Projects\test.txt with 'Hello World'"
```

**Create Project Structure:**
```
"Create a new .NET Web API project at C:\Projects\MyApp with:
- Controllers folder
- Models folder  
- Program.cs with basic setup
- appsettings.json with database config"
```

**Search Files:**
```
"Search all files in C:\Projects for 'connectionString'"
```

**Update Files:**
```
"In C:\Projects\MyApp\appsettings.json, update the database 
connection string to use localhost"
```

**Read Files:**
```
"Show me the content of C:\Projects\MyApp\Program.cs"
```

---

### 🔀 GitHub Operations

**Create Repository:**
```
"Create a new GitHub repo called 'my-awesome-app' and push 
all files from C:\Projects\MyApp"
```

**Commit & Push:**
```
"Commit all changes in C:\Projects\MyApp with message 
'Added authentication' and push to GitHub"
```

**Create Branch:**
```
"Create a new branch called 'feature/user-management' and switch to it"
```

**Search Code:**
```
"Search my GitHub repos for code that uses Entity Framework"
```

**Create Issues:**
```
"Create a GitHub issue in my-awesome-app: 'Add user profile page'"
```

---

### 📝 Notion Operations

**Create Page:**
```
"Create a Notion page titled 'MyApp API Documentation' with:
- Overview section
- List of all endpoints
- Authentication guide"
```

**Update Page:**
```
"Update my Notion page 'Project Status' to mark MyApp as 'In Progress'"
```

**Search Notion:**
```
"Search my Notion for pages about API development"
```

**Document Code:**
```
"Read C:\Projects\MyApp\Controllers\UserController.cs and 
create Notion documentation for all its endpoints"
```

---

### ⚡ Combined Workflows

**Complete Feature Development:**
```
"Create a complete user management feature:
1. Create UserController.cs at C:\Projects\MyApp\Controllers
2. Create UserService.cs at C:\Projects\MyApp\Services  
3. Add database models
4. Commit and push to GitHub
5. Document all endpoints in Notion"
```

**Clone & Setup:**
```
"Clone my GitHub repo 'existing-project', set it up at 
C:\Projects\ExistingProject, install dependencies, and 
create a Notion page with setup instructions"
```

**Automated Deployment:**
```
"Build the project at C:\Projects\MyApp, copy build files 
to C:\inetpub\wwwroot\MyApp, and update Notion deployment log"
```

---

## 🎬 Real-World Example

**You:** "I want to start a new Angular + .NET project"

**Claude will:**

1. **Create folder structure:**
   ```
   C:\Projects\MyFullStackApp\
   ├── Backend\
   │   ├── Controllers\
   │   ├── Models\
   │   └── Program.cs
   └── Frontend\
       ├── src\
       └── angular.json
   ```

2. **Generate all files** with complete code

3. **Create GitHub repo** and push initial commit

4. **Create Notion page** with:
   - Project overview
   - Setup instructions
   - API documentation
   - Development roadmap

**All in one request!** 🚀

---

## 📋 Example Workflow

Here's a typical day with MCP:

```
Morning:
"Create a new feature branch for user authentication"
"Generate login and register API endpoints"
"Create Angular login component"

Afternoon:
"Search all my projects for JWT authentication examples"
"Update my authentication code based on best practices"
"Run tests and fix any errors"

Evening:
"Commit everything with message 'Implemented user authentication'"
"Push to GitHub and create pull request"
"Update Notion project board to mark auth as complete"
"Document the new API endpoints in Notion"
```

**No manual file creation. No manual git commands. Just requests.** ✨

---

## 🛠️ Configuration Tips

### Allow Multiple Folders

```json
"filesystem": {
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "C:/Projects",
    "C:/Work", 
    "C:/Documents/Code",
    "D:/Repositories"
  ]
}
```

### Increase Security

Only give access to specific project folders, not your entire drive:

✅ Good: `"C:/Projects/MyApp"`  
❌ Bad: `"C:/"`

---

## 🐛 Troubleshooting

**"MCP not working"**
- Restart Claude Desktop after config changes
- Check that file paths use forward slashes `/`
- Verify tokens are correct and active

**"Can't access files"**
- Make sure the folder is listed in filesystem args
- Check folder permissions

**"GitHub push failed"**
- Verify your GitHub token has `repo` scope
- Check token hasn't expired

**"Notion not found"**
- Make sure you shared pages with the integration
- Check the integration token is correct

---

## 🎓 Learning Resources

- [MCP Documentation](https://modelcontextprotocol.io/)
- [GitHub API Docs](https://docs.github.com/en/rest)
- [Notion API Docs](https://developers.notion.com/)

---

## 💡 Pro Tips

1. **Start Simple:** Begin with basic file creation, then move to complex workflows
2. **Be Specific:** Include exact file paths in your requests
3. **Chain Actions:** Combine multiple tasks in one request
4. **Use Notion:** Document everything automatically as you code
5. **Iterate:** If Claude's output isn't perfect, just ask it to fix it

---

## 🎯 What This Project Does

This README demonstrates the setup and examples for:

✅ Connecting Claude to your filesystem  
✅ Linking Claude to GitHub for automated git operations  
✅ Integrating Notion for automatic documentation  
✅ Creating complete projects through simple requests  
✅ Automating your entire development workflow  

**The goal:** Never manually create files or run git commands again. Just tell Claude what you want! 🚀

---

<div align="center">

**⭐ Star this repo to remember the setup!**

**Questions?** Open an issue and ask!

</div>
