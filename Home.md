# Notes for Developers

## Run pymchelper from git repository

```
$ pip install versioneer [--upgrade]
$ git checkout master
$ versioneer install
$ PYTHONPATH=. python3 pymchelper/run.py --help
```

## Quality check your code before committing
```
$ pep8 --max-line-length=120 foobar.py
$ flake8 --max-line-length=120 foobar.py
```

## Avoid CI tests for a commit
```
$ git -m "Yadda yadda yadda. [CI Skip]"
```