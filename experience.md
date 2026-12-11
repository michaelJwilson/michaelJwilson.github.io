---
layout: default
title: Experience
wide: true
hide_title: true
permalink: /experience/
---

<!--
  Images: put files under assets/img/experience/ and add, inside a section,

  A wide banner under the section heading:
  {% include banner.html src="/assets/img/experience/princeton.jpg" alt="What it shows" %}

  A plot or figure with a caption:
  {% include figure.html src="/assets/img/experience/princeton-plot.png" alt="What it shows" caption="Optional caption" %}
-->

<div class="exp-layout">
<nav class="exp-nav" aria-label="Roles">
  <button class="exp-toggle" type="button" aria-expanded="false" aria-label="Show roles">›</button>
  <a href="#princeton"><strong>Princeton University</strong><span class="exp-role">Associate Research Scholar</span><span class="exp-tag">Statistical inference for high-resolution gene expression maps</span></a>
  <a href="#biomodal"><strong>biomodal</strong><span class="exp-role">Data Scientist</span><span class="exp-tag">Analysis &amp; validation of allele-specific methylation at scale</span></a>
  <a href="#durham"><strong>Durham University</strong><span class="exp-role">Postdoctoral Associate</span><span class="exp-tag">Inference of the most precise luminosity functions in the local Universe</span></a>
  <a href="#berkeley"><strong>Berkeley Lab</strong><span class="exp-role">Postdoctoral Fellow</span><span class="exp-tag">Recognized builder &amp; co-lead of BGS for the $70M DESI experiment</span></a>
  <a href="#edinburgh"><strong>University of Edinburgh</strong><span class="exp-role">PhD in Physics</span><span class="exp-tag">Efficient algorithms for theory-based compression of models of galaxy clustering</span></a>
</nav>
<div class="exp-roles" markdown="1">

<section class="role" id="princeton" markdown="1">
<div class="role-text" markdown="1">
## Princeton University
<p class="meta">Associate Research Scholar · 2024 – present</p>

I lead development of [`cna_maste`](https://github.com/raphael-group/cna_maste), open-source software for the detection of [copy-number aberrations](https://www.genome.gov/genetics-glossary/Copy-Number-Variation-CNV) — erroneous copies of DNA common in cancer — in high-resolution spatial transcriptomics. [Visium HD](https://www.10xgenomics.com/platforms/visium/product-family) by 10x Genomics and [StrataMap](https://www.illumina.com/products/by-brand/stratamap.html) by Illumina are leading platforms that map gene expression with sufficient accuracy.

By exploiting count sparsity, discrete optimization with graph cuts, autodiff and inductive bias, `cna_maste` improves sensitivity and recall by ~20% over existing methods, and scales inference to ~100K pixels in minutes. It achieves state-of-the-art results on datasets 20× the size of current ones.

The method is validated on realistic simulations and on an ovarian cancer sample.
</div>
<div class="role-figure">
{% include figure.html src="/assets/img/experience/princeton-spatial.jpg" alt="Spatial transcriptomics map of a tumor tissue section, coloured by region" %}
</div>
</section>

<section class="role" id="biomodal" markdown="1">
<div class="role-text" markdown="1">
## biomodal
<p class="meta">Data Scientist · Cambridge, UK · 2022 – 2023</p>

At [biomodal](https://biomodal.com/), I was a core developer of the flagship [allele-specific methylation](https://biomodal.com/technology/variant-associated-methylation/) software, which measures methylation differences between the two parental copies of each gene. This was a key technological demonstration of biomodal's unique protocol and IP, and shipped to customers. The development included intermediate data structures and formats, inference, analysis and validation.

I was lead developer of a commercial product for the analysis of protocol performance, biological validation and experimental design, with results presented at leading international genomics conferences (AGBT, Biology of Genomes), and also represented biomodal at the [Seqera (Nextflow) Summit](https://summit.nextflow.io/2023/barcelona/speakers/michael-wilson/).

Finally, I built and managed a scalable, reproducible [Nextflow](https://www.nextflow.io/) pipeline on GCP with Docker to classify colorectal cancer from epigenetic sequencing of a large patient cohort.
</div>
<div class="role-figure">
{% include figure.html src="/assets/img/experience/biomodal-methylation.jpg" alt="Chemical structures of cytosine (top) and 5-methylcytosine (bottom); the methyl group (CH3) at carbon 5 is highlighted" class="tall" %}
</div>
</section>

<section class="role" id="durham" markdown="1">
<div class="role-text" markdown="1">
## Durham University
<p class="meta">Postdoctoral Associate · UK · 2021 – 2022</p>

At Durham I designed and built the core inference pipeline for the luminosity function of the [DESI](https://www.desi.lbl.gov/) Bright Galaxy Survey — how many galaxies exist at each brightness in the local Universe — developing <span class="hl">optimal statistical estimators</span> that run on <span class="hl">distributed high-performance computing</span> for more than 10 million galaxies.

The result is the most precise measurement to date: it reaches unprecedentedly faint galaxies, with much smaller errors than previous benchmarks and is published in [MNRAS (2026)](https://arxiv.org/abs/2511.01803).
</div>
<div class="role-figure">
{% include figure.html src="/assets/img/experience/durham-telescope.jpg" alt="The Mayall Telescope dome on Kitt Peak under a starry sky at dusk" caption="The Mayall Telescope at Kitt Peak, home of the DESI instrument." %}
</div>
</section>

<section class="role" id="berkeley" markdown="1">
<div class="role-text" markdown="1">
## Lawrence Berkeley National Lab
<p class="meta">Postdoctoral Fellow · 2017 – 2021</p>

At Berkeley Lab I co-led the Bright Galaxy Survey team for the $70M [DESI](https://desi.lbl.gov) experiment, owning its science goals, survey design and software, which met strict Department of Energy performance requirements.

I developed statistical estimators that maximize survey efficiency by predicting a signal-to-noise metric calibrated on exposure telemetry (transparency, extinction); they run in production and underpin the survey's downstream science ([Hahn et al. 2022](https://iopscience.iop.org/article/10.3847/1538-3881/accff8/pdf); [Ruiz-Macias et al. 2020](https://academic.oup.com/mnras/article/502/3/4328/6127300); [Myers et al. 2023](https://iopscience.iop.org/article/10.3847/1538-3881/aca5f9/pdf)).

I also led the science case and design for a [next-generation high-redshift survey](https://iopscience.iop.org/article/10.1088/1475-7516/2019/10/015), built on simulations and forecasts across a range of experimental configurations; it is a key component of the five-year extension. I was <span class="hl">awarded DESI "Builder" status for critical contributions</span> to the survey.
</div>
<div class="role-figure">
{% include figure.html src="/assets/img/experience/berkeley.jpg" alt="Sather Tower at UC Berkeley at sunset, with the Golden Gate Bridge across the bay" caption="Berkeley at sunset, looking out to the Golden Gate." %}
</div>
</section>

<section class="role" id="edinburgh" markdown="1">
<div class="role-text" markdown="1">
## University of Edinburgh
<p class="meta">PhD in Physics · UK · 2012 – 2017</p>

For my PhD I designed [efficient algorithms](http://mnras.oxfordjournals.org/content/early/2016/10/08/mnras.stw2576.abstract) for the theory-based compression of models of galaxy clustering, making large-scale parameter inference with galaxy surveys 1,000× faster while improving accuracy; the method has been adopted as standard by major international collaborations. It was validated on idealized and realistic simulations of how galaxy populations are distributed, and calibrated on real observations.

I also reduced the ~100,000-galaxy VIPERS survey to summary statistics and used them to measure the cosmic growth rate to ~10% precision, finding it consistent with General Relativity.
</div>
<div class="role-figure">
{% include figure.html src="/assets/img/experience/edinburgh.jpg" alt="Edinburgh skyline from Calton Hill, with the castle and the Dugald Stewart Monument" caption="Edinburgh, from Calton Hill." %}
</div>
</section>

</div>
</div>
