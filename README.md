# ✈️ Australian Airport TSP (AI Optimisation Project)

A mini AI optimisation project exploring the **Travelling Salesman Problem (TSP)** using a dataset of **191 operational Australian airports**. This project compares two heuristic optimisation methods, **Hill Climbing** and a **Genetic Algorithm (GA)**, to evaluate their performance in solving a realistic routing problem.

Using the **Haversine formula** for accurate great-circle distances, both algorithms attempt to find the shortest route that begins and ends at **Darwin International Airport**.

**Result:**
💡 **Hill Climbing produced a far shorter route and ran ~36× faster than the Genetic Algorithm.**

---

## 🔑 Key Features

* 🛫 **Real-world TSP instance** using Australian airports from Kaggle’s *World Airport Dataset*
* 🌏 **Haversine formula** for accurate flight-distance calculations
* 🔍 **Two AI optimisation techniques implemented:**

  * **Hill Climbing** — fast, greedy local search
  * **Genetic Algorithm** — global, population-based search
* 📊 **Route visualisation** using Matplotlib
* ⚡ **Clear performance comparison** between both algorithms
* 🧠 Includes **parameter tuning**, **distance-matrix construction**, and **result interpretation**

---

## 🛠️ Technologies Used

* **Python 3.12**
* **NumPy**, **Pandas**
* **Matplotlib**
* Built-in modules: **random**, **time**, **collections**

---

## 🏁 Outcome Summary

| Metric             | Hill Climbing            | Genetic Algorithm |
| ------------------ | ------------------------ | ----------------- |
| **Total Distance** | **~114,539 km**          | ~305,937 km       |
| **Runtime**        | **~36× faster**          | Slower            |
| **Efficiency**     | **62.6% more efficient** | —                 |

**Conclusion:**
➡️ **Hill Climbing** outperformed the **Genetic Algorithm** dramatically for this dataset, producing a significantly shorter route in a fraction of the time.

