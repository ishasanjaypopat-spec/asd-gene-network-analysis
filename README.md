ASD Gene Regulatory Network Analysis

Builds and visualizes protein-protein interaction networks for genes associated with
Autism Spectrum Disorder (ASD), combining curated interaction data with live queries
to the STRING database.

What it does


Constructs multi-layer interaction networks (direct, secondary, and cross-connected
partners) for a set of ASD-associated master genes (e.g. CHD8, DYRK1A, SATB2)
Detects bidirectional connections between genes based on shared interaction partners
Colors nodes by how frequently they recur across different gene networks, surfacing
hub genes that may play outsized regulatory roles across multiple ASD-linked pathways
Computes standard network statistics: degree centrality, betweenness centrality,
closeness centrality, clustering coefficient
Outputs high-resolution network visualizations, GraphML files, and CSV summaries
for each gene processed


Why

Genes implicated in ASD rarely act in isolation. Looking at how their interaction
partners overlap across different ASD-associated genes can surface shared regulatory
pathways and candidate hub genes that aren't obvious from single-gene analysis alone.
Tech


networkx for graph construction and analysis
STRING API for protein-protein interaction data, supplementing a curated interaction
set for reliability
matplotlib for visualization
Batch processing to manage memory and API rate limits
Usage

bashpip install -r requirements.txt
python network_builder.py

Outputs are saved to network_outputs/, including a network image, GraphML file, and
node/edge CSVs per gene, plus a summary report across all processed genes.

To run on a custom gene list:

pythonfrom network_builder import run_analysis

run_analysis(master_genes=['CHD8', 'DYRK1A', 'SATB2'])
Notes

This project uses the STRING database's free public API and a small set of manually
curated interactions for genes where STRING coverage is sparse. Network structure
should be treated as exploratory rather than definitive — it's a tool for generating
hypotheses about candidate hub genes, not a validated biological model.
