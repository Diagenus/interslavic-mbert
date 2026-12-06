# interslavic-mbert

Code for **Interslavic in mBERT: Language Family Alignment, Script Gap and LAFT**
(Pavlenok & Voronina, ESSLLI 2026 Student Session, pp. 170–180). Paper: https://philarchive.org/rec/JOSPOT-2

The notebook measures where Interslavic (Latin and Cyrillic script) lies relative to Slavic and
non-Slavic languages in multilingual BERT, layer by layer, and how this changes after language-adaptive
fine-tuning (LAFT: continued masked-language-model training on Interslavic text).

## What the notebook does

1. **Setup:** installs packages, mounts Google Drive, sets the folder layout.
2. **Languages and word table:** selects 17 languages (Slavic, Germanic, Romance, Turkic) plus Interslavic in
   Latin and Cyrillic script, and builds a Swadesh-207 word table from PanLex lists.
3. **Baseline:** embeds every word with `bert-base-multilingual-cased` (mean over subword tokens, all 13 layers),
   computes language-by-language cosine-distance matrices, and draws t-SNE maps.
4. **Trees:** builds UPGMA and Neighbor-Joining trees from the distances and compares them with a pruned
   Glottolog tree using generalized quartet distance (GQD).
5. **Interslavic corpus:** collects Interslavic text from the Wikimedia Incubator (`Wp/isv`), split by script.
6. **LAFT:** continues masked-language-model training of mBERT on this text (1500 steps, block size 128,
   learning rate 5e-5).
7. **After LAFT:** recomputes distances and trees with the adapted model and compares them with the baseline
   (script gap between the two Interslavic variants, Slavic separation, GQD, heatmaps, t-SNE).
8. **Paper assets:** LaTeX tables and figures used in the paper.

## Requirements

- Google Colab (a GPU runtime is recommended for the LAFT step; CPU works but is slow).
- Package versions are listed in `requirements.txt` and installed by the first cell.

## Input data and folder layout

The notebook reads from and writes to `MyDrive/Interslavic/` (change `PROJECT` in the setup cell):

```
Interslavic/
├── panlex_swadesh/
│   ├── langs207.txt          # PanLex language metadata
│   └── swadesh207/*.txt      # one PanLex Swadesh-207 word list per language variety
├── data/                     # created by the notebook
├── gold/                     # Glottolog tree, downloaded by the notebook
└── ...                       # results, trees, models and paper assets are written here
```

The word lists for the two Interslavic varieties (`isv-000` Latin, `isv-001` Cyrillic) were compiled
manually and are stored with the other lists as `isv-000.txt` and `isv-001.txt`. The data files are not included in
this repository.

## Citation

If you use this code, please cite the paper (link above).
