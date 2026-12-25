# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**activejob-temporal** is a Ruby gem providing a production-ready ActiveJob adapter backed by Temporal's durable execution engine. It enables Rails applications to leverage Temporal's reliability, observability, and fault-tolerance while maintaining full ActiveJob compatibility.

### Architecture Pattern

The gem uses a **Temporal Workflow + Activity** pattern:
1. **Adapter** (`lib/activejob/temporal/adapter.rb`): Translates ActiveJob's `perform_later` calls into Temporal workflow starts
2. **Workflow** (`lib/activejob/temporal/workflows/aj_workflow.rb`): Orchestrates job execution with durable timers for scheduled jobs
3. **Activity** (`lib/activejob/temporal/activities/aj_runner_activity.rb`): Executes the actual job logic
4. **Supporting Services**: Payload serialization, retry mapping, search attributes, logging

Each enqueued job becomes a workflow execution, with optional activities for the job logic and retry handling managed through Temporal's native mechanisms.

## Key Components

- **Configuration** (`lib/activejob/temporal.rb`): DSL-style setup with automatic validation (validates at end of configure block)
- **Client** (`lib/activejob/temporal/client.rb`): Temporal gRPC client builder with target/namespace/credentials handling
- **RetryMapper** (`lib/activejob/temporal/retry_mapper.rb`): Introspects ActiveJob `retry_on`/`discard_on` and converts to Temporal retry policies
- **Payload** (`lib/activejob/temporal/payload.rb`): Job argument serialization/deserialization with size validation
- **SearchAttributes** (`lib/activejob/temporal/search_attributes.rb`): Generates metadata for Temporal UI filtering
- **Logger** (`lib/activejob/temporal/logger.rb`): Structured logging with context awareness
- **Cancel** (`lib/activejob/temporal/cancel.rb`): Job cancellation API and workflow termination logic

## Development Commands

### Testing

```bash
# Run all tests (unit + integration)
bundle exec rake spec

# Unit tests only (faster feedback)
bundle exec rake spec:unit

# Integration tests only (requires Temporal running)
bundle exec rake spec:integration

# Run a specific test file
bundle exec ruby -Ilib -Ispec spec/unit/adapter_spec.rb

# Run a specific test example
bundle exec ruby -Ilib -Ispec spec/unit/adapter_spec.rb --name /example name/
```

Tests are organized by type in `spec/unit/` and `spec/integration/`. Integration tests use real Temporal workers to validate end-to-end behavior. See `spec/support/temporal_test_server.rb` for test Temporal setup.

### Linting and Code Quality

```bash
# Check for Rubocop violations
bundle exec rake rubocop

# Auto-fix violations
bundle exec rake rubocop:autocorrect

# JSON output for CI
./tools/lint.sh
```

All files must have `# frozen_string_literal: true` at the top.

### Documentation

```bash
# Generate YARD documentation
bundle exec rake yard
```

Use YARD annotations extensively:
- `@param` for arguments (include types)
- `@return` for return values
- `@raise` for exceptions
- `@example` for usage patterns
- `@note` for important caveats
- `@api private` for internal methods

### Temporal Setup (Local Development)

```bash
# Start Temporal Server 1.32.2, Temporal UI, and Toxiproxy
docker compose up -d

# Temporal UI: http://localhost:8080
# Server: localhost:7233
```

The root stack stores Temporal state in a SQLite volume. It starts with a fresh database when upgrading from the Postgres stack.
Before running integration tests, run `tools/provision_temporal_test_namespace.sh`. It creates the `test` namespace, registers its search attributes, and waits until workflows can use it.

### Running a Worker

The `temporal-worker` executable uses smart Rails auto-detection:

#### From a Rails Application

```bash
cd your-rails-app
ACTIVEJOB_TEMPORAL_TARGET=localhost:7233 \
ACTIVEJOB_TEMPORAL_NAMESPACE=default \
ACTIVEJOB_TEMPORAL_TASK_QUEUE=default \
bundle exec temporal-worker
```

The worker auto-detects the Rails app in the current directory and loads your environment.

#### From the Gem Directory (Development)

```bash
ACTIVEJOB_TEMPORAL_TARGET=localhost:7233 \
ACTIVEJOB_TEMPORAL_NAMESPACE=default \
ACTIVEJOB_TEMPORAL_TASK_QUEUE=default \
bin/temporal-worker
```

When run from the gem directory (not a Rails app), it works without Rails.

#### Specifying a Custom Path

If you need to run the worker from a different directory, use `RAILS_ROOT`:

```bash
RAILS_ROOT=/path/to/app \
bundle exec temporal-worker
```

The worker will load the Rails app at that path.

#### Performance Tuning

Control concurrency for different environments:

```bash
# High-throughput production
ACTIVEJOB_TEMPORAL_TARGET=temporal.prod:7233 \
ACTIVEJOB_TEMPORAL_NAMESPACE=production \
ACTIVEJOB_TEMPORAL_TASK_QUEUE=jobs \
ACTIVEJOB_TEMPORAL_MAX_CONCURRENT_ACTIVITIES=500 \
ACTIVEJOB_TEMPORAL_MAX_CONCURRENT_WORKFLOW_TASKS=50 \
bundle exec temporal-worker

# Low-resource development
ACTIVEJOB_TEMPORAL_MAX_CONCURRENT_ACTIVITIES=20 \
ACTIVEJOB_TEMPORAL_MAX_CONCURRENT_WORKFLOW_TASKS=2 \
bundle exec temporal-worker
```

See `docs/worker_setup.md` for detailed tuning guidance.

### Build and Release

```bash
# Build gem
gem build activejob-temporal.gemspec

# Full validation (Rubocop + tests)
bundle exec rake default
```

## Code Conventions

### Structure and Style

- **Module composition** over inheritance; use modules for mixins
- **Explicit requires** at top of files
- **Frozen string literals** on every file: `# frozen_string_literal: true`
- **Proper namespacing**: `ActiveJob::Temporal::Workflows::AjWorkflow`
- **Visibility markers**: Use `private` or `private_class_method` explicitly

### Naming

- **Classes**: PascalCase (`TemporalAdapter`, `AjWorkflow`)
- **Methods**: snake_case (`build_workflow_id`, `from_job`)
- **Constants**: SCREAMING_SNAKE_CASE (used sparingly)

### Error Handling

The gem uses a custom exception hierarchy rooted at `ActiveJob::Temporal::Error`:
- `ConfigurationError`: Invalid or missing configuration
- `WorkflowNotFoundError`: Job not found in Temporal
- `TemporalConnectionError`: Network or server issues

**Pattern**: Always provide human-readable error messages with context. Wrap external Temporal errors into domain-specific exceptions for cleaner error handling in client code.

### Configuration Pattern

Configuration uses a DSL pattern with **automatic validation**:

```ruby
ActiveJob::Temporal.configure do |config|
  config.target = "localhost:7233"
  config.namespace = "default"
  # Additional settings...
  # Validation happens automatically at the end of this block!
end
```

Configuration is automatically validated at the end of the `configure` block. By default validation failures raise `ConfigurationError` immediately. `config.validation_level` can downgrade failures to warnings with `:warn` or skip validation with `:none`. You can also manually validate by calling `ActiveJob::Temporal.config.validate!` if you modify the config directly outside the block.

Environment variables with defaults are used for sensitive values (e.g., `ENV.fetch("TEMPORAL_TARGET", default)`).

## Testing Patterns

### Test Organization

- **Unit tests** (`spec/unit/`): Isolated component tests with mocking/stubbing
- **Integration tests** (`spec/integration/`): End-to-end tests using real Temporal
- **Fixtures** (`spec/fixtures/sample_jobs.rb`): Sample job classes with various retry/discard configurations

### SimpleCov and Coverage

Tests use SimpleCov with branch coverage enabled. Target coverage is ≥90%. Run tests to generate coverage reports.

### Test Isolation

Use `around` hooks and shared contexts to reset state between tests. Integration tests manage Temporal workers within test lifecycle.

### Common Patterns

- Mock Temporal client responses for unit tests
- Use real workers in integration tests
- Test both success and failure paths (retries, discards)
- Validate error messages and exception types

## Workflow Implementation Notes

**Determinism**: Workflows must be deterministic—no I/O, randomness, or system time calls in the main workflow logic. Use activities for these operations.

**Durable Timers**: For scheduled jobs, workflows use Temporal's durable sleep mechanism. This persists across workflow replays and cluster restarts.

**RetryPolicy Mapping**: The `RetryMapper` introspects ActiveJob's `retry_on` and `discard_on` declarations and converts them to Temporal native retry policies. Understand this mapping when debugging job retries.

## Branches and parallel agents

Several agents can work in this checkout at the same time, and the repo is used on more than one Mac. Work never stays on one computer: **a task is done only when its commits are on GitHub.**

### Start from the current code

Run `git fetch origin` before the first edit, also when you continue an older branch. Then:

| Where | Command |
|---|---|
| `main` in the shared checkout | `git merge --ff-only origin/main`. If it diverged: `git pull --rebase` |
| New branch | See [Choose where to work](#choose-where-to-work) |
| Existing branch | `git pull --rebase` if it is on GitHub, then `git rebase origin/main` |

- Rebase a branch again before its last push. If `main` brought changes to what you touched, rerun the checks for it.
- A branch stacked on another branch rebases onto that one.
- If another agent's uncommitted files block a rebase in the shared checkout, wait and retry. Never stash them.

### Choose where to work

Decide before the first edit. T3 does not copy uncommitted edits into a new worktree for a thread or a child agent, so do not count on it for a handoff.

| Work | Where |
|---|---|
| Small, low-risk change | The shared checkout, on `main` |
| Bigger, risky, or unfinished work in a T3 thread | `t3_worktree_handoff` with `baseRef` `origin/main` and `startFromOrigin: true`. Call it last in the turn: the thread continues in the worktree on its next turn |
| Child agents that edit code in parallel | `delegate_task` with `isolation: "worktree"`. It starts from your commit, so get the current code first |
| A new thread the user asked for | `t3_thread_launch` with a `worktree` workspace strategy |
| Outside T3 | `git worktree add --no-track ../activejob-temporal-<topic> -b <branch> origin/main` |

- In a T3 thread, never run `git worktree add` by hand. T3 cannot see that worktree. If the thread already has its own worktree, stay in it.
- **Finish a branch:** rebase it, run the checks, then `git push origin HEAD:main`. Skip this when the task uses a pull request.
- **Clean up:** when the branch is on `main` and `git status` in its worktree is clean, remove the worktree without `--force`, then delete the branch here and on GitHub. Remove only worktrees your task created. If this thread runs in the worktree, tell the user it is safe to remove instead.

### Push every commit

Commit each finished piece once its checks pass, and push it right after, without asking. A push does not publish the gem.

- **`main`:** `git push origin main`. If GitHub rejects it, get the current code as above and push again. Never force-push `main`.
- **Other branch:** `git push -u --force-with-lease --force-if-includes origin <branch>`. If GitHub rejects it, another Mac pushed: run `git pull --rebase` first. Never use `--force`.
- **Unfinished work:** commit it on its branch with the type `chore(wip):` and push it. Work that can outlast the session belongs on a branch, not on `main`.
- **Before the final answer:** `git status -sb` shows no `ahead` and none of your files. If a push fails, say so first in the answer.

### Work next to other agents

- A separate branch only in its own worktree. Never run `git checkout` or `git switch` in the shared checkout.
- In the shared checkout, stage and commit only your own paths. No `git add -A`, `git stash`, or `git reset`. Check `git diff --cached` for other agents' hunks.
- Expect HEAD to move between your commits. Read `git status` before each commit.

## Git Commit Conventions

Use **Conventional Commits** format: `<type>(<scope>): <description>`

**Types**:
- `feat`: New features
- `fix`: Bug fixes
- `docs`: Documentation changes
- `chore`: Maintenance, configuration, tooling
- `test`: Test additions/updates
- `refactor`: Code structure improvements (avoid in this project—prefer feature/fix commits)

**Common scopes**:
- `config`: Configuration handling
- `payload`: Job serialization
- `cancel`: Cancellation logic
- `adapter`: ActiveJob adapter
- `workflows`: Workflow implementations
- `activities`: Activity implementations
- `docs`: Documentation
- `yard`: Inline documentation
- `tasks`: Task tracking/checklists
- `ci`: CI/CD pipeline
- `release`: Release processes

**Example**: `feat(config): add worker performance tuning options`

Keep commits small and focused. A feature might consist of several commits: implementation, tests, documentation.

## Architecture Decision Records

See `docs/adr/` for recorded architectural decisions and rationale behind major design choices.

## Additional Resources

- **Configuration Reference**: `docs/configuration_reference.md`
- **Comparison Guide**: `docs/comparison.md` (choosing the right ActiveJob backend)
- **Worker Setup**: `docs/worker_setup.md`
- **Release Process**: `docs/publishing.md`, `docs/release_checklist.md`
- **README**: Comprehensive user guide and quick start
- **Temporal Docs**: https://docs.temporal.io/ (for workflow/activity patterns, API reference)
