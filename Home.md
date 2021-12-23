NiemaGraphGen (NGG) is a collection of efficient C++ implementations of graph generators for use in sampling contact networks in global-scale pandemic simulations. Importantly, NGG avoids actually storing the graph in memory and instead is intended to be used in a data streaming pipeline.

## Cookbook
In bash, run a NiemaGraphGen (FAVITES Output Format) executable, and save the output file.

```bash
ngg_complete 5 > complete_n5.tsv
```

In bash, run a NiemaGraphGen (FAVITES Output Format) executable, and gzip-compress and save the output file.

```bash
ngg_complete 5 | gzip > complete_n5.tsv.gz
```

In bash, run a NiemaGraphGen (Compact Output Format) executable, and save the output file.

```bash
ngg_complete 5 > complete_n5.ngg
```

In bash, run a NiemaGraphGen (Compact Output Format) executable, and gzip-compress and save the output file.

```bash
ngg_complete 5 | gzip > complete_n5.ngg.gz
```

In Python, load a contact network (FAVITES Output Format) into NetworkX.

```python
from networkx import Graph
g = Graph()
with open("complete_n5.tsv") as f:
    for line in f:
        if line.startswith("NODE"):
            g.add_node(line.split('\t')[1].strip())
        else:
            u, v = line.split('\t')[1:3]
            g.add_edge(u.strip(), v.strip())
```