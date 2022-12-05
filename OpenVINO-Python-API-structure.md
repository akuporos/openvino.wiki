OpenVINO PYTHON API has the following structure:

```
src/bindings/python
            ├── docs
            ├── src
            │     ├── compatibility
            │     │         ├── ngraph
            │     │         ├── openvino
            │     │         │        ├── inference_engine 
            │     │         └── pyngraph
            │     ├── openvino
            │     │         ├── frontend 
            │     └── pyopenvino
            │               ├── core
            │               ├── frontend
            │               ├── graph
            │               ├── test_utils
            │               ├── utils
            │               └── pyopenvino.cpp
            ├── tests
            │    ├── mock
            │    ├── test_frontend
            │    ├── test_graph
            │    ├── test_onnx
            │    ├── test_runtime
            │    ├── test_transformations
            │    └── test_utils
            ├── tests_compatibility
            │    ├── test_inference_engine
            │    ├── test_ngraph
            │    ├── test_onnx
            │    └── test_utils
            ├── thirdparty
            │    └── pybind11
            ├── wheel
            ├── requirements.txt
            ├── requirements_test.txt
            └── setup.cfg

```