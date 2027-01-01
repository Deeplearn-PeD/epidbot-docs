# Audit Trail & Verification

Every EpidBot answer carries its trail behind it: the question, the data it
used (pinned by content hash), every tool call with its exact arguments and
output, when it ran, and who reviewed it. Most AI products hide this path;
in public health an answer you cannot open is an answer you cannot trust.

This chapter shows how to **read** the trail, **verify** that nothing was
modified, **re-run** an analysis to see whether the answer still holds,
**export** everything as a Git repository, **review** — inside EpidBot or
offline with nothing but Git — and **import** an audit produced elsewhere.

## Opening the trail

Open any chat session and click **Audit** in the toolbar above the
conversation. The audit drawer opens over the chat; it is read-only, so
browsing it never changes the session.

At the top you see:

- a **capture status chip** — `Full trail` (every turn recorded), `Partial
  trail` (some answers predate the trail) or `No trail` (a legacy session;
  only tool-usage counts are shown);
- a summary line — turns, tool calls, datasets, messages;
- the **root hash** — the fingerprint of everything recorded. Click it to
  copy. Every export, review and replay is bound to this hash: if a single
  recorded byte changes, the hash changes with it.

!!! tip
    The interface language of the drawer follows your EpidBot language.
    Screens of findings and summaries are rendered in English, Portuguese,
    Spanish, Chinese or Arabic; the evidence itself is always shown as
    recorded.

## The scorecard

Below the header, five categories summarise the health of the trail:

| Category | What it judges |
|---|---|
| **Trail** | Is every answer covered by a recorded turn? |
| **Integrity** | Do the recorded hashes still match the stored content? |
| **Data** | Did any dataset used in the analysis change or disappear since? |
| **Reproducibility** | Can the recorded code be re-run, and does it still produce the same output? |
| **Review** | Has the session been reviewed, and is the review current? |

Each line shows a status (ok / attention / problem) with a one-line
explanation.

## Findings

Under **Findings**, the drawer lists everything an auditor should look at
before trusting the answer — each with a headline and the specifics:

- *Dataset changed since use* / *Dataset no longer exists* — the data behind
  an answer moved after the fact (the answer may still be right; the trail
  names the dataset and the turns affected);
- *Replay produced different output* — the recorded code was re-run and no
  longer reproduces the answer;
- *Tool calls that failed*, *Results the model never saw* — what to double
  check in the answer;
- *Stored content modified*, *Record chain broken* — integrity problems
  (these should never appear; if they do, treat the session as suspect);
- *Not reviewed*, *Review predates newer turns*, *Reviewed by the author* —
  the state of the human sign-off.

## Turn evidence

Expand any turn under **Turns** to see everything behind that answer:

- **Question** and **Answer** as recorded;
- **Numbers in the answer** — every number quoted in the answer, and whether
  it was found in that turn's tool outputs. A number flagged *not found in
  any tool output (computed by the model?)* deserves a second look;
- **Tool calls** — expand one to see its exact arguments and the output the
  model saw (and the untruncated output when it was kept);
- **Data used** — each dataset with its content hash (md5) and whether it is
  unchanged, changed or gone since the turn;
- **Model and environment** — which model answered, app version, commit,
  prompt and tool-registry hashes, sandbox image.

## Checking that nothing was modified

The trail is hash-chained: each turn seals the previous one. The drawer
verifies stored content against its hashes on every load; tick **Re-hash
content** in the header to also re-hash every stored tool output (slower,
but proves nothing was modified after the turn). A green **Integrity** line
means every hash matched.

## Re-running an analysis (replay)

Inside a turn that ran Python or SQL, the **Replay** section has a
**Re-run now** button. EpidBot re-executes the recorded code, in the
recorded order, in its sandbox — in a private workspace, so your session
files are never touched — and compares each output with what the model saw
at the time. Only what *cannot* match is normalised (execution times,
workspace paths, generated figure names); everything else must be
identical.

Each re-run is one of:

| Result | Meaning |
|---|---|
| **identical** | The output matches after normalisation — evidence the answer still holds |
| **different** | The output differs; the line-by-line diff is shown |
| **failed** | The re-run raised an error |
| **refused** | Today's safety rules do not allow the recorded code |
| **skipped** | The call recorded nothing runnable, or the replay budget ran out |

The replay also names the state of every dataset it used:

| Data state | Meaning |
|---|---|
| **current dataset** | The file's hash still matches the recorded pin |
| **pinned snapshot** | The data changed, so the replay read the copy an export kept |
| **dataset changed since** | No copy was kept; the code ran against today's data — a difference may come from the data, and the findings say so |
| **dataset no longer exists** | Same, but the file is gone |

Replays are recorded as part of the trail: who ran it, when, and what came
out — they travel with exports and feed the Reproducibility score.

!!! note
    Re-running costs compute, so it requires **write access** to the
    session (see [Sharing](sessions.md)), runs one replay per user at a
    time, and only on the server's sandbox.

## Reviewing in the app

At the bottom of the drawer, the **Review** section records a human
sign-off:

1. Choose a verdict — **Approved**, **Changes requested** or **Rejected**.
2. Write what you checked in the note field.
3. Click **Sign off**.

The sign-off is recorded against the session's exact state (turn count and
root hash). If new turns are added later, the drawer marks the review
*newer turns since this review* — the approval does not silently stretch
over work nobody reviewed. A review by the session's own author is marked
*self review*.

!!! note
    In-app review requires **write access** to the session and the
    **human review** feature (Team plan and above).

## Exporting as a Git repository

The **Export as a Git repository** section builds a self-contained
repository with the questions, answers, every tool call, the code that ran,
the datasets by content hash, the artifacts and the review log — **one
commit per turn**, authored by the asker with the date the turn happened.
`git log` reads as the chronology of the analysis.

Options:

| Option | Choices |
|---|---|
| **Format** | Git bundle (one file, keeps the history) or Zip (tree only) |
| **History** | One commit per turn, or a single snapshot commit |
| **Users** | Real usernames, or pseudonyms (`User-A`, …) |
| Checkboxes | Include the datasets used · Include full tool outputs · Include figures and files · Include the system prompt · Mask credentials |

Very large exports drop data snapshots first, then the biggest artifacts —
each removal appears as a warning in the export card. When the build
finishes, **Download** gives you the file (a `.bundle` clones with
`git clone x.bundle`; the zip unpacks anywhere).

A pseudonymous export has a different root hash than the server's — the
server keeps the original alongside it, so the two can still be tied
together.

## Verifying an export offline

The repository ships a verifier. Nothing about it requires EpidBot:

```bash
git clone session-42-audit.bundle audit-42
cd audit-42
python3 verify.py
```

`verify.py` re-hashes every file against `MANIFEST.json` and recomputes the
manifest's root hash. Compare that hash with the one EpidBot shows for the
export — if they match, the repository is exactly what the server recorded,
byte for byte.

Inside you find `transcript/` (one human and one full record per turn),
`evidence/tools/` (arguments and outputs), `code/runs/` (the Python and SQL
that ran), `data/` (datasets by hash, snapshots when included),
`artifacts/`, `environment/` (app version, commit, prompt hash), `review/`,
`replay/`, `README.md`, `MANIFEST.json` and `ro-crate-metadata.json` (an
RO-Crate 1.2 descriptor for archival tooling).

## Publishing to a Git archive

An audit that lives only on the server can be archived: with a completed
bundle export, the export card shows **Publish to** — pick one of the
server's configured archive remotes and click **Push**. The push sends
exactly the registered bytes to a branch dedicated to that export
(`audit/session-…`), and every attempt is recorded in the export.

You can always publish to **your own** Git server instead — click *Push to
your own Git server instead* for ready-made commands:

```bash
git clone epidbot-audit-session-42-1a2b3c4d.bundle audit
cd audit
git remote add origin <YOUR_REPOSITORY_URL>
git push -u origin main --tags
```

Remotes are configured by an administrator (see the [configuration
section](#administrator-configuration)); EpidBot never contacts a
user-supplied URL.

## Reviewing without an EpidBot account

A colleague with no account can review straight in the exported repository:

1. Clone the bundle and open `review/reviews.jsonl` — `review/REVIEW.md`
   explains the format.
2. Append one JSON line with your verdict:

   ```json
   {"verdict": "approved", "note": "Checked the SQL against the SINAN layout", "reviewer": "Bia"}
   ```

   Accepted verdicts are `approved`, `changes_requested` and `rejected`.
   The log is **append-only** — never edit or remove existing lines.
3. Commit (a cryptographic signature is honoured if you use one:
   `git commit -S`) and send your commits back as a Git bundle:

   ```bash
   git bundle create review.bundle audit/<export-id>..main
   ```

4. Whoever holds the EpidBot account opens the session's audit drawer,
   clicks **Import review commits…** and uploads the bundle.

EpidBot only accepts commits that extend a known export of that session,
touch nothing but the review log, and only append. A commit with an
invalid signature is refused; each imported review keeps its commit hash,
author and signature verdict next to the reviewer name the line claims —
so the timeline shows exactly who signed, in what capacity, and whether
the signature verified.

## Importing an audit from elsewhere

Received an audit from another team or another EpidBot instance? Open
**Audit repositories** in the sidebar and click **Import repository** — a
Git bundle or the zip export. EpidBot verifies the whole tree with the
same rule the shipped `verify.py` applies.

- **Verified:** every file matches its hash — the drawer opens it
  read-only, like any session trail.
- **Does not verify:** the repository is *accepted and labelled* — the
  drawer tells you which files were modified, which are missing and which
  are not listed in the manifest. Establishing that a repository was
  tampered with is a legitimate outcome, and EpidBot states it plainly
  instead of refusing the file.

Nothing in an imported repository is executed or trusted as code; imports
are private to the importer (an administrator can open them, and that is
logged), and each user may keep a bounded number of them — delete old ones
from the same page.

## Who can do what

| Action | Owner | Write-shared | Read-shared | Admin |
|---|---|---|---|---|
| View the trail | ✓ | ✓ | ✓ | ✓ (logged) |
| Sign off in the app | ✓ | ✓ | — | ✓ |
| Re-run a turn | ✓ | ✓ | — | ✓ |
| Export | ✓ | ✓ | ✓ | ✓ |
| Publish to a remote | ✓ | ✓ | — | ✓ |
| Import review commits | ✓ | ✓ | — | ✓ |

In-app review, review import and other review actions additionally require
the **human review** feature (Team plan and above). An admin opening
somebody else's session audit is always logged.

## Administrator configuration

Archive remotes are configured in `config.yaml` under `audit`:

```yaml
audit:
  archive_remotes:
    - name: archive
      url: https://git.example.org/health-audits/epidbot.git
      token_env: GIT_ARCHIVE_TOKEN   # the token lives in the environment, never in the file
      auth: basic                    # or: bearer
      # token_user: x-access-token   # username for basic auth (GitHub/GitLab convention)
      # admin_only: true             # restrict this remote to administrators
  import_max_bytes: 268435456        # largest accepted audit upload (256 MiB)
  imports_max_per_user: 50           # how many foreign audits one user keeps
```

The credential is read from `token_env` at push time and handed to Git
through environment variables — it is never stored, logged or placed in a
URL, and a token pasted directly into the YAML is dropped on load.
Remotes without `admin_only` are available to every user with write access
to the session being archived.
