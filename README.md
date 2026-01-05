# \<YOUR_PROJECT_NAME_HERE>

[Provide a brief, one-sentence description of your project here.]

______________________________________________________________________

## 🚀 Template Initialization

> **IMPORTANT:** This section is for the **initial setup** of your new repository.
> Follow these steps **once**, then **delete this entire "Template Initialization" section** from your `README.md`.

### 1. Create Your Repository

- **Recommended:** On the [template's GitHub page](https://github.com/f-PLT/python-project-template), click the `Use this template` button. Do not include all branches.

### 2. Transfer Existing Code (If Applicable)

- **Modules** (Python code meant to be imported) go into the `src/` folder.
- **Scripts** (Python files meant to be executed) go into the `scripts/` folder.

What are the differences between `scripts`, `modules` and `packages`?

| Feature             | Script                                                           | Module                                   | Package                                                    |
| :------------------ | :--------------------------------------------------------------- | :--------------------------------------- | :--------------------------------------------------------- |
| **Physical Unit**   | A single `.py` file.                                             | A single `.py` file.                     | A directory containing `.py` files and an `__init__.py`.   |
| **Primary Purpose** | **Action**: To execute a process.                                | **Definition**: To store reusable logic. | **Organization**: To group related modules hierarchically. |
| **How it's used**   | Run via CLI: `python file.py`. Generally imports python modules. | Imported: `import filename`              | Imported: `import dir.filename`                            |
| **Scope**           | Specific business logic.                                         | Generic and reusable tools.              | A complete toolkit or library.                             |
| **Internal State**  | `__name__` is `"__main__"`.                                      | `__name__` is the filename.              | N/A (refers to the structure).                             |

```
my_package/                      <-- This directory is the Package
├── __init__.py                  <-- Marks directory as a Python package
├── utils.py                     <-- Module inside the package
├── raster_tools.py              <-- Another module
└── landsat/                     <-- Sub-package
    ├── __init__.py
    └── landsat_loaders.py
scripts/
└── process_and_load_landsat.py  <-- Script that imports module functions/classes from raster_tools.py and landsat_loaders.py
```

### 3. Configure the Project

#### ⚙️ Project Configuration

- **Set the project's variables**

  In the [Makefile.variables](Makefile.variables), configure the following at the project level:

  | Variable              | Description                                                                            | Default Value |
  | :-------------------- | :------------------------------------------------------------------------------------- | :------------ |
  | `DEFAULT_INSTALL_ENV` | The method used to create the virtual environment \[`uv`, `poetry`, `conda`, `venv`\]. | `uv`          |
  | `DEFAULT_BUILD_TOOL`  | The tool used for building and dependency management \[`uv`, `poetry`\].               | `uv`          |
  | `PYTHON_VERSION`      | The Python version targeted for the project.                                           | `3.13`        |
  | `CONDA_ENVIRONMENT`   | **(Conda Only)** The name assigned to the Conda environment.                           | `src-env`     |
  | `CONDA_TOOL`          | **(Conda Only)** The executable used for Conda operations (e.g., `mamba`, `conda`).    | `mamba`       |

  You can go further by creating a `Makefile.private` and configure the project variable for an individual location
  or personal preference. See [Makefile.private.example](Makefile.private.example).

- **Define the important metadata**

  | File / Location                | Variable / Item         | Action                                                                                                                                                   |
  | :----------------------------- | :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `pyproject.toml`               | `description` (Line #4) | **Update** with your project description.                                                                                                                |
  | `pyproject.toml`               | `authors` (Line #5)     | **Replace** with your name.                                                                                                                              |
  | `pyproject.toml`               | `name` (Line #6)        | **Update** `"requires-python"` if you plan on using a different version. Also update the [Python version](#-python-version) section if this is the case. |
  | `CHANGES.md`, `pyproject.toml` | `<REPOSITORY_URL>`      | **Replace** the placeholder with your actual GitHub URL.                                                                                                 |
  | `.markdown-link-check.json`    | `<ignorePatterns>`      | **Add** new ignore patterns, like links to private repositories (which this tool can't access).                                                          |

#### 📦 Customizing the project

- **Setting a custom package name**

  **Goal:** Rename the default `src` folder to your specific package name (e.g., `my_package`) to enable `from my_package import ...`.

  > **Note:** Your package name must use **`snake_case`** (lowercase with underscores).
  >
  > - ❌ Bad: `my-package`, `MyPackage`
  > - ✅ Good: `my_package`

  | File / Location      | Variable / Item    | Action                                                  |
  | :------------------- | :----------------- | :------------------------------------------------------ |
  | **Project Root**     | `src/` folder      | **Rename** this folder to your new package name.        |
  | `pyproject.toml`     | `name` (Line #2)   | **Replace** `"src"` with your new package name.         |
  | `noxfile.py`         | `main_package`     | **Update** the variable to match your new package name. |
  | `src/utils.py`       | Imports            | **Update** internal imports to use the new name.        |
  | `Makefile.variables` | `APPLICATION_NAME` | **Set** this to match your new package name.            |
  |                      |                    |                                                         |

- **If working with a conda environment, rename the following**

  - The environment name in [environment.yml](environment.yml)
  - The `CONDA_ENVIRONMENT` in [Makefile.variables](Makefile.variables)
    - The `CONDA_ENVIRONMENT` should be the same as the environment name in the [environment.yml](environment.yml)

### 4. Final Cleanup

1. **Delete This Section:** Remove this entire `## ⚠️ ATTENTION` section from your new `README.md`.
2. **Update the README:** Change the title and description at the top of this file.
3. **Add Instructions:** Fill out the `## 📖 Project Usage` section with instructions for *your* project.
4. **Commit:** Commit your changes.

______________________________________________________________________

## 🐍 Python Version

This project uses **Python 3.13** and relies on a `Makefile` for standardized, reproducible commands.

You can read more about the makefile [here](.make/README.md).

## 📦 Package & Environment Management

- **Environment & Dependency Management:** **[uv](https://docs.astral.sh/uv/)** is the **recommended default** tool for fast, reliable dependency installation and virtual environment creation. It can be configured to use **[Poetry](https://python-poetry.org/docs/)** or `conda` via `Makefile.variables`.
  - When we mention `conda` in this project, we generally mean `mamba` or `micromamba` [See Mamba documentation](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html)
- **Configuration:** Review the project-level configurations in [Makefile.variables](Makefile.variables) or set individual preferences in `Makefile.private`.

## ⚡ Quick Start

First, make sure that either the project's [Makefile.variables](Makefile.variables) or [Makefile.private](Makefile.private) your choice of configuration.

You can review your current active configurations using this command:

```bash
make info
```

You can list the available targets using this command:

```bash
make targets
```

### 🛠️ Tool-Specific Setup

Select your preferred development stack below. Ensure your `Makefile.variables` are configured to match your choice.

#### 1. Configure Your Stack

Adjust the variables in `Makefile.variables` to match your desired setup:

| Desired Stack                | `DEFAULT_BUILD_TOOL` | `DEFAULT_INSTALL_ENV` |
| :--------------------------- | :------------------- | :-------------------- |
| **uv** (Default/Recommended) | `uv`                 | `uv`                  |
| **Poetry** (Standard)        | `poetry`             | `poetry`              |
| **Poetry + Conda**           | `poetry`             | `conda`               |
| **Poetry + Venv**            | `poetry`             | `venv`                |

#### 2. Install System Tools

If needed, run the command corresponding to your chosen stack to install the necessary system tools (e.g., `uv`, `poetry`, or `mamba`).

<details open>
<summary><strong>Stack: uv (Default)</strong></summary>

```bash
make uv-install
```

</details>

<details> <summary><strong>Stack: Poetry</strong></summary>

```bash
make poetry-install
```

</details>

<details> <summary><strong>Stack: Poetry + Conda</strong></summary>

```bash
# Install both the package manager and environment manager
make mamba-install
make poetry-install
```

</details>

### 📦 Installing the Project

Once your tools are configured and installed, run the universal install command. This will create the environment and install all dependencies defined in pyproject.toml.

```bash
make install
```

### 🔌 Activating the Environment

```bash
# Works for uv, poetry, and conda configurations
eval $(make <tool>-activate)
```

Examples:

- uv: `eval $(make uv-activate)`

- poetry: `eval $(make poetry-activate)`

- conda: `eval $(make conda-activate)`

Note: You can also view environment details (path, python version, etc.) by running `make <tool>-env-info` (`poetry` and `conda` only - `uv` does not provide this functionality).

## 📖 Project Usage

\<INSERT_YOUR_INSTRUCTIONS_HERE>

(e.g., How to run your main scripts, what the package does, basic examples)

## 🌐 Environment & Portability Note

This template is designed for reproducibility using the `lock` files (either `poetry.lock` or `uv.lock`, depending on your build tool).

## 🛠️ Development Workflow

### Adding Dependencies

To add new dependencies, see the [Contributing guidelines](CONTRIBUTING.md#adding-dependencies).

### Pre-commit

This project uses `pre-commit` for automated code formatting and linting. The hooks are defined in `.pre-commit-config.yaml`.

- **Installation:** The `pre-commit install` command installs git hook that run automatically before each commit. It is run automatically when you run the `make install` command. It can also be installed manually with the `make install-precommit` command.
- **Automatic Fixes:** When you `git commit`, `pre-commit` will run. It will automatically fix many formatting issues (like `black`). If it makes changes, your commit will be aborted. Simply `git add .` the changes and commit again.
- **Manual Run:** You can run all checks on all files manually at any time:
  ```bash
  make precommit
  ```
- **Uninstalling:** To remove the git hooks:
  ```bash
  make uninstall-precommit
  ```

**Note about `markdown-link-check`**:

This pre-commit uses a tool called [markdown-link-check](https://github.com/tcort/markdown-link-check). It's a great tool to make sure all your links are up and accessible. Il you need to modify the exception list, say, because you are linking to a private repository and the check keeps failing, add it to the ignore patterns [here](.markdown-link-check.json)

## Other useful development targets

To run linting checks with `ruff`, `flynt`, and `docformatter`:

```bash
make check-lint
```

To fix linting with `ruff`, `flynt`, and `docformatter`:

```bash
make fix-lint
```

To run tests:

```bash
make test
```

### Nox

Behind the scenes, the targets in this section make use of the
[Nox automation tool](https://nox.thea.codes/en/stable/).

The configurations can be found in the [noxfile.py](noxfile.py) file.

For more information about how `nox` is used in this project, see

### Contributing

Please read and follow the [Contributing guidelines](CONTRIBUTING.md) for details on submitting code, running tests, and managing dependencies.
