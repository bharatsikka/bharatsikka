# Bharat Sikka

I'm a data scientist who builds agentic AI systems and tools that make LLM evaluation trustworthy, and I use Nix to make them reproducible. I'm based in Mumbai and have worked in machine learning for financial services for most of my career.

## hermeval: can you trust that benchmark score?

[**hermeval**](https://github.com/bharatsikka/hermeval) records what an LLM score depends on, such as the weights, engine, settings and rendered prompt. It checks what the engine can report before the first question, and refuses to run on a mismatch.

Some of what it found:

- **Identical runs, different answers.** On vLLM and SGLang, batching without a deterministic mode changed 78–91% of answers between identical runs of 500 GSM8K questions.
- **A hidden default can cost points.** A repetition penalty that vLLM picked up from a model's own config cost up to 4.2 points.
- **It agrees with the standard tool.** With one model on the CPU reference engine, it matched lm-evaluation-harness on every question of GSM8K, ARC-Challenge and MMLU.

The [results and their limits](https://github.com/bharatsikka/hermeval#what-we-found) are in the repository.

[Documentation](https://bharatsikka.github.io/hermeval/) · [PyPI](https://pypi.org/project/hermeval/) · [Explained simply](https://github.com/bharatsikka/hermeval/blob/main/docs/explained.md)

## Nix

Nix is a large part of my daily work. I use Nixpkgs, NixOS and flakes to package and maintain R and Python data science toolkits for teams in several countries, and to ship AI tools as reproducible builds.

[**nix-data-science**](https://github.com/bharatsikka/nix-data-science) shows how I do it: Python, R and Java environments for Linux and macOS, built from plain lists of packages. Several versions live side by side, and overlays change single packages, such as pandas 3 next to pandas 2. JupyterLab, Spark, Emacs, VS Code and Positron come set up for each bundle's languages. To try it:

```sh
nix develop github:bharatsikka/nix-data-science
```

hermeval applies the same idea to evaluation: a score should be as reproducible as a build. [Its flake](https://github.com/bharatsikka/hermeval/blob/main/docs/nix.md) provides the app, development and GPU shells, an overlay and the checks CI runs. To try the browser UI without installing hermeval:

```sh
nix run github:bharatsikka/hermeval#ui
```

## Books

- [*Practical Data Analytics for BFSI*](https://www.amazon.com/dp/9388590902), with P. Yadav and P. Verma (Orange Education, 2023) · [code](https://github.com/OrangeAVA/Practical-Data-Analytics-for-BFSI)
- [*Elements of Deep Learning for Computer Vision*](https://www.amazon.com/dp/B097TNCSM8) (BPB Publications, 2021)

## Contact

[LinkedIn](https://www.linkedin.com/in/bharat-sikka/)
