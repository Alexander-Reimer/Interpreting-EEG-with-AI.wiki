## Table of Contents  
1. [Introduction](#introduction)  
2. [Installation](#installation)
3. [Usage](#usage)
# Introduction

This is a project by Alexander Reimer and Matteo Friedrich.

We are trying to create an open-source interface for recognizing ERPs of the human brain, for usage in brain–computer interfaces (BCIs). It is being developed with simplicity and ease of use in mind.

We hope to make peoples lives easier and give beginners like ourselves a better chance to develop their own BCIs.

We're just at the beginnings ourselves, however, and also want to learn and grow through this project. Any help and advice is appreciated!

# Installation

You just need to clone this GitHub Repository:

```git clone https://github.com/AR102/Interpreting-EEG-with-AI```

When executing the program, your working directory should be in _src_.

# Usage

The way this program is structured, it should be able to run by default. So the first think you should do is execute _main.jl_ in _src_ and check if any errors occur.

If there aren't, you can start customizing the program! The parameters we intend you to change are bold, but of course you can change anything you'd like!

For example:

```
# Decrease number of available EEG channels to 8
NUM_CHANNELS = 8
```

```
# Increase learning rate to 0.002
LEARNING_RATE = 0.002
```