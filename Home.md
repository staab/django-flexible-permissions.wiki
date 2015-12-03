### Installation

Add "flexible_permissions" to INSTALLED_APPS:

```
    INSTALLED_APPS = (
        ...
        'flexible_permissions',
    )
```

Run `python manage.py migrate` to create the models.

### Configuration


### Development

To release a new version, run:

```
python setup.py sdist
twine upload dist/*
```

