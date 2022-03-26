# Release procedure

1. Go to `master` branch: `git checkout master`
1. Merge it with the `develop` branch: `git merge develop`
1. Setup the version
    1. Set `version` attribute in `package.json`.
    1. Set the same version in `src/index.js`.
1. Describe changes in `CHANGELOG.md`.
1. Run tests: `npm run tests`
1. Build: `npm run build`
1. Check circular dependencies: `npm run madge`
1. Run the app just in case: `npm run start -- -d hard -s 25`
1. Build executables (see `exec/` directory for the result): `npm run deploy`
1. Commit changes (set version in the comment): `git add . && git commit -m "Prepare 1.x.x" && git push`
1. Create a tag (set version): `git tag -a 1.x.x -m "Version 1.x.x" && git push --tags`
1. Open [tags](https://github.com/DmitryDzz/dinonode/tags) and edit the new tag: add changes from the `CHANGELOG.md` to the tag. Now the new release has been added to [releases](https://github.com/DmitryDzz/dinonode/releases).
1. Return to `develop` branch: `git checkout -`
1. Merge and push changes: `git merge master && git push`