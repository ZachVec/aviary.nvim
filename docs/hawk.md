# Hawk

<!-- vimdoc: hawk.show() aviary.hawk.show() -->

Hawk reviews Git versions in a dedicated tab.
Staging, committing, pushing and creating PRs remain with your existing Git tools.
See [installation](../README.md#installation) and
[requirements](../README.md#requirements).

```lua
require("aviary").hawk.show()
```

Each call opens a new Review tab. Review takes the Git worktree from Neovim's
global cwd at opening. The current file, `:lcd` and `:tcd` do not affect it.
Later `:cd` calls affect where new Reviews open. Outside Git, Hawk warns and
leaves the current tab in place.

## Review

The bottom buffer starts with a `style` row set to `direct`, followed by empty
`old` and `new` inputs and the change list.

The `hawk` action opens `vim.ui.input()` on an endpoint row, `vim.ui.select()` on
the `style` row, and opens a preview on a change row. Enter invokes this action
by default. The endpoint input starts with the current draft, and the style
selector marks the current value as `[current]`. Confirming applies the value to
the row that opened the prompt. An empty or whitespace-only endpoint input clears
the value. Cancelling preserves the draft.

Both endpoint rows accept a Git revision such as a branch, tag, commit SHA or
`HEAD~2`, as well as `::index` for the staging area. Each refresh resolves revisions
and reads the current index as needed. `HEAD` works in a detached worktree, and an
unborn `HEAD` causes a Git error when the comparison uses it. If a comparison
reads the index and finds an unmerged path, it reports an error.

| Key | Action |
| --- | --- |
| Enter | Run `hawk` on the current row |
| `r` | Refresh the list using both endpoint drafts and the selected style |
| `x` | Run `toggle_check` on the current change |
| `X` | Run `toggle_all` on the change list |
| `q` | Close Review |

The `old` and `new` inputs must have a value for the refresh to run; an empty
`style` also skips the refresh. Edits, repository changes and moving between
tabs leave the list as shown until the next manual refresh. A failed comparison
displays a diagnostic and leaves the drafts, last list and previews available.
Fix the inputs or repository state and press `r` again.

The `direct` style compares `old` with `new`. Either side can be `::index`.
For example, `HEAD → ::index` shows the changes staged for the next commit.

The `merge-base` style compares the common ancestor of the two revisions with
`new`. When `new` is `::index`, Git finds the common ancestor of `old` and
`HEAD` and compares it with the index. For example, `main → ::index` shows the
net changes since the common ancestor with `main`, including staged changes.
`old` must be a revision when the endpoints differ. Unrelated histories report
a Git error.

Comparing `::index` with itself in either style produces an empty change list.
Changing the style updates its draft. Press `r` to apply it.

The initial list title is `Review #{id}`. After a successful comparison it
includes `old` and `new`. The `style` row shows a fixed icon before its label.
Commit hashes in titles are abbreviated to seven characters.

Change rows display repository-relative paths in order.
Each row shows a read mark, status, full path and added/deleted line counts,
such as `[ ] M lua/aviary/hawk/init.lua +12 -3`. Renames display both paths.
Counts use `10k+` at 10000 lines or more. Long rows follow the window's
`wrap` setting.

The `toggle_check` action switches a change row between unread `[ ]` (`Normal`)
and read `[x]` (`DiagnosticOk`). The `toggle_all` action marks every change read,
or clears every mark when all changes are already read. Read marks belong to the
current list in each Review tab. A successful refresh keeps the mark for entries
whose paths, status and captured versions are unchanged; new or changed entries
start unread. The first refresh starts every entry unread.

`hawk` on a change loads the selected file into the readonly `old` and `new`
windows and keeps the focus in the list. Both previews open at the first change
and use the blobs captured at refresh. `]c` and `[c` move between changes in
either preview. An open preview uses its captured blobs across list refreshes.
Binary and submodule entries show a description in each pane. Selecting another
item or closing the tab cancels pending preview reads.

Preview buffer names use the tab ID and side, as in `2:old/lua/main.lua` and
`2:new/lua/main.lua`. Renames use the original path on the left and the new path
on the right.

## Buffers and windows

<!-- vimdoc: hawk.nvim-buffers -->

Review owns two readonly version windows above a full-width readonly list. All
three windows use `winfixbuf`. The version windows use Neovim diff.

Complete UI creation is transactional. Failure cleans up the attempt and
restores the source window. Closing any owned window or wiping an owned buffer
ends Review and cancels pending reads. Last-tab closure uses native `qall` with
unsaved checks and confirmation. Each new Review starts with empty inputs.

## Configuration

```lua
require("aviary").setup({
  hawk = {
    keymaps = {
      close = { "q" }, hawk = { "<CR>" }, refresh = { "r" },
      toggle_all = { "X" }, toggle_check = { "x" },
    },
    actions = {},
  },
})
```

Each key array replaces defaults. Use `{}` to disable an action's keys. To
change the keys for the row action, set `hawk.keymaps.hawk`. To override how
the row action handles input or previews, supply `hawk.actions.hawk`. Actions
can also supply handlers for custom mappings. Supply a handler for every mapped
action. Review installs the mappings in its list buffer when it opens.

Actions receive the owning Tab. An input callback can use the row captured when
the prompt opened while that row still belongs to the open Tab.

| Method | Behavior |
| --- | --- |
| `tab:current()` | Return the selected row and its one-based buffer line. A `meta` row exposes `label`, `value` and `input`. A `diff` row exposes `path`, `checked` and the change metadata. |
| `tab:changes()` | Iterate the current change rows and their one-based buffer lines. Metadata rows are omitted. Rows are borrowed for the iteration. |
| `row:edit(value)` | Update a metadata row's draft with a single-line string. Follow with `tab:render(lnum - 1, lnum)` to redraw that row. |
| `row:toggle_check()` | Toggle a diff row's read mark. Follow with `tab:render(lnum - 1, lnum)` to redraw that row. |
| `row:jump(tab)` | Preview a diff row |
| `tab:render(first, last)` | Redraw a zero-based half-open range of list lines. Use `-1` for the end of the list. |
| `tab:refresh()` | Refresh the comparison using both endpoint drafts and the selected style |
| `tab:close()` | Close the Review |

The `style` row is a metadata row with the choices `direct` and `merge-base`.
For example, add an action that shows the selected path.

```lua
require("aviary").setup({
  hawk = {
    keymaps = {
      show_path = { "<leader>hp" },
    },
    actions = {
      show_path = function(tab)
        local row = tab:current()
        if row.kind == "diff" then
          vim.notify(row.path)
        end
      end,
    },
  },
})
```

### Revision picker

The default action accepts any Git revision. Bind an additional action to pick a
branch or tag with your picker. The default input accepts expressions such as
`HEAD~2` and the literal `::index`. Endpoint rows use the `revision` input kind.

```lua
require("aviary").setup({
  hawk = {
    keymaps = {
      pick_revision = { "<leader>hr" },
    },
    actions = {
      pick_revision = function(tab)
        local row, lnum = tab:current()
        if row.kind ~= "meta" then
          return
        end
        if row.input.kind ~= "revision" then
          return
        end
        local refs = vim.fn.systemlist({
          "git", "-C", row.input.root, "for-each-ref",
          "--format=%(refname:short)", "refs/heads", "refs/remotes", "refs/tags",
        })
        vim.ui.select(refs, { prompt = "Revision:" }, function(value)
          if value then
            row:edit(value)
            tab:render(lnum - 1, lnum)
          end
        end)
      end,
    },
  },
})
```

Replace `vim.ui.select` with your picker's selection function when you use one.

Full contracts live in [Hawk and Tab](../lua/aviary/hawk/init.lua)
and [Row](../lua/aviary/hawk/snapshot/row.lua).

The former `common` and `review` configuration sections are replaced by
`hawk.keymaps` and `hawk.actions`. Feature names and `select_feature` are removed;
use `aviary.hawk.show()` without arguments, replacing the root `review()` action.
The input fields replace the old version picker and its `b`, `B`, `f` and `F` bindings.
The `style` row replaces the old `t` toggle; select it with Enter and press `r`.
The former `merge` style value is now `merge-base`.

There is no custom highlight configuration. The former comments feature and
`hawk.comments` options have been removed.

<!-- vimdoc: hawk.nvim-health -->

`:checkhealth aviary.hawk` reports Git availability for Review.
