# Sensory Processing and AI Perception

## What I worked on

I used center-surround and Gabor filters, compared them with VGG16 features, and generated audio spectrograms.

## Results

Small receptive fields preserved fine edges; larger ones emphasized broad boundaries. Gabor filters retained part of a diagonal edge under higher noise.

## What I learned and challenges

Noise made the filtered images harder to interpret. I learned why visual systems need multiple scales.

## Files and how to use them

- [notebook.ipynb](notebook.ipynb)

Open in Colab or Jupyter. Libraries: numpy, matplotlib, scipy, torch, torchvision. Internet access is needed for pretrained weights.
