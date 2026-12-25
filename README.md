# Gitea for BB

Browse and act on Gitea issues and pull requests from BB, and let a BB agent fix or merge your pull requests. All Gitea access goes through the [`tea`](https://gitea.com/gitea/tea) CLI; BB stores no Gitea token.

## Requirements

- BB with bundled plugin SDK 0.6.146 or newer. The thread tab, header button, context row, context card row and sidebar badge use the SDK 0.6 slots.
- `tea` 0.15.1 or newer, signed in with `tea login add`.
- A BB project whose `origin` remote points at the Gitea instance, or repositories listed in `extraRepos`. Agent features need a project checkout.

## Install

```sh
bb plugin install https://github.com/scowalt/bb-plugin-gitea.git
bb plugin update gitea --yes   # later, to update
```

This installs `main`, and an update takes its latest commit. An install pinned to a tag or tracking a version range gets nothing newer than `v1.0.9`, the last tag. To move it to `main`, note your settings with `bb plugin config gitea`, run `bb plugin remove gitea`, which deletes them, and install again.

The plugin id is `gitea` and it adds the `bb gitea` command. This fork is [scowalt/bb-plugin-gitea](https://github.com/scowalt/bb-plugin-gitea); the original upstream is [Nick-Motion/bb-plugin-gitea](https://github.com/Nick-Motion/bb-plugin-gitea).

## Configure

| Setting              | Default             | Meaning                                                                                          |
| -------------------- | ------------------- | ------------------------------------------------------------------------------------------------ |
| `baseUrl`            | `https://gitea.com` | Gitea root URL. HTTPS is required except on localhost. A path prefix such as `/gitea/` is kept.  |
| `teaProfile`         | auto                | `tea` login to use. Leave empty when one login matches `baseUrl`.                                |
| `extraRepos`         | empty               | Extra `owner/repo` names, comma or space separated.                                              |
| `cacheEntryLimitMiB` | 16                  | Largest Gitea response the plugin reads and caches, in MiB. Larger responses fail with an error. |
| `cacheLimitMiB`      | 64                  | Memory for each display cache (conversations, diffs, lists, blockers), in MiB.                             |

```sh
bb plugin config gitea set baseUrl https://gitea.example.com
bb plugin config gitea set extraRepos owner/repo,team/project
```

Repositories are the union of matching project `origin` remotes and `extraRepos`.

## Panel

The Gitea panel has five tabs: **My PRs**, **My Issues**, **Issues**, **Pull requests**, and **Auto-fixers**. Lists filter by repository, state, and text. **My Issues** shows issues assigned to the signed-in account (not pull requests); creating an issue from that tab assigns it to you. Creating from **Issues** does not automatically assign anyone.

**Issues** and **My Issues** have a **Hide blocked** switch in the filter bar, on by default. It hides open issues with open Gitea dependencies, not issues with a particular label. Closed dependencies do not block. Failed or incomplete dependency checks stay visible with an **Unverified** badge; they are not confirmed ready. Turn the switch off to see all matches. The My Issues tab badge still counts all assigned open issues.

An issue or pull request opens on **Conversation**, where you can:

- comment, and edit or delete your own comments;
- add or remove labels and assignees from the repository's options;
- close or reopen, and mark a pull request as a draft or ready;
- review (comment, request changes, approve);
- see checks (click one to open its run) and reviews;
- follow issue sidebar links: **Blocked by** and **Blocking** come from Gitea dependencies, while **Related references** are issue mentions in the description and comments (`#N`, `owner/repo#N`, or same-instance issue URLs). Clicking one opens that issue in the Gitea plugin panel. These are not editable relationships; failed dependency reads show **Blockers unavailable** rather than an empty list.
- start an agent immediately (**Send agent** for an issue, **Review with agent** for a pull request), then open its BB thread. It uses the saved `agent-execution` selection or the project's execution defaults; there is no draft/composer step.

**Files changed** shows a file tree and diffs, unified or split. Click the `+` beside a line to leave a line comment; existing line comments appear under their line and in the conversation.

List rows also have **Start** (issues) and **Review** (pull requests). Successful manual sends append a persistent link, including sends from `bb gitea send-agent`. Lists and details show clickable **⚡ agent** badges, numbered when there are multiple threads; details also have an **Agents** sidebar section. Badges refresh when another client sends an agent. Like the GitHub plugin, these are historical associations, not live running-status indicators, and archiving or deleting a thread does not erase the record. Auto-fixers keep their separate controls and status indicators.

New link history is scoped to the configured Gitea server and login. Older single-thread links still open from detail; threads created through the former unlinked **Draft with agent** flow cannot be reconstructed automatically.

### A thread's pull requests

The side panel of a BB thread shows a **Gitea** table of every pull request associated with the thread, one row each, with the pull request, its **Review** status and its **CI** status. A pull request is associated with a thread when:

- the thread created it with `tea pr create`, `tea pulls create`, or `tea api -X POST …/pulls`. When the command cut its output down to `pulls/<n>` or a line holding only the number, as `| grep -o 'pulls/[0-9]*'` or `| jq -r .number` do, the plugin searches Gitea for the pull requests the tea login created while the command ran and links those with a number the output named. `#<n>` in the output does not count;
- the thread ran `git push` and Gitea answered with a `remote:` line that names the pull request;
- the plugin started the thread for it, with **Send agent**, **Review with agent**, or an auto-fixer;
- someone linked it with `bb gitea link`;
- a child thread has it, up to four levels down. Its row says **from child** and the child's title under the pull request's title. Opening the table reads new commands from at most 50 of those threads; the others are read when they go idle.

Hover a pull request's name to see how the thread got it. When Gitea says a pull request was created before the command that printed its URL ran, or that it does not exist, the row disappears, unless the thread also pushed to it or linked it: the URL came from other text the command printed, such as the new pull request's body. Issues the thread was started for or linked to follow the pull requests, with their title and **Issue · Open** or **Issue · Closed**. An old thread's history is read the first time its table opens, and the table says **Scanning thread history…** until that finishes.

The table has no description, comments or diff; click a row to open the item on Gitea. Review is **Changes requested** if any reviewer's latest approving or rejecting review requests changes, otherwise **Approved**, otherwise **Awaiting** the requested reviewers and teams that have not reviewed yet, otherwise **No review**. A requested reviewer who only commented, such as a review bot, is not awaited. CI comes from the head commit's statuses: **Passing**, **N failing** (click it to open the first failed check), **Running**, **No CI**, or **Unknown** when the status could not be read. Merged and closed pull requests show only **Merged** or **Closed**. A pull request the plugin has not read yet shows placeholders, and one it cannot read shows **Couldn't load** with Gitea's error. One row that fails to load does not hide the others.

The table reads what the plugin last stored, and the plugin refreshes it in the background: an open pull request or issue every 30 seconds while someone has its thread open and every 10 minutes otherwise, a closed one every 5 minutes or 6 hours, and a merged pull request never. Each refresh of an open pull request reads its reviews and CI again. Changes made through the plugin, such as a comment or a merge, are read again at once. **Refresh** asks for every open row, and every row not read yet, to be read again. A failed read keeps the last known state, shows a warning with Gitea's error, and backs off up to an hour. The refresher reads one item at a time and starts at most 12 tea calls in any 30 seconds: an open pull request costs three or more, and anything else one.

The thread header shows the count once a thread has one, with how the pull requests stand, worst first: **3 PRs · 1 failing** when any open pull request's CI fails, **2 PRs · CI running** while CI runs, **2 PRs · all merged**, and otherwise the merged count, such as **3 PRs · 2 merged**. Issues are not counted. Clicking it opens the table. When the Git plugin's **Commit** button also shows, the count comes first and Commit joins its menu.

The same pull requests show in the thread itself, so you can follow their CI without opening the table:

- The row above the composer lists them as **#n** pills in the colours of their table chips: green when CI passes, red when it fails, yellow while it runs, grey without CI or when CI could not be read, purple when merged, grey when closed or not read yet. Pull requests that can still change come first, and past three the rest collapse to **+N**. Hover a pill to see the pull request and its state.
- When the pane shows the thread context card instead of that row, the card has one row per pull request with **#n**, its title and the table's chip, and a **+N more pull requests** row past three. bb shows the card only while the `threadContextCard` experiment is on.
- A sidebar row shows how many pull requests its thread has, in a pill that is red when any open pull request's CI fails, yellow while CI runs, purple when all are merged and green otherwise. Hover it for the breakdown and each pull request. The pill needs the `threadRowMetadata` experiment and **Organize → Rows → Metadata** turned on, and shows only in bb's own sidebar or in a plugin's thread list that draws `experimental_ThreadRowMetadata`.

Clicking a pill, a card row or **+N** opens the table. None of them shows while the thread has no pull request. While bb shows a thread's header, context row or card, the plugin reads the thread's new commands every 30 seconds and keeps its open pull requests on the 30-second refresh. Sidebar badges read only what the plugin stored, so a long sidebar costs no tea calls and no history reads.

To attach an item to a thread that already exists, such as a pull request the thread lands but did not open, run `bb gitea link <issue|pr> <owner/repo> <number>` from that thread, or pass `--thread <thread-id>`. An issue or pull request URL on the configured server works in place of the three arguments. The link gets the same **⚡ agent** badge and **Agents** entry as a send. Linking an item that is already linked changes nothing. `bb gitea unlink` takes the same arguments and removes the link. Linking reads the item from Gitea to check that it exists and is the kind you named; it writes nothing to Gitea. A linked pull request's review and CI appear after the next background read.

## Gitea environment

When you start a thread, pick **Gitea** in the environment picker. Its menu has these parts:

- **Work in**: **New worktree** or **Existing worktree**, the same choices as BB's Worktree environment.
- **Your branches**: branches with an open pull request from you, newest pull request update first, then branches whose last commit is yours, newest commit first.
- **Other branches**: all other branches of the project's Gitea repository, newest commit first. This section is hidden until you select **Show other branches** or type a search.

A branch with a pull request shows the pull request title, with the branch name below it, and a badge with its number. The color shows the pull request's state:

| Color  | State |
| ------ | ----- |
| Grey   | Draft, or open with no CI statuses |
| Red    | CI failing |
| Yellow | CI running |
| Green  | CI passing |
| Purple | Merged |

The badge shows the newest open pull request for the branch, or else the newest merged one. Merged badges come from the 100 most recently updated closed pull requests. CI states load after the branch list, so badges start grey and then change color. The CI states of other people's pull requests are read only when **Other branches** is shown, for at most 100 of them. A passing or failing result is kept for 5 minutes per commit, and a running one for 20 seconds.

With **New worktree** and no branch picked, the thread gets a new branch from the default branch. Picking a branch creates a worktree on that branch itself. The plugin fetches the branch from `origin`, then uses the local branch or creates one that tracks `origin`.

Under **Existing worktree**, pick a worktree, then pick **Keep current branch** or a branch. A branch switches that worktree to it. The switch fails if the worktree has uncommitted changes.

The environment is available only when the `origin` remote of the project's checkout is on the configured Gitea instance. Branches from forks are not listed, because they cannot be checked out from `origin`. Worktrees go under the plugin's data folder on the machine that has the project checkout. The plugin does not copy `.worktreeinclude` files into new worktrees.

## Auto-fix and Auto-merge

Pull request rows in **My PRs** and **Pull requests** have two independent switches, both off by default:

- **Auto-fix**: fix CI failures and address review feedback. It may commit, push, rebase, reply to and resolve review comments, and mark a WIP pull request ready. It never merges.
- **Auto-merge**: merge once permissions, branch protection, required checks, approvals, and conflicts allow. It never changes code.

Turning either on starts an auto-fixer: a hidden BB thread that watches the pull request until it is merged or closed, or until it needs you. Changing a switch updates the same thread. Turning both off stops it and archives the thread. **Retry** resumes a failed or needs-you auto-fixer.

Closed or merged PRs automatically archive their auto-fixers, including paused and failed sessions. BB stops the thread, withdraws plugin-owned queued messages, and retires its terminals and managed environment through the thread archive lifecycle. Failed cleanup retries automatically. Archived sessions are hidden by default; select **Show archived** to view their history. A reopened closed PR can start a new auto-fixer.

Auto-fixers run on the host of the repository checkout discovered by the plugin. Install `tea` and sign in on that host as well as the BB server host. If BB has retired a failed auto-fixer’s workspace, Retry starts a replacement thread and preserves the archived one.

While idle, an auto-fixer waits with `bb gitea pr-watch`, which checks the pull request record and its combined CI status every 30 seconds and returns as soon as either changes. It rereads the full diff and conversation only after a change.

Gitea has no native auto-merge. The auto-fixer acts with your `tea` login's permissions, and the limits above are enforced by its instructions, not by Gitea. A reported merge or close counts only when Gitea confirms it.

The top of **My PRs** has **Auto-fix all** and **Auto-merge all**. When on, the plugin checks every five minutes, and immediately when switched on, and starts auto-fixers for your open pull requests that have none. The same bar picks the model for new auto-fixers.

## CLI

Every panel action has a `bb gitea` command. Read commands accept `--json`.

```sh
bb gitea status | repos | refresh
bb gitea issues|my-issues [owner/repo] [--state open|closed|all] [--query text] [--hide-blocked]
bb gitea prs|my-prs [owner/repo] [--state open|closed|all] [--query text]
bb gitea show <issue|pr> <owner/repo> <number>             # live read
bb gitea conversation <issue|pr> <owner/repo> <number> [--refresh]
bb gitea files <owner/repo> <number> [--refresh]
bb gitea create-issue <owner/repo> <title> [--body text]
bb gitea comment <owner/repo> <number> <body>
bb gitea comment-edit <owner/repo> <number> <comment-id> <body>
bb gitea comment-delete <owner/repo> <number> <comment-id>
bb gitea line-comment <owner/repo> <number> <path> <line> [--old] <body>
bb gitea options <owner/repo>                              # labels and assignees
bb gitea metadata <owner/repo> <number> <labels-csv> <assignees-csv>
bb gitea set-state <owner/repo> <number> <open|closed>
bb gitea draft <owner/repo> <number> on|off
bb gitea review <owner/repo> <number> <APPROVED|REQUEST_CHANGES|COMMENT> [body]
bb gitea send-agent <issue|pr> <owner/repo> <number>
bb gitea agent-execution [<provider> <model> <reasoning> [fast|default] | default]
bb gitea thread [<thread-id>] [--scan]                       # this thread by default
bb gitea link|unlink <issue|pr> <owner/repo> <number> [--thread <thread-id>]
bb gitea link|unlink <issue-or-pull-url> [--thread <thread-id>]
bb gitea auto-fix|auto-merge <owner/repo> <number> on|off
bb gitea auto-fixer-status|auto-fixer-retry <owner/repo> <number>
bb gitea pr-watch <owner/repo> <number> [--since token] [--timeout seconds]
bb gitea auto-fixer-thread <thread-id>
bb gitea auto-fixers
bb gitea automation-defaults [fix|merge on|off]
bb gitea auto-fixer-execution <provider> <model> <reasoning> [fast|default]
```

Comment ids come from `bb gitea conversation ... --json`. `--old` puts a line comment on the removed side of the diff.

`thread`, `link`, and `unlink` use the thread they run in when no thread is given; outside a thread they need one. `thread` prints one line per pull request, such as `merged    owner/repo#12  Title  (opened)`, and `--json` prints the table's data. `--scan` reads the thread's whole history again.

## Behavior and limits

- `conversation`, `files`, and the panel read through a short in-memory cache (about 15 seconds for conversations and lists, 5 minutes for diffs) and refresh in the background. Repository discovery is reused for 30 seconds and label and assignee options for 60 seconds; `bb gitea refresh` clears both. Any write through the plugin clears the affected entries. `show`, `issues`, `prs`, `my-prs`, `my-issues`, auto-fixers, and merges always read Gitea directly.
- Lists cover at most 50 repositories and 200 items. Hide blocked checks dependencies only for matching open issues within that cap, with at most eight concurrent tea requests. Checks stop once an open blocker is found, or after ten pages; incomplete results are unverified. Blocker checks are cached for 15 seconds without serving stale results; Refresh, writes, and account/settings changes invalidate them. A filtered list may be empty while additional issues exist beyond the cap; narrow the repository or search.
- Comments and reviews stop at 500, files at 500, checks at 100. Results that hit a cap say so.
- Checks come from commit statuses.
- Gitea marks a draft by title prefix. `draft on` adds `WIP: `; `draft off` removes `WIP:` or `[WIP]`.
- Agent threads started with **send-agent** are told not to write to Gitea unless asked. Auto-fixers are the exception, within their switches.

## CI

Woodpecker runs the existing TypeScript, unit/UI tests, and headless server/app/host
build on pushes and pull requests. Node 24.20.0, Bun 1.3.11 and bb-app 0.48.1 are
pinned. Tests use fake `tea`; CI gets no Gitea login, BB server, publishing token,
or host socket and does not install or reload the plugin.

The unchanged `package-lock.json` remains authoritative. Bun's frozen import
creates a disposable `bun.lock`, not a second maintained lock. Npm bootstraps only
the pinned Bun tool; native tooling uses the Node image's matching node-gyp and
system Python. Existing SDK/deprecation warnings remain visible; no SDK update,
minimum-version matrix proof, or published bundle is implied.

Install the staged Gitleaks hook before committing:

```sh
mise trust
mise install
mise exec -- lefthook install
```

## Development

```sh
npm install
npm run typecheck
npm test
bb plugin build .
```

Tests use a fake `tea` and never contact Gitea.

Design provenance: the approved filter-bar switch and its discarded alternatives are preserved on the local `prototype/blocked-issues-filter-thr_muruxj7g2u` branch (approval captured in `8661c96`). Only the selected interaction is implemented here.

## License

MIT. Adapted from the My GitHub plugin in [BB](https://github.com/get-bb/bb).
