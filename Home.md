# Notes for Developers

## Run pymchelper from git repository

```
$ pip install versioneer [--upgrade]
$ git checkout master
$ versioneer install
$ PYTHONPATH=. python3 pymchelper/run.py --help
```
