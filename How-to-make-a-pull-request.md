If you wish to make a pull request to the ECharts project, please read the following document.

## Steps of Making a Pull Request

### First-time Contributors

1. Read the [Apache Code of Conduct](https://www.apache.org/foundation/policies/conduct.html)
2. (Optional) If you don't know which issues to fix, read [Finding Easy Issues to Fix](#finding-easy-issues-to-fix)
3. Leave a comment on the issue and tell us that you are going to look into the issue
4. (Optional) If you wish to discuss the issue, read [Discussion](#discussion)
5. Before you start writing code, read [Coding Standard](#coding-standard)
6. Read [How to setup the dev environment](https://github.com/apache/incubator-echarts/wiki/How-to-setup-the-dev-environment)

### Making a Pull Request

1. [Name your branch](#name-your-branch) for each issue
2. Making changes (checkout Wiki [How to debug?](https://github.com/apache/incubator-echarts/wiki/How-to-debug%3F))
3. (Optional) [Add test cases](https://github.com/apache/incubator-echarts/wiki/How-to-debug%3F#4-add-test-cases)
4. [Run test locally](https://github.com/apache/incubator-echarts/wiki/How-to-debug%3F#5-run-test-cases)
5. Commit your changes following [Git Message Standard](#git-message-standard)
6. Push to remote and [create a pull request](#create-a-pull-request)
7. Wait for the code review

## Finding Easy Issues to Fix

If you don't have an idea about which issue to fix, you may use [difficulty: easy](https://github.com/apache/incubator-echarts/labels/difficulty%3A%20easy) label to filter issues that we think is easier to fix. These are issues that should be fixed using less time than the average. So it's a good way for beginners to make a PR.

You may also filter with [en](https://github.com/apache/incubator-echarts/issues?q=is%3Aopen+label%3A%22difficulty%3A+easy%22+label%3Aen) label for English issues only.

## Discussion

If you wish to have a discussion about the issue you are fixing or get some help from the committers, please comment in issues or pull requests or discuss it with us in the [mailing list](dev@echarts.apache.org).

## Coding Standard

Please follow the [coding standard](https://echarts.apache.org/en/coding-standard.html) before you make any changes.

It is recommanded to install [eslint](https://eslint.org) plugin to in your IDE to find the invalid code style.
Otherwise, we can also use
```bash
npm run lint
```
to check the the code style.


## Name Your Branch

Fork ECharts project into your own project. Checkout a branch from master branch named `fix-xxxx` for each issue, where xxxx is the issue id related. If there's no related issue, you need to create one in most cases to describe what's wrong or what new feature is required.

```bash
git checkout master
git pull
git checkout -b fix-xxx
```

If you are a committer of the `apache/incubator-echarts` project, which means you have the write access to the project, you still need to push to a new branch (by `git push origin HEAD:refs/heads/fix-xxxx`) and use pull request to push your code. You cannot push code directly to `master` branch, otherwise it will be rejected by GitHub.


## Setup the dev environment

Checkout Wiki: [How to setup the dev environment](https://github.com/apache/incubator-echarts/wiki/How-to-setup-the-dev-environment).


## Test

In most cases, one or more test cases should be added when developing a feature or fixing a bug.
All of the existing test cases are in directory `~/workspace/echarts/test`.
Check the file `~/workspace/echarts/test/dataZoom-action.html` as an example.

### Organize test cases

Each file can be regard as a **test suite** and each chart in the file can be regard as a **test case**,
which contains one or multiple expected results (check points).
If a feature or bug is related to a chart type or a component type, probably it should belongs to
a test file named `chartOrComponentType-someSubCategory.html`. Or some common feature is related
to multiple chart or component or has nothing to do with chart and component, probably it should
belongs a test file named `featureName-someSubCateogory.html`.

### Naming of test files

Generally speaking, the name of the test file should start with a chart type or component type
or a common feature name (like "hoverStyle", "clip").

### Add a test case

If intending to add a test case, firstly try to find in the existing test files which file this
new test case might belongs to.

If an existing file found, add the test case to the file.

Otherwise, add a new test file by commands as follows:

```shell
# Make a file named "bar-action.html" in directory "echarts/test" with 1 initial chart.
npm run mktest bar-action
# or `npm run mktest bar-action.html`

# Make a file named "bar-action.html" in directory "echarts/test" with 5 initial charts.
npm run mktest bar-action 5
```

### The expected results and the instructions of user interaction

Although we have auto-visual-test tool to run tests, we should better write the expected result
(check points) for each test cases for manual checking.

Some cases need user interactions involved. The instructions should be written clearly.

The expected results and the user instructions should be written in the `title` filed when creating a test by `testHelper.create` as follows:

```js
var chart = testHelper.create(echarts, 'main0', {
    title: [
        'Hover on the red circle',
        '**A blue label** should appear on the **top of red circle**.'
    ],
    option: option
});
```

## Run test cases

Before making a pull request, you must run `npm run test` locally to do the unit tests.

Visual tests are optional. If you changed view related logic, please test the related visual cases. For example, if you add a new layout for pie chart labels, you should run the visual tests of all pie test cases and add new cases if needed.

```bash
# puppeteer is not in the devDependencies and needs to be installed manually
npm install puppeteer --no-save
npm run test:visual
```

It will run all the test cases under `~/workspace/echarts/test` automatically to compare with the previous version. You can use this to check if your code bring some breaking change.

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


## Create a pull request

Fill in the templates when you create a pull request.
