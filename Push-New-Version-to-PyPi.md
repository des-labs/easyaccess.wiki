* Create Github tag
  1. make sure version_tag = (1, 4, 9) in ./easyaccess/version.py matches tag
* pip install twine
* In repository directory:
   1. python3 setup.py sdist # creates tar.gz file
   2. python3 setup.py bdist_wheel --universal # creates py2-py3 build wheel
   3. twine upload dist/* # uploads above two files to PyPi
