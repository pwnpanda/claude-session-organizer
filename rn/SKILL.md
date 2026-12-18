---
name: rn
description: Register the current Codex session under a short human-friendly name. Use when the user says "$rn NAME", "register this session as NAME", or "name this Codex session NAME".
---

# Register Named Session

Require a non-empty session name from the user's request. Run:

```bash
python3 ~/.codex/skills/resume-session/scripts/session_registry.py \
  --agent codex register-current "<session-name>" --cwd "$(pwd)"
```

Replace `<session-name>` with the exact name requested by the user. Do not register a
different session or agent. Reply with `Registered as <session-name>.` after the command
succeeds. If registration fails, report the error and do not claim it succeeded.
