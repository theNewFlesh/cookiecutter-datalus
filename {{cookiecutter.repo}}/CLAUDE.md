# Repository Structure
This is a repo templated from https://github.com/theNewFlesh/cookiecutter-datalus
It comes with a suite of developer tools defined in @docker/scripts/x_tools.sh
Read @README.md to get a full list of all avaialble x_tools.

The docker container you are running in has PDM installed and a virtual dev
environment which you need to run code against.`x_env_activate_dev` activates
the dev environment.

Try the `x_tools` commands first before running your own custom shell scripts,
with the exception of testing. All `x_tools` commands are found in the
`docker/scripts/x_tool.sh` file. Testing can be slow, `x_test_file` should be
useful for running a restricted set of tests, but you may need more control.
`x_tools` are general development tools and should be used as such.

You are never allowed to merge anything into the branches `master` or `prod`.

# Python Development
- Avoid nested comprehensions (list, dict, set, etc) and comprehensions that are
  long to read
- When reasonable avoid declaring constants in the module body
- Always attempt to avoid try blocks. If one cannot be reasonably avoided, make
  it as small as possible.
- If you are nesting try blocks, you are almost certainly doing something wrong.
- The goal of import statements is to keep the module namespace small, tidy and
  unambiguous. In general this means importing of modules as unique
  abbreviations, or importing classes with unique names. It generally means never
  importing anything other than classes and modules.

# Cache Directories
- Never create __pycache__, .mypy_cache, .ruff_cache or .pytest_cache inside this
  repo.
- Never run python with -I, -E or -S: they ignore PYTHONPYCACHEPREFIX and write
  __pycache__ into the repo. If isolation is needed, run from the scratchpad
  without those flags.
- Run linting and type checking only with x_test_lint. If ruff or mypy must be
  run directly, always pass `--config docker/config/pyproject.toml` (ruff) or
  `--config-file docker/config/pyproject.toml` (mypy).
- Run tests only with the x_test_* commands, which use
  `docker/config/pyproject.toml`.
- If you find any of these folders in the repo, delete them.
