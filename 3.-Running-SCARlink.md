## Running locally
For small data sets with few genes, run SCARlink sequentially on the gene set in the same output directory `multiome_out`, as before, for all the remaining steps. Note that `celltype` needs to be present in either `scrna_seurat.rds` or `scatac_archr`.

```
scarlink -o multiome_out -g hg38 -c celltype
```

#### Running locally without cell type information during training and computing cell type scores afterwards
SCARlink can also be run without providing cell type information using `-c`. In that case SCARlink only computes the gene-level regression model and does not estimate cell-type-specific Shapley values. 

```
scarlink -o multiome_out -g hg38 
```

The cell-type-specific Shapley scores can be computed later on by running `scarlink` with the `-c` parameter. In that case the previously estimated gene-regression models are used.

```
scarlink -o multiome_out -g hg38 -c celltype
```

#### Running locally with different cell type grouping
SCARlink can be run again with a different cell type annotation. For example, more granular annotations. Both `celltype` and `celltype_granular` scores would be retained.

```
scarlink -o multiome_out -g hg38 -c celltype_granular
```

## Running on cluster by parallelizing over gene set
To speed up computation, SCARlink can be run on a cluster in parallel. By default it parallelizes over 100 cores, `-np 100` when `-np` is not provided. 
```bash
scarlink -o multiome_out -g hg38 -c celltype -p $LSB_JOBINDEX
```

## parameters

-  -h, --help: show this help message and exit
-  -o, --outdir: Output directory. Must be the same as the output directory used for scarlink_processing. **Required**
-  -g, --genome: Default genome choices include mm10, hg38, hg19. Alternatively, a GTF file can be provided as input. **Required**
-  -p, --proc: Process id. This should be set to the job index when running in parallel on a cluster. **Optional**
-  -np, --nproc: Number of parallel jobs. Default value is 100 when -p is provided. **Optional**
-  -c, --celltype: Cell type column name. This column should be present in the Seurat/ArchR object provided in `scarlink_processing`. **Optional**
-  --sparsity: Maximum allowed sparsity in gene expression vector to run the regression model. Default is 0.9 meaning there can be at
                        most 90 percent zeros in the gene expression vector. **Optional**
