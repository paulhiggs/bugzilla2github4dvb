# bugzilla2github4dvb

[paulhiggs/bugzilla2github4dvb](https://github.com/paulhiggs/bugzilla2github4dvb)
is a fork of
[berestovskyy/bugzilla2github](https://github.com/berestovskyy/bugzilla2github).
Its `master` branch adapts the tool to migrate the DVB Bugzilla (`bugzilla.dvb.org`) to GitHub Issues. It is used
with **Bugzilla version 5.2+**, read either from an XML export (the export's
root element reads `<bugzilla version="5.2+" ...>`) or with the Bugzilla REST
API. It has not been tested with other Bugzilla versions.

The changes are listed below against the original project (up to commit
`705e215`). See [README.md](README.md) for the original documentation.

## Usage

```sh
# Dry run: reads GitHub, changes nothing, prints all the warnings
python bugzilla2github -x export.xml -o OWNER -r REPO -t TOKEN

# Real run: creates labels, milestones and issues
python bugzilla2github -x export.xml -o OWNER -r REPO -t TOKEN -f

# Also link back to Bugzilla, and fetch the attachment files from Bugzilla
# to upload them to GitHub
python bugzilla2github -x export.xml -o OWNER -r REPO -t TOKEN \
    -b https://bugzilla.dvb.org -k BUGZILLA_API_KEY -f

# Read the bugs with the Bugzilla REST API instead of an XML export
python bugzilla2github -b https://bugzilla.dvb.org -k BUGZILLA_API_KEY \
    -o OWNER -r REPO -t TOKEN -f
```

Requires Python 3 and `requests`. Reading with the REST API on Windows also
needs `tzdata` (`pip install tzdata`), for the time zone of the dates.

The token needs **Issues: Read and write** on the target repository
(fine-grained token) or the `repo` scope (classic token). To upload
attachments it also needs **Contents: Read and write**. The beta import API
option is `-e`, not `-b` as the original README says. In this fork `-b` gives
the Bugzilla URL.

A Bugzilla API key is made in Bugzilla under *Preferences → API Keys*.
`-c FOLDER` sets where the fetched files are kept. The default is an
`attachments` folder next to the XML file, or in the current folder when
there is no XML file.

A real run can be stopped and started again with the same command: issues
already on GitHub and up to date are skipped, and the run continues from the
first issue that is missing or different.

## Fixes

- **GitHub authentication.** GitHub no longer accepts the token as an
  `access_token` URL parameter, so every request was anonymous, limited to 60
  per hour, and failed. The token is now sent in the `Authorization` header.
- **"Not found" vs. failure.** Any failed request used to count as "this
  issue does not exist". Only a 404 does now, and other failures stop the
  script.
- **Updates use `PATCH`**, as the GitHub API requires.
- **Attachments referenced more than once, or missing from the export.**
  These used to crash the script with `KeyError`. Now:
  - an attachment can belong to several comments;
  - a missing attachment shows a placeholder and a warning.
- **Empty `<creation_ts>`.** Some Bugzilla 5.2 exports leave it empty, which
  crashed the script. The date of the bug's first comment is used instead.
- **Attributes of repeated XML elements.** Attributes such as
  `isobsolete` on `<attachment>` overwrote each other at bug level. They are
  now kept with each element.
- **Label names.** Label names are now:
  - URL-encoded when checked on GitHub, so names like `dvb.org/metadata/`
    work;
  - stripped of commas, which GitHub rejects;
  - cut to GitHub's 50-character limit;
  - de-duplicated without regard to case, as GitHub treats labels.
- **Python 3 only.** The Python 2 code (`six`, `reload(sys)`) is removed.
  Mixed tab/space indentation and an invalid `"\d"` escape are fixed.
- **Usage text.** The beta API option is shown as `-e`, which is what the
  script accepts.

## Changes

### No Bugzilla information is dropped

The original script printed a warning and dropped any field it did not map.
Now every field is kept:

- **Labels.** Each of these becomes a GitHub label, using its own name when the
  conversion tables have no entry for it:
  - product
  - component
  - priority (`P1` to `P5`)
  - each keyword
  - resolution
- **Bugzilla fields table.** Each issue description has a table of the exact
  values: product, component, version, target milestone, status and
  resolution, severity, priority, keywords, URL (`bug_file_loc`), whiteboard,
  deadline, hardware, OS, time tracking, restricted groups and flags.
  Placeholder values such as `---`, `unspecified` and `Not used` are left out.
- **Attachments.** Each attachment also shows who attached it, when, when it
  was last modified, and whether it is a patch or obsolete. Each issue
  description also has a table of all its attachments.

Only Bugzilla internals (tokens, access settings, sort order) are ignored.

### Attachment files

The XML export only describes attachments, without the files. With `-b`
(and `-k` when Bugzilla requires a login), the script:

- fetches each file with the Bugzilla REST API
  (`GET /rest/bug/attachment/{id}`), keeping a local copy so each file is
  fetched only once;
- uploads it to the GitHub repository as
  `attachments/<bug>/<attachment id>-<Bugzilla file name>`, skipping files
  already there and identical. Each file is one commit on the default
  branch;
- links the file from the comment that added it and from the attachments
  table. Images are also shown inline.

All attachments are included. Obsolete ones are struck through, marked
**(obsolete)**, and the comment says "This attachment is obsolete".

The Bugzilla file name and content type are kept. Characters not allowed in
file names are replaced with `_`, and a file name with no extension gets one
from its content type. The API key is sent as the `api_key` query parameter,
because `bugzilla.dvb.org` ignores the `X-BUGZILLA-API-KEY` header.

Without `-b`, the issues say the attachment contents were not exported.

### Links to comments

Bugzilla text often refers to comments by their number within the bug, as
in `(In reply to comment #3)`. On GitHub, `#3` would link to issue #3. Now:

- `comment #N`, `comment N` and `comments N` link to that comment's
  `## Comment` heading in the same issue;
- `bug 123, comment 4` links to the comment in issue #123;
- a comment number that does not exist in the bug, such as
  `Additional Comment #1` in old pasted text, is left as text. A zero-width
  space after the `#` stops it linking to an issue.

The original text is kept as the link text. Each `## Comment` heading has an
anchor (`<a name="comment-ID">`) for these links. In the DVB export, 683
references become links and 72 are left as text. With the beta import API
(`-e`) comments are separate on GitHub, so all references are left as text.

### Links back to Bugzilla

With `-b`, each issue links back to its bug on Bugzilla
(`show_bug.cgi?id=N`), each comment to itself (`#cN`), and each attachment
to its Bugzilla page (`attachment.cgi?id=N`). These links stop working when
`bugzilla.dvb.org` goes offline.

### Reading bugs with the Bugzilla REST API

The bugs can be read from an XML export or with the Bugzilla REST API:

- **With `-x export.xml`**, the export file is used, exactly as before.
- **Without `-x`**, the bugs are read from the Bugzilla given with `-b`,
  using the API key given with `-k`.

The API reader builds the same per-bug data the XML reader builds, so
everything after reading is shared: the conversion to issues, labels,
milestones, attachments, links, and creating and updating issues on GitHub.

The API data is made to match the export:

- **Dates.** The API gives dates in UTC. They are shown in the time zone
  of an XML export, which is the Bugzilla server's: `-z` sets it, and the
  default is `Europe/London`.
- **Numbers and flags.** Time fields are shown as `8.00`, and true/false
  values as `1`/`0`.
- **Real names** of comment authors and attachers are looked up with
  `GET /rest/user`, as the API gives only their login.
- **Control characters** that XML cannot hold are removed from the text.
- **Bugs with no creation date.** 33 DVB bugs have no creation date, and
  Bugzilla fails when it is asked for one. Those bugs are read without it,
  and the date of their first comment is used, as with the export.

On the DVB Bugzilla, the two paths give identical issues for all 3,322 bugs
not changed since the export of 25 November 2026. Reading all the bugs
with the API takes about a minute, in batches of 100.

### GitHub milestones

Each Bugzilla target milestone becomes a GitHub milestone, and each issue is
added to its milestone.

- A milestone is created closed if all its bugs are closed, and open
  otherwise.
- An existing milestone with the same title is reused.

### Text shown as written

Bugzilla text is plain text, but GitHub reads issue text as Markdown and HTML.
Comment text, attachment descriptions and field values are now escaped, so
that:

- XML such as `<ServiceList version="1">` is shown, not hidden as HTML;
- lines starting with `#`, `=`, `-` or `1)` are not turned into headings,
  rules or lists;
- `*`, `_`, `~` and backticks are not turned into formatting;
- indentation is kept without turning text into code blocks;
- `@schemeIdUri` and similar words are shown as code, so they do not link to
  or notify GitHub users;
- URLs are still links.

This was checked with GitHub's Markdown API: 310 real DVB comments rendered
identical to the original text.

### People and email addresses

People with no GitHub login in `EMAIL2LOGIN` are shown by the part of their
email address before the `@`, with their Bugzilla name when there is one, for
example `Patrick Ladd (pladd)`. Full addresses are no longer published in the
issue header, CC list, attachments or flags.

No `@` is added in front of these names, because `@name` would link to and
notify whichever GitHub user has that login. Email addresses written inside
comment text are not changed.

### Rate limits and resuming

- **Retries.** Every GitHub request is retried after network errors and
  server errors, up to 10 times with increasing waits.
- **Rate limits.** When GitHub reports a rate limit, the script waits as long
  as GitHub says. If GitHub gives no time, it waits a minute longer each time,
  up to 15 minutes, until the request is accepted. Rate-limit waits do not
  count as failures.
- **Pacing.** The script pauses one second after each request that changes
  GitHub, as GitHub asks.
- **Resuming.** A resumed run skips issues already up to date: same title,
  body, state, labels, assignees and milestone. It also skips placeholders for
  deleted bugs that are already closed. This saves GitHub's limit of about 500
  content changes per hour.

GitHub's limit means a real run creates about 250 issues per hour, because
creating a closed issue takes two requests: create, then close. About 3,400
DVB bugs take roughly 12–14 hours.

## Unchanged from the original

- **Open/closed state** uses the original `STATUS2STATE` table. In
  particular, `VERIFIED` bugs become **open** issues. The resolution is kept as
  a label and in the fields table.
- **Issue numbers** match Bugzilla bug numbers. Deleted bug numbers get closed
  placeholder issues.
- **Comments.** In the default (stable API) mode, all comments go into the
  issue description, and issues are dated by the GitHub run, not by Bugzilla.
  The original dates are shown in the text.
- **Bug references.** `bug 123` in text becomes `bug #123`, which links to
  that issue.

## To do

### Before a permanent migration

- [ ] **GitHub logins for contributors.** Collect contributors' GitHub logins.
      Have the script read the email-to-login mapping from a local CSV file
      given on the command line, rather than from `EMAIL2LOGIN` in the script,
      so the addresses are not published in this repository. Mapped users
      become @mentions and assignees.
- [ ] **Email addresses in comment text.** About 300 full addresses appear
      in comment text, mostly quoted emails. Shorten them, as is already done
      in the issue headers.
- [ ] **Members-only bugs.** Decide what to do with bugs that were
      restricted to a group in Bugzilla (7 in the DVB export, `DVB-members`)
      before any repository is made public. Options are to skip them or to
      leave out their text.
- [ ] **"Trash" product.** Decide whether its 15 bugs should be migrated, or
      skipped with a command line option.
- [ ] **Original dates and separate comments.** Test the beta import API
      (`-e`). It may keep Bugzilla's created and closed dates and post each
      comment as a dated GitHub comment, in one request per issue. GitHub may
      no longer support it.

### Improvements

- [x] **`comment #N` links.** They link to the comment's heading (see
      [Links to comments](#links-to-comments)).
- [x] **Attachment files.** Fetched from Bugzilla and uploaded to the
      repository (see [Attachment files](#attachment-files)). All 312 files
      of the DVB export (35 MB) fetch correctly. Attachment 88 is referenced
      by bug 1191 but is not in the export, so it is still shown as not
      available.
- [x] **Links back to Bugzilla.** Added with `-b` (see
      [Links back to Bugzilla](#links-back-to-bugzilla)).
- [ ] **Fewer requests for open issues.** Open issues are created and then
      updated with the same content. Skipping that update would save about
      a tenth of the requests that count against GitHub's hourly limit
      (666 of the DVB issues are open).
- [ ] **Original README.** It still says the beta API option is `-b`.
