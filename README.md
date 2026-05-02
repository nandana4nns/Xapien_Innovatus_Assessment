**Xapien Innovatus Technical Assessment**



This repository contains the solutions for the SDE Intern Technical Assessment for Xapien Innovatus. 



**Project Structure**

* src: Contains the core Python modules for each question.
* data: Contains sample data (e.g., the 3D mesh object) used for testing.
* Exploration.ipynb: A Jupyter Notebook containing interactive visual tests and my thought process.



**Setup Instructions**

To run these scripts locally, please install the required dependencies:



```bash

pip install -r requirements.txt



**Overview of Solutions**



Question 1: 3D Mesh Measurement

Calculates the waist circumference using the trimesh library to slice the 3D geometry horizontally and measure the resulting continuous loop.



Question 2: Data Sanitizer

An object-oriented approach to parsing and normalizing user measurements, including heuristic logic to detect imperial units (inches) and biological outliers.



Question 3: "Best-Fit" Search

A scoring algorithm that applies asymmetric penalties to find the top 3 garments.



Note: For scaling this to 1 million items, I recommend utilizing a Vector Database (like Elasticsearch) with a custom scoring script to handle the asymmetric constraints natively, avoiding an O(n) full table scan.

