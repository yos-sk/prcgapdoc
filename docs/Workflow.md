# Workflow

This page describes how PRCGAP is structured internally: the modules, their dependencies, the rule files that wire them together, and the output directory layout. The figure below gives the bird's-eye view; the **per-step descriptions** that follow walk through every block in the same top-to-bottom order.

## Workflow overview

![PRCGAP workflow](./plot/prcgap_workflow.svg)

The figure above is a hand-curated, high-level summary: each rectangle corresponds to a module group rather than a single Snakemake rule. Solid boxes run by default; the dashed box is an alternative that is off by default.

### Rule graph

The rule graph below shows every Snakemake rule of one tumor / normal pair with both HiFi and ONT reads under the default configuration (`--mutation-caller deepsomatic`, `--mutation-seqtypes primary`, all in-workflow annotation steps on). Rules are grouped by the steps described below (§0–§9), and each group is labelled with the directory its outputs are written to (see [Output directory layout](#output-directory-layout)). Dashed blue edges carry the assembly annotation of §0, and green edges carry the refined BAMs of §1.

![PRCGAP rule graph](./plot/prcgap_rulegraph.svg)

Notes on reading the graph:

- `deepsomatic` (dashed) is one job per contig chunk. The chunks are decided by the `deepsomatic_chunks` checkpoint at run time, so this node is added by hand; `snakemake --rulegraph` does not print it before the run.
- Nanomonsv runs once per seqtype (`_hifi` and `_ont` rules), while point mutations run on HiFi only in this configuration. With `--mutation-seqtypes all`, the §5 and §7 rules also run on ONT; with `--mutation-caller clairs` or `both`, the same chain appears for ClairS (§6).
- The final target rule `all`, which only collects the leaves, is omitted.

To draw the rule-level DAG of your own configuration, run snakemake with `--rulegraph` (rule-only view) or `--dag` (per-sample / per-chunk view; much larger) and pipe to Graphviz:

```bash
snakemake \
    --snakefile /path/to/PRCGAP/workflow/Snakefile \
    --configfile /path/to/config.yaml \
    --directory /path/to/output \
    --rulegraph | dot -Tsvg > prcgap_rulegraph.svg
```

## Per-step description

The workflow has four layers: **(A) assembly annotation**, built from the assembly and the references; **(B) BAM refinement**, the foundation of every callset; **(C) per-tumor analysis modules** (methylation, copy number, SV, point mutations) which consume the refined BAMs; and **(D) annotation leaves** which consume the postprocessed callsets and the layer-A annotation.

### 0. Assembly annotation

**Scope:** per assembly pair (a tumor and its normal share one, so it is computed once). **Rule file:** `annotation.smk`.

PRCGAP builds the minimum annotation set it needs to interpret its own calls, so a run needs nothing beyond reads, the assembly, and the public references. Each per-haplotype step is its own rule, so hap1 and hap2 are submitted as concurrent jobs rather than looped inside one script.

| Rule(s) | Switch | Output | Consumed by |
|---------|--------|--------|-------------|
| `dna_brnn` (per hap) | `--run-dna-brnn` (on) | Alpha-satellite / HSat BED per haplotype | Copy number: masks the per-haplotype reference |
| `liftoff_reference` → `liftoff_hap` (per hap) → `liftoff_merge` | *always* | Gene GFF (tabix-indexed) + GTF on the assembly | SV / SNV / INDEL gene annotation, `nanomonsv insert_classify` |
| `prepare_mask_regions` → `chain_files_hap` (per hap × ref) → `chain_files_merge` | `--run-chain-files` (on) | Assembly → CHM13 and → GRCh38 chain files | SV / SNV / INDEL liftover, gnomAD |
| `line1_hap` (per hap) → `line1_merge` | `--run-line1` (on) | Full-length young LINE-1 (L1HS, L1PA2–5) BED | `nanomonsv insert_classify`: transduction source elements |
| `simple_repeat_hap` (per hap) → `simple_repeat_merge` | `--run-simple-repeat` (on) | ULTRA tandem-repeat BED (period ≤ 10) | `nanomonsv get`: drops indel-like SVs inside a repeat |

Notes on two of these:

- **LINE-1.** `insert_classify` needs the elements a transduction can originate from: the full-length young L1 set, not a general L1 annotation. RepeatMasker would produce it at hundreds of core-hours per sample; aligning the L1.3 query and typing the hits against Dfam's subunit models reproduces the same list in minutes. The reference set is described in `resource/line1/README.md`.
- **Chain files.** `prepare_mask_regions` masks satellite / centromere / GRC-exclusion regions out of CHM13 and GRCh38 first (and drops chrY for a female sample), then each haplotype is aligned to each masked reference and the two haplotype chains are concatenated per target.

`--no-run-<step>` turns a step off; you then supply that file through its config key instead. RepeatMasker, SEDEF segmental duplications, cenSat satellite subtypes, and misassembly tracks are **not** built here and remain optional config-supplied inputs; see [Preparation](./Preparation.md).

### 1. BAM Refiner

**Scope:** per sample, per seqtype (HiFi / ONT). **Rule file:** `bam_refiner.smk`.

Aligns tumor and normal reads to the phased de novo assemblies (`assembly_hap1`, `assembly_hap2`) and emits one refined BAM per `sample × seqtype`. A separate per-assembly k-mer step (`bam_refiner_kmer`) extracts haplotype-specific k-mer positions used to score haplotype assignment; it is computed once per assembly pair and shared by tumor and normal. Every downstream module consumes these BAMs, so this step is the foundation of the DAG.

### 2. Methylation

**Scope:** per sample, per available seqtype. **Rule file:** `methylation.smk`.

Methylation calling on the refined BAMs. HiFi reads are processed with `pb-CpG-tools`, which emits per-haplotype and combined tracks (BED + bigWig); ONT reads with `modkit`, which emits a single BED. Both tools read the base-modification calls from the `MM` / `ML` tags of the input reads, so the reads must carry these tags (i.e. they were basecalled with a modification model and the tags were kept through any conversion).

::: info In the paper
Methylation was analysed on **HiFi** only (`methylation/{sample}/hifi/output/`), because the ONT data of several cell lines carried no `MM` / `ML` tags. See [Introduction → Configuration used in the paper](./Introduction.md#configuration-used-in-the-paper).
:::

### 3. Copy Number

**Scope:** per tumor, on the primary shared seqtype. **Rule file:** `copynumber.smk`.

Split into a chain of rules so each piece is a separate job: `copynumber_reference` stages the reference, `copynumber_ref_table` (per haplotype) maps each haplotype onto CHM13 and `copynumber_ref_table_final` finalises the two reference tables, `copynumber_depth` computes per-bin depth, `copynumber_segment` performs CBS segmentation and estimates ploidy, and `copynumber_plot` renders the two-haplotype figure. Tumor ploidy is auto-estimated from the depth-ratio mode unless overridden.

The per-haplotype `ref.table` files are also what `reclassify_sv` (§8) consumes.

### 4. Nanomonsv pipeline (SV calling)

**Scope:** per tumor, independently per available seqtype. **Rule file:** `nanomonsv.smk`.

`parse → get → postprocess → insert classify` runs for each seqtype shared by the tumor and its normal. The HiFi and ONT pipelines are independent: each produces its own callset, and the two are combined only by the optional `merge` step below.

- `parse` (tumor + normal) extracts candidate breakpoints from the refined BAMs.
- `get` calls SVs from the parsed pair, using the tandem-repeat BED to drop indel-like calls inside a repeat.
- `postprocess` filters and types the calls.
- `insert classify` types insertion events, using the liftoff GTF and the LINE-1 BED.
- `connect` (optional, `--run-nanomonsv-connect`) joins fragmented SV calls.
- `merge` (optional, `--run-nanomonsv-merge`) combines the HiFi and ONT callsets; only meaningful when both seqtypes are present.

Both optional steps are off by default and were not used in the paper.

::: info In the paper
The SVs reported in the paper are the **ONT** callset (`annotate_sv/{tumor}/ont/`). The HiFi callset was generated by the same run but was not used for the reported results. See [Introduction → Configuration used in the paper](./Introduction.md#configuration-used-in-the-paper).
:::

### 5. Point mutation calling: DeepSomatic

**Scope:** per tumor, per called seqtype. **Rule file:** `deepsomatic.smk`.

The default caller. Somatic SNV / INDEL calling against the personalized reference. The work is scattered over contig chunks (`deepsomatic_scatter_setup` → `deepsomatic_chunks` → per-chunk jobs → `deepsomatic_merge`): contigs at least `--caller-solo-contig-min-bp` long get their own job, shorter ones are bundled.

The DeepSomatic model follows the seqtype: `--model_type=PACBIO` for HiFi and `--model_type=ONT` for ONT. There is no flag to override it. The DeepSomatic ONT model is trained on R10.4.1 data, so ONT data from older flow cells (e.g. R9.4.1) should be called on HiFi instead.

::: info In the paper
DeepSomatic was run on the tumor / normal **HiFi** BAMs with the `PACBIO` model, which is what the defaults (`--mutation-caller deepsomatic`, `--mutation-seqtypes primary`) do when both seqtypes are present. See [Introduction → Configuration used in the paper](./Introduction.md#configuration-used-in-the-paper).
:::

### 6. Point mutation calling: ClairS

**Scope:** per tumor, per called seqtype. **Rule file:** `clairs.smk`.

An **alternative** to DeepSomatic, off by default. It plays the same role, is scattered the same way, and is selected with `--mutation-caller clairs`. Unlike DeepSomatic, the ClairS model does not follow the seqtype; set it with `--clairs-model`. ClairS was not used for any result in the paper and the paper does not evaluate it. With `--mutation-caller both`, the two callsets stay separate through post-processing and are cross-checked during annotation (the `other` step in §9).

Which seqtypes the callers run on is controlled by `--mutation-seqtypes`: `primary` (default) uses one seqtype, HiFi when both are present; `all` uses every seqtype shared by tumor and normal.

### 7. Point mutation post-processing

**Scope:** per tumor, per tool, per called seqtype. **Rule files:** `clairs.smk`, `deepsomatic.smk` (postprocess rules).

Raw VCFs go through `point_mutation_postprocess`: `prepare` → `parse_vcf` → `realign` (local re-alignment of the candidate flanks) → `split_bed` → `pileup` (`samtools mpileup` over balanced chunks) → `haplotype` (haplotype-aware refinement). Output is `<tool>_post/{tumor}/{seqtype}/{tumor}.haplotyped.bed` together with the postprocessed VCF.

### 8. SV annotation + reclassification

**Scope:** per tumor, per seqtype. **Rule file:** `annotate_sv.smk` (+ the shared `gff_to_bed`).

- `gff_to_bed`: derives the SV gene BED from the liftoff GFF, once per assembly.
- `prep_sv`: filters the per-seqtype insert-classified table to PASS calls and extracts a breakpoint BED. `filter_PRCGAP.py` first relabels calls with a normal or tumor depth below 10, a VAF below 0.05, or a deletion-candidate ID with duplication-like directions (`Low_normal_depth`, `Low_tumor_depth`, `Low_VAF`, `False_dup`), so only calls that pass both Nanomonsv's filters and these checks go on.
- `coordconv_sv_{grch38,chm13}`: lifts the breakpoint BED through the chain files (each step is skipped if its chain is empty).
- `annotate_sv_main`: appends the annotation columns to the PASS table in one shell wrapper (`scripts/annotate/annotate_sv.sh`): gene → RepeatMasker → contig size → liftover to GRCh38 / CHM13 → k-mer ratio → centromere → segdup → cross-seqtype (`nanomonsv_other`) → misassembly → gnomAD. A step whose resource is not configured is skipped, and its columns are absent from the SV table; only the gnomAD columns are always written, as `-`.
- `reclassify_sv`: reclassifies inter-contig SV directions on a CHM13-normalized basis using the per-haplotype copy-number reference tables from §3, then `add_sv_filter.py` appends `filter_pass` (k-mer ratio and misassembly; config `min_kmer_ratio` and `sv_filter`) and sorts the rows by `Chr_1`, `Pos_1`. It runs per seqtype, beside its own input, because it is the same product of the same (tumor, seqtype) as `annotated.txt`.

The `nanomonsv_other` column cross-checks a call against the other seqtype's callset and is absent when only one seqtype was analysed. Every column of the final table is described in [Columns of the annotated tables → SV table](#sv-table).

### 9. SNV / INDEL annotation

**Scope:** per tumor, per tool, per called seqtype, per mode (snv / indel). **Rule file:** `annotate_mut.smk`.

- `mut_vcf_index`: re-bgzips and tabix-indexes the postprocessed VCF, producing a single tabix-ready form that both `bed2vcf.py` and the `other` cross-tool check consume via `pysam.TabixFile`.
- `prep_mut`: splits `<tool>_post/{tumor}/{seqtype}/{tumor}.haplotyped.bed` into separate 14-column SNV and INDEL BEDs (equal-length `Ref` / `Alt` pairs go to the SNV table, so it also holds multi-base substitutions), the exact input format coordconv (SNV) and `bed2vcf.py` (INDEL) expect.
- **SNV liftover:** `coordconv_snv_{grch38,chm13}` lifts coordinates directly.
- **INDEL liftover:** `bed2vcf_indel` constructs a per-tool INDEL VCF, `indel_hap_reference` concatenates and indexes the hap1+hap2 FASTA as the source reference, and `liftvcf_indel_{grch38,chm13}` performs the allele-aware transanno lift.
- `annotate_mut_main`: runs the per-tool / per-mode chain in one shell wrapper (`scripts/annotate/annotate_mut.sh`): `add_lift_coords → gene → rmsk → size → misassembly → cen → segdup → other → check_unassigned → SNV context (SNV only) → population → reversion → filter`, and writes `annotated_main.txt`. The `other` step cross-checks against the *other* tool's tabix-indexed VCF (clairs ↔ deepsomatic) and is `-` when only one caller ran. `population` looks each call up in `population_vcf` at its GRCh38 position, `reversion` flags calls that go back to the GRCh38 / CHM13 base, and `filter` appends `filter_pass` from the thresholds in `mutation_filter` and `min_kmer_ratio`.
- `population_mask`: builds, from the SNV table, a BED of windows dense in common population variants (config `population_mask`: by default 10 consecutive SNVs with `population_AF` of 0.01 or more within 1 Mb). Such a run is germline differences called as somatic where the normal has lost a haplotype, for example a V(D)J rearrangement in a T-cell clone, and every call inside is suspect whatever its own allele frequency.
- `cluster_triage_find` → `cluster_triage_assemble` → `cluster_triage_judge` (SNV on HiFi only, when `run_cluster_triage` is on and `censat_bed` is set): a cluster of somatic SNVs inside a satellite array is usually not real but reads forced through an SV breakpoint. The `filter_pass` calls inside the cenSat annotation are clustered (config `cluster_triage`), the tumor HiFi reads over each cluster are assembled with hifiasm, every candidate path is placed back on the contig, and each cluster gets one verdict: `1_SV_NEAR`, `2_NO_SV_NO_SNV`, `3_NO_SV_SNV` or `0_UNCOVERED`. Only `3_NO_SV_SNV` keeps its calls. `cluster_triage_assemble` runs in its own `cluster_triage` container image (`--cluster-triage-image`); the other two rules run in the `annotation` image.
- `annotate_mut_final`: applies the population mask (`population_mask` column) and the cluster verdicts (`cluster_id` and `cluster_triage` columns), sets `filter_pass` to `False` for masked calls and for calls in a cluster judged `1_`, `2_` or `0_`, sorts the rows by `Contig`, `Start`, and writes the final `annotated.txt`. Without the triage the two cluster columns are `-`, so the layout is the same either way.

Gene annotation is restricted to each gene's MANE transcript when `--mane-summary` is supplied; without it, every protein-coding transcript over the site is reported.

`check_unassigned` replaces the earlier `check_homozygous` step: a somatic mutation is essentially never homozygous, and records that look homozygous are LOH, so collapsing the two haplotypes into one label would lose the haplotype assignment for no gain.

Every optional annotation writes its column even when its resource is absent, filled with the `-` placeholder, so the table's column positions stay invariant. Every column of the final tables is described in [Columns of the annotated tables → SNV and INDEL tables](#snv-and-indel-tables).

## Computation time

The table below shows the computation time of the development version of PRCGAP v0.2.1 (the `devel` branch as of September 2026; not yet released) for one representative whole-genome sample, the GIAB cancer cell line HG008 (tumor HG008-T, pancreatic, with the matched normal HG008-N). The input was:

| Sample | Platform | Coverage | Read N50 |
|--------|----------|---------:|---------:|
| Tumor HG008-T | HiFi (Revio) | 81x | 18.0 kb |
| Tumor HG008-T | ONT ultra-long | 80x | 107 kb |
| Normal HG008-N | HiFi | 36x | 16.9 kb |
| Normal HG008-N | ONT | 42x | 25.8 kb |

Coverage is the total bases divided by the mean haplotype length of the normal assembly (approximately 3.02 Gb). Both platforms were used for the tumor and the normal. DeepSomatic, Nanomonsv and methylation calling were run on both HiFi and ONT (`--mutation-seqtypes all`), and ClairS was not run. This is more work than the default configuration, which calls point mutations on HiFi only.

The workflow ran on the SHIROKANE supercomputer (Human Genome Center, The University of Tokyo) with the Univa Grid Engine scheduler. Each rule ran as a separate cluster job with the default [per-rule resources](./Options.md#per-rule-resources) (1, 4 or 8 cores), with up to 32 cores in use at the same time. The haplotype-resolved normal assembly is an input of PRCGAP; de novo assembly is not part of the workflow and is not included in the times below.

| Stage | Workflow step | Jobs | Longest job (h) | Job wall-clock total (h) | CPU time (h) | Peak memory (GB) |
|-------|---------------|-----:|----------------:|-------------------------:|-------------:|-----------------:|
| `annotation` | [§0](#_0-assembly-annotation) | 11 | 0.44 | 1.71 | 3.62 | 40.6 |
| `bam_refiner` | [§1](#_1-bam-refiner) | 5 | 27.13 | 73.37 | 496.24 | 34.0 |
| `methylation` | [§2](#_2-methylation) | 4 | 5.00 | 10.13 | 60.29 | 16.4 |
| `copynumber` | [§3](#_3-copy-number) | 9 | 0.23 | 0.55 | 1.67 | 32.7 |
| `nanomonsv` | [§4](#_4-nanomonsv-pipeline-sv-calling) | 10 | 2.37 | 4.04 | 22.14 | 47.0 |
| `bwa_index` | [§4](#_4-nanomonsv-pipeline-sv-calling) | 1 | 1.32 | 1.32 | 1.24 | 6.8 |
| `deepsomatic` | [§5](#_5-point-mutation-calling-deepsomatic) | 106 | 0.56 | 18.36 | 269.05 | 27.9 |
| `deepsomatic_postprocess` | [§7](#_7-point-mutation-post-processing) | 12 | 0.28 | 0.55 | 2.36 | 5.3 |
| `annotate_common` | [§8](#_8-sv-annotation-reclassification) | 1 | <0.01 | <0.01 | <0.01 | 6.6 |
| `annotate_sv` | [§8](#_8-sv-annotation-reclassification) | 10 | 0.07 | 0.13 | 0.13 | 4.7 |
| `annotate_mut` | [§9](#_9-snv-indel-annotation) | 22 | 0.07 | 0.37 | 0.23 | 6.6 |
| **Total** | | 191 | 27.13 | 110.54 | 856.98 | 47.0 |

The main run of 178 jobs finished in **37.6 h** end to end (wall-clock, without idle periods), and all 191 jobs used **857 CPU hours** in total.

- **bam_refiner is the rate-limiting step.** The end-to-end time is set by bam_refiner on the tumor ONT data (27.1 h), followed by Nanomonsv and methylation calling on the ONT data. bam_refiner also dominated the CPU time (496 of 857 CPU hours). Its runtime grows with the input size: tumor ONT 27.1 h vs normal ONT 14.7 h, and tumor HiFi 21.0 h vs normal HiFi 9.9 h.
- **DeepSomatic** was split into 50 chunks per platform (longest chunk 0.56 h) and used 269 CPU hours. With the default `--mutation-seqtypes primary` it runs on HiFi only and needs correspondingly less.
- **Memory.** Peak memory stayed below the default per-rule memory for every rule. The largest value was 47.0 GB for `nanomonsv_get` (default 64 GB).
- **Earlier invocation.** The 13 jobs for annotation of the normal assembly and k-mer counting for bam_refiner (2.3 h of job wall-clock in total) had been completed in an earlier invocation. They are included in the table and in the totals of jobs and CPU hours, but not in the 37.6 h.

These values describe the current software. They are not the runtime of the version used for the [paper](./Introduction.md#configuration-used-in-the-paper), in which some steps, such as the copy-number analysis, were slower.

For the chr20 test data set of [Example](./Example.md), the whole run takes roughly 1–2 hours on a cluster.

### How these values were measured

Wall-clock time per job was taken from the Snakemake benchmark files, since every rule has a `benchmark:` directive (`<output-dir>/benchmarks/`). CPU time and peak memory were taken from the scheduler accounting (`qreport`), because the benchmark files do not record CPU time and memory correctly for jobs running inside Singularity containers. Peak memory is the maximum virtual memory reported by the scheduler and is therefore an upper bound of the resident memory.

## Rule file map

PRCGAP's Snakemake rules live under `PRCGAP/workflow/rules/`. The workflow is composed by importing modular rule files:

| File | Role |
|------|------|
| `commons.smk` | Sample-sheet loading and validation, seqtype-availability helpers, resource lookups, annotation path resolution |
| `process.smk` | Top-level imports tying the rule files together |
| `annotation.smk` | In-workflow assembly annotation (dna-brnn, liftoff, chain files, LINE-1, tandem repeats) |
| `bam_refiner.smk` | Read alignment to the phased de novo assemblies (per sample, per seqtype) + k-mer extraction |
| `methylation.smk` | Methylation calling (HiFi: pb-CpG-tools; ONT: modkit) |
| `copynumber.smk` | Copy-number reference tables, depth, segmentation, ploidy, plot |
| `nanomonsv.smk` | nanomonsv parse / get / postprocess / insert classify / connect / merge |
| `deepsomatic.smk` | DeepSomatic calling (scattered) and post-processing |
| `clairs.smk` | ClairS calling (scattered) and post-processing |
| `annotate_sv.smk` | SV annotation (`gff_to_bed`, `prep_sv`, `coordconv_sv_*`, `annotate_sv_main`, `reclassify_sv`) |
| `annotate_mut.smk` | SNV / INDEL annotation (`mut_vcf_index`, `prep_mut`, `coordconv_snv_*`, `bed2vcf_indel`, `indel_hap_reference`, `liftvcf_indel_*`, `annotate_mut_main`, `population_mask`, `cluster_triage_{find,assemble,judge}`, `annotate_mut_final`) |

Tool-specific wrapper scripts live alongside in `PRCGAP/workflow/scripts/`, and JSON Schemas validating `config.yaml` and the sample sheet live in `PRCGAP/workflow/schemas/`. All annotation rules run inside the single `annotation` Singularity image, except `cluster_triage_assemble`, which runs in the `cluster_triage` image.

The default target (`rule all`) enumerates the leaf outputs of every analysis path, per available sequencing type; Snakemake's DAG resolution pulls in everything upstream. HiFi-only and ONT-only samples work because the enumeration uses the seqtypes actually present; see [Usage → Sequencing types](./Usage.md#sequencing-types-hifi-only-ont-only-and-both).

## Output directory layout

All paths are relative to the run directory (`--output-dir`, passed to snakemake as `--directory`). `{seqtype}` is `hifi` or `ont`; `{tool}` is `clairs` or `deepsomatic`; `{tumor}` / `{normal}` are the sample names of the pair.

```
<output-dir>/
├── annotation/                                     # (0) in-workflow assembly annotation
│   ├── references/
│   │   ├── liftoff/GRCh38.{fa,fa.fai,gtf,gtf_db}    #     staged liftoff source
│   │   └── {GRCh38,chm13}.masked[_noY].fa{,.fai}    #     masked chain-file targets
│   └── {normal}/
│       ├── dna_nn/{normal}.hap{1,2}_dna-brnn.bed.gz{,.tbi}
│       ├── liftoff/{normal}.liftoff.gff.gz{,.tbi}
│       ├── liftoff/{normal}.liftoff.gtf.gz
│       ├── line1/{normal}.LINE1.bed.gz{,.tbi}
│       ├── simple_repeat/{normal}.simple_repeats.bed.gz{,.tbi}
│       └── chain_files/{normal}_to_{GRCh38,chm13}.chain
│
├── bam_refiner/{sample}/{seqtype}/                  # (1) refined BAMs per sample × seqtype
│   │   {sample}_bam_refined.sorted.bam{,.bai}
│   │   {sample}_kmer_ratio.txt
│   │   bam_refiner_result.tsv.gz, bam_refiner.log.gz
│   └── ../kmer/                                     #     haplotype-specific k-mers (once per assembly)
│       hap{1,2}_cnt_kmerposition.bed.gz{,.tbi}, hap{1,2}_list.txt.gz
│
├── methylation/{sample}/hifi/output/                # (2) pb-CpG-tools
│   │   {sample}_methylation.{combined,hap1,hap2}.bed.gz{,.tbi}
│   │   {sample}_methylation.{combined,hap1,hap2}.bw
│   └── ../../ont/output/                            #     modkit
│       {sample}_methylation.bed.gz{,.tbi}
│
├── copynumber/{tumor}/output/                       # (3) copy number
│       {tumor}.copynumber.png                       #     two-haplotype plot
│       {tumor}.hap{1,2}.copynumber.tsv              #     per-bin copy number
│       {tumor}.hap{1,2}.cbs.txt                     #     CBS segments
│       {tumor}.hap{1,2}.cbs.split.txt               #     segments split at assembly gaps
│       {tumor}.hap{1,2}.ploidy                      #     estimated (or overridden) ploidy
│       {normal}.hap{1,2}.ref.table                  #     assembly → CHM13 reference table
│
├── nanomonsv/{seqtype}/                             # (4) SV calling, per seqtype
│       {sample}.{bp_info,deletion,insertion}.sorted.bed.gz{,.tbi}    # parse, tumor + normal
│       {sample}.rearrangement.sorted.bedpe.gz{,.tbi}                 # parse, tumor + normal
│       {tumor}.nanomonsv.result.txt / .result.vcf                    # get
│       {tumor}.nanomonsv.supporting_read.txt, .sbnd.result.txt
│       {tumor}.simple_repeat_scores.tsv
│       {tumor}.nanomonsv.result.filt.txt                             # postprocess
│       {tumor}.nanomonsv.new_result.sv_typed.txt
│       {tumor}.nanomonsv.{group,pair}_info.txt
│       {tumor}.nanomonsv.new_result.sv_typed.insert_classified.txt   # insert classify
├── nanomonsv/{tumor}.nanomonsv.result.merged.txt    #     only with --run-nanomonsv-merge
│
├── {tool}/{tumor}/{seqtype}/output.vcf.gz{,.tbi}    # (5,6) raw caller output
├── {tool}_post/{tumor}/{seqtype}/                   # (7) post-processed point mutations
│       {tumor}.haplotyped.bed                       #     the callset downstream annotation reads
│       output.vcf.gz, output.tabix.vcf.gz{,.tbi}
│       pileup/{tumor}_pileup.bed.gz{,.tbi}
│       realign/realign.bam{,.bai}, realign/parsed_vcf.bed
│       haplotyping.log
│
├── annotate_common/{normal}/liftoff.gene.bed.gz{,.tbi}   # (8) shared gene BED
├── annotate_sv/{tumor}/{seqtype}/                   # (8) SV annotation
│       {tumor}.PRCGAP.nanomonsv_results.annotated.txt
│       {tumor}.PRCGAP.nanomonsv_results.reclassified.txt   # ← the final SV table
│
├── annotate_snv/{tumor}/{tool}/{seqtype}/           # (9) SNV annotation
│   │   {tumor}.{tool}.snv.annotated_main.txt        #     before the population mask and the triage
│   │   {tumor}.{tool}.population_mask.bed           #     masked windows (applied to the INDELs too)
│   │   {tumor}.{tool}.snv.annotated.txt             # ← the final SNV table
│   └── cluster_triage/                              #     HiFi only: clusters, local assemblies, verdicts
│       {tumor}.{clusters,cluster_snv,paths,events,triage}.tsv
├── annotate_indel/{tumor}/{tool}/{seqtype}/         # (9) INDEL annotation
│       {tumor}.{tool}.indel.annotated_main.txt
│       {tumor}.{tool}.indel.annotated.txt           # ← the final INDEL table
│
├── benchmarks/<module>/...                          # per-rule wall time / peak RSS (TSV)
└── logs/
    ├── <module>/...                                 # per-rule logs
    └── slurm/<rule>/<jobid>.{out,err}               # scheduler logs (profile-dependent)
```

### Final callsets

The leaves worth looking at first. The last column gives the variant of each output that the results in the paper were based on (see [Introduction → Configuration used in the paper](./Introduction.md#configuration-used-in-the-paper)). The columns of the three variant tables are described in [Columns of the annotated tables](#columns-of-the-annotated-tables).

| Result | Path | Used in the paper |
|--------|------|-------------------|
| Copy-number plot | `copynumber/{tumor}/output/{tumor}.copynumber.png` | HiFi |
| Copy-number segments | `copynumber/{tumor}/output/{tumor}.hap{1,2}.cbs.txt` | HiFi |
| Structural variants | `annotate_sv/{tumor}/{seqtype}/{tumor}.PRCGAP.nanomonsv_results.reclassified.txt` | `{seqtype}` = `ont` |
| SNVs | `annotate_snv/{tumor}/{tool}/{seqtype}/{tumor}.{tool}.snv.annotated.txt` | `{tool}` = `deepsomatic`, `{seqtype}` = `hifi` |
| INDELs | `annotate_indel/{tumor}/{tool}/{seqtype}/{tumor}.{tool}.indel.annotated.txt` | `{tool}` = `deepsomatic`, `{seqtype}` = `hifi` |
| Methylation (HiFi) | `methylation/{sample}/hifi/output/{sample}_methylation.hap{1,2}.bed.gz` | Yes |
| Methylation (ONT) | `methylation/{sample}/ont/output/{sample}_methylation.bed.gz` | No |
| Refined BAM | `bam_refiner/{sample}/{seqtype}/{sample}_bam_refined.sorted.bam` | HiFi and ONT |

### Scratch removed on success

Once every target is built, PRCGAP deletes the intermediates a finished run no longer needs and prints what it removed:

- every `workspace/` directory (copy number, annotation, methylation, SV / SNV / INDEL annotation),
- the caller scatter directories `{tool}_scatter/{tumor}/{seqtype}/`,
- `bwa_index/`,
- `copynumber/reference/`,
- the per-rule copies of `reference.fa`, and a handful of nanomonsv and realign side products.

A failed or interrupted run keeps all of it for inspection. `setup_workflow.py --debug` keeps it unconditionally. Everything removed is reproducible from the inputs that remain; only `copynumber/reference/` is a declared output, and restaging it is seconds of work.

## Columns of the annotated tables

The three final variant tables of a run (SV, SNV and INDEL) are tab-separated text files with one header line. The two tables below list every column in its order in the file; the Step column names the script or rule that writes it. The placeholder `-` means "not evaluated" (the resource was not configured, or the call is not lifted to the reference the column needs) as well as "looked, found nothing"; a filter never treats `-` as a positive. Coordinates are on the assembly contigs unless the column name says otherwise: `Chr_1` / `Chr_2` and `Contig` are contig names, not chromosomes.

### SV table

`annotate_sv/{tumor}/{seqtype}/{tumor}.PRCGAP.nanomonsv_results.reclassified.txt`: one row per SV call that passed Nanomonsv's filters and the checks of `prep_sv` (§8), sorted by `Chr_1`, `Pos_1`. Positions are 1-based. In this table a column whose annotation resource is not configured is **absent**, not written as `-`; the exceptions are the gnomAD columns, which are always present. The Resource column says which. Every `bp1_*` column has a `bp2_*` twin for the second breakpoint.

| Column | Step | Resource | Description |
|--------|------|----------|-------------|
| `Chr_1`, `Pos_1`, `Dir_1` | `nanomonsv get` (§4) | always | Contig, position and direction of the first breakpoint. The direction is `+` or `-` in Nanomonsv's convention: a deletion is `+` at `Pos_1` and `-` at `Pos_2`, a tandem duplication `-` and `+`, and an inversion has the same direction at both breakpoints. See the [nanomonsv output format](https://github.com/friend1ws/nanomonsv#5-output-file-format). |
| `Chr_2`, `Pos_2`, `Dir_2` | `nanomonsv get` (§4) | always | The same for the second breakpoint. |
| `Inserted_Seq` | `nanomonsv get` (§4) | always | Sequence inserted at the junction; `---` when none. |
| `SV_ID` | `nanomonsv get` (§4) | always | Nanomonsv's identifier of the call. |
| `Checked_Read_Num_Tumor`, `Supporting_Read_Num_Tumor` | `nanomonsv get` (§4) | always | Tumor reads Nanomonsv checked at the junction, and how many of them support the SV. |
| `Checked_Read_Num_Control`, `Supporting_Read_Num_Control` | `nanomonsv get` (§4) | always | The same for the normal. |
| `Is_Filter` | `nanomonsv get` (§4) | always | Filter status. Always `PASS` in this table: `prep_sv` keeps only calls that pass Nanomonsv's own filters and the depth, VAF and direction checks of `filter_PRCGAP.py`. |
| `Identical_SVs` | `nanomonsv_postprocess` (§4) | always | Comma-separated `SV_ID`s of the calls that `nanomonsv_postprocess` grouped as one event seen on both haplotype contigs; the row is their representative. |
| `Supporting_Read_Num_Total` | `nanomonsv_postprocess` (§4) | always | Supporting reads of that group after re-alignment, over both haplotypes and the unassigned reads. |
| `Haplotype_bp1`, `Haplotype_bp2` | `nanomonsv_postprocess` (§4) | always | `haplotype1`, `haplotype2` or `Unassigned`: the haplotype (`HP` tag of the refined BAM) carried by the majority of the supporting reads at each breakpoint. |
| `SV_Type` | `sv_type.py` (§4) | always | `Deletion`, `Insertion`, `Duplication`, `Inversion` or `Translocation`, derived from the contigs and directions on the assembly. An inter-contig call is a `Translocation` here even when both contigs belong to one chromosome; `SV_Type_chm13` below resolves that. |
| `Insert_Type` | `nanomonsv insert_classify` (§4) | always | Class of the inserted sequence: `Solo_L1`, `Partnered_L1` or `Orphan_L1` (a LINE-1 without a transduction, with a 3' transduction, or a transduced sequence alone), `Alu`, `SVA`, `PSD` (processed pseudogene); `---` when the inserted sequence matched none of these, and `None` when there was no inserted sequence to classify (the 13 columns that follow are then `---`). |
| `Is_Inversion` | `nanomonsv insert_classify` (§4) | always | `Simple`, `Inverted` or `Other`: structure of the retrotransposed sequence (with or without a 5' inversion); `NA` otherwise. |
| `L1_Raito`, `Alu_Ratio`, `SV_Ratio` | `nanomonsv insert_classify` (§4) | always | Fraction of the inserted sequence masked as LINE-1, Alu and SVA. The header spellings are those of `insert_classify`. |
| `RMSK_Info` | `nanomonsv insert_classify` (§4) | always | RepeatMasker hits on the inserted sequence. |
| `Alignment_Info`, `Inserted_Pos` | `nanomonsv insert_classify` (§4) | always | Alignments of the non-repeat part of the inserted sequence to the assembly (the candidate transduction source), and the part of the inserted sequence they cover. |
| `Is_PolyA_T` | `nanomonsv insert_classify` (§4) | always | `polyA` or `polyT`: the poly(A) tail found at the insertion, which also gives its orientation. |
| `Target_Site_Duplication` | `nanomonsv insert_classify` (§4) | always | Target-site duplication sequence. |
| `L1_Source_Info` | `nanomonsv insert_classify` (§4) | always | The full-length LINE-1 of the §0 LINE-1 BED that a transduction originates from, per haplotype. |
| `PSD_Gene`, `PSD_Overlap_Ratio`, `PDS_Exon_Num` | `nanomonsv insert_classify` (§4) | always | For a processed pseudogene insertion: the source gene, the fraction of its transcript covered, and the number of exons. |
| `bp1_gene`, `bp2_gene` | `annotate_sv_main` (§8) | liftoff (always built) | Gene whose liftoff gene model covers the breakpoint (within 1 bp); `-` when none. |
| `bp1_cgc`, `bp2_cgc` | `annotate_sv_main` (§8) | `cancer_gene_census_tsv` | `True` / `False`: that gene is in the COSMIC Cancer Gene Census; `-` without the resource. |
| `bp1_rmsk_class`, `bp1_rmsk_type`, `bp2_rmsk_class`, `bp2_rmsk_type` | `annotate_sv_main` (§8) | `repeat_masker_bed` (absent without it) | RepeatMasker class / family (e.g. `LINE/L1`, `Simple_repeat`) and repeat name (e.g. `L1PA2`) at the breakpoint; `-` outside a repeat. |
| `bp1_contig_size`, `bp2_contig_size` | `annotate_sv_main` (§8) | always | Length of the contig in bp. |
| `bp1_GRCh38_lf`, `bp2_GRCh38_lf` | `annotate_sv_main` (§8) | GRCh38 chain (absent without it) | `True` when the breakpoint lifts to an exact GRCh38 position (coordconv `Match`), `False` otherwise. |
| `bp1_GRCh38_lf_cood`, `bp2_GRCh38_lf_cood` | `annotate_sv_main` (§8) | GRCh38 chain (absent without it) | The lifted coordinate as `chr:pos`, or the flanking interval `chr:start-end` when the breakpoint falls in a gap between chain blocks; `-` when unmapped. Several candidates are comma-separated. |
| `bp1_chm13_lf`, `bp2_chm13_lf`, `bp1_chm13_lf_cood`, `bp2_chm13_lf_cood` | `annotate_sv_main` (§8) | CHM13 chain (absent without it) | The same on T2T-CHM13. |
| `kmer_ratio` | `annotate_sv_main` (§8) | always | Mean over the supporting reads of the call and of its `Identical_SVs` of bam_refiner's per-read haplotype-specific k-mer ratio (§1): the fraction of the haplotype-specific k-mers on a read that agree with the haplotype it was placed on (1.0 for a read carrying none); `-` when no supporting read is listed. |
| `bp1_centromere`, `bp2_centromere` | `annotate_sv_main` (§8) | `censat_bed` (absent without it) | Name of the satellite array at the breakpoint, as in the name column of the cenSat BED; `-` outside. |
| `bp1_segdup`, `bp2_segdup` | `annotate_sv_main` (§8) | `segdup_bed` (absent without it) | `True` / `False`: the breakpoint lies in a segmental duplication. |
| `nanomonsv_other` | `annotate_sv_main` (§8) | the other seqtype (absent with one seqtype) | `SV_ID` of the same call in the other seqtype's Nanomonsv callset: same contigs and directions, both breakpoints within 100 bp. The other callset is taken before `prep_sv`, so the match can be a call that did not pass. `-` when none. |
| `bp1_misassembly`, `bp2_misassembly` | `annotate_sv_main` (§8) | `misassembly_hap{1,2}_bed` (absent without them) | `True` / `False`: the breakpoint lies in a misassembly interval of either haplotype BED. |
| `gnomAD_SV_ID`, `gnomAD_SV_type`, `gnomAD_SV_AF` | `annotate_sv_main` (§8) | `gnomad_bed` and the GRCh38 chain | The gnomAD v4.1 SV whose two breakpoints both lie within 50 bp of the call's GRCh38-lifted breakpoints, in either order (the one with the highest AF when several match): its name, SV type (`DEL`, `DUP`, `INS`, `INV`, `BND`, `CPX`, `CTX`, `CNV`) and allele frequency. `-` when none matches, a breakpoint is not lifted, or the resource is not configured. |
| `CHM13_Chr_1`, `CHM13_Chr_2` | `reclassify_sv` (§8) | always | CHM13 chromosome each contig maps to, from the copy-number reference tables (§3); `NA` when the contig is not in them. |
| `Contig_Strand_1`, `Contig_Strand_2` | `reclassify_sv` (§8) | always | `+` / `-`: orientation of each contig relative to CHM13; `NA` as above. |
| `Dir_1_chm13`, `Dir_2_chm13` | `reclassify_sv` (§8) | always | `Dir_1` / `Dir_2` flipped where the contig is reverse to CHM13, so that the directions of two contigs are comparable. |
| `SV_Type_chm13` | `reclassify_sv` (§8) | always | The SV type to use. An intra-contig call keeps `SV_Type`. An inter-contig call is a `Translocation` when its contigs map to different CHM13 chromosomes or belong to different haplotypes; otherwise it is re-derived from the CHM13-normalized directions as `Deletion`, `Insertion`, `Duplication` or `Inversion`. A call with a contig missing from the tables keeps `SV_Type`. |
| `filter_pass` | `reclassify_sv` (§8) | always | `True` when `kmer_ratio` is at least `min_kmer_ratio` of the seqtype (HiFi 0.8, ONT 0.6) and neither breakpoint is in a misassembly (`sv_filter.exclude_misassembly`, on by default). A non-numeric `kmer_ratio` fails. |

### SNV and INDEL tables

`annotate_snv/{tumor}/{tool}/{seqtype}/{tumor}.{tool}.snv.annotated.txt` and `annotate_indel/{tumor}/{tool}/{seqtype}/{tumor}.{tool}.indel.annotated.txt`: one row per PASS call of the caller after post-processing (§7) and `check_unassigned` (§9), sorted by `Contig`, `Start`. A call whose `Ref` and `Alt` have the same length is in the SNV table (so it also holds multi-base substitutions), every other call in the INDEL table. The two tables have the same columns except for the lifted alleles and the SNV context, marked in the Column column. Unlike the SV table, every optional column is present in every run, as `-` when its resource is not configured.

| Column | Step | Resource | Description |
|--------|------|----------|-------------|
| `Contig` | caller + `point_mutation_postprocess` (§7) | always | Assembly contig the call was made on. |
| `Start`, `End` | caller + `point_mutation_postprocess` (§7) | always | 0-based, half-open interval of `Ref` on the contig (BED convention). For an SNV, `End` is the 1-based position of the base. |
| `Ref`, `Alt` | caller + `point_mutation_postprocess` (§7) | always | Alleles on the contig. The assembly is the normal's genome, so `Ref` is the normal's allele on that haplotype and `Alt` the tumor's. A multi-allelic VCF record is split into one row per `Alt`. |
| `GRCh38_contig`, `GRCh38_pos`, `GRCh38_status` | `add_lift_coords` (§9) | GRCh38 chain | The call on GRCh38. SNV: coordconv of `End` through the GRCh38 chain; `GRCh38_status` is `Match` (exact position), `Gap` (`GRCh38_pos` is the start of the flanking interval), or `Unspecified` / `Overlap` (unmapped; contig and position `-`), and all three are `-` without the chain. INDEL: transanno `liftvcf` with the alleles; `GRCh38_status` is `Match` (`GRCh38_pos` is the 1-based `POS` of the lifted VCF record, which includes the anchor base) or `Rejected` (the lift failed, or no chain is configured). |
| `GRCh38_ref`, `GRCh38_alt` (INDEL table only at this position) | `add_lift_coords` (§9) | GRCh38 chain | The GRCh38 sequence at the lifted site, and the tumor allele written on GRCh38. Equal when the call is a reversion (see `reversion`). `-` when not lifted. The SNV table carries these two columns after `context`. |
| `chm13_contig`, `chm13_pos`, (`chm13_ref`, `chm13_alt`,) `chm13_status` | `add_lift_coords` (§9) | CHM13 chain | The same on T2T-CHM13. |
| `VAF`, `Depth` | caller + `point_mutation_postprocess` (§7) | always | Tumor variant allele fraction and depth as reported by the caller (`AF` / `DP` of ClairS, `VAF` / `DP` of DeepSomatic). |
| `Normal_VAF`, `Normal_depth` | caller + `point_mutation_postprocess` (§7) | always | The same in the normal (`NAF` / `NDP` of ClairS). DeepSomatic reports neither, so they are `0.0` and `0`. |
| `ID` | caller + `point_mutation_postprocess` (§7) | always | `ID_<n>`: the record's index in the caller's VCF. The SNV and INDEL tables of one tumor / tool / seqtype share the numbering. |
| `Haplotype` | `point_mutation_postprocess` (§7) | always | `haplotype1` or `haplotype2`: the haplotype of the reads supporting the call, assigned from the refined BAM; `unassigned` when the supporting reads carry no haplotype; `homozygous` when reads of both haplotypes support it (the call is then written once per haplotype contig). |
| `Kmer_ratio` | `point_mutation_postprocess` (§7) | always | Mean over the supporting reads of bam_refiner's per-read haplotype-specific k-mer ratio (§1; see `kmer_ratio` of the SV table). |
| `liftoff_gene` | `annotate_mut_main` (§9) | liftoff (always built) | Protein-coding gene(s) with a transcript spanning the call, `;`-separated; `-` when none. With `mane_summary`, only the MANE transcript of each gene counts, and a gene without a MANE transcript is not reported. |
| `liftoff_gene_info` | `annotate_mut_main` (§9) | liftoff (always built) | For each gene, `transcript_id:feature` per reported transcript (`,` between transcripts, `;` between genes), where `feature` is the most specific GFF feature of that transcript at the site (`CDS`, `five_prime_utr`, `three_prime_utr`, `start_codon`, `stop_codon`, `exon`; `transcript` for an intronic site). |
| `cgc` | `annotate_mut_main` (§9) | `cancer_gene_census_tsv` | The reported genes that are in the COSMIC Cancer Gene Census, `,`-separated; `False` when none is; `-` without the resource. |
| `cmrg` | `annotate_mut_main` (§9) | `cmrg_gene_tsv` | The same for the CMRG gene list. |
| `rmsk_class`, `rmsk_type` | `annotate_mut_main` (§9) | `repeat_masker_bed` | RepeatMasker class / family (e.g. `LINE/L1`, `Simple_repeat`) and repeat name (e.g. `L1PA2`) of the repeat containing the call; `-` outside a repeat. |
| `contig_size` | `annotate_mut_main` (§9) | always | Length of the contig in bp. |
| `misassembly` | `annotate_mut_main` (§9) | `misassembly_hap{1,2}_bed` | `True` / `False`: the call lies in a misassembly interval of either haplotype BED. |
| `centromere` | `annotate_mut_main` (§9) | `censat_bed` | Name of the satellite array containing the call, as in the name column of the cenSat BED; `-` outside. |
| `segdup`, `segdup_similarity` | `annotate_mut_main` (§9) | `segdup_bed` | `True` / `False`: the call lies in a segmental duplication; and the `score` column of that SEDEF record (column 8 of the BED, where a lower value means a more similar pair). `-` otherwise. |
| `point_mutation_other` | `annotate_mut_main` (§9) | the other caller | `True` / `False`: the other caller (ClairS or DeepSomatic) called the same `Contig`, position, `Ref` and `Alt` in the same seqtype; `-` with a single caller. |
| `context` (SNV table only) | `annotate_mut_main` (§9) | always | The 5' base, `Ref` and the 3' base on the contig, in the contig's orientation: the trinucleotide context on the normal's own sequence. |
| `GRCh38_strand`, `GRCh38_ref`, `GRCh38_alt` (SNV table only) | `annotate_mut_main` (§9) | `grch38_fasta` and the GRCh38 chain | `forward` / `reverse`: orientation of the contig relative to GRCh38 at the site; the GRCh38 base at the lifted site; and `Alt` on the GRCh38 forward strand (reverse-complemented when `reverse`). `GRCh38_ref` equals `Ref` (complemented when `reverse`) unless the normal carries a germline variant there. All `-` unless `GRCh38_status` is `Match`. The context on the GRCh38 forward strand is `context`, reverse-complemented when `reverse`. |
| `chm13_strand`, `chm13_ref`, `chm13_alt` (SNV table only) | `annotate_mut_main` (§9) | `chm13_fasta` and the CHM13 chain | The same on T2T-CHM13. |
| `population_ID`, `population_allele`, `population_AF`, `population_AC` | `annotate_mut_main` (§9) | `population_vcf` and the GRCh38 chain | The record of the population VCF (gnomAD, or gnomAD and ToMMo merged) at `GRCh38_pos` whose alleles are `GRCh38_ref` > `GRCh38_alt`: its `ID`, `REF>ALT`, `AF` and `AC` (`AC` is `-` when the VCF has none). An SNV lifted without a strand is looked up as `Ref` > `Alt` and as its reverse complement. All `-` when nothing matches, the call is not lifted, or the resource is not configured. |
| `reversion` | `annotate_mut_main` (§9) | always | `True` when the tumor shows the reference allele where the normal carries a germline variant: `GRCh38_ref` equals `GRCh38_alt` on a `Match`, or likewise on CHM13. Such a call is a reversion of a germline variant rather than a somatic mutation, and it fails `filter_pass`. `False` otherwise, including for a call lifted to neither reference. |
| `population_mask` | `annotate_mut_final` (§9) | `population_vcf` | `True` when the call lies in a window dense in common population variants: by default 10 or more consecutive SNVs with `population_AF` of 0.01 or more within 1 Mb on the contig (config `population_mask`). The windows are built from the SNV table and applied to the SNV and INDEL tables of the same tumor / tool / seqtype. Such a run is germline differences called as somatic where the normal has lost a haplotype. `False` without the resource. |
| `cluster_id` | `annotate_mut_final` (§9) | `censat_bed`, `run_cluster_triage` | `C0001`, `C0002`, ... : the satellite SNV cluster the call belongs to (SNV table on HiFi only); `-` otherwise, and always `-` in the INDEL table and on ONT. |
| `cluster_triage` | `annotate_mut_final` (§9) | `censat_bed`, `run_cluster_triage` | The verdict of that cluster from its local assembly: `1_SV_NEAR` (an SV within 2 kb of the cluster explains it), `2_NO_SV_NO_SNV` (the local assembly reproduces none of the substitutions), `0_UNCOVERED` (no reliable placement covers the cluster), or `3_NO_SV_SNV` (the assembly reproduces the substitutions: a real-mutation candidate). `-` when the call is in no cluster. |
| `filter_pass` | `annotate_mut_main` + `annotate_mut_final` (§9) | always | `True` when the call passes every filter: `misassembly` is not `True` (`mutation_filter.exclude_misassembly`, on by default), `Kmer_ratio` is at least `min_kmer_ratio` of the seqtype (HiFi 0.8, ONT 0.6), `VAF` is at least 0.05, `Depth` is at least 10, `VAF` times `Depth` exceeds 3, `rmsk_class` is not `Simple_repeat`, `centromere` is `-` (only with `mutation_filter.exclude_centromere`), every `population_AF` is below 0.001, `reversion` is not `True`, `population_mask` is `False`, and `cluster_triage` is not `1_SV_NEAR`, `2_NO_SV_NO_SNV` or `0_UNCOVERED`. The thresholds are the config keys `mutation_filter` and `min_kmer_ratio`. A non-numeric `Kmer_ratio`, `VAF` or `Depth` fails. |

## Where to look when something goes wrong

- Per-rule logs: `<output-dir>/logs/<module>/<sample>_<...>.log`, where the tool's own stdout/stderr goes.
- Per-rule benchmarks: `<output-dir>/benchmarks/<module>/...` (wall time and peak RSS), useful when a rule is being OOM-killed.
- Snakemake driver log: `<output-dir>/.snakemake/log/`.
- Cluster job stderr/stdout: wherever your profile's `cluster_logpath` points (`logs/slurm/<rule>/<jobid>.{out,err}` with the default SLURM template). The driver job's own log goes to `log/` next to the runner script.
- Validation errors from `config.yaml` / the sample sheet: the messages come from the schemas in `PRCGAP/workflow/schemas/`.
- Rules failing with "no such file" inside a container almost always mean a missing bind mount; see [Usage → `--singularity-bind`](./Usage.md#bind-mounts).

For the practical command sequence and a worked example, see [Example](./Example.md).
