# Building a Github Release

1. Create a pull request with all of the final changes. Make sure that you make a very nice git name and git description as that will be what is displayed in the Release.

1. Merge the pull request

1. Build the release files with the following commands
```
python3 setup.py bdist sdist
```

1. Draft a new release on Github and set the version number

1. Choose the git commit number of the pull request

1. Upload the files generated under `dist/`

You now have a new Github release