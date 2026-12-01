<!-- Exported from https://github.com/paulhiggs/bugzilla2github4dvb/issues/2. The description and each comment are between the HTML comment markers below, exactly as on GitHub, so the issue can be imported again. -->

# Read the email-to-GitHub-login mapping from a CSV file (-n)

| Field | Value |
| --- | --- |
| Issue | #2 |
| State | closed (completed) |
| Labels | enhancement |
| Author | paulhiggs |
| Created | 2026-12-01T00:12:48Z |
| Closed | 2026-12-01T10:21:57Z |
| Original URL | https://github.com/paulhiggs/bugzilla2github4dvb/issues/2 |
| Comments | 6 |

<!-- description:start -->
## Goal

Read the mapping from Bugzilla email addresses to GitHub logins from a CSV file named on the command line with a new option, `-n FILE`. The mapping would no longer have to be written into `EMAIL2LOGIN` in the script.

This is the "GitHub logins for contributors" to-do item in [DVB-README.md](https://github.com/paulhiggs/bugzilla2github4dvb/blob/master/DVB-README.md#before-a-permanent-migration).

## Why

- **Privacy.** The mapping holds contributors' email addresses. If it lives in the script, the addresses are published in this public repository. A CSV file can stay private, outside the repository.
- **Maintenance.** Contributors' GitHub logins are being collected in a spreadsheet. The same file could then feed the script directly, without editing code.

## Proposed behaviour

- `-n FILE` reads the CSV file before the bugs are converted. It works the same way with `-x` (XML export) and without it (Bugzilla REST API).
- **Columns** are found by name in the header row: `email` and `github_login`. Other columns, such as `name`, are ignored. This means the CSV already used to collect logins (`name,email,github_login`) works as it is.
- **Matching** of email addresses ignores case and surrounding spaces.
- **Rows** with an empty `github_login` are skipped. Those people are shown by the part of their email before the `@`, as now.
- A leading `@` in a login is removed.
- **UTF-8** files with or without a byte-order mark are read. Spreadsheet programs often save one.
- **Errors:** the script stops with a clear error if the file is missing or has no `email` or `github_login` column. It warns when the same email address is mapped to two different logins.
- **`EMAIL2LOGIN` in the script** still works. Where both give a login for the same address, the CSV wins.
- The number of mappings read is printed. The addresses themselves are never printed.

## Decided: the import must not notify anyone

The migration must not send notifications or emails to contributors' GitHub accounts. Today a mapped user would get notified twice over:

- **every `@login` mention** in an issue notifies that user when the issue is created or edited, which means one notification per bug they took part in;
- **being made assignee** notifies the user ("assigned you").

So a mapped user should be shown without a mention, and not made assignee:

- **People are shown as a link to their GitHub profile**, written `[@login](https://github.com/login)`. GitHub's Markdown renderer shows it as "@login" linking to the profile, but does not treat it as a mention (checked with the Markdown API). This applies everywhere people are shown: the issue header (From, To, CC), comment authors, attachers and flag setters.
- **No GitHub assignees are set.** The Bugzilla assignee is still shown in the issue header (`To:`). Assigning could be a separate, later step, run on purpose once contributors know about the new repository.
- **Mentions inside comment text** (`@word`) are already turned into code, so they do not notify anyone either.

The same must hold for `EMAIL2LOGIN` in the script, which currently produces `@login` mentions and assignees.

## Questions

- **Unknown logins.** Should a login that does not exist on GitHub be treated as unmapped (shown by its email name), rather than only warned about?
- **Assigning later.** Is a separate option to set GitHub assignees wanted, once the repository is announced? It would notify each assignee once per issue.

## Done when

- [ ] `-n FILE` is accepted and appears in the usage text.
- [ ] The DVB contributors CSV (`name,email,github_login`) can be used without changes.
- [ ] Mapped users are shown as profile links, not `@` mentions, and are not made assignees, so the import notifies no one.
- [ ] Runs without `-n` behave exactly as before.
- [ ] DVB-README.md describes the option and the CSV format.
<!-- description:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T00:28:30Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/2#issuecomment-7296375811 -->
**Comment 1 by paulhiggs, 2026-12-01T00:28:30Z**

The CSV mapping should always be used and is likely to only contain valid Github logins. 

Since this will probably always be a private Github repository, we should have an option to use the full email address in the imported Github issue, also with a mailto: URL associated.

We can think about the "Assigning later" problem at another time. It may be we have a seperate script that can assign issues given an email address, i.e. `assignUser.py -e someone@somewhere.net` 
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T00:38:02Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/2#issuecomment-7296557636 -->
**Comment 2 by paulhiggs, 2026-12-01T00:38:02Z**

Implemented on branch [`issue-2-logins-csv`](https://github.com/paulhiggs/bugzilla2github4dvb/tree/issue-2-logins-csv) (commit 3433588), taking the comment above into account. No pull request yet.

**`-n FILE`: email to GitHub login mapping from a CSV file**
- Columns are found by header name, `email` and `github_login`, in any order and case. Other columns, such as `name`, are ignored, so the DVB `name,email,github_login` file works unchanged.
- Emails match ignoring case and surrounding spaces. A leading `@` on a login is removed. Rows with no login are skipped.
- UTF-8 files with or without a byte order mark are read.
- The script stops if the file cannot be read or a column is missing. It warns, giving the line number rather than the address, if one email has two different logins.
- A login from the CSV overrides `EMAIL2LOGIN` for the same address.
- Only the number of mappings is printed.

**No notifications**
- Mapped users, from the CSV or from `EMAIL2LOGIN`, are shown as `[@login](https://github.com/login)` profile links, not @mentions.
- No GitHub assignees are set. The assignee is shown in the `To:` line only.
- A resumed run no longer sends or compares assignees, so it will not clear assignees added later, for example by a separate `assignUser.py -e someone@somewhere.net`.

**`-m`: full email addresses (from the comment)**
For a private repository, `-m` shows full addresses as `mailto:` links:
- `Jane Doe ([jane.doe@example.com](mailto:jane.doe@example.com))` for someone with no login
- `[@janedoe](https://github.com/janedoe) ([jane.doe@example.com](mailto:jane.doe@example.com))` for someone with a login

Without `-m`, only the part before the `@` is shown, as before.

**Unknown logins**
Following the comment, CSV logins are treated as valid and are not checked on GitHub. The old assignee check (`/users/<login>`) is removed, because there are no assignees left to check.

**Docs**
DVB-README.md now covers the CSV format, `-n` and `-m`. The to-do item is ticked, and a new one is added for assigning issues separately.

**Testing**
I ran the conversion offline (nothing posted to GitHub) on `export.xml` and a test CSV. The CSV had a BOM, mixed-case headers and emails, a leading `@`, a duplicate email and an empty login.
- Without `-n`, the only output changes are the profile-link format and one fewer warning.
- A flag name containing `|` renders correctly in the fields table.

**Notes**
- A resumed run will update issues that are already imported, because the people links change each issue body.
- `_` and `*` in names and addresses are now escaped so they don't turn into italics. Pages look the same; only the raw Markdown differs.
- The `-m` letter and the address format were my choice; easy to change.


---
_Generated by [Claude Code](https://claude.ai/code)_
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T05:33:43Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/2#issuecomment-7301899589 -->
**Comment 3 by paulhiggs, 2026-12-01T05:33:43Z**

Update: `-a` for assigning issues is now on branch [`issue-2-logins-csv`](https://github.com/paulhiggs/bugzilla2github4dvb/tree/issue-2-logins-csv) (latest commit ea467f2). It replaces the separate `assignUser.py -e` idea from the comment above. No pull request yet.

```sh
python bugzilla2github -o OWNER -r REPO -t TOKEN -n logins.csv -a jane@example.com,john@example.com -f
```

**What `-a EMAIL[,EMAIL...]` does**
- It only assigns issues. It does not import, and does not change any issue text, label or milestone.
- It uses only the GitHub API: no XML export and no Bugzilla. It can be run at any time after the import, for example when contributors send their GitHub logins.
- Every address must have a login in the `-n` CSV (or `EMAIL2LOGIN`), and that login must exist on GitHub. Otherwise the script stops before changing anything.
- It lists the imported issues on GitHub and reads who the bug was assigned to from the `To:` line at the top of each issue. Matching issues are assigned to that user, and GitHub notifies them.
- Existing assignees are kept, and issues already assigned to the user are skipped.
- GitHub only assigns users with access to the repository, so the script warns when an assignment does not happen.
- `-a` can be given more than once. Without `-f`, nothing is changed.

**Matching depends on how the issues were imported**

| The `To:` line shows | Matched by | Reliability |
| --- | --- | --- |
| Full address (imported with `-m`) | Full address | Exact |
| `[@login](…)`, or `@login` from older imports | The address's GitHub login | Exact |
| `Jane Doe (jane)` (imported without `-m`) | `jane` only | Could also be another "jane" at a different domain |

For the last case, the script names each issue matched this way and warns at the end. If two `-a` addresses have the same part before the `@`, it stops and asks for them to be given in separate runs.

If `-a` will be relied on later, importing with `-m` is the only way to make every match exact. Users who already had a login at import time match exactly either way.

**Testing**
I ran it against a mocked GitHub (no real requests), with a check that fails if the XML file is opened.
- Issues showing the full address, the login link, `@login`, or just the part before the `@` were assigned. The last of these was flagged.
- An issue already assigned to the user was skipped.
- These were left alone: an address at a different domain, a different person, an issue the script did not import, a pull request, an issue with no description, and a `To:` line inside a comment.
- The `To:` line of every issue converted from `export.xml` reads correctly.
- A normal import produces the same output as before.

DVB-README.md is updated to match.


---
_Generated by [Claude Code](https://claude.ai/code)_
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T10:22:07Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/2#issuecomment-7308082360 -->
**Comment 4 by paulhiggs, 2026-12-01T10:22:07Z**

Merged into `master` (5f33f02), together with the Bugzilla REST API path from #1. The import now notifies nobody: mapped users are profile links, there are no `@` mentions in the issue text, and no assignees are set.

**One risk to fix before using `-a` on issues imported without `-m`:** those issues show only the part of the address before the `@`, and `-a` then matches on that part alone. In the DVB data, 7 such parts are shared by two different addresses, and 4 of those involve someone who is assigned bugs. So `-a` could assign a bug to the wrong one of the two people. Today it only prints a warning.

Possible fixes:
- refuse to assign on a match by that part alone when the part is ambiguous, using the `name` column of the `-n` CSV to tell people apart;
- or have the import write an unambiguous key into the `To:` line (for example the Bugzilla user id), so `-a` can match exactly without publishing the address.
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T10:27:22Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/2#issuecomment-7308215160 -->
**Comment 5 by paulhiggs, 2026-12-01T10:27:22Z**

**Decided: `-a` must not depend on `-m`.** `-m` is only a display choice for private repositories, and a public repository must never show full addresses. So `-a` has to match exactly from what a normal import writes in the `To:` line, `Name (user)`.

Checked on the DVB data: in all 4 shared user parts that involve an assignee, both addresses have the **same real name**. They are most likely the same person at two email domains, not two people. (In the other 3 shared parts, 2 have different names.)

Proposed change to `-a`:
- Match on both the name and the part before the `@` when the `To:` line has a name. The name comes from the Bugzilla export or the `name` column of the `-n` CSV. Different names are then told apart.
- When the name and the user part are the same, treat the two addresses as one person. The CSV should map both to the same GitHub login. If it maps them to different logins, stop with an error instead of guessing.
- Drop the special matching on `mailto:` addresses, which only works with `-m`.
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T10:32:31Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/2#issuecomment-7308343715 -->
**Comment 6 by paulhiggs, 2026-12-01T10:32:31Z**

Done in `master` (f30d256). `-a` now matches on the name and the part of the address before the `@`, as every import shows them, so it no longer depends on `-m`:
- other CSV addresses with the same name and user part are treated as the same person and must map to the same login;
- addresses with different names are told apart by the name;
- `-a` stops when there is no name to compare.

Checked offline on the DVB data: for all 92 assignee addresses, `-a` picks exactly their bugs, with and without `-m`.
<!-- comment:end -->
