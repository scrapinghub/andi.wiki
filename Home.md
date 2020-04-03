Welcome to the andi wiki!

# Release process:

You would need a `bumpversion` package (`pip install bumpversion`).

* Update Changelog (a separate commit / PR)
* After changelog is merged, run `bumpversion minor --dry-run --verbose`, to check which changes are needed to update the version, and then `bumpversion minor` to actually commit them. This command should update version numbers, commit changes and add a git tag. 
* Push version change to github, master branch. Pypi release will be handled by CI.

