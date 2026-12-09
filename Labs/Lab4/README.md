# Simulating Spiking Neurons

## What I worked on

I built a leaky integrate-and-fire neuron, compared rate and latency coding, and simulated a five-neuron network.

## Results

Stronger input produced 59 spikes, while weak input produced none. Removing a connection stopped downstream coincidence detection.

## What I learned and challenges

Increasing the time constant produced fewer spikes than I expected. This helped me understand the difference between accumulating input and reaching threshold.

## Files and how to use them

- [notebook.ipynb](notebook.ipynb)

Open in Colab or Jupyter. Libraries: numpy, matplotlib.
