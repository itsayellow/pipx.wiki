Welcome to the itsayellow's pipx wiki!

# Bugs (Actionable)
* [Suggest solution to missing python interpreters #493](https://github.com/pipxproject/pipx/issues/493)
* [Can't install non-PyPI package which requires system site packages #495](https://github.com/pipxproject/pipx/issues/495)
* [pipx upgrade exit codes should follow convention and indicate failure #497](https://github.com/pipxproject/pipx/issues/497)
* [Log Exceptions, Errors to file with traceback info #274](https://github.com/pipxproject/pipx/issues/274)
* ['reinstall-all' should also reinstall shared libraries #424](https://github.com/pipxproject/pipx/issues/424)
* [Testing: fixture to temporarily add certain utilities to binary path #303](https://github.com/pipxproject/pipx/issues/303)
* [`pipx run` crashes if .cache venv has link to non-existent python interpreter #449](https://github.com/pipxproject/pipx/issues/449)
* [Uninstall injected package #67](https://github.com/pipxproject/pipx/issues/67)
* [add isort to lint tests #257](https://github.com/pipxproject/pipx/issues/257)
* [Add `reinstall` command #256](https://github.com/pipxproject/pipx/issues/256)

# Bugs (General)

* [Once system python and pipx upgraded, cannot install new app if some previous old shared_venv existed #294](https://github.com/pipxproject/pipx/issues/294)
* [pipx upgrade with a URL #356](https://github.com/pipxproject/pipx/issues/356)

# General Info
## Github General
* [Basic writing and formatting syntax (Github-flavored Markdown)](https://docs.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax)
## PEPs
* [PEP 440 -- Version Identification and Dependency Specification](https://www.python.org/dev/peps/pep-0440/)
* [VCS-based Version Labels](https://www.python.org/dev/peps/pep-0440/#dvcs-based-version-labels)
* [PEP 508 -- Dependency specification for Python Software Packages](https://www.python.org/dev/peps/pep-0508/)

## Github Workflows
* [Workflow syntax for GitHub Actions (Reference)](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
* [Authenticating with the GITHUB_TOKEN](https://docs.github.com/en/actions/configuring-and-managing-workflows/authenticating-with-the-github_token)
* [Using Python with GitHub Actions](https://docs.github.com/en/actions/language-and-framework-guides/using-python-with-github-actions)
* [Caching dependencies to speed up workflows](https://docs.github.com/en/actions/configuring-and-managing-workflows/caching-dependencies-to-speed-up-workflows)
  * https://github.com/actions/cache
  * [Python - pip (examples)](https://github.com/actions/cache/blob/master/examples.md#python---pip)
* Manual Trigger `workflow_dispatch`
  * [GitHub Actions: Manual triggers with workflow_dispatch (blog)](https://github.blog/changelog/2020-07-06-github-actions-manual-triggers-with-workflow_dispatch/)
  * [Who can manually trigger a workflow using workflow_dispatch](https://github.community/t/who-can-manually-trigger-a-workflow-using-workflow-dispatch/128592)
  * [How to Manually Trigger a GitHub Actions Workflow](https://levelup.gitconnected.com/how-to-manually-trigger-a-github-actions-workflow-4712542f1960)
* Docs Deploy Documentation
  * https://github.com/mhausenblas/mkdocs-deploy-gh-pages
  * https://github.com/peaceiris/actions-gh-pages