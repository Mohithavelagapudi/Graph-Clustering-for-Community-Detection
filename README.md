# Graph Clustering for Community Detection: A Case Study on Zachary's Karate Club
An analysis and comparison of clustering algorithms (K-Means, Agglomerative, Spectral) for community detection in social networks.

---
### 🧠 Introduction & Motivation

Community detection is a fundamental problem in graph analytics and social network analysis. The goal is to identify densely connected groups of nodes within a larger network, which represent "communities," "clusters," or "factions." These communities can reveal underlying structures, functional groups, or social circles.

This project explores and compares several clustering algorithms to solve this problem. We move from simple geometric clustering (K-Means) to more advanced graph-native techniques (Spectral Clustering) that leverage the network's topology.

To benchmark our algorithms, we use the famous Zachary's Karate Club dataset. This dataset is a canonical example in social network analysis because it documents a real-life social network that split into two distinct factions. This provides us with a "ground truth" to evaluate the performance of our clustering methods. Our objective is to determine if an algorithm, given only the social connections, can accurately predict the final group membership of each student.

---
## 📊 Dataset Description

<div align="center">
  <h3 style="background:#e0f7fa; color:#006064; padding:10px 15px; border-radius:12px; width:fit-content;">
    🧩 Zachary’s Karate Club Dataset
  </h3>
</div>

<div style="display:flex; flex-wrap:wrap; gap:10px; justify-content:center;">

  <div style="background:#fef6e4; border:1px solid #f8e1a1; border-radius:12px; padding:15px; width:45%; min-width:260px; box-shadow:0 2px 5px rgba(0,0,0,0.05);">
    <b>🧠 Nodes (V):</b> 34 <br>
    <span style="color:gray;">Each node represents a club member</span>
  </div>

  <div style="background:#e8f5e9; border:1px solid #c8e6c9; border-radius:12px; padding:15px; width:45%; min-width:260px; box-shadow:0 2px 5px rgba(0,0,0,0.05);">
    <b>🔗 Edges (E):</b> 78 <br>
    <span style="color:gray;">Representing friendships and social ties</span>
  </div>

  <div style="background:#ede7f6; border:1px solid #d1c4e9; border-radius:12px; padding:15px; width:45%; min-width:260px; box-shadow:0 2px 5px rgba(0,0,0,0.05);">
    <b>📈 Type:</b> Undirected, weighted (valued) and unweighted (binary)
  </div>

  <div style="background:#fff3e0; border:1px solid #ffe0b2; border-radius:12px; padding:15px; width:45%; min-width:260px; box-shadow:0 2px 5px rgba(0,0,0,0.05);">
    <b>🎯 Ground Truth:</b> The club split into two factions — one led by the <i>administrator ("John A")</i> and the other by the <i>instructor ("Mr. Hi")</i>.
  </div>
</div>

---

This dataset provides a **real-world binary clustering benchmark**, where the true group labels (two factions) are known — enabling **quantitative evaluation of clustering performance**.

| 🧾 Property | 📘 Description |
|-------------|----------------|
| **Nodes** | 34 members of a karate club |
| **Edges** | 78 friendship relations |
| **Clusters (True)** | 2 (John’s group & Mr. Hi’s group) |
| **Type** | Undirected, social network |
| **Source** | Wayne W. Zachary, 1977 |

---

### ⚙️ Methodology
## Feature Construction

For **K-Means**, nodes are represented by randomly sampled 2D feature coordinates.

For **Spectral Clustering**, we construct the **Graph Laplacian (L)** from the **Adjacency Matrix (A)** as:

\[
L = D - A
\]

where \( D \) is the **degree matrix** (a diagonal matrix containing node degrees).

---

##  Eigen Decomposition

We compute the **eigenvalues** and **eigenvectors** of \( L \):

$$
L \ v = \lambda \ v
$$

The smallest \( k \) non-zero eigenvectors capture the **community structure**, serving as node embeddings in a **low-dimensional manifold**.  
These eigenvectors are then clustered using **K-Means**.

---

## 🧮 Mathematical Foundation

### 1. Graph Laplacian & Eigen Spectrum

The **eigenvalues of the Laplacian** encode structural information about graph connectivity.  

The **second smallest eigenvalue** (called the *Fiedler value*) measures how easily the graph can be partitioned.  

The corresponding **eigenvector** (called the *Fiedler vector*) provides a natural split of nodes into two communities.

<p align="center">
  <img src="image (32).png" alt="" width="1000"/>
</p>

---

### 2. K-Means Objective Function


Given data points \( x_1, x_2, \ldots, x_n \), the K-Means algorithm minimizes the within-cluster sum of squared distances:

$$
J = \sum_{i=1}^{k} \sum_{x_j \in C_i} \| x_j - \mu_i \|^2
$$

where \( \mu_i \) is the **centroid** of cluster \( C_i \).

<p align="center">
  <img src="image (33).png" alt="" width="1000"/>
</p>

---

### 3. Spectral Clustering as a Relaxation of Min-Cut

Spectral Clustering can be interpreted as a **continuous relaxation** of the NP-hard **Normalized Cut (N-Cut)** problem.  

It leverages the **eigenvectors of the Laplacian** to approximate the optimal partition of the graph in a computationally efficient manner.

<p align="center">
  <img src="image (34).png" alt="" width="1000"/>
</p>

---

### 🧭 Key Learnings

- Spectral properties of graphs (via the Laplacian matrix) are powerful tools for uncovering community structures.

- Eigenvector-based embeddings capture latent relational patterns not visible in raw adjacency data.

- The Fiedler vector directly encodes the most natural partition in a two-community setting.

- Hybrid clustering (Spectral + K-Means) balances mathematical rigor with empirical robustness.
