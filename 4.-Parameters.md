A typical `pipesnake` command might look like this:
```console
nextflow run ausarg/pipesnake --input samplesheet.csv --outdir <OUTDIR> -profile docker
```
But there are *many* parameters we can change to fit the workflow to our needs. We outline all available parameters in the [parameters-usage](https://github.com/AusARG/pipesnake/blob/main/docs/usage.md) file, but below we highlight a limited number that are most likely to be of broad interest. 

---

| Required Parameter       | Type |  Description  |
|---------------|:---------------:|---------------------|
| --input   | string |   Path to comma-separated file containing information about the samples in the experiment.
| --outdir  | string |   The output directory where the results will be saved. <br/> You ***must*** use absolute paths to storage on Cloud infrastructure. |
| --blat_db   | string | Path to the target sequences FASTA file.|

---

| Optional Parameter       | Type |  Description  |
|---------------|:---------------:|---------------------|
--disable_filter  | boolean | Default is `true`.<br />Disable bbmap filtration process. <br/> When enabled (`--disable_filter false`), the reference genome parameter is required. <br/> Consider the tradeoff between filtering reads (`--disable_filter false`; slow mapping of reads to reference sequences, faster contig assembly) versus not filtering reads (`--disable_filter true`; no read mapping, slower contig assembly).| 
|--reference_genome | string | Path to the filter sequences FASTA file. <br/> Only if `--disable_filter false`.|
| --tree_method  | string | Default is `iqtree`.<br /> The supported options are: `iqtree` or `raxml`. <br/> Both methods should offer qualitatively identical results. | 
| --trim_alignment  | boolean | Default is `false`.<br />Trim initial MAFFT alignments using GBLOCKS. <br/> If `true` there are a number of [additional GBLOCKS parameters](https://github.com/AusARG/pipesnake/blob/main/docs/usage.md) that can be optimized. |
| --batching_size  | integer |  Default is `250`.<br /> Number of alignment files to be processed sequentially in batches <br/> to avoid submitting a large number of jobs when using HPCs. | 
| --trinity_scratch_tmp  | boolean |  Default is `true`.<br /> Trinity generates large number of intermediate files. <br/>This can be an issue for some HPCs that limits the file number for each user.<br/> This option will make trinity writes to the `/tmp` directory on the compute node <br/> then copy the compressed output directory (not the fasta) to the working directory to avoid this issue. |  
|--phylogeny_make_alignments_minsamp|`integer`|Default is `4` <br/>Minimum number of samples to constitute an alignment Some phylogeny building methods rely on a minimum number of samples in an alignment. To estimate bootstraps for a genetree or include a genetree in an ASTRAL analysis, the minimum number of samples is 4. Suggested Usage: 4|
|--make_rgb_kept_tags|`string`|Default is `easy_recip_match,complicated_recip_match` <br/> |
