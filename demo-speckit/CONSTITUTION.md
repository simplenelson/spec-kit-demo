# Product Constitution

## Core Principles

### I. Simple Design
The solution should favor simplicity over complexity. Avoid over-engineering. Use standard libraries and patterns where possible.

### II. Modular Architecture
Code should be organized into small, focused modules with clear responsibilities. Each module should be independently testable.

### III. User-Centric UI
The user interface must be intuitive and responsive. Prioritize drag-and-drop interactions for organization tasks. Feedback should be immediate.

### IV. Data Integrity
User data (photos and metadata) must never be lost. Operations should be atomic where possible.

## Technical Constraints

- **Frontend**: Vanilla HTML/CSS/JS or a lightweight framework (e.g., Vue.js via CDN) to keep it simple.
- **Backend**: Python (Flask/FastAPI) or Node.js (Express) for the API.
- **Database**: SQLite for local storage ease.
- **Storage**: Local file system for photo storage.

## Development Standards

- **Code Style**: Follow standard linting rules (PEP8 for Python, ESLint for JS).
- **Testing**: Unit tests are required for all core logic.
- **Documentation**: All public API endpoints must be documented.
