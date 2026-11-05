# runbook-exec

> Run the runbook, and the runbook is what actually ran.

**Status:** 🚧 In development

## Overview

Execute the fenced commands in a runbook one at a time with confirmation and a transcript, so a documented procedure and what was actually run cannot diverge.

## Features

- Parses fenced `bash` blocks out of a Markdown runbook and executes them in document order
- Confirms every step with run, skip, edit-before-running, or abort
- Writes a timestamped transcript of each command, its exit code, stdout and stderr, ready to attach to the incident
- Variables (`${HOST}`) prompted once and substituted across every later step
- `--dry-run` prints the plan; `--from 4` resumes a procedure you had to stop halfway
- Fence info strings tag steps (`bash step=verify`), so a triage pass can run the read-only subset

## Stack

Go + cobra, goldmark for Markdown parsing, creack/pty so interactive commands still behave.

## Usage

```bash
runbook-exec run docs/runbooks/failover.md --var HOST=db-02 --transcript ./inc-1043.log
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [runbook-lint](https://github.com/moveeeax/runbook-lint/issues/1).
