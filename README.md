# Ducky

Ducky is a local-first CLI tool for auditing AI coding-tool usage during a development session.

It passively watches for development-session signals, summarizes them into a local report, and produces a rough AI-assistance score. The goal is not surveillance. The goal is to help developers understand how much of a coding session involved AI-assisted tooling, generated artifacts, or AI-related workflow patterns.

## Features

* `ducky start`: begins a local monitoring session for the current project
* `ducky stop`: stops the session and writes a `ducky-report.json` summary
* Tracks local development signals such as file changes, process hints, and project artifacts
* Produces a readable terminal summary and JSON report
* Runs locally; no source code or telemetry is sent to an external server

## Privacy

Ducky is designed as a voluntary self-audit tool.

* All tracking runs locally
* No source code is uploaded
* No network service is required
* Reports are written locally as JSON
* The tool is intended for personal transparency, not employee monitoring or covert surveillance


## Recommended privacy defaults

Ducky is intended for voluntary self-auditing. Before sharing a report, review the generated JSON and remove anything you do not want to disclose.

Future flags planned:
- `--no-browser`
- `--no-shell-history`
- `--no-clipboard`
- `--no-env-scan`

These are listed here to make the intended privacy model explicit: Ducky should help a developer understand their own workflow, not surveil someone else.

## Installation

```bash
npm install
npm link
```

Then run:

```bash
ducky --help
```

## Usage

Start a session from the root of the project you want to audit:

```bash
ducky start
```

Stop the session and generate a report:

```bash
ducky stop
```

This writes a local report:

```text
ducky-report.json
```

## Example Output

```json
{
  "sessionStart": "2026-07-08T12:00:00.000Z",
  "sessionEnd": "2026-07-08T12:35:00.000Z",
  "score": 42,
  "signals": {
    "fileActivity": 18,
    "aiToolHints": 3,
    "generatedArtifactHints": 2
  }
}
```

## Project Structure

```text
src/
  index.js          # CLI entrypoint
  commands/         # start/stop/report commands
  daemon/           # background session logic
  trackers/         # local signal collectors
  utils/            # shared helpers
```

## Limitations

Ducky uses heuristics. It cannot prove whether code was or was not AI-generated. It should be interpreted as a rough session-level signal rather than a definitive detector.
