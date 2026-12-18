# PubCaseFinder-RDF

PubCaseFinder-RDF collects open-source disease, phenotype, and gene resources and
converts them into RDF Turtle files for loading into the PubCaseFinder Virtuoso
database.

## How It Works

The build has two stages.

1. Optional data download

   The Python workflow downloads the following resources when the corresponding
   `*_url` and `*_path` values are configured in scripts/config.ini.
   Each `*_path` value is interpreted relative to the scripts directory.

   | Config key | Official source |
   | --- | --- |
   | `ncbi_gene_info_url` | https://ftp.ncbi.nlm.nih.gov/gene/DATA/GENE_INFO/Mammalia/Homo_sapiens.gene_info.gz |
   | `omim_mim2gene_data_url` | https://www.omim.org/static/omim/data/mim2gene.txt |
   | `medgen_mim2gene_url` | https://ftp.ncbi.nlm.nih.gov/gene/DATA/mim2gene_medgen |
   | `medgen_omim_hpo_url` | https://ftp.ncbi.nlm.nih.gov/pub/medgen/MedGen_HPO_OMIM_Mapping.txt.gz |
   | `orphanet_product4_url` | https://github.com/Orphanet/Orphadata_aggregated/raw/refs/heads/master/Rare%20diseases%20with%20associated%20phenotypes/en_product4.xml |
   | `orphanet_product6_url` | https://github.com/Orphanet/Orphadata_aggregated/raw/refs/heads/master/Genes%20associated%20with%20rare%20diseases/en_product6.xml |
   | `mondo_owl_url` | https://purl.obolibrary.org/obo/mondo/mondo-international.owl |
   | `gencc_submissions_url` | https://thegencc.org/download/action/submissions-export-tsv |
   | `panelsearch_manual_url` | https://dev-pubcasefinder.dbcls.jp/sparqlist/api/pcf_rdf_nando_gene_association |
   | `hpo_phenotype_url` | http://purl.obolibrary.org/obo/hp/phenotype.hpoa |
   | `hpo_inheritance_url` | http://purl.obolibrary.org/obo/hp.owl |
   | `hpo_japanese_url` | https://github.com/ogishima/HPO-Japanese/raw/refs/heads/master/HPO-japanese.alpha.21Jul2023.tsv |
   | `kegg_disease_source_url` | https://www.genome.jp/ftp/kegg/medicus/disease/disease |
   | `genereviews_omim_url` | https://ftp.ncbi.nlm.nih.gov/pub/GeneReviews/NBKid_shortname_OMIM.txt |

   :warning: Data without a configured `*_url` must be prepared manually and
   placed at the path configured in `scripts/config.ini`. 

2. RDF conversion

   `scripts/main.py` runs the RDF build steps in this order.

   | Step | Purpose | Output |
   | --- | --- | --- |
   | `NCBIGeneSummaryHelper` | Generates the NCBI gene summary cache. This only runs when the NCBI `datasets` and `dataformat` tool paths are configured. | `gene_summary.tsv.gz` |
   | `NCBIHGNCGeneCatalog` | Generates the NCBI/HGNC gene catalog. | `all_gene.ttl` |
   | `DiseaseMetadataOMIM` | Generates OMIM disease metadata RDF. | `OMIM.ttl` |
   | `DiseaseMetadataORDO` | Generates Orphanet disease metadata RDF. | `Orphanet.ttl` |
   | `DiseasePhenotypeOMIM` | Generates OMIM disease-phenotype RDF. | `OMIM_HP_Association.ttl` |
   | `DiseasePhenotypeORDO` | Generates Orphanet disease-phenotype RDF. | `Orphanet_HP_Association.ttl` |
   | `DiseaseGeneOMIM` | Generates OMIM disease-gene RDF. | `OMIM_Gene_Association.ttl` |
   | `DiseaseGeneORDO` | Generates Orphanet disease-gene RDF. | `Orphanet_Gene_Association.ttl` |
   | `DiseaseGeneMONDO` | Generates MONDO disease-gene RDF. | `MONDO_Gene_Association.ttl` |
   | `DiseaseGeneNANDO` | Generates NANDO disease-gene RDF. | `NANDO_Gene_Association.ttl` |
   | `DiseaseGeneGenCC` | Generates GenCC disease-gene RDF. | `GenCC_Gene_Association.ttl` |
   | `HP_ja` | Generates Japanese HPO label RDF. | `HPO_ja.ttl` |

## Input Data

The Docker workflow expects source files under `data/source` by default. The
default config values point to a dated or `latest` layout such as
`data/source/NCBIGene/latest/Homo_sapiens.gene_info.gz`. If your files are in a
different layout, set the corresponding `*_path` value in `scripts/config.ini`.

Common local source files include:

| Config key | Default file | Notes |
| --- | --- | --- |
| `ncbi_gene_summary_path` | `gene_summary.tsv.gz` | Generated only when `ncbi_gene_datasets_path` and `ncbi_gene_dataformat_path` are configured. Otherwise, prepare it locally. |
| `panelsearch_association_path` | `nando_gene_association.txt` | PanelSearch disease-gene association data. |
| `hpo_inheritance_ja_path` | `HPO_Inheritance_en_jp.txt` | Seed Japanese translation map for HPO inheritance terms. The build reads and updates this file. |
| `kegg_disease_source_path` | `disease` | Raw KEGG MEDICUS disease data. When present, the build uses it to generate `KEGG_disease.tsv`. |
| `kegg_disease_path` | `KEGG_disease.tsv` | Generated OMIM-to-KEGG disease map used by disease metadata RDF. |

## Usage

1. Clone the repository.

   ```bash
   git clone https://github.com/PubCaseFinder/pubcasefinder-rdf.git
   cd pubcasefinder-rdf
   ```

2. Build the container image.

   ```bash
   docker compose build
   ```

3. Create and edit `scripts/config.ini`.

   ```bash
   cp scripts/config.ini.template scripts/config.ini
   vi scripts/config.ini
   ```

   If you already have the source files locally, leave the matching `*_url`
   values empty and set the `*_path` values as needed. If you want the workflow
   to download a supported resource, set both its `*_url` and output `*_path`.

   The main configurable values are:

   ```ini
   ncbi_gene_info_path=
   ncbi_gene_summary_path=
   ncbi_gene_datasets_path=
   ncbi_gene_dataformat_path=
   ncbi_gene_info_url=
   omim_mim2gene_data_path=
   omim_mim2gene_data_url=
   medgen_mim2gene_path=
   medgen_mim2gene_url=
   medgen_omim_hpo_path=
   medgen_omim_hpo_url=
   orphanet_product4_path=
   orphanet_product4_url=
   orphanet_product6_path=
   orphanet_product6_url=
   mondo_owl_path=
   mondo_owl_url=
   gencc_submissions_path=
   gencc_submissions_url=
   panelsearch_association_path=
   panelsearch_manual_path=
   panelsearch_manual_url=
   hpo_phenotype_path=
   hpo_phenotype_url=
   hpo_inheritance_ja_path=
   hpo_inheritance_url=
   hpo_inheritance_path=
   hpo_japanese_path=
   hpo_japanese_url=
   kegg_disease_path=
   kegg_disease_source_path=
   kegg_disease_source_url=
   genereviews_omim_path=
   genereviews_omim_url=
   rdf_output_dir=
   ```

4. Create and edit `.env`.

   ```bash
   cp template.env .env
   vi .env
   ```

   `DATA_SOURCE_DIRECTORY` is mounted as `/data/source` in the container, and
   `RDF_DATA_DIRECTORY` is mounted as `/data/rdf`.

5. Prepare any local-only source files, such as `nando_gene_association.txt` and `HPO_Inheritance_en_jp.txt`.

6. Run the full RDF build.

   ```bash
   docker compose run --rm rdf_create_tools python main.py
   ```

   The full build usually takes about 20 minutes. New Turtle files are written
   to the directory configured by `rdf_output_dir`; with the default Docker
   layout, this is the host directory configured by `RDF_DATA_DIRECTORY`.

## Running Individual Steps

Data download and RDF conversion modules can also be run individually.

```bash
# docker compose run --rm rdf_create_tools uv run python3 -m package.<module_name>
docker compose run --rm rdf_create_tools python -m package.disease_gene_nando
```

Useful module names include:

```text
package.get_data_helper
package.ncbi_hgnc_gene_catalog
package.disease_metadata_omim
package.disease_metadata_ordo
package.disease_phenotype_omim
package.disease_phenotype_ordo
package.disease_gene_omim
package.disease_gene_ordo
package.disease_gene_mondo
package.disease_gene_nando
package.disease_gene_gencc
package.hp_ja
```

### Rebuilding Orphanet and MONDO gene associations

Both steps read `en_product6.xml` and accept `Gene/Smb` (December 2026)
and the older `Gene/Symbol`. If no Orphanet gene associations map to NCBI
Gene IDs, the step fails before writing its output. Check the XML and NCBI
gene inputs before retrying.

After updating the parser, rebuild the image and run both steps with the
same source files. These commands do not download data or update Virtuoso.

```bash
docker compose build rdf_create_tools
docker compose run --rm rdf_create_tools python -m package.disease_gene_ordo
docker compose run --rm rdf_create_tools python -m package.disease_gene_mondo
```

## Validating RDF in Virtuoso

### Rebuilding Disease-Phenotype Associations

The HPOA loader excludes individual records with `qualifier=NOT` or zero
frequency (`0/N` with a positive denominator, `0%`, or `HP:0040285`) before
deduplicating disease-HPO pairs. An unspecified frequency is not zero. A pair
with an independent positive record is retained; other associations for the
same disease or gene are not removed. Unsupported qualifiers or malformed
frequencies on non-negated records stop the build instead of silently becoming
positive associations.

HPOA determines which associations are emitted. Orphanet product 4 enriches
retained associations with frequency; it does not create additional pairs.
When duplicate product-4 records contain both excluded and positive frequency
categories, the positive category is used. If product 4 only reports
`Excluded (0%)` for a retained HPOA positive pair, the build logs the conflict
and omits that frequency rather than deleting the positive association or
marking it as excluded. Review such conflicts against the source versions.

To regenerate only the two affected files, set `hpo_phenotype_path`,
`orphanet_product4_path`, and `rdf_output_dir` in `scripts/config.ini`, then run
from the repository root:

```bash
docker compose build rdf_create_tools
docker compose run --rm rdf_create_tools python -m package.disease_phenotype_omim
docker compose run --rm rdf_create_tools python -m package.disease_phenotype_ordo
```

The outputs are `OMIM_HP_Association.ttl` and `Orphanet_HP_Association.ttl`
under `rdf_output_dir`. Use recorded versions of both source files. There is
no need to rebuild unrelated RDF outputs for this correction.

Validate the outputs in a separate database before deployment. Replacing TTL
files on disk does not change an already loaded database. Replace the old
association data in every serving RDF store, including the RDF Portal copy,
rather than appending the new triples. The per-file graph example below is
only applicable when each file has its own graph. If deployment combines all
files into one graph, do not clear that graph and reload only these two files;
rebuild the combined graph from the full RDF set with these two files replaced.
Refresh affected query caches and check whether derived ranking data needs
rebuilding. Temporary SPARQList exclusion filters are unnecessary once all
relevant serving stores use the corrected associations.

Run the regression suite using the locked dependencies:

```bash
cd scripts
uv sync --frozen
uv run --frozen python -X utf8 -m pytest test
```

### Disposable Test Database

You can load the generated Turtle files into a disposable Virtuoso container for
local checks. The example below loads each `xxx.ttl` file into the graph
`https://pubcasefinder.dbcls.jp/rdf/xxx`.

1. Create a loader script.

   ```bash
   cat << 'EOF' > load_rdf.sh
   #!/usr/bin/env bash
   set -euo pipefail

   for ttl_path in /usr/share/proj/*.ttl; do
       [ -e "$ttl_path" ] || continue

       file_name="$(basename "$ttl_path" .ttl)"
       graph_name="https://pubcasefinder.dbcls.jp/rdf/${file_name}"

       isql 1111 dba dba exec="DELETE FROM DB.DBA.LOAD_LIST WHERE ll_graph = '${graph_name}';"
       isql 1111 dba dba exec="log_enable(2,1); SPARQL CLEAR GRAPH <${graph_name}>;"
       isql 1111 dba dba exec="log_enable(2,1); ld_dir_all('/usr/share/proj', '${file_name}.ttl', '${graph_name}');"
       isql 1111 dba dba exec="rdf_loader_run();"
       isql 1111 dba dba exec="checkpoint;"
   done
   EOF
   ```

2. Start Virtuoso.

   ```bash
   docker run \
       --detach \
       --name test-virtuoso \
       --interactive \
       --tty \
       --env DBA_PASSWORD=dba \
       --publish 8000:8890 \
       --volume ./data/rdf:/usr/share/proj \
       --volume ./load_rdf.sh:/load_rdf.sh \
       openlink/virtuoso-opensource-7:7.2.12
   ```

   If your generated RDF files are not under `./data/rdf`, change the first
   volume path to the directory that contains them.

3. Load the RDF files.

   Virtuoso may reject commands immediately after the container starts. If that
   happens, wait 30 to 60 seconds and run the command again.

   ```bash
   docker exec -it test-virtuoso /bin/bash /load_rdf.sh
   ```

4. Query the data.

   Open `http://localhost:8000/sparql` in a browser. For example, this query
   counts triples by graph.

   ```sparql
   SELECT ?g (COUNT(?s) AS ?c)
   WHERE {
     GRAPH ?g {
       ?s ?p ?o .
     }
   }
   GROUP BY ?g
   ORDER BY DESC(?c)
   ```

5. Clean up.

   ```bash
   docker stop test-virtuoso
   docker rm test-virtuoso
   rm load_rdf.sh
   ```

## Legacy Java Sources

The current workflow is the Docker and Python workflow described above. Older
Java implementations are retained under `scripts/archives` and `scripts/java`
for reference. Those sources require a JDK, not only a JRE, because they must be
compiled before running.

## Contact

- Jae-Moon Shin (shin@dbcls.rois.ac.jp)
