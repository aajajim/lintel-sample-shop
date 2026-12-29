# .lintel

This folder belongs to Lintel, the framework this project is built with,
not to the project itself.

- Do not edit anything here. Every file is replaced when the installer
  runs. To change behaviour, change the selection of profiles (the
  `reprofile` workflow) or record a decision in `docs/decisions/`.
- `manifest.json` lists the installed profiles, the framework version and
  every file the framework owns, including the workflows and agents it
  placed in the folders the coding tools read.
- `profiles/` holds the conventions and checks of each installed profile,
  `lifecycle.md` the stages and standing rules, `catalogue.md` every
  profile that could be added, `tools/` the framework's and the profiles'
  scripts, `templates/` files a workflow copies into the project when it
  needs them.

Everything outside this folder and those tool folders is the project's:
`docs/` in particular holds only the project's own documents.

Commit this folder. `python .lintel/tools/check.py` fails if any file the
framework owns is missing or was changed by hand; it needs nothing but
Python, so put it in the project's check command and in CI. From a Lintel
checkout, `python <lintel>/scripts/install.py . --check` also reports files
that are out of date against that version.

`python .lintel/tools/status.py` writes `status.html`, a page showing where
the project stands: stages, criteria built and proved, each plan's tasks,
and what is waiting for a person. It reads `docs/` and the git history and
records nothing. Keep `status.html` out of git.

`python .lintel/tools/docs_check.py` checks `README.md` and
`docs/architecture.md` against the repository: links, paths, and the
architecture Map. `python .lintel/tools/test_guard.py` fails when a change
deletes, skips or weakens tests without a row in `docs/test-changes.md`.
Put both in the project's check command.
`python .lintel/tools/change_size.py` measures a change in lines of logic,
leaving out tests, documents, comments and docstrings; reviews use it.

`tool-settings/` holds a copy of what Lintel wrote into each coding tool's
own settings file (`.claude/settings.json`, `kilo.jsonc`): the paths an
agent may not edit or read, and, where the tool can run one, the command
that holds an agent back while its uncommitted code fails the check
(`tools/stop_check.py`). Those settings files are the project's to extend;
`check.py` reports a rule of Lintel's that is no longer in them.
