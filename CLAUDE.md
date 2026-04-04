# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Rails 8.1 API-only backend for Uppies (file upload service). Uses SQLite for all datastores (primary, cache, queue, cable). Ruby 3.4.4.

Part of a monorepo at `uppies2/` — this repo lives in `uppies-api-2/` alongside `uppies-cli-2/` (Go CLI client). Each subfolder is its own git repo.

## Commands

```bash
bin/setup              # Install deps, prepare DB, start server
bin/dev                # Start dev server (rails server)
bin/rails test         # Run all tests
bin/rails test test/models/user_test.rb          # Run a single test file
bin/rails test test/models/user_test.rb:14       # Run a single test by line number
bin/ci                 # Full CI pipeline (setup, rubocop, bundler-audit, brakeman, tests, seeds)
bin/rubocop            # Lint (rubocop-rails-omakase style)
bin/brakeman --quiet   # Security static analysis
bin/bundler-audit      # Gem vulnerability audit
bin/rails db:prepare   # Create/migrate DB
```

## Architecture

- **API-only** (`config.api_only = true`) — no views/assets pipeline
- **SQLite** for everything: primary DB in `storage/`, plus separate SQLite DBs for Solid Cache, Solid Queue, and Solid Cable in production
- **Active Storage** with `image_processing` for file uploads
- **Solid Queue** for background jobs, **Solid Cache** for caching, **Solid Cable** for WebSocket
- **Kamal** for Docker-based deployment (see `config/deploy.yml`, `Dockerfile`)

