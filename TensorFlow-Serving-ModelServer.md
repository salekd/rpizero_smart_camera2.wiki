This wiki describes how to serve the *Inception-v3 model* with TensorFlow Serving.
Inception-v3 is trained for the ImageNet Large Visual Recognition Challenge using the data from 2012. This is a standard task in computer vision, where models try to classify entire images into 1000 classes.

Links:
* https://github.com/tensorflow/models/tree/master/research/inception
* http://arxiv.org/abs/1512.00567
* http://image-net.org/

The model serving is done using a Docker container, running on a desktop computer. I closely followed the instructions given in the official documentation here: https://www.tensorflow.org/serving/serving_inception

I tried running TensorFlow Serving ModelServer on a Raspberry Pi Zero directly, but failed to install it. For more details on this endeavour, see the notes in https://github.com/salekd/rpizero_smart_camera2/wiki/Notes


***
### Get TensorFlow Serving ModelServer via Docker

Install Docker and make sure it is running.

```
brew install ruby
brew cask install docker
```

You will need to increase the memory resources dedicated to Docker from default 2GB to something like 8GB. This is to avoid the error during building the TensorFlow Serving code with Bazel described in
https://github.com/tensorflow/serving/issues/590
The memory usage can be monitored by

```
docker stats
```

Copy Dockerfile.devel from https://github.com/tensorflow/serving/blob/master/tensorflow_serving/tools/docker/Dockerfile.devel
and build a container:

```
docker build --pull -t $USER/tensorflow-serving-devel -f Dockerfile.devel .
```

Run the container:

```
docker run --name=inception_container -it $USER/tensorflow-serving-devel
```

Clone and configure TensorFlow Serving in the running container and build the example code:

--local_resources 2048,0.8,1.0
https://github.com/tensorflow/serving/issues/227




```
git clone --recurse-submodules https://github.com/tensorflow/serving
cd serving/tensorflow
./configure
cd ..
bazel build -c opt tensorflow_serving/example/...
```

Next we can either install a TensorFlow ModelServer with apt-get using the instructions here, or build a ModelServer binary using:

```
bazel build -c opt tensorflow_serving/model_servers:tensorflow_model_server
```


***
### Prepare the model for TensorFlow Serving

The instructions below on how to prepare a model for TensorFlow Serving are based on the discussion here:
https://stackoverflow.com/questions/45229165/how-can-i-serve-the-faster-rcnn-with-resnet-101-model-with-tensorflow-serving

```
python models/object_detection/export_inference_graph.py \
--pipeline_config_path=models/object_detection/samples/configs/ssd_mobilenet_v1_coco.config \
--trained_checkpoint_prefix=ssd_mobilenet_v1_coco_11_06_2017/model.ckpt \
--output_directory /tmp/model/1 \
--export_as_saved_model --input_type=image_tensor
```

Run the model server:

```
tensorflow_model_server --port=9000 —model_name=ssd_mobilenet_v1_coco --model_base_path=/tmp/model --enable_batching=true
```