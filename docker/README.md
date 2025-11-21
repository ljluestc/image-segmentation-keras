## Installing Docker

General installation instructions are
[on the Docker site](https://docs.docker.com/installation/), but we give some
quick links here:

* [OSX](https://docs.docker.com/installation/mac/): [docker toolbox](https://www.docker.com/toolbox)
* [ubuntu](https://docs.docker.com/installation/ubuntulinux/)

For GPU support, install compatible NVIDIA drivers with CUDA9.0 and CUDNN 7.6

## Running the container

Build the container:

    $ docker build -t isk

To run the image:

    $ docker run --gpus all -it isk

## Keypoint Regression Support

This Docker container includes keypoint regression functionality for pose estimation and landmark detection. The container comes pre-installed with:

- Keypoint regression models (U-Net variants optimized for keypoints)
- Training scripts for keypoint datasets
- Prediction tools with sub-pixel coordinate extraction
- Example scripts and test suites

### Testing Keypoint Regression

After starting the container, you can test the keypoint regression functionality:

```bash
# Run the comprehensive test suite
python test_keypoint_regression.py

# Run the keypoint regression example
python example_keypoint_regression.py

# Run unit tests for keypoint functionality
python -m unittest discover test/unit -k keypoint
```

### Keypoint Regression Example

```bash
# Inside the container
cd /image-segmentation-keras

# Run the keypoint regression example
python example_keypoint_regression.py
```

This will:
1. Generate synthetic keypoint data
2. Train a keypoint regression model
3. Make predictions and extract coordinates
4. Visualize results

## Data Volume Mounting

If you want to train with a dataset on your local machine, or make inference on images or videos, mount a volume to share this data with the docker container:

    $ docker run --gpus all -v /path/to/data/folder:/image-segmentation-keras/share -it isk

For keypoint regression, your data folder should contain:
- `images/` - RGB images (JPG/PNG)
- `heatmaps/` - Keypoint heatmaps (NumPy arrays or images)

## Graphical Interface

If graphical interface is needed, to show results, like `predict_video --display`, first let docker to use system interface. In your local host, type this line once:

    $ xhost +local:docker

And run the container with access to X11:

    $ docker run --gpus all -v /path/to/data/folder:/image-segmentation-keras/share -e DISPLAY=$DISPLAY -v /tmp/.X11-unix/:/tmp/.X11-unix --env QT_X11_NO_MITSHM=1 -it isk
