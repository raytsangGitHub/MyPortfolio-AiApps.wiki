# There are two approaches to train an AI model:
1. use an existing pre-trained ONNX model
   1. Prerequisites: 
    1. The pre-trained model: ONNX model zoo.
    1. The Cuda SDK:
    1. The cuDNN:
    

2. Create and train you own AI model in Python. 
* Most AI frameworks (e.g., TensorFlow, PyTorch, scikit-learn) are written in and for Python
* Access to cutting-edge research, pre-trained models, libraries
* GPU training support is mature and robust (CUDA, cuDNN integrated)

# Typical Workflow:
* Data scientists train models in Python using powerful tools and GPUs (e.g., on cloud or workstation)
* Save/export the model in ONNX, TensorFlow, or PyTorch format