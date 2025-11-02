## Markdown Task Format

Tasks use standard markdown checkbox syntax!**Format Rules:**

- **List name**: H1 heading (`# Name`) becomes Google Tasks list name (filename is auto-normalized to lowercase with hyphens)
- **Task hierarchy**: Subtasks must be indented alteast 2 spaces from their parent
- **Task descriptions**: Any non-task, non-empty line following a task becomes its description
- **Checkbox format**: `- [ ]` for incomplete, `- [x]` for completed
- **Due dates**: Optional `| YYYY-MM-DD` or `| YYYY-MM-DD HH:MM` after task title
  - Time is optional; if omitted, defaults to midnight UTC
  - When syncing from Google, time is only shown if not midnight
- **Blank lines**: One blank line may separate a task from its description

## 2-Way Sync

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
     - Tasks in both locations → Updated to match (based on whichever was updated most recently)

### Deletion Sync

- **Markdown → Google**: When you delete a task from markdown, it will be deleted from Google Tasks on the next sync.
- **Google → Markdown**:
  - **Incomplete tasks**: Deleted from markdown to match Google Tasks
  - **Completed tasks**: Behavior controlled by `keep_completed_in_markdown` config option:
    - `true` (default): Completed tasks remain in markdown as historical records
    - `false`: Completed tasks are deleted from markdown to mirror Google Tasks exactly

## Auto-sync on buffer write

```lua
vim.api.nvim_create_autocmd("BufWritePost", {
  pattern = vim.fn.expand("~/gtask.nvim") .. "/*.md",
  callback = function()
    require('gtask').sync()
  end,
})
```

## Other Notes

- Filenames are auto-normalized (e.g., "My Shopping List" → `my-shopping-list.md`) to prevent duplicates