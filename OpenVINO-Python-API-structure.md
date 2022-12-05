OpenVINO Python API has the following structure:

```
src/bindings/python
            ├── docs                                          - root folder for Python API
            ├── src
            │     ├── compatibility                           - all sources for the old Python API (a.k.a. Python API 1.0)
            │     │         ├── ngraph                        - python source code for nGraph API
            │     │         ├── openvino                       
            │     │         │        ├── inference_engine     - source code for openvino.inference_engine API
            │     │         │        ├── requirements.txt     - requirements which need to be installed for building and using Python API 1.0
            │     │         │        ├── requirements-dev.txt - requirements which need to be installed for building Python API 1.0
            │     │         │        └── requirements_dev.txt - requirements which need to be installed for running codestyle check for Python API 1.0
            │     │         └── pyngraph                      - binding code for nGraph API 
            │     ├── openvino
            │     │         ├── frontend                      -
            │     └── pyopenvino
            │               ├── core                          -
            │               ├── frontend                      -
            │               ├── graph                         -
            │               ├── test_utils                    -
            │               ├── utils                         -
            │               └── pyopenvino.cpp                -  
            ├── tests                                         - tests for Python API 2.0 (2022.1 release and newer)
            │    ├── mock                                     -
            │    ├── test_frontend                            - 
            │    ├── test_graph                               -
            │    ├── test_onnx                                -
            │    ├── test_runtime                             -
            │    ├── test_transformations                     -
            │    └── test_utils                               -
            ├── tests_compatibility                           - tests for Python API 1.0
            │    ├── test_inference_engine                    -
            │    ├── test_ngraph                              -
            │    ├── test_onnx                                -
            │    └── test_utils                               -
            ├── thirdparty
            │    └── pybind11                                 - <pre><code><a href="https://github.com/pybind/pybind11">pybind11</a></code></pre> library which is used for building Python API 2.0
            ├── wheel                                         -
            ├── requirements.txt
            ├── requirements_test.txt
            └── setup.cfg

```