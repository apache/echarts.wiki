If you wish to make a pull request to the ECharts project, please read the following document.

## Steps of Making a Pull Request

### First-time Contributors

1. Read the [Apache Code of Conduct](https://www.apache.org/foundation/policies/conduct.html)
2. (Optional) If you don't know which issues to fix, read Finding Easy Issues to Fix
3. Comment in the issue and tell us that you are going to look into the issue
4. (Optional) If you wish to discuss the issue, read Discussion
5. Before you start writing code, read Coding Standard
6. Read How to Debug ECharts

### Making a Pull Request

1. Making changes
2. (Optional) Add test cases
3. Run test locally
4. Commit your changes
5. Push to remote and create a pull request
6. Wait for the code review

## Finding Easy Issues to Fix

If you don't have an idea about which issue to fix, you may use [difficulty: easy](https://github.com/apache/incubator-echarts/labels/difficulty%3A%20easy) label to filter issues that we think is easier to fix. These are issues that should be fixed using less time than the average. So it's a good way for beginners to make a PR.

You may also filter with [en](https://github.com/apache/incubator-echarts/issues?q=is%3Aopen+label%3A%22difficulty%3A+easy%22+label%3Aen) label for English issues only.

## Discussion

If you wish to have a discussion about the issue you are fixing or get some help from the committers, please comment in issues or pull requests or discuss it with us in the [mailing list](dev@echarts.apache.org).

## Coding Standard

Please follow the [coding standard](https://echarts.apache.org/en/coding-standard.html) before you make any changes.

## How to Debug ECharts



## Git Message Standard

Git commit messages are in the following format:

```
<type>(<scope>): <subject>. close #<issue_id>
```

> In most cases, you need an issue to describe the pull request details and reference the issue number in PR commit message. If not, the ` close #<issue_id>` part could be omitted.

A typical git message looks like:

```
feat(pie): provide two label layouts. close #1234
```

### Types

`<type>` part must be one of the following:

* **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
* **ci**: Changes to our CI configuration files and scripts (example scopes: Circle, BrowserStack, SauceLabs)
* **docs**: Documentation only changes
* **feat**: A new feature
* **fix**: A bug fix
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **test**: Adding missing tests or correcting existing tests

### Scopes

`<type>` part could be:

* **pie/line/bar/...**: Series names
* **visualMap/logAxis/legend/...**: Component names
* **svg/ie/...**: Environments
* ...

