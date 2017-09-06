### Install TensorFlow

https://petewarden.com/2017/08/20/cross-compiling-tensorflow-for-the-raspberry-pi/

```
sudo apt-get install libblas-dev liblapack-dev python-dev libatlas-base-dev gfortran python-setuptools
sudo pip2 install http://ci.tensorflow.org/view/Nightly/job/nightly-pi-zero/lastSuccessfulBuild/artifact/bazel-out/pi/tensorflow-1.3.0-cp27-none-any.whl
```


***
### Install TensorFlow Object Detection API

```
git clone https://github.com/tensorflow/models.git
```

The Tensorflow Object Detection API uses Protobufs to configure model and training parameters. Before the framework can be used, the Protobuf libraries must be compiled.

```
sudo apt-get install protobuf-compiler
cd models
protoc object_detection/protos/*.proto --python_out=.
```

Add libraries to PYTHONPATH in .bashrc as explained in https://github.com/tensorflow/models/blob/master/object_detection/g3doc/installation.md#add-libraries-to-pythonpath

```
export PYTHONPATH=$PYTHONPATH:/home/pi/models:/home/pi/models/slim
```


***
### Download pre-trained model

```
wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz
```




```
sudo apt-get install libjpeg-dev
sudo pip install Pillow
```



https://stackoverflow.com/questions/45229165/how-can-i-serve-the-faster-rcnn-with-resnet-101-model-with-tensorflow-serving

```
cd models/object_detection
python models/object_detection/export_inference_graph.py \
--pipeline_config_path=models/object_detection/samples/configs/ssd_mobilenet_v1_coco.config \
--trained_checkpoint_prefix=ssd_mobilenet_v1_coco_11_06_2017/model.ckpt \
--output_directory /tmp/model/1 \
--export_as_saved_model --input_type=image_tensor
```

```
tensorflow_model_server --port=9000 —model_name=ssd_mobilenet_v1_coco --model_base_path=/tmp/model --enable_batching=true
```