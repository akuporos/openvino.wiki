There are two

# How to run Python API tests

For testing OpenVINO Python API you need to do next steps:

1) Change directory to python api root folder:
```
cd src/bindings/python
```
2) Install the special requirements file for testing:
```
python -m pip install -r requirements_test.txt
```
## Run Python API tests
For running python API test execute this command:
```
python -m pytest tests/
```
## Check codestyle of Python APIFor running compatibility tests execute this command:
```
python -m pytest tests_compatibility/
```

