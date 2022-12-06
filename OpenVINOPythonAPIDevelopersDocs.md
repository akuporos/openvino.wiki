# OpenVINO Python API developers docs

OpenVINO Python API is a part of the [OpenVINO toolkit](https://github.com/openvinotoolkit/openvino). 
The component is responsible for:

* Bindings of OpenVINO - allowing users to use the OpenVINO library in their Python code. Python API provides bindings to basic and advanced APIs from OpenVINO Runtime.
* Extending OpenVINO with pythonic features - on top of direct translations from C++, Python API component:
    * Adds specific extensions to support numpy-based data.
    * Provides support for external frameworks inputs.
    * Provides shortcuts and helpers with more pythonic design.
    * Allows to apply advanced concepts, like shared memory, to take full advantage of OpenVINO.

- [[Python API code structure|OpenVINO Python API structure]]
- [[How to debug Python API|PythonAPIDebugging]]
- [[testing of Python API|PythonAPITests]]