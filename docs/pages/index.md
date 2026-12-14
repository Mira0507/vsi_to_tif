# vsi_to_tif

This repository is designed to convert multiple image files with the `vsi` format to 
[OME-TIFF](https://docs.openmicroscopy.org/ome-model/5.6.3/ome-tiff/) in parallel using 
[Snakemake](https://snakemake.readthedocs.io/en/stable). Each input produces one 
multi-channel OME-TIFF for the selected series plus one OME-TIFF for each configured 
channel.

Run the workflow directly on a local computer using the [local quickstart](quickstart.md).
For cluster execution, follow the [NIH Biowulf guide](biowulf.md).
Both routes use the same sample table and conversion settings.

The `vsi` image files generated 
by Olympus microscopes (e.g. [Olympus VS200 scanner](https://www.olympus-global.com/news/2019/nr01430.html))
have limited compatibility with image processing tools. Converting individual `vsi` 
images using [Fiji](https://imagej.net/software/fiji/) with 
[Bio-Formats](https://bio-formats.readthedocs.io/en/v8.3.0/about/index.html) or 
[QuPath](https://qupath.github.io/) has been a common solution with substantial effort and time, 
depending on the input load. 

The current pipeline reduces time and energy by leveraging 
[`bftools`](https://bio-formats.readthedocs.io/en/v8.3.0/users/comlinetools/index.html), 
a collection of command-line tools provided by 
the Bio-Formats library.
Refer to the following documentation about commands used in the current 
workflow:

- [`showinf`](https://bio-formats.readthedocs.io/en/v8.3.0/users/comlinetools/display.html)
- [`bfconvert`](https://bio-formats.readthedocs.io/en/v8.3.0/users/comlinetools/conversion.html)

## Scripts

```bash
$ tree snakemake
snakemake
├── config
│   ├── config.yaml
│   └── sampletable.txt
├── conversion_all.Rmd
├── conversion_separated.Rmd
├── Snakefile
└── WRAPPER_SLURM
```

- `snakemake/Snakefile`: Running Snakemake pipeline to convert `vsi` to `tif`
- `snakemake/config/config.yaml`: Configuring Snakemake
- `snakemake/WRAPPER_SLURM`: Optionally enabling Snakemake to run on a cluster. 
See the [NIH Biowulf guide](biowulf.md) for profile setup and submission.
- `snakemake/config/sampletable.txt`: 
Specifying sample names and corresponding input image paths
- `snakemake/conversion_all.Rmd`: 
Wrapper script running `bftools` for all-channel conversion
- `snakemake/conversion_separated.Rmd`: 
Wrapper script running `bftools` for per-channel conversion
