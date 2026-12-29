# Task Tracker CLI

A command-line task management application written in Go
as part of the Roadmap.sh backend learning path.

The application uses only the Go standard library and
stores tasks in a local JSON file without requiring
a database or external service.

**Original assignment:**
[Task Tracker](https://roadmap.sh/projects/task-tracker)

## Features

- Create tasks with descriptions.
- Update existing task descriptions.
- Delete tasks by ID.
- Mark tasks as in progress or completed.
- List all tasks or filter them by status.
- Track creation and modification timestamps.
- Display tasks in a formatted terminal table.
- Persist tasks between application executions.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Go 1.21.1 | Application development |
| Go standard library | CLI, file operations, and JSON |
| JSON | Local data persistence |
| Go testing | Automated integration tests |

The project has no third-party dependencies.

## Prerequisites

- Go 1.21.1 or later

## Build

```bash
go build -o task-cli .
```

Run the generated executable:

```bash
./task-cli help
```

Alternatively, execute the application directly:

```bash
go run . help
```

## Available Commands

| Command | Description |
| --- | --- |
| `add <description>` | Create a task |
| `update <id> <description>` | Update a task description |
| `delete <id>` | Delete a task |
| `mark-in-progress <id>` | Mark a task as in progress |
| `mark-done <id>` | Mark a task as completed |
| `list` | List all tasks |
| `list todo` | List pending tasks |
| `list done` | List completed tasks |
| `list in-progress` | List tasks in progress |
| `help` | Display available commands |

## Usage

```bash
./task-cli add "Write project documentation"
./task-cli add "Implement automated tests"

./task-cli list
./task-cli update 1 "Complete project documentation"
./task-cli mark-in-progress 1
./task-cli mark-done 1

./task-cli list done
./task-cli list todo
./task-cli list in-progress

./task-cli delete 2
```

## Task Lifecycle

New tasks are assigned the `pending` status.

Tasks can subsequently be marked as `in-progress`
or `done` using their numeric identifiers.

Creation and modification timestamps are maintained
automatically by the application.

## Data Storage

Tasks are stored in `tasks.json` in the current
working directory.

Each task contains the following fields:

| Field | Description |
| --- | --- |
| `id` | Numeric task identifier |
| `description` | Task description |
| `status` | Current task status |
| `time` | Creation timestamp |
| `updateAt` | Last modification timestamp |

An alternative storage file can be specified through
the `TASK_FILE` environment variable:

```bash
TASK_FILE=/tmp/example-tasks.json ./task-cli list
```

The generated default data file is excluded from
version control.

## Project Structure

```text
main.go               CLI command processing
main_test.go          Integration tests
go.mod                Go module configuration

models/
  task.go             Task data model

utils/
  deleteTask.go       Task deletion
  generateID.go       Identifier generation
  printTask.go        Terminal table formatting
  readTask.go         JSON file reading
  repairID.go         Identifier reassignment
  writeNewTask.go     JSON file writing
  tests/              Test and storage path utilities
```

## Tests

Run the original test suite:

```bash
go test ./...
```

Display detailed test results:

```bash
go test -v ./...
```

The integration tests cover:

- Task creation (`TestAddTask`).
- Task deletion (`TestDeleteTask`).
- CLI help output (`TestHelp`).

Task creation and deletion tests use temporary JSON files
and execute the CLI through separate Go processes.

## Known Limitations

- Task identifiers are reassigned after deletion.
- Identifier generation always reads the default data file,
  even when an alternative file is configured.
- Empty filtered lists may display incorrect status messages.
- Concurrent writes to the same data file are not protected.
- There is no dedicated command for resetting a task
  to its initial pending status.
- Automated tests cover only a subset of CLI operations.

## Project Status

This project was developed as a backend learning exercise.

The original implementation, automated tests, and Git history
have been recovered from the historical backend monorepo.

The project is archived and is no longer actively maintained.

## Author

Patrik Bajzík

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
