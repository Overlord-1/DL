Title:

Implementation of Deep Feedforward Network for Logic Gates (AND & XOR) using MCP and Perceptron Models

Objective:
To design and implement McCulloch–Pitts (MCP) and Perceptron models to realize the AND and XOR logic gates, and to analyze their capabilities and limitations.

Problem Statement:
You are required to build and test neural network models for the AND and XOR logic gates. The task will demonstrate the differences between linearly separable and non-linearly separable problems, and highlight the need for multi-layer networks.

The implementation should include:

Part A – AND Gate using MCP & Perceptron

Define MCP neuron with fixed weights and threshold to model the AND gate.

Implement a Perceptron model that learns the AND gate truth table through training.

Verify the output matches the expected truth table.



Part B – XOR Gate using MCP & Perceptron

Show that MCP/Single-Layer Perceptron fails to model the XOR function.

Implement a Multi-Layer Perceptron (MLP) to solve the XOR gate problem.

Train the MLP and verify correct outputs for all inputs.



Model Design Requirements:

Clearly define neuron structure, weights, bias/threshold, and activation functions.

Use suitable learning rate and number of epochs for training the Perceptron/MLP.



Evaluation & Visualization:

Display truth tables with actual vs. predicted outputs.

Plot training error vs. epochs for the Perceptron/MLP.



Expected Deliverables:

Python code implementing MCP, Perceptron, and MLP models.

Tabulated comparison of actual and predicted outputs for AND and XOR gates.

Observations highlighting the inability of single-layer models to solve XOR.



Dataset:

Logic gate truth tables (manually defined input–output pairs).