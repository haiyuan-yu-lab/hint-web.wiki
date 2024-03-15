# Pre-processing

The HINT-web script that loads raw files into a working database requires the following data:

* a directory that includes interaction files as created by the HINT pipeline (see [naming](#interaction-file-naming) and [format](#hint-interaction-file-format))
* A tissue metadata file (see [format](#hint-tissue-file-format))
* a [psi-mi](https://github.com/HUPO-PSI/psi-mi-CV) ontology file (in OBO format)
* A copy of the [Controlled vocabulary of species](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/docs/speclist.txt) from UniprotKB.

## Interaction file naming

HINT will generate files with the following structure in the file name `<Organism Name>_<evidence type>_<quality>.txt`, for example:
```bash
.
├── HomoSapiens
│   ├── HomoSapiens_binary_all.txt
│   ├── HomoSapiens_binary_hq.txt
│   ├── HomoSapiens_both_all.txt
│   ├── HomoSapiens_both_hq.txt
│   ├── HomoSapiens_cocomp_all.txt
│   └── HomoSapiens_cocomp_hq.txt
└── MusMusculus
    ├── MusMusculus_binary_all.txt
    ├── MusMusculus_binary_hq.txt
    ├── MusMusculus_both_all.txt
    ├── MusMusculus_both_hq.txt
    ├── MusMusculus_cocomp_all.txt
    └── MusMusculus_cocomp_hq.txt
```

The loading script will __ONLY__ handle files with `all` as the quality and `binary` or `cocomp` as the evidence type. Make sure your files follow this naming convention, as the loading script will __IGNORE__ files such as `MusMusculus_binary_hq.txt` or `MusMusculus_both_all.txt`. You should __NOT__ delete these files however, as they will be listed as downloadable files.

## Step by step parsing and preparation

Here, we assume you have already started the containers and applied the migrations. If you're updating the database, be sure to read [how to rotate the HINT-web version]() before proceeding with the data loading steps below.

1. Pre-parse the species names (`speclist.txt` downloaded from UniprotKB) needs to be translated into TSV format, and we provide a parser for this, simply run:
```bash
python utilities/parse_speclist.py -i speclist.txt -o speclist.tsv
```
2. Run the `load_data` command from Django, inside the `hint` service container. Be sure to ensure the interaction files are [appropriately named](#interaction-file-naming) __before__ running the following command:
```bash
python manage.py load_data 2024 \
                           03 \
                           /home/app/data/interactions/ \
                           /home/app/data/psi-mi.obo \
                           /home/app/data/proteins-meta.txt \
                           /home/app/data/speclist.tsv \
                           /home/app/data/tissue-meta.txt
```
> Note that in your case the paths ato the files above may be different, and you need to take care of ensuring the data sources are bind mounted to the service, or are available in a named volume inside the Docker container. Also, the first two arguments are `<year>` and `<month>`, and they must not exist, or the script will fail. If you put a `year-month` combination that is previous to existing files in the raw files directory, all "newer" versions will be ignored in the Download pages.
3. Run the `update_pubmed` command from Django, inside the `hint` service container:
```bash
python manage.py update_pubmed
```
4. Finally, process the downloadable files by running `bake_downloadable_content` command, also inside the `hint` service container:
```bash
python manage.py bake_downloadable_content
```

## File formats

### HINT interaction file format

The HINT pipeline produces text files with the following format (TSV):

```tsv
Uniprot_A       Uniprot_B       Gene_A  Gene_B  pmid:method:quality
A0A024R0L9      Q93062-3                        32296183:0397:HT|32296183:1112:HT|32296183:1356:HT
A0A024R0L9      Q96IW2          SHD     25814554:1356:HT|25814554:0397:HT
A0A024R1L7      O43933          PEX1    32814053:1356:HT|32814053:0397:HT|32814053:0398:HT
A0A024R1L7      O60333          KIF1B   32814053:1356:HT|32814053:0397:HT|32814053:0398:HT
A0A024R1L7      O76024          WFS1    32814053:1356:HT|32814053:0397:HT|32814053:0398:HT
A0A024R1L7      P04792          HSPB1   32814053:1356:HT|32814053:0397:HT|32814053:0398:HT
A0A024R1L7      Q9Y3C5          RNF11   32814053:1356:HT|32814053:0397:HT|32814053:0398:HT
A0A024R275      Q9NXG0-2                        32296183:0397:HT|32296183:1112:HT|32296183:1356:HT
A0A024R493      Q07283          TCHH    17353931:0006:LC
```

### HINT tissue file format

The tissue information is a text file with the following format (TSV):

```tsv
tissue name     description
neuron  brain tissue
bone  bone tissue
.
.
.
```
