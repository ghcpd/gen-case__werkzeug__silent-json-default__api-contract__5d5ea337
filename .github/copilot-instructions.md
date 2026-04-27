# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_wrappers.py::TestJSON::test_bad_content_type tests/test_wrappers.py::TestJSON::test_bad_data tests/test_wrappers.py::TestJSON::test_cache_disabled -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
