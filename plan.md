# Backend FastAPI Tests

## Problem and approach
Add backend API tests in a separate `tests/` directory. Use pytest with FastAPI’s `TestClient`, and structure each test using Arrange–Act–Assert.

## Todos
- Add `pytest` to `requirements.txt`.
- Create `tests/test_api.py` with AAA tests for:
  - The root route redirecting to the UI.
  - Successful signup adding a participant.
  - Duplicate signup being rejected without adding another participant.
- Restore in-memory activity data between tests to keep them independent.
- Run the tests with `pytest`.

## Notes
The initial test scope excludes activity listing and unregister behavior.