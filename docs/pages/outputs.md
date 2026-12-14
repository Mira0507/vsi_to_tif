# Output files

Once you complete the run, the output directory will contain the following 
output files:

```bash
# From the output directory
$ tree
.
├── noperm
│   ├── conversion_all.html
│   ├── conversion_separated_c0.html
│   ├── conversion_separated_c1.html
│   ├── conversion_separated_c2.html
│   ├── conversion_separated_c3.html
│   ├── conversion_separated_c4.html
│   ├── converted.ome.c0.tif
│   ├── converted.ome.c1.tif
│   ├── converted.ome.c2.tif
│   ├── converted.ome.c3.tif
│   ├── converted.ome.c4.tif
│   ├── converted.ome.tif
│   ├── input_metadata_all.txt
│   ├── input_metadata_c0.txt
│   ├── input_metadata_c1.txt
│   ├── input_metadata_c2.txt
│   ├── input_metadata_c3.txt
│   ├── input_metadata_c4.txt
│   ├── output_metadata_all.txt
│   ├── output_metadata_c0.txt
│   ├── output_metadata_c1.txt
│   ├── output_metadata_c2.txt
│   ├── output_metadata_c3.txt
│   └── output_metadata_c4.txt
└── perm
    ├── conversion_all.html
    ├── conversion_separated_c0.html
    ├── conversion_separated_c1.html
    ├── conversion_separated_c2.html
    ├── conversion_separated_c3.html
    ├── conversion_separated_c4.html
    ├── converted.ome.c0.tif
    ├── converted.ome.c1.tif
    ├── converted.ome.c2.tif
    ├── converted.ome.c3.tif
    ├── converted.ome.c4.tif
    ├── converted.ome.tif
    ├── input_metadata_all.txt
    ├── input_metadata_c0.txt
    ├── input_metadata_c1.txt
    ├── input_metadata_c2.txt
    ├── input_metadata_c3.txt
    ├── input_metadata_c4.txt
    ├── output_metadata_all.txt
    ├── output_metadata_c0.txt
    ├── output_metadata_c1.txt
    ├── output_metadata_c2.txt
    ├── output_metadata_c3.txt
    └── output_metadata_c4.txt

2 directories, 48 files
```

- `converted.ome.tif`: output converted OME-TIFF file, all channels
- `converted.ome.<channel>.tif`: output converted OME-TIFF file, individual channels
- `conversion_all.html`: summary of image conversion process, all channels
- `conversion_separated_c<index>.html`: summary of image conversion process, individual channels
- `input_metadata_all.txt` and `input_metadata_<channel>.txt`: metadata of input `vsi` image
- `output_metadata_all.txt`: metadata of output OME-TIFF image, all channels
- `output_metadata_<channel>.txt`: metadata of output OME-TIFF image, individual channels

## Further steps

Converted images can be loaded as a NumPy array in Python for further 
image analyses.

```python
# Load required packages
import dask.array as da
from dask_image.imread import imread as dask_imread

# Read image lazily using dask
img_array = dask_imread(input_image)
```
