# Adding to PyPI


To upload to PyPi you need a .pypirc in your home directory. It gives the python package that uploads to PyPI, setuptools, some info about your PyPI repository.


This is my .pypirc

```
    [distutils]
    index-servers =
      pypi
      pypitest

    [pypi]
    repository: https://upload.pypi.org/legacy/
    username=user_name
    password=password

    [pypitest]
    repository: https://test.pypi.org/legacy/
    username=user_name
    password=password
```

I'm not going to tell you the username or password. Because this is public.


Next you need to update the setup.py file in the repo, this contains most of the info that pypi will need.

For example, this is mine:

```
    from setuptools import setup, find_packages
    from distutils.command.install import INSTALL_SCHEMES

    # install data_files with the source
    for scheme in INSTALL_SCHEMES.values():
        scheme['data'] = scheme['purelib']

    setup(name='NuGridpy',
        version='0.1.6654', 
        description='Python tools for NuGrid',
        long_description=open('README', 'r').read(), # get discription from README
        author='NuGrid Team',
        author_email='samuel.jones@h-its.org',
        url='http://www.nugridstars.org/',
        #download_url='http://www.nugridstars.org/', #must be uptodate if used
        #py_modules=['ppn', 'ppm', 'nugridse', 'mesa', 'data_plot', 'utils',
        #            'ascii_table', 'h5T','grain'],
        py_modules=['ppn', 'nugridse', 'mesa', 'data_plot', 'utils',
                    'ascii_table', 'h5T','grain','astronomy'],
        # https://pypi.python.org/pypi?:action=list_classifiers : PyPI classifiers.
        classifiers=['Development Status :: 5 - Production/Stable',
                 'Environment :: Console', 'Framework :: IPython',
                 'Intended Audience :: Science/Research',
                 'License :: OSI Approved :: BSD License',
                 'Natural Language :: English',
                 'Operating System :: OS Independent',
                 'Programming Language :: Python :: 2.7',
                 'Programming Language :: Python :: 3.5',
                 'Topic :: Scientific/Engineering :: Astronomy',
                 'Topic :: Scientific/Engineering :: Visualization'],
        packages = find_packages(),
        license='BSD 3-clause',
        platforms=['Linux', 'Windows', 'OS X'],
        data_files=[('./NuGridpy', ['LICENSE', 'README', 'AUTHORS'])])
```
**Note** this one reads the README directly as the description, pypi recognizes restructured text but not markdown. So I used pandoc (pip install pandoc) to convert the .md to .rst. This is not on astrohub so I did this locally and then uploaded to astrohub.


Now, time to upload, these are the commands:

```
    python setup.py sdist upload -r pypitest
```
this uploads to the [pypi test server](https://testpypi.python.org/) which is where you should upload until you like what you see.

**Note** the server will only upload if your version i.e. 0.1.7 or whatever is different from an existing version.


Finally 
```
    python setup.py sdist upload -r pypi
```


[md to rst](https://bfroehle.com/2013/04/26/converting-md-to-rst/)

[outdated but useful](http://peterdowns.com/posts/first-time-with-pypi.html)

[migration from old site](https://packaging.python.org/guides/migrating-to-pypi-org/#uploading.)
