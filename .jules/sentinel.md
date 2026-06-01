## 2026-06-01 - Sensitive Data Exposure in Execution Logs
**Vulnerability:** Execution logs (`app_output.log`) containing the Flask Debugger PIN were found. This could lead to Remote Code Execution (RCE).
**Learning:** Redirecting output during development often captures sensitive process information that should never be version-controlled.
**Prevention:** Added `*.log` to `.gitignore` and removed existing log files.

## 2026-06-01 - Insecure Default Secret Key
**Vulnerability:** Hardcoded default secret key `"dev-secret-key-change-me"`.
**Learning:** Default keys are easily discovered and exploited for session hijacking.
**Prevention:** Replaced hardcoded fallback with `os.urandom(24).hex()` and added a security warning for missing environment configuration.
