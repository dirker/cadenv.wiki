# Requirements

* Run on Linux
* Have software packages (git, python, perl, ...)
* Have releases for each package (versions)
* Support package releases for varying distributions (RHEL, Ubuntu, ...)
* Have no dependency management
* Each user can select their own set of packages
* Allow selecting package releases globally
* Allow selecting package releases per project (`<project-dir>/.cadenv` file)
* Allow selecting package releases per shell (environment variable(s))
* Have central pool of releases (multi-site)
* Auto updates (no `cadenv update` for new packages)

# Design

This is a mixture of concepts from homebrew and rbenv.

Ideas:
* download from package repository
* extract to `$HOME/.cadenv/packages/<package>/<release>`
* have startup scripts for environment variables (see `rbenv init`)
* create shims in `$HOME/.cadenv/bin` (super set of all packages `bin/` contents)

# Open questions

* how to handle package index/global state?
* disk size requirements if each user downloads their packages?
  * rather have machine/network local mirror of package repository?
