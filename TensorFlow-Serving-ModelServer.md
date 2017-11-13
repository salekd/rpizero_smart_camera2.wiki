### Get TensorFlow Serving ModelServer via Docker

https://www.tensorflow.org/serving/docker

Install Docker and make sure it is running.

```
brew install ruby
brew cask install docker
```

Copy Dockerfile.devel from https://github.com/tensorflow/serving/blob/master/tensorflow_serving/tools/docker/Dockerfile.devel
and build a container:

```
wget https://github.com/tensorflow/serving/blob/master/tensorflow_serving/tools/docker/Dockerfile.devel
docker build --pull -t $USER/tensorflow-serving-devel -f Dockerfile.devel .
```

Run the container:

```
docker run -it $USER/tensorflow-serving-devel
```

Clone, configure and test Tensorflow Serving in the running container:

```
git clone --recurse-submodules https://github.com/tensorflow/serving
cd serving/tensorflow
./configure
cd ..
bazel test tensorflow_serving/...
```


***
### Prepare the model for TensorFlow Serving

The instructions below on how to prepare a model for TensorFlow Serving are based on the discussion here:
https://stackoverflow.com/questions/45229165/how-can-i-serve-the-faster-rcnn-with-resnet-101-model-with-tensorflow-serving

```
cd models/object_detection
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