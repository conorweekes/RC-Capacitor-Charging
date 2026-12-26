# RC Capacitor Charging

Module: The Evolution of Machine Learning and AI

Assignment: Final Capstone Project

Author: Conor Weekes

## Project Overview

The aim of this project was to see how accurately a neural network could predict the voltage of a capacitor using the RC circuit law without being given examples of voltage.

I compared this model to ordinary neural networks trained using examples and to Llama 3.2 1B using Ollama.

## Circuit Values

| Parameter | Value |
|---|---|
| Resistance | 10,000 ohms |
| Capacitance | 100 microfarads |
| Supply voltage | 300 V |
| Time constant | 1,000 ms |
| Starting voltage | 0 V |
| Simulation duration | 5,000 ms |
| Success test time | 2,302.585 ms |
| Allowed error | 0.68 V |

## Notebooks

| Notebook | Week | Description |
|---|---|---|
| capstone_step1.ipynb | 7 | RC circuit law and answer sheet |
| capstone_step2.ipynb | 8 | Training the first model |
| capstone_step3.ipynb | 9 | Model comparison and quantisation |
| capstone_step4.ipynb | 10 | Three tests and limitations |
| capstone_step5.ipynb | 11 | Ollama comparison and report pack |

## How to Run

1. Open Google Colab.
2. Open or download the notebooks from the Notebooks folder.
3. Run the initial setup cells.
4. Run Part 2 of each notebook for the capacitor model.
5. Run the report pack cell in the Week 11 notebook to generate the results and graphs.

Part 1 contains the lecturer's class example. Parts 3 and 4 are not relevant to my chosen law.

The main Python libraries used are NumPy, JAX, SciPy and Matplotlib.

The initial training seed is 0. Seed 1 was used for the examples and seed 7 was used for testing new points.

## Main Results

| Test | Result |
|---|---|
| Maximum model error | 0.3686 V |
| Success test error | 0.0256 V |
| Success test | Passed |
| Error with 64 examples | 3.679 V |
| Smallest passing model | Estimated 13 bytes of parameters |
| Ollama | Incorrect answers in all three attempts |

## Week 10 Checks

| Check | Result |
|---|---|
| New points | Biggest error 0.37 V at the checking points, 0.372 V at 1,000 new points. |
| Must always be true | Holds at 100% of 2,000 moments. |
| 20% wrong law test | The answer moves by 13.9 V. The loss did not warn me that the law was wrong. |

## Ollama

To repeat the experiment, install Ollama and run:

    ollama run llama3.2:1b --verbose

The question used in the experiment is available in the Week 11 notebook. The notebook uses the recorded answers rather than running Ollama automatically.

## Limitations

The law assumes ideal components and constant supply voltage. It ignores capacitor leakage.

The model was tested against a mathematical equation rather than readings from an actual capacitor.

The estimated size of 13 bytes only refers to the model parameters and not the size of an actual application.

## Supporting Files

- Notebook Graphs: Graphs generated throughout the project.
- report_pack.zip: Results, tables and graphs from Week 11.
- AI use log.md: Details of how I used AI throughout the project.
