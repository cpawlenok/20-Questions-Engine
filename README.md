# 20-Questions AI Game

A local AI-powered guessing game that tries to figure out what noun you’re thinking of — in 20 questions or less.

---

## Overview

This project is a modern spin on the classic **20 Questions** game. Using a **local Mistral-7B LLM** to generate descriptive properties for over **2,000 nouns**, the system builds a structured knowledge base of yes/no relationships. During gameplay, a **Bayesian search algorithm** navigates a **trinary decision tree**, asking the most informative question each round until it homes in on your secret noun.

---

## ⚙️ How It Works

1. **Property Generation:**  
   Mistral-7B was prompted to describe each noun with semantic attributes (e.g., *is it alive?*, *is it edible?*).  
   The results were stored in a local JSON knowledge base.

2. **Inference Engine:**  
   The game uses **Bayesian updating** and **Entropy Selection** to track probabilities after every answer.  
   Each question reduces the search space until the model can confidently guess your noun.

3. **Decision Logic:**  
   Every question is structured as a simple yes/no comparison like  
Is it more metallic than a toaster?

Once confidence exceeds a threshold or 20 questions have been asked, the system makes its final guess.

---

## Tech Stack

| Component | Purpose |
|------------|----------|
| **Python** | Core logic & game flow |
| **Mistral-7B (local)** | Property generation |
| **Pandas / NumPy** | Data organization & numeric ops |
| **Scikit-learn** | Bayes utilities & structure |
| **Custom scripts** | Question selection, tree search, and evaluation |

---

## Performance Snapshot

In informal testing, the model was able to **guess the correct noun in ~11 questions on average**, occasionally nailing exact matches like *Bald Eagle* or *Laptop* with surprisingly human-like reasoning.

---

## Try It Yourself

1. **Clone the repo:**
```bash
git clone https://github.com/yourusername/20-Questions-Engine.git
cd 20-Questions-Engine
```
Run the notebook:

```bash
jupyter notebook TwentyQuestions.ipynb
```

## Play the game:
Think of a noun from the dataset and answer yes or no to each question.
The AI will try to guess what you’re thinking of — and probably surprise you.

## Future Ideas
Introduce user-feedback tuning for adaptive improvement

Host on a public facing API

Expand the knowledge base beyond the initial 2,000 nouns

## Files
noun_universe.txt – all available nouns

property_universe.txt – all property labels

noun_property_ratings.json – file generated from mistral-7b ratings

BuildProperties.ipynb - file using a local mistral-7b implementation to rate nouns based on properties.txt

TwentyQuestions.ipynb – main implementation notebook

Also included .py files for user's convenience

---
