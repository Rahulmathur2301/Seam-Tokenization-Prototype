Project Overview
This project implements:

Mesh Normalization & Quantization (Tasks 1-3)

Load and inspect 3D meshes

Min-Max and Unit Sphere normalization

Quantization to 1024 bins

Reconstruction and error analysis

Seam Tokenization Prototype (Bonus)

Identify mesh seams

Encode seams as discrete tokens

SeamGPT-style sequential processing

Quick Start
Install Dependencies
bash
pip install -r requirements.txt
Run the Project
bash
python mesh_processor.py
This will:

Create a sample mesh (ellipsoid)

Process with both normalization methods

Generate error comparison plots

Perform seam tokenization

Output all results

Expected Results
Part 1: Normalization & Quantization
Min-Max MSE: ~0.0000026

Unit Sphere MSE: ~0.0000042

Generates: plot1_error_comparison.png

Part 2: Seam Tokenization
Identifies boundary seams

Encodes as token sequence

Token format: [<START>] [V_ID, X, Y, Z] ... [<END>]

Generates: Seam analysis output

Project Structure
text
project/
├── mesh_processor.py          # Main implementation (850+ lines)
├── example_usage.py           # Quick start examples
├── requirements.txt           # Dependencies
├── README.md                  # Documentation
├── plot1_error_comparison.png # Error visualization
└── plot2_seam_tokenization_analysis.png # Seam analysis

Key Features
Task 1: Mesh Inspection (20 marks)
Load mesh data

Compute statistics (min, max, mean, std per axis)

Print formatted tables

Task 2: Normalization & Quantization (40 marks)
Min-Max: x' = (x - x_min) / (x_max - x_min)

Unit Sphere: Scale to unit sphere, then map to [0,1]

Quantization: q = round(x' × 1023)

Task 3: Reconstruction & Error (40 marks)
Dequantize: x' = q / 1023

Denormalize: Reverse normalization

Compute MSE, MAE, per-axis errors

Generate visualizations

Bonus: Seam Tokenization
Identify boundary edges as seams

Create seam graph structure

Encode as token sequence

Decode back to geometry

Connection to SeamGPT architecture
