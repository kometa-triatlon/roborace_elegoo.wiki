This car employs the behavioral cloning approach to self-driving. This means that the driving model is trained on recordings of manual control to produce controlling signals in the end-to-end fashion: From the camera image directly to the X and Y values of the joystick. 

Such an approach works as following:
1. Data collection: Drive the car through the lap several times in both directions while recording the camera input and your driving behavior (i.e. the joystick activations)
2. Model training: Using the collected data, train a CNN model that clones your behavior
3. Race: Deploy the trained model on the car and use it instead of the Xbox gamepad to control the car.

I employ Caffe for the deep learning framework since it is [[known to be fast enough|https://www.linkedin.com/pulse/how-run-deep-neural-networks-weak-hardware-dmytro-prylipko/]] on the Raspberry Pi. 

**Important**: To achieve the maximum performance, build Caffe on the device using OpenBLAS linear algebra library. The OpenBLAS, in turn, should be compiled using its `optimized_for_deeplearning` branch. 

## Data collection

Run the [[xbox-controlled.py|https://github.com/kometa-triatlon/roborace_elegoo/blob/master/xbox-controlled.py]] script with flag `--record` to dump the camera inputs as well as your control commands. 

In case of trouble, you can check whether the joystick communicates fine with your receiver by running the Xbox driver kernel in detached mode:

```
xboxdrv -d
```


## Model training
### Data preparation
Copy the data collected on the car to the workstation used for training. Then, use the [[mkhdf5.sh|https://github.com/kometa-triatlon/roborace_elegoo/blob/master/data/mkhdf5.sh]] to convert it to the HDF5 format suitable for training a Caffe model.

### Training
Use the [[template configuration|https://github.com/kometa-triatlon/roborace_elegoo/tree/master/model/caffe-xy_pred/template]] to define the model architecture and the data sources. The `train.sh` script will start the training.

When training is finished, the `visualize.py` script can be used to visualize the predictions vs. ground truth on the validation set.

## Deployment
Copy the trained model (the model definition and the weights) to the device and run [[model-controlled.py|https://github.com/kometa-triatlon/roborace_elegoo/blob/master/model-controlled.py]] script with args `--model` and `--weights` to make it move autonomously.