# White Springs, FL — WordPress Site Setup Guide
## Claudeus WP MCP + Claude Code Workflow

---

## Overview

This guide gets you from zero to Claude Code actively building a WordPress site for the **Town of White Springs, FL** — a small historic river town (pop. ~740) on the Suwannee River, home of the annual Florida Folk Festival. The goal is a modern, accessible, professional municipal website that replaces their aging CivicPlus platform.

**The Stack:**
- **WordPress** (self-hosted on LocalWP or a staging host)
- **Claudeus WP MCP** — 145 tools giving Claude Code full WordPress control
- **Claude Code** — terminal-based AI that drives the entire build
- **CLAUDE.md** — the instruction file that tells Claude Code exactly what to build

---

## Prerequisites

Before you start, make sure you have:

- [ ] **Node.js 22+** installed (`node --version` to check)
- [ ] **pnpm** installed (`npm install -g pnpm`)
- [ ] **Claude Code** installed (`npm install -g @anthropic-ai/claude-code`)
- [ ] **A WordPress site** running (LocalWP, WP Engine, Kinsta, or any host)
- [ ] **WordPress 6.0+** with REST API enabled (default on any modern WP install)

---

## Step 1: Spin Up a WordPress Site

**Option A — LocalWP (Recommended for Development)**

1. Download and install [LocalWP](https://localwp.com/) (free)
2. Click **+ Create a new site**
3. Site name: `white-springs-fl`
4. Choose **Preferred** setup (PHP 8.2+, MySQL 8.0+)
5. Set admin credentials: `admin` / pick a password
6. Click **Add Site** — your local site is live at something like `http://white-springs-fl.local`

**Option B — Live/Staging Host**

Any cPanel host, WP Engine, or Kinsta works. Just have your site URL, admin username, and the ability to create Application Passwords.

---

## Step 2: Generate a WordPress Application Password

This is how Claudeus WP MCP authenticates without using your real login password.

1. Log into wp-admin
2. Go to **Users → Profile** (or **Users → Your Profile**)
3. Scroll down to the **Application Passwords** section
4. In the "New Application Password Name" field, type: `Claude Code MCP`
5. Click **Add New Application Password**
6. **Copy the generated password immediately** — it will look like: `AbcD 1234 EfGh 5678 IjKl 9012`
   - **Keep the spaces** — they are intentional and required
7. Save this somewhere safe — you won't be able to see it again

---

## Step 3: Configure Claudeus WP MCP

### 3a. Create the wp-sites.json Config File

Create a folder and config file:

```bash
mkdir -p ~/.wp-mcp
```

Create the file `~/.wp-mcp/wp-sites.json` with this content:

```json
{
  "white-springs": {
    "URL": "http://white-springs-fl.local",
    "USER": "admin",
    "PASS": "AbcD 1234 EfGh 5678 IjKl 9012",
    "authType": "basic"
  }
}
```

> Replace the URL with your actual WordPress URL, and the PASS with the Application Password you generated in Step 2.

### 3b. Add Claudeus WP MCP to Claude Code

Run this command in your terminal:

```bash
claude mcp add claudeus-wp-mcp \
  --command npx \
  --args "-y,claudeus-wp-mcp" \
  --env "WP_SITES_PATH=/Users/YOUR_USERNAME/.wp-mcp/wp-sites.json"
```

> **Replace `YOUR_USERNAME`** with your actual macOS/Windows username. Run `whoami` in terminal to confirm.

**On Windows**, the path format is different:
```bash
claude mcp add claudeus-wp-mcp \
  --command npx \
  --args "-y,claudeus-wp-mcp" \
  --env "WP_SITES_PATH=C:\Users\YOUR_USERNAME\.wp-mcp\wp-sites.json"
```

### 3c. Verify the Connection

Start Claude Code and test:

```bash
claude
```

Then type:
```
List the 5 most recent posts on white-springs
```

If it returns WordPress data (even just "no posts found"), the MCP connection is working. ✅

**Troubleshooting:**
- "Server disconnected" → Check that the `WP_SITES_PATH` has your actual username, not a placeholder
- "Authentication failed" → Re-check Application Password (copy including spaces)
- "Connection refused" → Make sure LocalWP site is actually running (green indicator in LocalWP)
- Check logs: `cat ~/Library/Logs/Claude/mcp-server-claudeus-wp-mcp.log | tail -20`

---

## Step 4: Set Up Your Project Folder

Create a working directory for the project:

```bash
mkdir ~/projects/white-springs-wp
cd ~/projects/white-springs-wp
```

Place the `CLAUDE.md` file (from the companion document) in this folder.

Then start Claude Code from this folder:

```bash
claude
```

Claude Code will automatically detect and read `CLAUDE.md` when it starts, giving it full context about the project.

---

## Step 5: Launch the Build

With Claude Code running and the MCP connected, kick off the build with:

```
Read CLAUDE.md carefully and then begin building the White Springs, FL WordPress site. Use the white-springs site connection for all WordPress operations.
```

Claude Code will:
1. Read the full instructions from CLAUDE.md
2. Connect to your WordPress site via Claudeus WP MCP
3. Install the recommended theme and plugins
4. Build all pages with correct content
5. Configure menus, widgets, and site settings
6. Set up departments, news, and event structures

**Your role during the build:** Claude Code will ask questions or pause at key decision points. Answer in the terminal. The build will take approximately 45–90 minutes of generation + your review time.

---

## Recommended WordPress Plugins to Pre-Install

You can let Claude Code install these, or do it manually first to speed things up:

| Plugin | Purpose |
|--------|---------|
| **GeneratePress** (theme) | Fast, accessible, lightweight base theme |
| **GenerateBlocks** | Block-based page building |
| **The Events Calendar** | Events & Florida Folk Festival listing |
| **WPForms Lite** | Contact forms |
| **Yoast SEO** | SEO optimization |
| **WP Super Cache** | Performance caching |
| **UpdraftPlus** | Backup solution |
| **Accessibility Checker** | ADA/WCAG compliance |

---

## What Claude Code Will Build

Based on the CLAUDE.md instructions, the final site includes:

**Pages:**
- Home (hero + quick links + news + events + weather)
- Government (Town Council, Boards & Commissions)
- Departments (Fire, Police, Public Works, Utilities, Finance, Building)
- Community (History, Suwannee River, Folk Festival, Tourism)
- Services (Pay a Bill, Forms, Permits, Report an Issue)
- News & Announcements
- Events Calendar
- Contact & Staff Directory

**Design Direction:** Historic small-town charm meets clean municipal clarity — warm earth tones, Suwannee River blues, typography that references the town's Victorian heritage.

---

## After the Build

1. **Review each page** in wp-admin and on the front end
2. **Screenshot issues** and feed them back to Claude Code: "The header looks too large on mobile. Fix it."
3. **Add real content** — contact the Town of White Springs at (386) 397-2310 to get actual staff names, agendas, and documents
4. **Test accessibility** using the Accessibility Checker plugin (critical for a government site)
5. **Launch** — point the domain `whitesprings.org` to the new hosting, update DNS

---

## Important Notes

- Claudeus WP MCP has **full admin access** to your WordPress site. Always test on a local or staging site first — never run first on a live production site.
- Claude Code will ask for confirmation before doing destructive operations (deleting, overwriting themes, etc.)
- If Claude Code gets confused or goes off track, just say: "Stop. Read CLAUDE.md again and continue from [section name]."