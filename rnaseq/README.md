# Potok Nextflow – RNA-Seq (analiza ekspresji różnicowej)

Potok porównuje ekspresję genów *Staphylococcus aureus* RN4220 między mutantem
delecyjnym czynnika transkrypcyjnego SaoC (`mt`) a typem dzikim (`wt`, grupa
referencyjna) na podstawie sparowanych odczytów RNA-Seq (3 repliki na grupę).

## Etapy
| Etap | Narzędzie | Wynik |
|---|---|---|
| 1. Indeks transkryptów | `salmon index` | katalog indeksu |
| 2. QC i filtrowanie odczytów | `fastp` | przefiltrowane FASTQ + raporty HTML/JSON |
| 3. Mapowanie i zliczanie | `salmon quant` | katalog `quant` na replikę |
| 4. Tabela zliczeń | `salmon quantmerge` | `numreads_merged.tsv` |
| 5. Metadane | `quantMetadata` (exec) | `quant_metadata.tsv` |
| 6. Analiza DGE | DESeq2 (`templates/dge.r`) | `dge.tsv` |
| 7. Wykres wulkaniczny | `templates/dgeplot.py` | `dgeplot.png` |

## Struktura
```
rnaseq/
├── main.nf
├── nextflow.config
├── refs/rn.fna          # transkryptom referencyjny
├── reads/               # rn_{wt,mt}_lg_{1,2,3}_R{1,2}.fastq.gz (nie w repo)
├── envs/                # środowiska Conda
└── templates/           # dge.r, dgeplot.py
```

## Uruchomienie
```bash
cd rnaseq
nextflow run main.nf -resume
```

*W trakcie realizacji.*
