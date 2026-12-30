<!--
Title the merge request as a Conventional Commit, such as `fix(export): keep the file names with a space`, and leave out the scope when the change concerns the whole repository.
Keep the sections that apply, delete the others, and delete every comment before saving.
-->

## 📌 Summary

<!--
Say in one paragraph what changes and why, so that a person or an agent who reviews it understands the change before reading the diff.
Example: The export script now quotes every file name, since a name that holds a space stopped it and left three files out of the weekly report.
-->

## 🔧 Changes

<!--
List the notable changes of files or of behavior, one per line, each one opening with a verb.
Example: - Quote every file name that `scripts/export.ts` passes to the archive.
Example: - Add a test with a file name that holds a space.
-->

## 🧪 Testing

<!--
List the commands that were run with their result, then what was verified by hand, and say plainly what was not tested.
Example: - `npm test` passes, the new test included.
Example: - Exported a folder with three such files by hand, and the report lists them all.
Example: - Not tested on Windows.
-->

## 🔗 Related

<!--
List the issues that this merge request closes or refers to, one per line, as `Closes #N` and `Refs #N`.
Example: Closes #12
Example: Refs #8
-->

## 📝 Changelog

<!--
Give the subsection of `CHANGELOG.md` and the line added there, and leave this section out in a repository that keeps no `CHANGELOG.md`.
Example: `### Fixed`, with the line `- Keep the file names with a space in the export.`
-->
