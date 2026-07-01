# Changelog

Summary of the work done since the initial prototype notebook (plain GCN, data loading only, no
explanation). The list is grouped by area and kept high-level.

## Model
- Replaced the plain **GCN** (`GCNConv`, relation-agnostic) with a relational **R-GCN**
  using `FastRGCNConv`, so the model actually uses the different edge types of the RDF graph.
- Added the relation/`edge_type` tensor and passed it through the model; the `Data` object now
  carries `edge_type`.
- Retuned the architecture and training (hidden size, dropout, weight decay) and turned the
  training/evaluation into clean, runnable `train()` / `evaluate()` functions.

## Explanation (new)
- Added **GNNExplainer** (PyG `Explainer`) to explain individual node predictions.
- Configured it to learn the **edge mask only** (`node_mask_type=None`), since node features are the
  identity matrix.
- Added a mapping from internal edge indices back to **human-readable labels** (person names,
  publication titles, relation names) and printed the top-k most important edges.

## Evaluation
- Added a proper **metrics table** (Accuracy, Precision, Recall, macro-F1) on train and test, instead
  of only tracking accuracy inside the training loop.
- Added **fidelity** evaluation (Fidelity+ / Fidelity-) for a single node and averaged over several
  test nodes.

## Own contributions (new)
- **Relation-type ablation:** re-trains the model with individual relations removed to measure their
  contribution, including empty-relation detection, a majority-class baseline, a collapse check, and a
  results bar chart.
- **Class-imbalance analysis:** quantifies the 73:1 class imbalance and reports per-class test
  performance, plus a class-distribution bar chart.

## Visualization (new)
- Added a `networkx`/`matplotlib` rendering of the explained subgraph with readable labels, saved as
  a figure for the report.

## Data pipeline
- Consolidated the graph construction into a single **unified node index** covering all nodes and
  rebuilt the edge index (multiple relation types, bidirectional) on top of it.
- Made the train/test split reproducible (fixed seed) and removed the earlier duplicate/work-in-
  progress split and edge-building cells.

## Fixes
- Fixed **double-UTF-8-encoded names** (mojibake, e.g. "JÃ¼rgen" -> "Jürgen") in the label mapping.
- For the ablation, disabled the self-loop path (`root_weight=False`) so removing a relation actually
  changes the result instead of being bypassed by the self-loop.
- Completed previously undefined references (`total_nodes`, `train`/`evaluate`, `edge_type`) so the
  notebook runs top to bottom without errors.

## Housekeeping
- Consolidated all imports into a single cell.
- Added markdown cells interpreting the fidelity and ablation results.
- Notebook now runs cleanly end to end via **Restart & Run All**.
