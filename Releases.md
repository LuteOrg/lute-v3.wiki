> These notes need some revision, but the idea is there.
> Some of the points from the lutev2 making_a_release.md need to be pulled in here as well.

The release process.  Steps are in order:

## Test and re-baseline

```
inv full
inv db.reset
inv db.export.baseline
```

## Get the old version

```
OLDVERSION=$(python -c "import lute; print(lute.__version__)")
echo "CURRENT VERSION: ${OLDVERSION}"
```

## Bump version to x.y.z.dev1

Version is in `lute/__init__.py`

**DON'T FORGET THE dev1**

```
git add lute/__init__.py
VERSION=$(python -c "import lute; print(lute.__version__)")
if [[ "$VERSION" == *"dev"* ]]; then
   echo "$VERSION   (dev confirmed)"
else
   echo "MISSING dev, please fix"
   exit 1
fi
git commit -m "Pre-release ${VERSION}"
```

See "Versioning" below.

## Pre-release to testpypi, testing

The pre-release to testpypi uncovers any packaging issues.

```
# from lute-v3 dir
flit publish --repository testpypi

# deactivate, switch to new folder for testing.
deactivate

mkdir -p ../lute-v3-${VERSION}
pushd ../lute-v3-${VERSION}

rm -rf .venv
python3.8 -m venv .venv
source .venv/bin/activate

echo
echo "Pulling version ${VERSION}"

# `lute3` has dependencies that aren't in TestPyPi,
# so we have to pull some things from PyPi as well.
#
# Note if it's a pre-release, you have to specify
# the *full value* of the tag
#
pip install --upgrade -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ lute3==${VERSION}

# Maybe delete old app files:
rm -rf /Users/jeff/Library/Application\ Support/Lute3

# Run and check
python -m lute.main
# ... Ctl-C when done

deactivate

popd
source .venv/bin/activate
```

## Generate the change log (to use new version number)

```
./utils/dump_changelog.sh $OLDVERSION
```

Edit the change log, then

```
git add docs/CHANGELOG.md
git commit -m "Changelog."
```

## Bump version to final value x.y.z, commit.

Version is in `lute/__init__.py`

```
git add -u
VERSION=$(python -c "import lute; print(lute.__version__)")
if [[ "$VERSION" == *"dev"* ]]; then
   echo "STILL HAS dev, please fix"
   exit 1
else
   echo "Version ${VERSION}"
fi
git commit -m "Version ${VERSION}"
```

## Release to pypi and check

```
flit publish --repository pypi
```

Optional check:

```
cd lute-v3-test
deactivate
rm -rf .venv
python3.8 -m venv .venv
source .venv/bin/activate
pip install lute3
python -m lute.main
# check
# Ctl-C
```

## Tag and push to GitHub

```
git tag $VERSION HEAD
git push origin $VERSION
```

Then go to [https://github.com/jzohrab/lute-v3/releases/new](https://github.com/jzohrab/lute-v3/releases/new), make a release, using notes from the changelog.

> have to think about when to do this a bit more ...

## Release to docker hub

DO_PUSH=1 ./docker/build_all.sh

## Announcements

On Discord etc.