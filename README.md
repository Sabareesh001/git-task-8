# Task 8: Git Hooks - Pre-Commit

## Objective

Learn how to use Git hooks to automate tasks during the Git workflow:

- Understand what Git hooks are
- Create and configure pre-commit hooks
- Run automated checks before committing
- Prevent commits when checks fail
- Use tools like Prettier with pre-commit hooks

## Setup Instructions

This task is part of the git-fundamentals project. Ensure you have:

- Git installed on your system
- A local git repository initialized in this directory
- Node.js and npm installed
- Prettier installed (`npm install --save-dev prettier`)
- A code editor (VS Code recommended)
- Understanding of shell scripting basics

## Exercise Overview

Git hooks are scripts that run automatically at certain points in the Git workflow. Pre-commit hooks run before a commit is created, allowing you to validate code, run tests, or enforce code style.

### 1. Understanding Git Hooks

**Hook Types:**

- **Pre-commit**: Runs before creating a commit
- **Commit-msg**: Validates commit message format
- **Pre-push**: Runs before pushing to remote
- **Post-merge**: Runs after a successful merge

**Hook Location:**

```bash
.git/hooks/
```

Each hook is a shell script file without an extension.

### 2. Creating a Pre-Commit Hook

**Basic Structure:**

```bash
#!/bin/sh

# Your checks here

exit 0  # Success
exit 1  # Failure - prevents commit
```

**Step 1: Create the hook file**

```bash
# Navigate to .git/hooks directory
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh

if prettier --check .; then
  echo "Prettier check passed"
  exit 0
else
  echo "Prettier check failed! Run: prettier --write ."
  exit 1
fi
EOF
```

**Step 2: Make it executable**

```bash
chmod +x .git/hooks/pre-commit
```

### 3. Pre-Commit Hook with Prettier

**What this hook does:**

- Runs prettier's check on all files
- If formatting issues are found, prevents the commit
- Provides instructions to fix formatting

**Hook Code:**

```bash
#!/bin/sh

# Check if prettier finds formatting issues
if prettier --check .; then
  echo "Prettier check passed - commit allowed"
  exit 0
else
  echo "❌ Prettier found formatting issues!"
  echo "Run: prettier --write . to fix"
  exit 1
fi
```

### 4. Capturing Output and Exit Code

**Storing command output in a variable:**

```bash
#!/bin/sh

# Store output in a variable (no spaces around =)
status=$(prettier --check .)

# Capture exit code immediately after command
prettier_exit=$?

echo "$status"

if [ $prettier_exit -eq 0 ]; then
  echo "Prettier check passed"
  exit 0
else
  echo "Prettier check failed!"
  exit 1
fi
```

**Important:** Check the exit code immediately after running the command. If you run another command first (like `echo`), the exit code will be for that command instead.

### 5. Testing the Hook

**With passing checks:**

```bash
# Add and commit valid code
git add index.html
git commit -m "Add feature"
# ✓ Commit succeeds
```

**With failing checks:**

```bash
# Make formatting changes
git add index.html
git commit -m "Add feature"
# ✗ Commit blocked - fix formatting first
prettier --write .
git add index.html
git commit -m "Add feature"
# ✓ Now commits successfully
```

### 6. Using Pre-Commit Hooks Effectively

**Common Use Cases:**

- Run code formatters (Prettier, Black)
- Lint checks (ESLint, Flake8)
- Unit tests
- Type checking
- Security scans

**Best Practices:**

- Keep hooks fast - slow hooks frustrate developers
- Provide clear error messages
- Make hooks easy to bypass if needed (`git commit --no-verify`)
- Document hooks in project README
- Store hooks in version control (optional: in a `scripts/hooks/` directory)

### 7. Visual Reference

![Pre-commit hook workflow](snapshots/precommit.png)

This diagram shows how the pre-commit hook integrates into the Git workflow, running validation before the commit is created.

### 8. Bypassing Hooks

If you need to skip the pre-commit hook:

```bash
git commit --no-verify -m "Your message"
```

**Use with caution** - only when absolutely necessary!
