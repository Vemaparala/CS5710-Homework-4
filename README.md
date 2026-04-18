# CS5710 Machine Learning – Homework 4
Student Name: Vemparala Nishitha
Student ID: 700774602
Course: CS5710 – Machine Learning
Semester: Spring 2026
University: University of Central Missouri

---
# 📌 Overview

This assignment covers:

* Hierarchical clustering (MIN & Average link)
* K-means clustering
* NLP concepts and ambiguity
* Practical NLP implementation using Python (spaCy)

---

# ✅ Part A: Calculations

*## 🔹 Q1: Hierarchical Clustering*

---

*## 🔹 Q2: K-Means Clustering (K = 3)*

---

# ✅ Part B: Short Answers

---

# ✅ Part C: Coding

## 🔹 Q1: NLP Processing Pipeline

import spacy
# Load English NLP model
nlp = spacy.load("en_core_web_sm")

# Input text
text = "John enjoys playing football while Mary loves reading books in the library."

# Process text
doc = nlp(text)

# Step 1: Tokenization
tokens = [token.text for token in doc]

# Step 2–4 combined:
# - Remove stopwords
# - Lemmatization
# - Keep only nouns and verbs

filtered_tokens = []
for token in doc:
    if not token.is_stop and token.pos_ in ["NOUN", "VERB"]:
        filtered_tokens.append(token.lemma_)

# Output results
print("Original Tokens:")
print(tokens)

print("\nFiltered (No stopwords, Lemmatized, Only NOUN & VERB):")
print(filtered_tokens)

---

## 🔹 Q2: NER + Pronoun Ambiguity Detection

import spacy

# Load model
nlp = spacy.load("en_core_web_sm")

# Input text
text = "Chris met Alex at Apple headquarters in California. He told him about the new iPhone launch."

doc = nlp(text)

# Step 1: Named Entity Recognition (NER)
print("Named Entities:")
for ent in doc.ents:
    print(f"{ent.text} --> {ent.label_}")

# Step 2: Pronoun ambiguity detection
pronouns = {"he", "she", "they", "him", "her", "them"}

found_pronoun = False
for token in doc:
    if token.text.lower() in pronouns:
        found_pronoun = True
        break

if found_pronoun:
    print("\nWarning: Possible pronoun ambiguity detected!")

---

# 🚀 Submission Checklist

✔ Code pushed to GitHub
✔ README properly explained
✔ Code commented
✔ Dendrograms included
✔ Student info added

---

# 🎯 Conclusion

This assignment demonstrates:

* Clustering techniques (hierarchical & K-means)
* Importance of distance metrics
* NLP preprocessing and ambiguity challenges
* Practical implementation using Python

---
