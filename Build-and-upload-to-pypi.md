### Checkout from GitHub

```
git clone git@github.com:snobear/ezmomi.git
virtualenv --python=python3 --no-site-packages ezmomi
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

```
python setup.py register -r pypi
```

### Build and upload

First update the version number in `ezmomi/version.py`, then:

```
python setup.py sdist
python setup.py sdist upload -r pypi
```