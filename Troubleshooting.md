## Enabling debug mode

There is a very verbose debug mode built into Sal. To enable it when using Docker, add the following to your startup command:

```
-e DOCKER_SAL_DEBUG=true
```

If you are using the legacy method, add the following to ``sal/settings.py``:

``` python
DEBUG = True
```

This will cause any application error to throw up a detailled error (which will be returned by the preflight and postflight scripts if the error is on the client end). If you don't understand the error, post the full error to the [Google Group](http://groups.google.com/group/sal-discuss).

## Update Sal

You may be running a version with a known bug - install the latest version of both Sal and the Sal Scripts.

## Search not working properly?

You can rebuild the search index (warning: this can take some time if you have a lot of machines).

If you are using Docker, you will need to enter into your container first:

```
docker exec -ti sal bash
```

If not, you will need to activate your virtual environment and cd into the directory you installed Sal to

```
cd /usr/local/sal_install
source sal_env/bin/activate
```

Now to rebuild the index (for all install methods)

```
python manage.py buildwatson
```