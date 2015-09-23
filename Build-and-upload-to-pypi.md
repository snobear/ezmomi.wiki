### Checkout from GitHub

```
git clone git@github.com:snobear/ezmomi.git
virtualenv --no-site-packages ezmomi
cd ezmomi && source bin/activate
pip install -r requirements.txt
export PYTHONPATH=$PWD:$PYTHONPATH
```

### Create ~/.pypirc with pypi credentials:

```
[distutils]
index-servers =
    pypi

[pypi]
username:myusername
password:secret
```

Update the version number in setup.py.

### Build and upload

```
python setup.py sdist
python setup.py register -r pypi
python setup.py sdist upload -r pypi
```