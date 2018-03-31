ASBMobile is developed using the gitflow branching strategies. For reference, check <https://github.com/petervanderdoes/gitflow-avh>.

Generally this means development work occurs on the  `develop` branch. Larger features can be isolated on feature branches using the `git flow feature` commands, while releases are handled nicely using `git flow release`.

## Getting started
To enable working with gitflow you need to initialise it. With a fresh, up-to-date clone, run:
```sh
> git flow init -d
```

## Working on feature branches
Small work items can be done directly on the `develop` branch. Larger work items that might take some time should be done on a new feature branch. These instructions show how to work using a feature branch called `add-new-widget-feature`.

 - Start a feature branch:
```sh
> git fetch
> git flow feature start add-new-widget-feature
```
 - Work as normal, committing as normal.
 - To get remote changes:
```sh
> git fetch
> git flow feature rebase
```
 - To complete the work, merging it back into `develop`:
```sh
> git flow feature finish
> git push
```
(you can also squash all your commits into one clean one by adding `-s` to the `git flow finish` command)

## Publishing a new release
Ensure all work is committed to `develop`, then follow the following steps. Throughout, replace `VERSION` with the version number, e.g. 1.1.0 or 0.1.0-preview1 (search for SemVer for guidance).

 - Start the release process:
```sh
> git fetch
> git flow release start 'VERSION'
```
 - Update version number in `package.json`
 - (ensure you have an personal https certificate generated - if not run `npm run gencert` and follow instructions)
 - Update and build:
```sh
> npm i
> npm run build
> npm run liveserver
```
 - Test locally by checking <https://localhost:8888>
 - Kill liveserver
 - Commit all with title: *Prepare release VERSION*
 - Complete the release process:
```sh
> git flow release finish 'VERSION' -p -m "<short version title here>"
> git push origin 'VERSION'
```

