Welcome to the python-vector wiki!

Release process:

- Create a release through github web interface. Make sure to set as the latest.
- git checkout the tag. nbdev_pypi. Username = `__token__`. Password= api token
- nbdev_bump_version, edit Changelog, and create & merge post-release pr
- after post-release PR version in setting.ini should be the _next_ version