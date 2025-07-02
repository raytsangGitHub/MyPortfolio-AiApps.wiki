# There are two approaches to train an AI model:
### 1. use an existing pre-trained ONNX model
   * Prerequisites: 
     1. The pre-trained model: ONNX model zoo.
     1. The Cuda SDK:
     1. The cuDNN:
    
### 2. Train and Develop Models in Python
* Most AI frameworks (e.g., TensorFlow, PyTorch, scikit-learn) are written in and for Python
* Access to cutting-edge research, pre-trained models, libraries
* GPU training support is mature and robust (CUDA, cuDNN integrated)

### Typical Workflow:
* Data scientists train models in Python using powerful tools and GPUs (e.g., on cloud or workstation)
* Save/export the model in ONNX, TensorFlow, or PyTorch format

## Deploy Models Using ONNX or TensorFlow Lite (in other languages)
* ONNX = interoperability format: once the model is trained (usually in Python), it can be used anywhere
* Used for inference only in:
   * C#
   * C++
   * JavaScript (browser
   * Mobile (via TensorFlow Lite/ONNX Runtime Mobile)
## Inference in Production Apps (C#, Java, C++, etc.)
* Developers integrate the trained model into:
   1. Desktop apps (e.g., ML.NET or ONNX Runtime in C#)
   1. Web APIs (C# or Node.js)
   1. Mobile apps (TensorFlow Lite)
* GPU acceleration is used only at inference time, not training