NiemaGraphGen (NGG) is a collection of efficient C++ implementations of graph generators for use in sampling contact networks in global-scale pandemic simulations. Importantly, NGG avoids actually storing the graph in memory and instead is intended to be used in a data streaming pipeline.

## Cookbook
Run a NiemaGraphGen (FAVITES Output Format) executable, and save the output file.

```bash
ngg_complete 5 > complete_n5.tsv
```

Run a NiemaGraphGen (FAVITES Output Format) executable, and gzip-compress and save the output file.

```bash
ngg_complete 5 | gzip > complete_n5.tsv.gz
```

Run a NiemaGraphGen (Compact Output Format) executable, and save the output file.

```bash
ngg_complete 5 > complete_n5.ngg
```

Run a NiemaGraphGen (Compact Output Format) executable, and gzip-compress and save the output file.

```bash
ngg_complete 5 | gzip > complete_n5.ngg.gz
```