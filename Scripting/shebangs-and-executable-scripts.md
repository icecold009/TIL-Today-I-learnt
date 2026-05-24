---
title: "Shebangs and executable scripts"
tags:
  - scripting
  - shell
difficulty: beginner
related:
  - ../Dev%20workflow/shortcuts-with-aliases.md
---

# Shebangs and executable scripts

## What it is
A shebang is the first line of a script, such as `#!/usr/bin/env python3`, that tells the operating system which interpreter to use when you run the file directly.

## Why it matters
It lets you execute scripts without typing the interpreter every time, and it makes a script easier to share across machines.

## Pitfalls
- The file still needs execute permission on Unix-like systems.
- `#!/usr/bin/env python3` is usually more portable than hard-coding an interpreter path.
- On Windows, the shebang may be ignored outside of tooling that understands it, so direct interpreter calls are still common.

## Example
```bash
#!/usr/bin/env bash
echo "hello"
```

```bash
chmod +x hello.sh
./hello.sh
```

## Related notes
- [Shortcuts with aliases](../Dev%20workflow/shortcuts-with-aliases.md)
