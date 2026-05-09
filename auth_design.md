## Module Boundary

`auth/auth.py` owns user authentication (login and credential verification), session lifecycle management (creation, validation, and removal), and route-level authentication enforcement via the `require_auth` decorator. It delegates database lookups to `_get_user_by_username()` and token generation to `_generate_token()`. It does NOT own authorisation (role or scope checks), user registration, password storage, or password reset flows. Session state is held in a module-level in-memory dict, making this module stateful and unsuitable for multi-process deployments without modification.

## API Surface

| Function | Parameters | Returns |
|---|---|---|
| `login(username, password)` | `username: str`, `password: str` | `Optional[str]` — session token on success, `None` on failure |
| `validate_session(token)` | `token: str` | `Optional[dict]` — `{user_id, created_at}` if valid, `None` if not found |
| `logout(token)` | `token: str` | `bool` — `True` if token existed and was removed, `False` otherwise |
| `require_auth(fn)` | `fn: callable` — the route function to wrap | `callable` — wrapped function that enforces authentication |

## Data Flow

1. **Login path**: Caller supplies `username` and `password` → `login()` hashes the password with MD5 → calls `_get_user_by_username()` (stubbed DB lookup) → compares stored hash against computed hash → on match, calls `_generate_token(user_id)` → MD5 hash of `user_id + timestamp + SECRET_KEY` is returned as token → token and `{user_id, created_at}` are stored in the module-level `_sessions` dict → token returned to caller.
2. **Validation path**: Caller supplies `token` → `validate_session()` performs a dict lookup on `_sessions` → returns session dict or `None`; no expiry check is applied.
3. **Logout path**: Caller supplies `token` → `logout()` removes key from `_sessions` if present → returns bool.
4. **Route guard path**: `require_auth` decorator extracts `Bearer <token>` from the `Authorization` request header → calls `validate_session()` → on failure returns `{"error": "Unauthorized"}, 401` → on success injects `user_id` into `request.user_id` and delegates to the wrapped function.

## Dependencies

| Dependency | Type | Notes |
|---|---|---|
| `hashlib` | Standard library | Used for MD5 password hashing and token generation |
| `time` | Standard library | Used to record `created_at` timestamp and as token input |
| `logging` | Standard library | Used for warning-level login failure logging |
| `typing.Optional` | Standard library | Type hints on public function signatures |
| `_sessions` dict | Module-level in-memory state | Single-process only; lost on restart; not thread-safe under concurrent writes |
| Database (user store) | External (stubbed) | Accessed via `_get_user_by_username()`; real implementation would require a DB driver or ORM |
