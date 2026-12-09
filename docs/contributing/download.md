# Download data

The [data blocks](../introduction/data.md#data-blocks) are copied to your HPC with `rsync` over SSH. The transfer is run
from your HPC.

1. Send us the public SSH key of the HPC account that will run the transfer. We will tell you when it has been added.
2. From that account, run:

```bash
rsync -avP --rsh="ssh \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=10 \
    -o TCPKeepAlive=yes" anonsftp@ui.sci.unican.es::bmedina-CONTINENTAL-BENCH/ ./<download_path>/
```

`<download_path>` is the directory on your HPC where the data will be stored. It receives the mask, the orography, the `train/`
directory (one subdirectory per experiment with all its training blocks) and the `test/` directory, with one directory per
block (`<driver>/<period>/`).

The full transfer is about 555 GB:

| Directory | Size |
|---|---|
| `train/Experiment_A` | 53 GB |
| `train/Experiment_B` | 147 GB |
| `train/Experiment_C` | 144 GB |
| `test` | 212 GB |

To transfer a single experiment, list its training directory, the test blocks, the mask and the orography. For example, for
experiment A (about 265 GB):

```bash
rsync -avPR --rsh="ssh \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=10 \
    -o TCPKeepAlive=yes" \
    anonsftp@ui.sci.unican.es::bmedina-CONTINENTAL-BENCH/./mask_EUR-100_ICTP_RegCM5-0_fx.nc \
    ::bmedina-CONTINENTAL-BENCH/./orog_EUR-12_ICTP_RegCM5-0_fx.nc \
    ::bmedina-CONTINENTAL-BENCH/./train/Experiment_A \
    ::bmedina-CONTINENTAL-BENCH/./test \
    ./<download_path>/
```

`-R` keeps the directory layout under `<download_path>`. For experiment B or C, replace `train/Experiment_A` by
`train/Experiment_B` or `train/Experiment_C`.
