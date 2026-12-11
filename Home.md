# devscripts

The manual for the scripts in [Istarlabs/devscripts](https://github.com/Istarlabs/devscripts). The README has what
they are, the requirements and the quick start; the pages here have the rest.

| Page | What it covers |
| --- | --- |
| [Installation and setup](Installation-and-Setup) | What `install.py` writes into a project, where a shim finds this checkout, and how to put a project on it. |
| [Project configuration](Project-Configuration) | `Scripts/project.toml`: everything a project differs by, block by block. |
| [Languages and toolchains](Languages-and-Toolchains) | Rust scripts and the dependency licence list, Godot (C#) projects, PHP and JavaScript/TypeScript projects, and Firefox browser extensions. |
| [Git and GitHub workflow](Git-and-GitHub-Workflow) | Parallel branches, a change without a pull request, the check before a repository goes public, and CI. |
| [RPM packages](RPM-Packages) | Our apps as RPMs, packaging your own project, and a signed package repository on your own server for `dnf upgrade`. |
| [Machines and servers](Machines-and-Servers) | `ops/server.py` for a machine over ssh and `system.py` for this one. |
| [Claude Code integration](Claude-Code-Integration) | The hooks, the guideline blocks, the Istarnova building blocks and the shared skills. |
| [Contributing and design notes](Contributing-and-Design-Notes) | How the checkout is laid out, how to write a script that lives here, and what does not belong. |
