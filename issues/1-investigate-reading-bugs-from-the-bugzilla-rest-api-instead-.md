<!-- Exported from https://github.com/paulhiggs/bugzilla2github4dvb/issues/1. The description and each comment are between the HTML comment markers below, exactly as on GitHub, so the issue can be imported again. -->

# Investigate reading bugs from the Bugzilla REST API instead of the XML export

| Field | Value |
| --- | --- |
| Issue | #1 |
| State | closed (completed) |
| Labels | enhancement, question |
| Author | paulhiggs |
| Created | 2026-11-30T22:38:56Z |
| Closed | 2026-12-01T10:37:30Z |
| Original URL | https://github.com/paulhiggs/bugzilla2github4dvb/issues/1 |
| Comments | 3 |

<!-- description:start -->
## Question

Can `bugzilla2github` read bugs directly from the Bugzilla REST API instead of an XML export, while keeping everything it does today?

Today a run needs an XML export saved by hand from Bugzilla (*Search → all statuses → XML*). The script already calls the Bugzilla 5.2 REST API to fetch attachment files (`-b`, `-k`). Reading the bugs through the same API would remove the manual export. It would also make it possible to sync only the bugs that changed.

## What must keep working

Everything listed in [DVB-README.md](https://github.com/paulhiggs/bugzilla2github4dvb/blob/master/DVB-README.md) must still work. The main points:

- issue numbers that match bug numbers, with closed placeholders for deleted bugs;
- labels from product, component, priority, severity, resolution and keywords;
- GitHub milestones from target milestones;
- the table of Bugzilla fields: version, status, resolution, URL, whiteboard, deadline, hardware, OS, time tracking, groups and flags;
- open/closed state from `STATUS2STATE`;
- people shown by the part of their email before the `@`, with their real name;
- comments with dates and authors, and links between comments (`comment #N`);
- attachments uploaded to the repository and linked, with obsolete ones marked;
- links back to Bugzilla;
- escaping of Markdown and HTML;
- resumable runs that skip issues already up to date.

## Where each piece of data would come from

| Data | XML export today | Bugzilla 5.2 REST API |
| --- | --- | --- |
| Bug fields | `<bug>` elements | `GET /rest/bug?id=…` or a search, with `include_fields=_all` |
| Comments | `<long_desc>` | `GET /rest/bug/{id}/comment` (several bugs per request with `ids=`) |
| Comment number (`comment #N`) | `<comment_count>` | `count` field of each comment |
| Attachment details | `<attachment>` | `GET /rest/bug/{id}/attachment` (with or without `data`) |
| Real names | `name` attribute on people | `*_detail` fields on bugs. For comment authors, maybe `GET /rest/user?names=…` |
| Flags | `<flag>` | `flags` field of the bug and of each attachment |
| Groups | `<group>` | `groups` field |
| Time tracking | `estimated_time` and similar | Same fields, only for users in the time-tracking group |
| Deleted bugs | Gaps in bug numbers | Gaps in bug numbers (to check) |

## Questions to answer

- **Field names.** The REST names differ from the XML names (`summary` / `short_desc`, `creator` / `reporter`, `dupe_of` / `dup_id`, `blocks` / `blocked` and others). Is it simplest to map the REST data to the dictionaries that `XML2bug()` makes today, so the rest of the conversion stays the same?
- **Date formats.** The REST API returns dates in UTC ISO 8601 (`2026-10-01T14:10:58Z`). The XML has local time with an offset (`2026-10-01 15:10:58 +0100`). Should dates be converted so the issues stay identical? If they changed, every issue would be updated again.
- **Missing data.** Is anything in the XML not in the REST API, or the other way round? Examples are `everconfirmed`, `cclist_accessible`, private comments, and attachment 88, which a comment references but which is missing from the export.
- **Permissions.** Does one API key see everything the XML export saw, including bugs restricted to `DVB-members` and private comments?
- **Load and speed.** The DVB Bugzilla has about 3,400 bugs and 12,500 comments. How many requests does a full read take? Does the server limit them?
- **Incremental runs.** Searching by `last_change_time` could fetch only the bugs changed since the last run. Can resuming then skip unchanged issues without reading every issue from GitHub?
  - **Answer: not needed.** The migration from Bugzilla to GitHub is expected to be done rarely, so a full run (about 30 minutes when nothing has changed) is acceptable.
- **New data.** `GET /rest/bug/{id}/history` returns each bug's change history, which the XML export does not include. Is it worth adding to the issues?
  - **Answer: left out.** The XML export has no history, so including it from the API would make the two paths give different issues.
## Decided: two input paths, one GitHub path

- **`-x export.xml` keeps today's behaviour.** A user who gives `-x` expects the export file to be used, so that path stays as it is.
- **The Bugzilla API is a separate, second input path.** It is used when no `-x` is given, for example `-b URL -k KEY`.
- **Both paths share everything after reading Bugzilla.** That means the conversion to issues and all the GitHub routines: labels, milestones, attachment uploads, creating and updating issues, and resuming. Only the reading of bugs differs.

```
-x export.xml ──> XML reader ──┐
                               ├──> same bug dictionaries ──> conversion ──> GitHub writes and updates
-b URL -k KEY ──> API reader ──┘
```

## Suggested approach

1. Write an API reader that builds the same per-bug dictionaries that `XML2bug()` builds from the XML. Then `bug2issue()` and the GitHub code need no changes.
2. Convert the DVB bugs from both sources and compare the generated issues, as was done for the comment-link change. The only differences should be ones we decide to accept.
3. Choose the path from the command line: with `-x`, read the export file as today. Without `-x` but with `-b` (and `-k`), read from the API. In both cases `-b` still gives the attachment files and the links back to Bugzilla.
4. Document both paths in DVB-README.md.

## Done when

- [x] Each question above has an answer.
- [x] A run from the REST API produces issues identical to a run from the XML export, or the differences are listed and accepted.
- [x] Runs with `-x` behave exactly as before.
- [x] Both paths use the same conversion and GitHub code.
- [x] DVB-README.md says how to run from the API.
<!-- description:end -->

---

<!-- comment:start author=paulhiggs created=2026-11-30T23:33:12Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/1#issuecomment-7295254403 -->
**Comment 1 by paulhiggs, 2026-11-30T23:33:12Z**

## Findings from testing the Bugzilla API on bugzilla.dvb.org

These tests only read from Bugzilla. The server reports version `5.2+` and has no custom fields. The API key used can see bugs restricted to `DVB-members`.

**Result:** the API holds the same data as the XML export, so an API reader can build the same per-bug data. The differences are formatting, one server bug and real names, and each has a workaround (see below).

### How the fields line up

| XML export | Bugzilla API | Same data? |
| --- | --- | --- |
| `short_desc`, `product`, `component`, `version`, `target_milestone`, `bug_status`, `resolution`, `bug_severity`, `priority`, `rep_platform`, `op_sys`, `bug_file_loc`, `status_whiteboard`, `keywords`, `classification` | `summary`, `product`, `component`, `version`, `target_milestone`, `status`, `resolution`, `severity`, `priority`, `platform`, `op_sys`, `url`, `whiteboard`, `keywords` (a list), `classification` | Identical in 8 sample bugs |
| `reporter`, `assigned_to`, `cc` | `creator`, `assigned_to`, `cc`, plus `*_detail` with `real_name` | Identical |
| `dup_id`, `dependson`, `blocked`, `see_also`, `group` | `dupe_of`, `depends_on`, `blocks`, `see_also`, `groups` | Identical |
| `flag` (name, status, setter) | `flags` | Identical; the API adds flag dates |
| `creation_ts`, `delta_ts` | `creation_time`, `last_change_time` | Same moment, different format |
| `estimated_time` and the other time fields | Same names | `0.00` in the XML, `0` in the API |
| `everconfirmed`, `cclist_accessible`, `reporter_accessible` | `is_confirmed`, `is_cc_accessible`, `is_creator_accessible` | `1` in the XML, `true` in the API (not used by the script) |
| `long_desc`: `commentid`, `comment_count`, `who`, `bug_when`, `thetext`, `attachid` | comments: `id`, `count`, `creator`, `creation_time`, `text`, `attachment_id` | Text and IDs identical for 291 comments in 100 bugs |
| `attachment`: `filename`, `type`, `size`, `desc`, `isobsolete`, `ispatch`, `attacher`, `date`, `delta_ts` | `file_name`, `content_type`, `size`, `summary`, `is_obsolete`, `is_patch`, `creator`, `creation_time`, `last_change_time` | Identical |
| (not exported) | `history` for each bug, `tags`, `qa_contact` | Only in the API |

### Differences an API reader must handle

1. **Server bug with empty creation dates.** Asking for `creation_time` makes the server fail with `Can't call method "iso8601" on an undefined value` for the 33 bugs whose `<creation_ts>` is empty in the export. A request for many bugs fails completely if any one of them is affected. Leaving the field out works, so the reader can use the first comment's date instead, as the XML path does.
2. **Dates are in UTC.** The API gives `2026-10-01T14:10:58Z` where the XML gives `2026-10-01 15:10:58 +0100`, which is UK local time. Converting to Europe/London time keeps the issues identical.
3. **Numbers and true/false values.** The time fields come back as `0` or `8` rather than `0.00` or `8.00`, and flags such as `is_obsolete` come back as `true`/`false` rather than `1`/`0`.
4. **Real names.** Comment authors and attachers come with their login only, without the real name. `GET /rest/user?names=…` returns the real names.

### Reading everything

- **Listing bugs:** a search with no criteria (`GET /rest/bug?include_fields=id&limit=0`) returns all bugs (3,327) in under 2 seconds. That's every bug in the export, plus two created since. The gaps in the numbers are the deleted bugs, as with the export.
- **Bulk requests:** 100 bugs, or the comments or attachments of 100 bugs, take about 1.5 to 2.5 seconds per request. For comments and attachments, `GET /rest/bug/{id}/comment?ids=…` and `GET /rest/bug/{id}/attachment?ids=…` work, but `/rest/bug/comment?ids=…` is rejected. A full read is roughly 100 requests.
- **Changed bugs only:** `last_change_time=2026-11-25` returned the 16 bugs changed since that date.
- **Attachment 88**, which a comment references but which is missing from the export, cannot be read with this key either ("not authorized"). It is probably private.
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T00:35:23Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/1#issuecomment-7296506702 -->
**Comment 2 by paulhiggs, 2026-12-01T00:35:23Z**

A solution is on the [`bugzilla-api`](https://github.com/paulhiggs/bugzilla2github4dvb/tree/bugzilla-api) branch:

- With `-x export.xml` the export is used exactly as before. The issues and warnings are identical to `master` for all 3,325 bugs.
- Without `-x`, the bugs are read from the Bugzilla given with `-b` (and `-k`), in batches of 100, about a minute for all of them. The API reader builds the same per-bug data as the XML reader, so the conversion and all the GitHub code are shared.
- Each difference listed above is handled: dates are converted to the export's time zone (`-z`, default `Europe/London`; Windows needs `pip install tzdata`), numbers and flags are formatted as in the export, real names are looked up, bugs with no creation date are read without it, and control characters XML cannot hold are removed (bug 1101 has one).
- Result: both paths give identical issues for all 3,322 bugs not changed since the export.
- A dry run of the API path against the migrated repository would only update the 3 bugs changed on Bugzilla since the export and add the 2 new ones. The other 3,432 issues and all 312 attachment files are already up to date.
<!-- comment:end -->

---

<!-- comment:start author=paulhiggs created=2026-12-01T10:37:29Z url=https://github.com/paulhiggs/bugzilla2github4dvb/issues/1#issuecomment-7308466501 -->
**Comment 3 by paulhiggs, 2026-12-01T10:37:29Z**

Done in `master`: without `-x` the bugs are read with the Bugzilla REST API, and both paths give identical issues. Incremental runs are not needed (the migration is rare), and the change history is left out so both paths stay identical.
<!-- comment:end -->
