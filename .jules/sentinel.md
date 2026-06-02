## 2026-06-02 - [Secure Configuration and Headers]
**Vulnerability:** Hardcoded Flask secret key and enabled debug mode by default. Missing security headers (CSP, X-Frame-Options, X-Content-Type-Options).
**Learning:** Hardcoded secrets and debug mode in production-like environments are critical risks. Use environment variables with secure random fallbacks and explicit debug controls.
**Prevention:** Always use `os.urandom().hex()` for secret keys if not provided by environment. Default `debug=False` in `app.run()`. Implement a global after-request handler for security headers.
