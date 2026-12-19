Robust Detection of Phishing Intent in OTP Messages Using Structural-Aware Graph Neural Networks (GNNs)

A deep learning and cybersecurity project that detects deceptive phishing intent inside One-Time Password (OTP) and transactional SMS messages by modeling structural, syntactic, and semantic relationships as graphs using Graph Neural Networks (GNNs).

Overview

Attackers frequently disguise phishing links and social-engineering prompts inside legitimate-looking OTP or banking alert templates. Standard keyword or bag-of-words classifiers struggle against subtle template spoofing. This project transforms SMS/OTP messages into structural-aware graph representations—capturing relationships between tokens, URLs, sender patterns, and intent cues—and classifies malicious vs. legitimate messages using GNN architectures.

Tech Stack & Libraries

• Language: Python 3
• Deep Learning & Graph ML: PyTorch / PyTorch Geometric (PyG) / TensorFlow & Keras
• Graph Construction & NLP: NetworkX, NLTK / SpaCy, Regular Expressions (re), Scikit-learn
• Data Analysis & Visualization: Pandas, NumPy, Matplotlib / Seaborn
• Environment: Google Colab (otp_phishing_gnn_detection.ipynb)

Key Features & Workflow

1. Text & Entity Preprocessing: Cleaned raw OTP/SMS texts, extracted structural indicators (embedded URLs, numeric OTP codes, urgency triggers, domain patterns), and normalized tokens.
2. Structural-Aware Graph Construction: Represented each message as a graph where nodes encode words, entities, and structural attributes, and edges capture syntactic dependencies and co-occurrence patterns.
3. GNN Model Training: Built and trained a Graph Neural Network (e.g., GCN / GAT / GraphSAGE) to aggregate neighborhood structural features and learn discriminative message embeddings.
4. Robustness & Performance Evaluation: Evaluated model performance across accuracy, precision, recall, F1-score, and ROC-AUC, demonstrating resilience against obfuscated phishing templates.
