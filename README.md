✅ Recommended GitHub Description

A mini AI optimisation project exploring the Travelling Salesman Problem (TSP) using a dataset of 191 operational Australian airports. This project compares two heuristic AI techniques — Hill Climbing and a Genetic Algorithm (GA) — to determine their performance in route optimisation.

Using the Haversine formula for realistic great-circle distances, both algorithms evaluate the shortest possible route starting and ending at Darwin International Airport. The results show that Hill Climbing produced a significantly shorter route and was ~36× faster than the Genetic Algorithm for this dataset.

Key Features

🛫 TSP applied to real Australian airports (filtered from Kaggle’s World Airport Dataset)

🌏 Accurate Haversine distance calculation

🔍 Implementation of two AI optimisation techniques:

Hill Climbing — fast local search

Genetic Algorithm — global population-based search

📊 Visualisation of routes using Matplotlib

⚡ Performance comparison of both algorithms

🧠 Includes parameter tuning, distance matrix construction, and result interpretation

Technologies Used

Python 3.12

Pandas, NumPy

Matplotlib

Random, Time, Collections

Outcome Summary

Hill Climbing distance: ~114,539 km

Genetic Algorithm distance: ~305,937 km

HC was ~36× faster and 62.6% more efficient
