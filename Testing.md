# Structure of tests
Pretty simplistic, there is a 
[testing](https://github.com/w3s7y/fluffy-octo-telegram/tree/develop/application/vets/testing) 
folder within the `vets` django application which houses the tests.

## Env vars for local testing
```shell
export DJANGO_SECRET_KEY="<< some long string>>>"
export DJANGO_DATABASE="local"
export DJANGO_DEBUG="True" 
```

# Running the tests
Just a call to:
```shell
python application/manage.py test --keepdb
```

# Database interactions / manual validation
```shell
python application/manage.py dbshell
```

