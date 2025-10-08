# Amazon-Music-Clustering-Dashboard
A reproducible project that clusters songs from Amazon Music (or any music dataset) and presents interactive visualizations and an exploratory dashboard to analyze clusters, track similarity, artist/group patterns, and playlist recommendations.


🧪 Dataset Schema
---
Your dataset (e.g., songs_dataset.csv) must include numeric audio descriptors similar to Spotify’s API features:

Category	Feature Columns
Rhythm / Tempo	danceability, tempo, liveness
Energy	energy, loudness
Timbre	acousticness, instrumentalness
Vocals	speechiness
Emotion	valence
Duration	duration_ms

🧠 Clustering Workflow
----
Data Preparation – Load, clean, drop non-numeric columns, and handle nulls.

Feature Selection – Extract relevant numerical audio features only.

Distribution Analysis – Visualize each feature’s spread via histograms or KDE plots.

Feature Scaling – Standardize values (StandardScaler) for uniform clustering.

Dimensionality Reduction (optional) – Use PCA to 2D for visualization.

Model Selection – Find optimal k via Elbow and Silhouette methods.

Clustering – Apply K-Means (or alternative models like DBSCAN).

Evaluation Metrics – Compute Inertia, Silhouette Score, and Davies–Bouldin Index.

Visualization – PCA scatterplots, cluster heatmaps, and feature boxplots.

Export – Save final clustered data to songs_with_clusters.csv.



Dataset Requirements
-----
Numeric: danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness, valence, tempo, duration_ms

Optional (ignored): track_name, artist_name, track_id

Pipeline Overview
Step	Action	Tool
1	Import dataset, clean text & nulls	pandas
2	Keep only numeric columns	pandas
3	Explore feature distributions	seaborn
4	Scale features to unit variance	scikit-learn StandardScaler
5	(Optional) Apply PCA to 2D	scikit-learn PCA
6	Determine best k	Elbow & Silhouette
7	Run K-Means clustering	scikit-learn KMeans
8	Evaluate results	silhouette, inertia, Davies-Bouldin
9	Visualize clusters	seaborn + matplotlib
10	Export final CSV	pandas


🧩 Data Inputs

🎵 danceability, energy, tempo, valence, acousticness, instrumentalness, speechiness, loudness, liveness, duration_ms
------
🗑️ Drop → track_name, artist_name, track_id

⚙️ Clustering Flow

Load → Clean → Scale → Reduce → Cluster → Evaluate → Visualize → Export

Phase	Goal	Key Method
Preprocessing	Prepare clean numeric data	pandas
Scaling	Equalize feature importance	StandardScaler
Dim. Reduction	2D view	PCA
Clustering	Group similar tracks	K-Means
Evaluation	Validate separation	Silhouette, Davies–Bouldin
Visualization	Interpret results	Heatmap, PCA scatter, boxplots
Output	Store clusters	songs_with_clusters.csv



