---
layout: post
title: "3B1B Neural Networks: Part 2"
date: 2026-12-5
description: "How neural network learns"
categories: ["Machine Learning", "Deep Learning", "Neural Networks", "3B1B"]
---

# Neural Networks II

Continuing my notes on NN from [3B1B NN Part 1](https://itisuday.github.io/blog/2026/neural-networks/)

## Cost function

- Learning in ML is mostly calculus — it comes down to minimizing a specific function, the **Cost Function**.
- Weights represent the strength of connections between each neuron in one layer and each neuron in the next. Bias indicates whether its neuron tends to be active or inactive.
- Initially, all weights and biases (the model's parameters) are set to random numbers. Feed in the number 3, and the output neurons that light up are utterly wrong.
- You need a way for the computer to be aware of how wrong it is. If you calculate how much the wrong result costs compared to the ideal result, that's the **Cost Function** — a way of saying "I wanted the 3rd output neuron to be activated, and you're way off."
- Formally: sum the squares of the differences between the actual output activations and the ideal activations. That's a feedback value for a single run — to judge the network generally, average the cost over many examples.
- Functionally, this mirrors the network itself: just as the network takes an input image (784 pixel values) and spits out 10 values, the (average) cost function takes the network (13,002 weights and biases) and numerous training examples, and spits out a single number.

## Finding the minimum

- Since cost is always non-negative, and zero cost per result is the ideal case, a minimum of the cost function exists. Assume for now that finding that minimum tells the computer the ideal weights and biases.
- To find the minimum, imagine riding down the slope of a multidimensional graph (input space is weights and biases, output is cost) — you can't just plot every possible combination of weights and biases directly.
- In calculus terms: finding the minimum means asking which direction to step in input space to decrease the function's output fastest. In higher dimensions, the direction of steepest _ascent_ is called the **gradient** — it points in the direction that increases the output most quickly. The negative of the gradient points toward the steepest descent. The length of the gradient vector tells you how steep the slope is.

## Gradient descent

- The algorithm for minimizing the cost function: find the negative gradient, step downhill, repeat. This is **gradient descent**.
- In our example, the negative gradient vector is the 13,002 tiny nudges that should be applied to the 13,002 weights and biases to decrease the cost function.
- The algorithm for calculating this gradient vector is called **backpropagation**.

## Q&A

- Why initialize weights and biases to random numbers instead of all zeros, or some heuristic chosen to avoid local minima?
  - All-zero weights make every neuron in a layer compute the same thing and get the same gradient update forever — they never differentiate (the "symmetry problem"). Random initialization breaks that symmetry so different neurons learn different features. In practice there are so many weights (high-dimensional space) that true local minima are rare; most stuck points are saddle points, and techniques like momentum or restarts handle those. Heuristics do exist (Xavier/He initialization scale the random range to the layer size, to keep activations from vanishing/exploding early on) — but they're a refinement of random init, not a replacement for it.
- Squared error is one cost function for digit recognition — what else is used, and what makes a cost function "good"?
  - Alternatives: cross-entropy loss (standard for classification; penalizes a confidently wrong prediction much more sharply than squared error does), hinge loss (SVMs), L1/MAE (regression, robust to outliers). A good cost function needs to be differentiable (gradient descent needs a gradient), have a minimum at the correct answer, and shaped, so its gradient is informative near that minimum — squared error's gradient shrinks as you approach zero, which usefully slows the steps down, but it also flattens out when a sigmoid output is badly wrong and saturated, which is part of why cross-entropy replaced it for classification: cross-entropy's gradient stays large exactly when the prediction is confidently wrong.
- Is training one pass of forward → compute cost → backprop → repeat for every single example, or is cost computed over a batch first?
  - In practice, over a batch: forward pass a batch of examples → average their cost → one backprop → one weight update, then move to the next batch (mini-batch gradient descent). One cost, one backprop, one update per batch, not per example — doing it per example (true stochastic gradient descent) is noisier and rarely used directly at scale; batching smooths the gradient estimate and uses hardware parallelism.
- If the cost function's "input space" is really weights, biases, _and_ the training data, how does gradient descent treat the training data as fixed rather than a variable to step through?
  - Training data isn't part of the input space gradient descent steps through — it's baked into _which_ function you're minimizing. For a fixed training set, the cost function is a specific numeric function of weights and biases alone (the data determines its _shape_, not an axis of it); the gradient is only ever taken with respect to weights and biases, never with respect to the data. The training data are fixed values the cost function is built from, not an input it varies over.
- What if you're standing exactly on the crest line of a ridge, where moving to either side only loses elevation — doesn't that break gradient descent, since the only direction left that still changes the value is along the crest?
  - Real failure mode, but a narrow one. Exactly on the crest, the cross-direction partial derivative is zero (you're at a max in that direction), so pure gradient descent takes zero step sideways and only moves along the length — it could in principle crawl along the ridge forever without ever "discovering" that falling off either side changes the value far faster. This is the same category of pathology as **getting stuck on a saddle point**: the gradient is zero (or tiny) in a direction that isn't actually where the minimum is.
  - It's unstable, though, not a practical blocker. It requires landing on a measure-zero set of points — exactly, perfectly centered, with the cross-direction derivative being _exactly_ zero. Two things break that every time in real training: (1) floating-point rounding never lands on an exact value, so any computation nudges you a hair off-center, and the moment you're off-center the cross-direction gradient becomes nonzero and pulls you off the crest, down the now much steeper side; (2) real training uses stochastic/minibatch gradients, not the true gradient, and that randomness alone is enough to break any exact symmetry. So the edge case is real in theory — it's why saddle points are a named concern in optimization — but once perturbed infinitesimally, you fall off and gradient descent resumes normally. It's one of the real justifications for SGD's randomness and for momentum-based methods: they help escape exactly this kind of flat, symmetric trap faster than waiting on floating-point noise alone.

## References

- [Neural networks — 3Blue1Brown](https://www.3blue1brown.com/lessons/gradient-descent/)
