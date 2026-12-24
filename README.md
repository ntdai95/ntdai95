# Tan Dai Ngo

**Software Engineer building ML and data systems**<br>
Victoria, BC · [LinkedIn](https://linkedin.com/in/ntdai95) · [Portfolio](https://ntdai95.github.io) · [Resume](https://ntdai95.github.io/documents/Ngo%20Tan%20Dai%20-%20Resume.pdf) · ngotandai95@gmail.com

I spent nearly two years supporting T-Mobile through BeaconFire Inc., building Java and Spring Boot services backed by Kafka and Cassandra. I returned to graduate school to go deeper into ML and data systems, with recent work in Spark pipelines and deployed inference services.

I'm interested in whether a result holds up. On my graduate capstone, that meant showing our own benchmark leaked capture session identity, and reporting that PR-AUC fell from **0.981 to 0.125** once the split was honest.

I am **available from May 2027 to April 2028** for a co-op or internship in software engineering, machine learning, data engineering, or data science, and I am authorized to work in Canada.

---

## At a Glance

- The [**Ocean Data ML Platform with RAG**](https://github.com/ntdai95/Ocean-Data-ML-Platform-with-RAG) processes 10.8M sensor records through Spark, forecasting, and RAG. Its retrieval benchmark reached hit@k 0.9 and term recall 0.85.
- The [**Multi-Stage IoT Intrusion Detection**](https://github.com/ntdai95/ECE592B-Capstone-Project) combines unsupervised scoring with supervised classification. It reached 99.5% recall at 0.94% FPR and exposed leakage in the benchmark.
- The [**Distributed Facility Reservation System**](https://github.com/ntdai95/Distributed-Facility-Reservation-System) interoperates with four peer teams through a shared REST contract. It exposes 27 versioned endpoints backed by 71 pytest tests.
- The [**Auction Marketplace Microservices**](https://github.com/ntdai95/Auction-Website) splits the marketplace across six Flask services with isolated databases and durable messaging. Its 14 Docker containers use dependency ordered startup.
- [**Predicting Social Tags from Song Lyrics**](https://github.com/ntdai95/CSC575-Final-Project) recovers 50 listener tags from lyrics alone across 84,103 tracks. Holding out 1,723 artists cost the best model only 0.011 micro F1.
- The [**Anomaly Detection at Scale on Species Data**](https://github.com/ntdai95/CSC502-Final-Project) implements Isolation Forest in NumPy from the published algorithm. It processed 1,093,203 records and verified runtime scaling linear in tree count.
- The [**End-to-End Multi-Output Fuel Blending System**](https://github.com/ntdai95/Shell.ai-Hackathon-2025) deploys multi-output regression through FastAPI. CatBoost reached a MAPE of 0.64 versus XGBoost’s 1.29.

---

## Technical Stack

| | |
|---|---|
| **Languages** | Python · Java · Go · SQL · MATLAB · JavaScript · HTML · CSS · Cypher |
| **Machine Learning & Statistics** | PyTorch · scikit-learn · XGBoost · CatBoost · Isolation Forest · SVM · kNN · SMOTE · Fairlearn · GARCH · Granger causality |
| **NLP & Retrieval** | Sentence Transformers · DistilBERT · FinTwitBERT · TF-IDF · Qdrant · Ollama · RAG |
| **Data & Graphs** | Apache Spark · PySpark · pandas · NumPy · Kafka · Cassandra · MySQL · SQLite · MongoDB · Neo4j · knowledge graphs |
| **Backend & Systems** | Spring Boot · FastAPI · Flask · REST APIs · microservices · RabbitMQ · Go concurrency · goroutines · channels · bulk synchronous parallelism |
| **Cloud, MLOps & Delivery** | AWS (EC2, S3) · Docker · Docker Compose · MLflow · Optuna · Streamlit · Jenkins · GitHub Actions · CI/CD · OpenAPI · pytest |

---

## Production Experience

**Software Developer, T-Mobile (via BeaconFire Inc.)**<br>
*Bellevue, WA · Jun 2022 - Apr 2024 · Java, Spring Boot, Kafka, Cassandra, Jenkins*

- Developed and maintained REST endpoints across 5+ Roaming Business System microservices in Java and Spring Boot.
- Automated reprocessing of rejected roaming tests with weekly Kafka retries, cutting manual effort by 80%.
- Traced 20+ cross service defects to their root cause and deployed features via Jenkins across 50+ releases.
- Tuned Cassandra queries across multiple data sources to respond in under 1 second, debugging in Splunk.

---

## Education

**M.Eng. Applied Data Science (Co-op)**, University of Victoria - Sep 2025 - Apr 2028<br>
**M.S. Computer Science**, University of Chicago - Sep 2020 - Mar 2022<br>
**B.S. Economics**, University of Washington - Sep 2015 - Aug 2019

---

## Featured Work

### [Ocean Data ML Platform with RAG](https://github.com/ntdai95/Ocean-Data-ML-Platform-with-RAG)
*Personal Project · Python, Spark, XGBoost, MLflow, Optuna, Qdrant, FastAPI, Docker*

This is a platform over **10.8M ocean and weather sensor observations** from NOAA and ONC, two agencies whose NetCDF formats don't agree on much.

- Bronze ingestion runs in pandas and xarray, Spark handles the Silver layer, and the result is a **3.69 million row Gold** forecasting table.
- I validated the XGBoost forecasts on **chronological** holdouts, because the series is temporally correlated and a random split would leak.
- **Sentence Transformers** embeds the dataset metadata, **Qdrant** searches those vectors and **Ollama** writes the answer, all three running on the host machine.
- MLflow tracks the experiments and Optuna runs the hyperparameter search, and Docker Compose containerizes FastAPI together with the vector store.

**I scored retrieval against a held out query set covering every document, reaching hit@k 0.9 and term recall 0.85.**

On **water temperature**, a naive persistence baseline (predict = previous reading) beats the tuned XGBoost model on raw RMSE. That is expected for a high-frequency, smooth signal, and it is why this section gives both numbers instead of the model's R² on its own. I extended the check across seven horizons out to 2 hours, and added a version with sensor context (salinity and dissolved oxygen). Persistence won every horizon, and XGBoost’s R² went negative past 30 minutes, which is what a model looks like when it fits training-period noise instead of learning real drift.

**I ran the same benchmark as a control, on a signal from the same ONC network that should be forecastable.** Air temperature from ONC's Baynes Sound weather station has an obvious deterministic driver (the daily solar cycle) that persistence can't anticipate. There, XGBoost wins decisively from 3-12 hours out. Persistence's R² actually goes negative at 6 and 12 hours, while XGBoost cuts RMSE by up to 48% at the twelve hour mark. The pipeline and the evaluation stayed the same. Only the signal changed, and the answer came out the other way.

---

### [Multi-Stage IoT Intrusion Detection](https://github.com/ntdai95/ECE592B-Capstone-Project)
*Capstone Project (ECE 592B), University of Victoria · team of 7 · Python, XGBoost, scikit-learn*

The detector works in two stages on CIC IoT-DIAD 2024, and I compared six models under a hard **1% false positive budget**.

- Stage one scores packets with k-means and an autoencoder, Deep SVDD, and an Anomal-E edge-feature GNN, fused into a single score.
- Stage two is a supervised flow classifier that consumes that score, calibrated to the 1% budget across **206,000** CIC IoT-DIAD 2024 flows.
- Binary XGBoost came out best at **99.5% recall, 0.94% FPR, PR-AUC 0.989**, and I regenerated all six under split-first preprocessing.

**The benchmark leaks capture session identity.** Benign traffic was recorded on two days while each attack class occupies its own. The same threshold that holds 1% FPR on one capture day costs 25 to 29% on another. I ran a four condition holdout to isolate it. Under an honest split with disjoint sessions, PR-AUC falls from **0.981 to 0.125**, and holding recall costs **25% FPR**, roughly twenty-five times the budget. Calibration is what breaks first. The ranking itself still holds up.

**My contribution** was the leakage discovery, the four condition experiment, and `verify_context_integrity.py`, which rebuilds the 60 second connection count feature on a truncated capture to prove it uses no future flows.

---

### [Distributed Facility Reservation System](https://github.com/ntdai95/Distributed-Facility-Reservation-System)
*Applied Software Engineering (MPCS 51220), University of Chicago · team of 4 · Python, FastAPI, SQLite, pytest*

This is a booking service that had to interoperate with **four other teams' independent implementations** of one shared HTTP contract that nobody could change unilaterally.

- The service exposes **27 versioned `/v1/` endpoints** with published OpenAPI documentation, the contract the four peer teams built their own implementations against.
- **71 pytest tests** cover the API, database and reservation rules layers, and every change reruns the whole suite rather than a subset.
- Every request checks its session token for existence, one-hour freshness and permission scope, so all 27 endpoints enforce one rule instead of each its own.
- A SQLite layer over four tables models users, reservations and transactions as half hour blocks, enforcing the rules on funds, conflicts and availability.

---

### [Auction Marketplace Microservices](https://github.com/ntdai95/Auction-Website)
*Topics in Software Engineering (MPCS 51205), University of Chicago · team of 4 · Python, Flask, MySQL, MongoDB, RabbitMQ*

This is an auction marketplace split into six Flask REST services (items, users, auctions, transactions, watchlist and messages), each owning its own datastore, so a schema change in one cannot break its callers.

- Five of the six services sit behind their own MySQL database and messages uses MongoDB, pairing a relational and a document store in one system.
- Messages move between services through **RabbitMQ** and are stored in MongoDB for durable delivery, so a consumer that is down does not lose them.
- The stack runs as **14 Docker containers** with dependency ordered startup on a shared bridge network, so every database is up before the service that reads it.

---

### [Predicting Social Tags from Song Lyrics](https://github.com/ntdai95/CSC575-Final-Project)
*Music Retrieval Techniques (CSC 575), University of Victoria · team of 2 · Python, scikit-learn, Transformers, Streamlit*

This asks whether the tags a listener attaches to a song can be recovered from the words of that song alone, across **84,103 Music4All-EN tracks** and 14,126 distinct tags once normalised.

- One binary classifier per tag over 50 tags, comparing logistic regression, a linear SVM and Naive Bayes on TF-IDF and bag of words, scored at vocabularies of 20, 50 and 100 tags.
- An **artist-disjoint split** holds out 1,723 artists whose songs appear nowhere in training, and costs the best model **0.011 micro F1**, 0.320 against 0.309.
- Tuning one cut per tag on validation lifts macro F1 from 0.169 to 0.233 on the random split, improving 44 of the 50 tags.

**The decision threshold mattered more than the model.** The same fitted logistic regression scores **0.067 at the scikit-learn default cut of 0.5 and 0.320 at a cut of 0.15**. Across both splits and all three vocabulary sizes the spread between the three learners never reaches 0.05 micro F1, so the first comparison I ran was reading a threshold artefact rather than a difference between models.

**A sentence embedding baseline tied the bag of words rather than beating it.** MiniLM-L6-v2 at 384 dimensions, against 53,828 TF-IDF terms, reached micro F1 0.315 and 0.308 against 0.320 and 0.309. At the shared cut the embeddings looked better on macro F1, which is the result I nearly reported, but that gap was calibration: once every tag got its own cut the two landed within 0.005 of each other. Tag noise sets the ceiling here, not the representation.

**My contribution** was the splits, the tag vocabulary, the three learners, the threshold study and the embedding baseline. Maki Akinkunmi built the evaluation harness, the audio descriptor comparison and the error analysis.

---

### [Anomaly Detection at Scale on Species Data](https://github.com/ntdai95/CSC502-Final-Project)
*Systems for Massive Datasets (CSC 502), University of Victoria · team of 3 · Python, NumPy, PySpark*

This is an Isolation Forest written from the published paper instead of taken from a library, evaluated against the records eBird's own reviewers flagged as unusual, a **0.75% base rate** across the dataset.

- Implemented the published Isolation Forest algorithm in **NumPy** on **1,093,203** eBird records, with PySpark upstream of the model, reaching **ROC-AUC 0.67**.
- Stratified samples across eight quantile bins to preserve the data distribution, then confirmed the runtime scales linearly in tree count across the sweep.
- Identified geographic swamping, where dense regions made the model miss unusual records, and proposed rank transformation plus local density subsampling.

---

### [End-to-End Multi-Output Fuel Blending System](https://github.com/ntdai95/Shell.ai-Hackathon-2025)
*Shell.ai Hackathon 2025 · Python, CatBoost, FastAPI, Docker, AWS EC2*

This predicts **ten properties of a fuel blend** from the fractions and measured properties of its five components, where a linear weighted average of those components does not reproduce the measured blend.

- I built and deployed multi-output regression across 10 blend properties through FastAPI on Dockerized AWS EC2.
- Advanced CatBoost to deployment based on 5-fold cross-validation with a MAPE of 0.64 versus XGBoost’s 1.29.
- I engineered entropy based mixture metrics and serialized the preprocessing so training and inference stayed consistent.

---

## Additional Selected Work

- In [**Stock Sentiment Analysis**](https://github.com/ntdai95/Resume-Projects/tree/main/Stock%20Sentiment%20Analysis), I worked in a team of four for Algorithms and Data Models (CSC 501) at the University of Victoria to score financial tweets with FinTwitBERT, join daily sentiment to market returns in SQLite, and preserve author-to-tweet-to-stock relationships in Neo4j. NVDA was the only stock with a significant Granger result, and the broader sample did not support influencer sentiment as a strong standalone signal.
- In the [**Parallel Image Processing Engine**](https://github.com/ntdai95/Resume-Projects/tree/main/Parallel%20Image%20Processing%20Engine), I implemented grayscale, sharpening, blurring, and edge detection in Go with custom convolution kernels and three execution models. On batches of more than 30 images, fan-in/fan-out reduced runtime by **20%**, while bulk synchronous execution reduced it by **30%**.
- In the [**Belay Real-Time Chat Application**](https://github.com/ntdai95/Personal-Projects/tree/main/Belay), I built channels, messages, threaded replies, and shareable client-side routes with Flask and JavaScript for Web Development (MPCS 52553) at the University of Chicago. The service uses four SQLite tables, nested REST endpoints, hashed passwords, and a token checked on every authenticated request.
- In [**Support Ticket Triage**](https://github.com/ntdai95/ECE569A-Final-Project), I worked in a team of four for Selected Topics in Computer Engineering: AI (ECE 569A) at the University of Victoria to compare TF-IDF with a linear SVM, retrieval kNN, and DistilBERT on the same routing task. Retrieval kNN at k=5 won on all three labels, including queue accuracy of **0.702 versus 0.597** for DistilBERT, and the Streamlit demo showed the retrieved tickets behind each prediction.
- In the [**Loan Approval Classifier**](https://github.com/ntdai95/CSC503-Final-Project), I worked in a team of six for Data Mining (CSC 503) at the University of Victoria to compare tuned XGBoost and neural-network classifiers across baseline, SMOTE, class weighted, and quantum transformed feature sets. I applied Fairlearn constraints across age and income and tested a specialist ensemble trained separately on inlier and outlier partitions.
