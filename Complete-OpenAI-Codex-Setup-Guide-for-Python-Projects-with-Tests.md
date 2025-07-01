# Complete Codex Setup Guide for Python Projects with Tests

## 1. Project Structure Requirements

### Essential Files to Create Before Using Codex:

#### **AGENTS.md** (Project Root)
```markdown
# AGENTS.md

## [Project Name]

### Environment Setup
This project requires Python 3.9+ and uses requirements.txt for dependency management.
We use `uv` for fast, reliable dependency installation.

### Testing Guidelines

**IMPORTANT**: Many tests require API keys that are not available in the CI environment. 
Always run tests with the marker filter to skip API-dependent tests:

```bash
# Run all tests EXCEPT those requiring API keys
pytest -v -m "not requires_api"

# Run only unit tests (recommended for CI)
pytest tests/unit -v -m "not requires_api"

# If you need to run a specific test file
pytest tests/unit/test_exact_match.py -v
```

### Code Style
- Use Black for formatting
- Type hints are required for all new functions
- Docstrings follow Google style

### Common Tasks
- **Install dependencies**: `uv pip install -r requirements.txt`
- **Run safe tests**: `pytest -v -m "not requires_api"`
- **Run a specific test**: `pytest tests/unit/test_example.py -v`
- **Check types**: `mypy core --ignore-missing-imports`
- **Format code**: `black core tests`

### Important Notes
- Do NOT commit API keys or .env files
- Tests marked with `requires_api` will be skipped in CI environments
- Focus test efforts on business logic that doesn't require external APIs
```

#### **tests/conftest.py**
```python
import pytest
import os

def pytest_configure(config):
    config.addinivalue_line(
        "markers", "requires_api: marks tests that need API keys"
    )

@pytest.fixture
def mock_api_keys():
    return {
        "openai": "test-key",
        "anthropic": "test-key",
        "google": "test-key"
    }
```

#### **pyproject.toml** (Dynamic Dependencies)
```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "your-project-name"
version = "0.1.0"
description = "Your project description"
readme = "README.md"
requires-python = ">=3.9"
license = {text = "MIT"}
dynamic = ["dependencies"]

[tool.setuptools.dynamic]
dependencies = {file = ["requirements.txt"]}
```

## 2. Codex Environment Configuration

### Step 1: Create/Select Environment
1. In ChatGPT → Codex → Settings → Environments
2. Select your repository
3. Switch from "Basic" to "Advanced" mode

### Step 2: Container Settings
- **Container Image**: `universal` (default)
- **Internet Access**: 
  - Setup phase: **ON** (required for installing dependencies)
  - Runtime: **ON** (required for pip/pytest to work)

### Step 3: Domain Allowlist (CRITICAL)
Add these domains to allow package installation while blocking unwanted access:
```
pypi.org
files.pythonhosted.org
*.python.org
github.com
raw.githubusercontent.com
*.pythonhosted.org
astral.sh
```

### Step 4: Setup Script
```bash
#!/usr/bin/env bash
set -euo pipefail

# Install uv if not present (Codex might not have it)
if ! command -v uv &> /dev/null; then
    echo "Installing uv..."
    curl -LsSf https://astral.sh/uv/install.sh | sh
    export PATH="$HOME/.cargo/bin:$PATH"
fi

# Create virtual environment with uv
uv venv

# Activate the virtual environment
source .venv/bin/activate

# Install all dependencies with uv
uv pip install -r requirements.txt

# Install development dependencies
uv pip install pytest pytest-asyncio pytest-cov

# Pre-compile any large models/resources if needed
python -c "import nltk; nltk.download('punkt', quiet=True)" 2>/dev/null || true

# Verify critical imports
python -c "import streamlit, pandas, openai, anthropic, google.generativeai"
echo "✓ Core dependencies installed successfully"

# Make sure pytest can find the project modules
export PYTHONPATH="${PYTHONPATH:-}${PYTHONPATH:+:}${PWD}"

# Disable any API keys during testing
export OPENAI_API_KEY=""
export ANTHROPIC_API_KEY=""
export GOOGLE_API_KEY=""

echo "✓ Environment configured for safe testing (API keys disabled)"
```

## 3. Test Configuration

### Mark API-Dependent Tests
```python
import pytest

@pytest.mark.requires_api
def test_that_needs_real_api():
    """This test will be skipped in CI/Codex"""
    pass

def test_normal_unit_test():
    """This test will run normally"""
    pass
```

### Integration Test Example
```python
# tests/integration/test_example.py
import pytest

class TestIntegration:
    @pytest.mark.requires_api
    @pytest.mark.asyncio
    async def test_llm_generation(self):
        """Test that requires real API keys"""
        # This will be skipped
        pass
    
    def test_data_processing(self):
        """Test that doesn't need APIs"""
        # This will run normally
        pass
```

## 4. Common Issues and Solutions

### Issue: "ModuleNotFoundError: No module named 'pandas'"
**Cause**: Dependencies not installed or virtual environment not activated
**Solution**: Ensure setup script runs successfully and includes all dependencies

### Issue: "PYTHONPATH: unbound variable"
**Cause**: Using undefined variable with `set -u`
**Solution**: Use `export PYTHONPATH="${PYTHONPATH:-}${PYTHONPATH:+:}${PWD}"`

### Issue: Network/Proxy Errors (403 Forbidden)
**Cause**: Internet access disabled or domains not allowlisted
**Solution**: Enable internet access and add required domains to allowlist

### Issue: Tests try to use real API keys
**Cause**: API keys present in environment
**Solution**: Export empty API keys in setup script

## 5. Pre-Flight Checklist

Before running Codex on your project:

- [ ] Create `AGENTS.md` with testing instructions
- [ ] Create `tests/conftest.py` with pytest configuration
- [ ] Mark all API-dependent tests with `@pytest.mark.requires_api`
- [ ] Ensure `requirements.txt` includes all dependencies
- [ ] Update `pyproject.toml` to use dynamic dependencies
- [ ] Configure Codex environment with proper setup script
- [ ] Enable internet access with domain allowlist
- [ ] Test locally that `pytest -v -m "not requires_api"` works

## 6. Quick Setup Template

For new Python/Streamlit projects, use this template:

```bash
# 1. Create project structure
mkdir -p tests/unit tests/integration
touch tests/conftest.py
touch AGENTS.md

# 2. Copy the templates from above into:
#    - AGENTS.md
#    - tests/conftest.py
#    - pyproject.toml (update project name)

# 3. In Codex settings:
#    - Use the setup script template
#    - Enable internet with domain allowlist
#    - Save configuration

# 4. Test with a simple request like:
#    "Update the default system prompt in llm_judge.py"
```

## 7. Key Principles

1. **Safety First**: Always disable API keys during testing
2. **Mark API Tests**: Use `@pytest.mark.requires_api` consistently
3. **Document Everything**: AGENTS.md is your contract with Codex
4. **Internet Access**: Required for modern Python development, use allowlists
5. **Test Locally**: Ensure `pytest -v -m "not requires_api"` works before using Codex

Save this guide and follow it for all future Python projects with Codex!


________________

# FURTHER FIXES FOR CODEX - PERFORM ALL TESTS AND TASKS

______

# ChatGPT

Below is the quickest path to un-blocking your test-suite, followed by fixes for the secondary issues you called out.

---

## 1 · Restore the missing **`create_sample_data` / `load_evaluation_data`** exports

**Why the tests fail**

`tests/integration/test_end_to_end.py` imports those helpers from the **package’s public interface (`core.ingestion`)**, but your `core/ingestion/__init__.py` does not re-export them.  `pytest` therefore imports the package successfully, then can’t find the names inside, producing the `ImportError`.

**Patch**

```python
# core/ingestion/__init__.py
"""
Public API for ingestion utilities.
"""

from .sample_data import create_sample_data          # noqa: F401
from .evaluation_data import load_evaluation_data    # noqa: F401

__all__ = [
    "create_sample_data",
    "load_evaluation_data",
]
```

* If those functions live in different files, adjust the relative import paths accordingly.
* Commit + rerun `pytest -v -m "not requires_api"` – the import error should disappear.

---

## 2 · Give the test-runner *full* visibility of your source tree

1. **Use a modern “src” layout** (recommended by PyPA):

   ```
   project-root/
     pyproject.toml
     src/
       core/
       ...
   ```

   Then add in *pyproject.toml*:

   ```toml
   [tool.setuptools]
   package-dir = {"" = "src"}
   ```

2. **Editable install for Codex’ sandbox** – once the layout is correct the editable build will expose all code to the test environment:

   ```bash
   uv pip install --system -e .
   ```

3. **Tell pytest where the code lives** (only needed if you keep the current flat layout):

   ```ini
   # pytest.ini
   [pytest]
   pythonpath = .
   ```

   but prefer switching to the “src” layout instead of extending `PYTHONPATH`.

---

## 3 · Silence the Pydantic v1 deprecation warnings (optional but future-proof)

* Replace every legacy decorator
  `@validator("input", "expected_output")`
  with the v2 syntax:

  ```python
  from pydantic import field_validator

  @field_validator("input", "expected_output")
  def _name(cls, v): ...
  ```

* Follow the official migration guide for any advanced cases (e.g. `each_item`) ([docs.pydantic.dev][1]).

This isn’t breaking the current tests, but by Pydantic v3 the old decorator will be removed.

---

## 4 · Resolve the **`pyproject.toml`** build break

Setuptools ≥ 77 deprecated the *TOML-table* style licence field. Change:

```toml
[project]
license = {text = "MIT"}          # ❌ deprecated
```

to the simple SPDX string:

```toml
[project]
license = "MIT"                   # ✅ PEP 639-compliant
```

(or another SPDX expression that matches your project).  See the Setuptools changelog and warning message for context ([setuptools.pypa.io][2]).

---

## 5 · Network-access warning from OpenTelemetry exporter (low priority)

Codex’ execution sandbox blocks outbound HTTP on `localhost:4318`.  Either:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="http://0.0.0.0:4318"   # open TCP to “any” iface
# or, if you don’t need spans during unit tests
export OTEL_TRACES_EXPORTER="none"
```

or disable the exporter in your `otel_config.py` while running tests.  This removes the “Some requests to localhost:4318 were blocked” noise.

---

### Quick checklist before you re-run CI

1. Expose `create_sample_data`, `load_evaluation_data` in `core/ingestion/__init__.py`.
2. Adopt “src” layout **or** add pytest `pythonpath`.
3. `uv pip install --system -e .` should now build (licence string fixed).
4. Optional: migrate Pydantic validators and tune OTLP settings.

With those changes Codex will see *all* of your code when it spins up the sandbox, and the `pytest` targets that previously failed import-time will execute end-to-end.  Let me know if anything else blocks the run and we can iterate.

[1]: https://docs.pydantic.dev/latest/migration/?utm_source=chatgpt.com "Migration Guide - Pydantic"
[2]: https://setuptools.pypa.io/en/latest/userguide/pyproject_config.html?utm_source=chatgpt.com "Configuring setuptools using pyproject.toml files"

____

# PERPLEXITY

Based on the search results and the errors you're encountering, here's a comprehensive solution to address your critical issues:

### Critical Fix: ImportError in pytest
The `ImportError: cannot import name 'create_sample_data'` indicates a circular import or module initialization issue. Here's how to resolve it:

1. **Refactor imports to avoid circular dependencies**:
```python
# Instead of top-level imports, move imports inside functions
def test_end_to_end():
    from core.ingestion import create_sample_data
    # rest of test code
```

2. **Verify module structure**:
   - Ensure `core/ingestion/__init__.py` exports `create_sample_data`:
     ```python
     # core/ingestion/__init__.py
     from .your_module import create_sample_data
     ```

3. **Check for circular imports**:
   - Use tools like `pylint` or `vulture` to detect import cycles
   - Consider consolidating shared functionality into a separate module

### Network Access Issue: Blocked OTLP requests
The blocked requests to `localhost:4318` indicate an OpenTelemetry misconfiguration:

1. **Set correct environment variables**:
```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://your-collector:4317
export OTEL_LOGS_EXPORTER=otlp  # Required for logs
```

2. **Update agent configuration**:
```yaml
# otel-config.yaml
exporters:
  otlp:
    endpoint: "your-collector:4317"
service:
  pipelines:
    traces:
      exporters: [otlp]
    logs:  # Explicitly enable logs pipeline
      exporters: [otlp]
```

### Testing Issue: Build Failure
The build failure stems from deprecated `project.license` format in `pyproject.toml`:

1. **Update license declaration**:
```toml
# Before
[project.license]
text = "Apache-2.0"

# After
project.license = "Apache-2.0"
```

2. **Handle Python 3.8 compatibility**:
```toml
# For backward compatibility
[project]
license = { text = "Apache-2.0" }  # Temporary workaround
requires-python = ">=3.9"  # Consider dropping 3.8 support
```

### Additional Fixes

**Pydantic Migration**:
```python
# Before
from pydantic import validator

# After
from pydantic import field_validator
```

**Setuptools Build Fix**:
```toml
[build-system]
requires = ["setuptools>=77.0.0"]  # Minimum version with V2 support
build-backend = "setuptools.build_meta"
```

### Implementation Steps
1. Refactor imports to break circular dependencies
2. Update OpenTelemetry configuration with correct endpoints
3. Migrate Pydantic validators to V2 syntax
4. Update `pyproject.toml` license declaration
5. Upgrade build system requirements
6. Consider dropping Python 3.8 support if feasible

These changes address your critical issues while maintaining backward compatibility where necessary. The import restructuring resolves immediate test failures, while the configuration updates fix the build system and telemetry pipeline issues.

[1] https://stackoverflow.com/questions/9252543/what-can-i-do-about-importerror-cannot-import-name-x-or-attributeerror
[2] https://docs.pytest.org/en/stable/explanation/goodpractices.html
[3] https://docs.pydantic.dev/latest/migration/
[4] https://docs.pydantic.dev/2.5/concepts/validators/
[5] https://github.com/open-telemetry/opentelemetry-java-instrumentation/discussions/9861
[6] https://github.com/astral-sh/uv/issues/11123
[7] https://github.com/pypa/setuptools/issues/4903
[8] https://github.com/run-llama/llama_index/issues/10976
[9] https://github.com/pydantic/bump-pydantic
[10] https://github.com/astral-sh/uv/issues/12557
[11] https://rollbar.com/blog/python-importerror-cannot-import-name/
[12] https://github.com/pytest-dev/pytest/issues/3151
[13] https://docs.pytest.org/en/stable/reference/reference.html
[14] https://stackoverflow.com/questions/76734333/pydantic-v2-field-validator-values-argument-equivalent
[15] https://stackoverflow.com/questions/76734236/pydantic-v2-field-validator-got-an-unexpected-keyword-argument-pre
[16] https://github.com/open-telemetry/opentelemetry-java-instrumentation/discussions/12179
[17] https://github.com/grafana/tempo/issues/4465
[18] https://github.com/pydata/xarray/issues/10191
[19] https://python.plainenglish.io/10-fixes-to-try-if-pip-install-isnt-working-b28f010e456a
[20] https://github.com/langchain-ai/langchain/issues/31085
[21] https://www.reddit.com/r/learnpython/comments/7lb4qh/python_import_error_cannot_import_name/
[22] https://stackoverflow.com/questions/41748464/pytest-cannot-import-module-while-python-can
[23] https://www.youtube.com/watch?v=bQEubsVi4Uo
[24] https://www.youtube.com/watch?v=4yUXPZGhIX8
[25] https://stackoverflow.com/questions/78310067/pydantic-migrate-from-v1-to-v2-validator-to-field-validator
[26] https://workfloworchestrator.org/orchestrator-core/migration-guide/2.0/
[27] https://github.com/gopro/OpenGoPro/issues/640
[28] https://www.reddit.com/r/Python/comments/18xrc1y/pydantic_has_too_much_deprecation_making_it/
[29] https://github.com/open-telemetry/opentelemetry-java/issues/6467
[30] https://splunk.my.site.com/customer/s/article/Java-Instrumentation-Connection-Refused-Error
[31] https://stackoverflow.com/questions/71773917/unable-to-export-traces-to-opentelemetry-collector-on-kubernetes
[32] https://opentelemetry.io/docs/specs/otel/protocol/exporter/
[33] https://github.com/open-telemetry/opentelemetry-collector/issues/5187
[34] https://www.honeycomb.io/blog/troubleshooting-cors-errors-offsite-api-calls
[35] https://docs.newrelic.com/docs/opentelemetry/best-practices/opentelemetry-otlp-troubleshooting/
[36] https://stackoverflow.com/questions/60709574/how-to-fix-command-errored-out-with-exit-status-1-with-pip-install
[37] https://discuss.python.org/t/pip-complains-your-backend-does-not-support-editable-installs-with-latest-setuptools/26387
[38] https://docs.astral.sh/uv/reference/troubleshooting/build-failures/
[39] https://stackoverflow.com/questions/78519640/pip-fails-because-it-could-not-find-a-version-of-setuptools-but-its-installed
[40] https://gitlab.mpcdf.mpg.de/mtr/ducc/-/issues/16