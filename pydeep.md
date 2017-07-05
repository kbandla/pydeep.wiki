Welcome to the pydeep wiki!

# Installing ssdeep
* [Install ssdeep](http://ssdeep.sourceforge.net/usage.html#install) from http://ssdeep.sourceforge.net
* Run `sudo ldconfig` after installing ssdeep

# Installing pydeep
```
python setup.py build
python setup.py test
sudo python setup.py install
```

# FAQ

## ImportError

```
running test
Traceback (most recent call last):
  File "test.py", line 7, in <module>
    import pydeep
ImportError: libfuzzy.so.2: cannot open shared object file: No such file or directory
```
If you see the above error message, most likely you have not run `sudo ldconfig` after installing ssdeep. Running it should solve this issue.
