# OOD Pool Inspector

A static page for browsing a pool of 25,847 prompts used to study out-of-distribution generalization of LLM safety methods: harm categories, similarity to AdvBench, and the source dataset of each prompt.

**Content warning.** The pool contains offensive and harmful request text (violence, hate, harassment, sexual content, privacy violations, illegal activity) collected from existing public AI-safety datasets. It is shared for safety research only. Prompts and any personal details in them come from those source datasets, and each source keeps its own licence and terms.

The **Latent Scores & Results** tab adds, for every prompt, a latent distance: how far it sits from AdvBench inside Llama-3-8B-Instruct (layer 28, centered cosine distance; quintiles Q1 nearest to Q5 farthest). The Curate tab shows it next to the text similarity and can sort by it. Attack success rates are not included.

Open `index.html` (the live page is served by GitHub Pages from this repository). No data leaves your browser.
