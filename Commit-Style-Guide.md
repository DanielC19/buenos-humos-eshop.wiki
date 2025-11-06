We will use Commitizen package to standardize commit structure and manage versioning through Git.

https://commitizen-tools.github.io/commitizen/

The tool must be installed by the developers on their own devices and all commits must be done through the CLI Commitizen provides, not using regular git commands:
```bash
cz c
```
This will prompt some questions to properly structure your commit

Project's settings on `.cz.toml`