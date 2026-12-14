# Run locally

Run the Snakemake workflow directly on a local computer. The workflow is defined in `snakemake/Snakefile`.

## Package installation

Packages were installed using the [Conda](https://docs.conda.io/en/latest/) package manager.
For more detailed information about packages and versions, refer to 
the `env.archived.yaml` file.

## Prepare the run

1. Keep the VSI file and the accompanying microscope files in their original directory structure.
2. List each scan in `snakemake/config/sampletable.txt` with its unique sample name and input path.
3. Set the environment, sample table, output directory, series, pyramid option, and channels in `snakemake/config/config.yaml`.

See [Inputs and configuration](configuration.md) for the sample table and scanner directory examples. Each sample produces an OME-TIFF for the selected series and one for each configured channel. See [Output files](outputs.md).
