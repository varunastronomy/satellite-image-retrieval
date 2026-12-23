<!-- PORTFOLIO_VISUAL_START -->
<p align="center">
  <img src="assets/portfolio-header.gif" width="960" alt="Satellite Image Retrieval · Rerank labeled Sentinel-2 tiles with natural-language queries.">
</p>
<!-- PORTFOLIO_VISUAL_END -->

# Satellite Image Retrieval

Vision-language reranking of Sentinel-2 tiles from text queries.

[Satellite imagery and pilot summary](assets/cover.webp)

## Results

Relevant tile ranked first for 2/4 queries. Mean nDCG@5 was 0.682 across galleries of 3 to 7 tiles. Scores the same yes/no prompt across the tiles in each gallery with frozen SmolVLM. Sorts by the yes score and reports top-rank relevance, recall@5 and nDCG@5 against RSVQA-LR labels on held-out tiles. The four labeled galleries are small. [Recorded outputs](evidence/retrieval.json)

![Animated replay of actual pilot outputs](assets/demo.gif)

## Reproduce

Use Python 3.12. The initial checkpoint download is about 500 MB.

```bash
python -m pip install -r requirements.txt
python fetch.py
python -m spatial_vqa.data
python run.py
```

See [data and model credits](DATA_SOURCES.md).
