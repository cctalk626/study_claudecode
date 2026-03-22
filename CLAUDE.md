# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 🎯 Project Overview

**Douyin Downloader** is a comprehensive batch downloader tool for Douyin (TikTok China) content. It supports video, gallery, music, collection downloads with advanced features like no-watermark downloads, database deduplication, transcript generation, and browser fallback for rate limiting.

## 🏗️ Architecture Structure

```
douyin-downloader/
├── cli/               # Command-line interface & progress display
├── core/              # Core download logic, API client, URL parsing
├── storage/           # File management, metadata handling, database
├── auth/              # Cookie & token management
├── control/           # Rate limiting, retry handling, queue management
├── config/            # Configuration loading & defaults
├── tools/             # Utility scripts (cookie fetcher)
└── utils/             # Logging, validators, cryptographic utilities
```

## 🚀 Common Development Commands

### Installation & Setup (using uv)
```bash
# Install uv (if not already installed)
pip install uv

# Install core dependencies
uv pip install -r requirements.txt

# Install with optional features
uv pip install ".[browser,transcribe,dev]"

# Install Playwright for browser fallback
uv pip install playwright
python -m playwright install chromium

# Get cookies automatically
python -m tools.cookie_fetcher --config config.yml
```

### Alternative: Using pip
```bash
# Install core dependencies
pip install -r requirements.txt

# Install with optional features
pip install ".[browser,transcribe,dev]"

# Install Playwright for browser fallback
pip install playwright
python -m playwright install chromium
```

### Running the Application
```bash
# Basic usage
python run.py -c config.yml

# With command-line overrides
python run.py -c config.yml -u "https://www.douyin.com/video/7604129988555574538" -t 8 -v

# Using the installed CLI
douyin-dl -c config.yml
```

### Testing
```bash
# Run all tests
python -m pytest -q

# Run specific test file
python -m pytest tests/test_video_downloader.py -v

# Run with coverage
python -m pytest --cov=core --cov=storage tests/
```

### Linting & Formatting
```bash
# Run ruff linter
ruff check .

# Format code
ruff format .

# Check and fix
ruff check --fix .
```

## 📋 Core Components

### CLI Layer (`cli/`)
- **main.py**: Entry point with argument parsing and orchestration
- **progress_display.py**: Rich-based progress reporting
- **whisper_transcribe.py**: Audio transcription using OpenAI Whisper

### Core Layer (`core/`)
- **api_client.py**: Douyin API client with signing (X-Bogus)
- **downloader_base.py**: Base downloader with common logic
- **downloader_factory.py**: Factory pattern for different content types
- **transcript_manager.py**: OpenAI transcription integration
- **URLParser**: URL parsing and type detection

### Storage Layer (`storage/`)
- **database.py**: SQLite database for deduplication & history
- **file_manager.py**: File download & path management
- **metadata_handler.py**: JSON metadata & manifest handling

### Control Layer (`control/`)
- **rate_limiter.py**: Request rate limiting (default 2 req/s)
- **retry_handler.py**: Exponential backoff retry logic
- **queue_manager.py**: Concurrent download queue management

## 🔧 Configuration System

Configuration hierarchy: **Command-line > Environment Variables > Config File > Defaults**

Key configuration sections:
```yaml
link:                          # URLs to download
  - https://www.douyin.com/video/...

mode:                          # Download modes
  - post                        # User posts
  - like                        # User likes
  - mix                         # User collections
  - music                       # User music

number:                        # Download limits per mode
  post: 0                       # 0 = unlimited
  like: 0
  mix: 0

increase:                      # Incremental download flags
  post: true
  like: true

cookies:                       # Authentication
  msToken: ""
  ttwid: ""
  odin_tt: ""
  passport_csrf_token: ""
  sid_guard: ""

database: true                 # Enable SQLite deduplication
thread: 5                      # Concurrent download count
retry_times: 3                 # Max retry attempts
```

## 🧪 Testing Strategy

### Test Organization
- **Unit tests**: Individual component tests
- **Integration tests**: Download flow tests
- **Async tests**: Using pytest-asyncio

### Key Test Files
- `tests/test_api_client.py`: API client functionality
- `tests/test_downloader_factory.py`: Downloader creation
- `tests/test_video_downloader.py`: Video download logic
- `tests/test_database.py`: Database operations
- `tests/test_rate_limiter.py`: Rate limiting behavior

### Mocking Strategy
- API responses are mocked to avoid network dependencies
- File system operations use temporary directories
- Time-based operations are patched for deterministic tests

## 📦 Distribution & Packaging

### Building
```bash
# Install build dependencies with uv
uv pip install build

# Build package
python -m build

# Build for PyPI
python -m build --sdist --wheel
```

### PyPI Publishing
```bash
# Upload to TestPyPI
twine upload --repository testpypi dist/*

# Upload to PyPI
twine upload dist/*
```

## 🚢 Docker Support

```dockerfile
# Build image
docker build -t douyin-downloader .

# Run container
docker run -v $(pwd)/config.yml:/app/config.yml \
           -v $(pwd)/Downloaded:/app/Downloaded \
           douyin-downloader
```

## 🔍 Debugging & Development Tips

### Logging Levels
- **ERROR**: Critical failures
- **WARNING**: Non-critical issues
- **INFO**: Progress information (`-v` flag)
- **DEBUG**: Detailed debugging

### Common Debug Scenarios
1. **Cookie Issues**: Use `tools/cookie_fetcher.py` to refresh
2. **Rate Limiting**: Enable browser fallback in config
3. **URL Parsing**: Test with `python -c "from core import URLParser; print(URLParser.parse('URL'))"`
4. **Database Inspection**: Use SQLite CLI or DB browser

### Performance Optimization
- Adjust `thread` count based on network capacity
- Tune `rate_limit` to balance speed and blocking risk
- Use `increase` mode for incremental updates
- Enable database for deduplication in batch scenarios

## 📚 API Documentation

### Key Classes & Methods

#### DouyinAPIClient
```python
async with DouyinAPIClient(cookies, proxy) as client:
    # Resolve short URLs
    resolved = await client.resolve_short_url(short_url)

    # Get user posts
    posts = await client.get_user_posts(sec_uid, mode)

    # Get video data
    video_data = await client.get_video_detail(aweme_id)
```

#### BaseDownloader
```python
downloader = DownloaderFactory.create(
    content_type, config, api_client, file_manager,
    cookie_manager, database, rate_limiter, retry_handler,
    queue_manager, progress_reporter
)

result = await downloader.download(parsed_url)
```

#### Database
```python
db = Database(db_path="dy_downloader.db")
await db.initialize()

# Check if downloaded
is_downloaded = await db.is_downloaded(aweme_id)

# Add download record
await db.add_aweme(aweme_data)
```

## 🎯 Development Guidelines

### Code Style
- Follow existing code patterns and conventions
- Use type hints for all function signatures
- Maintain async/await consistency
- Follow project's error handling patterns

### Testing Requirements
- Add tests for new downloader types
- Test edge cases in URL parsing
- Verify database operations
- Mock external API calls

### Configuration Management
- Add new config options to `config/default_config.py`
- Update `config.example.yml` with examples
- Document new options in README

This CLAUDE.md provides essential guidance for developing with and extending the Douyin Downloader codebase. The project follows clean architecture principles with clear separation of concerns and comprehensive test coverage.