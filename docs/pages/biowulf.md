# Run on NIH Biowulf

The pipeline includes an optional Slurm wrapper for NIH Biowulf, `snakemake/WRAPPER_SLURM`. Local and cluster runs use the same sample table and conversion settings.

- List sample names and input VSI paths in `snakemake/config/sampletable.txt`.
- Set the conversion options in `snakemake/config/config.yaml`.

See [Inputs and configuration](configuration.md) for the file formats and [Output files](outputs.md) for the images and reports produced by each run.
