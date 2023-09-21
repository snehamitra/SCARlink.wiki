SCARlink requires preprocessed scRNA-seq (normalized counts) in a Seurat object and scATAC-seq (non-binary tile matrix) in ArchR object. The cell names in both the objects need to be identical. Please refer to the [example notebook](https://github.com/snehamitra/SCARlink_private/blob/main/notebooks/preprocessing_scRNA_scATAC.ipynb) for generating Seurat and ArchR objects.

Run `scarlink_preprocessing` to generate `coasssay_matrix.h5` to use as input to SCARlink.

```
scarlink_processing --scrna scrna_seurat.rds --scatac scatac_archr -o multiome_out
```

#### parameters
The input parameters for `scarlink_processing` are as follows:

-  -h, --help:            show help message and exit
-  --scrna:         Seurat object of scRNA-seq data. The cell names must match the cell names in the scATAC-seq object. **Required.**
-  --scatac:       ArchR object of scATAC-seq data. The cell names must match the cell names in scRNA-seq object. **Required**
-  -o, --outdir: Output directory. The same output directory must be used later to run scarlink and scarlink_tiles. **Required**
-  --window:      Number of bases to consider beyond the gene body both upstream and downstream. Default is 250000. **Optional**
-  -nc, --ncores: Number of cores to parallelize the preprocessing step. Default is 5. **Optional**
-  --scale {median,10k}: scRNA-seq normalization scaling factor. Default is 10k. **Optional**

