### Authentication & Security

The plugin uses a secure OAuth proxy service for authentication. No manual Google Cloud setup required!

**Authentication Flow:**

1. Run `:GtaskAuth` in Neovim
2. The auth URL is displayed in `:messages` and copied to your clipboard
3. Visit the URL in your browser and complete Google OAuth consent (you'll see an "unverified app" warning - see why below)
4. Authentication completes automatically - return to Neovim

**Note:** You only need to authenticate once. Tokens are stored securely in Neovim's data directory and refreshed automatically.

#### Why "Unverified App" Warning?

When you authenticate, Google will show a warning that gtask.nvim is an "unverified app". This is **expected** - here's why:

**What "unverified" means:**

- Google requires apps to go through a security verification process before removing this warning
- Verification is designed for commercial apps and requires:
  - Formal security audits ($15,000-$75,000 cost)
  - Legal documentation (privacy policies, terms of service)
  - Company information and compliance certifications
  - Ongoing compliance reviews

**Why gtask.nvim is unverified:**

- This is a small open-source personal project, not a commercial application
- The verification process is prohibitively expensive and time-consuming for hobby projects
- Many legitimate open-source tools remain unverified for this reason

**Is it safe to proceed?**

- **Yes!** The code is open source - you can review exactly what it does
- The OAuth proxy only handles authentication - it never sees or stores your task data
- Your tasks sync directly between Neovim and Google's servers
- Tokens are stored locally on your machine only
- You may also host the backend server yourself and eliminate all third-parties

**How to proceed:**

1. Click "Advanced" on the warning screen
2. Click "Go to gtask.nvim (unsafe)"
3. Grant the requested permissions (read/write access to Google Tasks only)

The "unsafe" label is Google's standard warning for unverified apps - it doesn't mean the app is actually unsafe.

### Markdown Task Format

Tasks use standard markdown checkbox syntax!**Format Rules:**

- **List name**: H1 heading (`# Name`) becomes Google Tasks list name (filename is auto-normalized to lowercase with hyphens)
- **Task hierarchy**: Subtasks must be indented alteast 2 spaces from their parent
- **Task descriptions**: Any non-task, non-empty line following a task becomes its description
- **Checkbox format**: `- [ ]` for incomplete, `- [x]` for completed
- **Due dates**: Optional `| YYYY-MM-DD` or `| YYYY-MM-DD HH:MM` after task title
  - Time is optional; if omitted, defaults to midnight UTC
  - When syncing from Google, time is only shown if not midnight
- **Blank lines**: One blank line may separate a task from its description

### 2-Way Sync

`:GtaskSync` performs intelligent bidirectional synchronization:

1. **Scans your markdown directory** (default: `~/gtask.nvim`, or configured in `setup()`) for all `.md` files recursively
2. **Fetches all Google Task lists** from your account
3. **Groups tasks by H1 heading** (list name)
4. **For each list**:
   - Finds or creates the list in Google Tasks
   - Fetches existing tasks from that list
   - Syncs in both directions:
     - Tasks in markdown but not in Google → Created in Google Tasks
     - Tasks in Google but not in markdown → Written to `[normalized-list-name].md`
     - Tasks in both locations → Updated to match (markdown is source of truth)

**Important Notes:**

- Filenames are auto-normalized (e.g., "My Shopping List" → `my-shopping-list.md`) to prevent duplicates
- The H1 heading in the file preserves the original list name from Google Tasks
- The markdown directory is created automatically if it doesn't exist
- Files/directories matching `ignore_patterns` are skipped during scanning