1. Check that everything you want in that release has been merged in `master`.
2. [Test suite](https://github.com/swoosh/swoosh/branches) should be passing on `master`.
3. Run `MIX_ENV=docs mix docs` and check that the docs look good.
4. Create a commit with the [CHANGELOG](https://github.com/swoosh/swoosh/blob/master/CHANGELOG.md) update. The Swoosh project follows the principle of [Semantic Versioning](http://semver.org) (we try at least). That means we should bump the patch number for bug fixes, minor version number when we add features in a backward-compatible manner and the major version number for incompatible changes. Currently Swoosh hasn't reached 1.0 so we reserve the rights to make backward-incompatible changes when we bump the minor version number.
5. Create a commit where you bump the version number in the right places (check [this commit](https://github.com/swoosh/swoosh/commit/2f3b471c7ac48a562d8a8b902a84325884101b03) as an example).
6. Push the new release to Hex with `MIX_ENV=docs mix hex.publish`. If you spot something wrong after you've published the package, you have one hour to remove it from Hex using the following command: `mix hex.publish --revert VERSION`
7. Check that the package has been properly published on Hex and that the docs are ok.
8. If everything is good, tag the release commit that you have created in step 5 and push to Github.

```
$ git tag -a v0.X.X -m "v0.X.X"
$ git push origin master --tags
```