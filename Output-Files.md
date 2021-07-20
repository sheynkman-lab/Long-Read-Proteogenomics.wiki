Output files are customized based on "name" parameter provided as input. here that parameter will be called "name"

<details>
<summary>reference_tables</summary>
Output directory: outdir/name/reference_tables

| filename | description |
|----------|-------------|
| ensg_gene.tsv | GENCODE gene id to gene name mapping |
| enst_isoname.tsv | GENCODE transcript id to transcript name mapping |
| gene_ensp.tsv | gene name to GENCODE protein id mapping |
| gene_isoname.tsv | gene name and gene isoname mapping |
| gene_lens.tsv | Gene nucleotide length statistics |
| isoname_lens.tsv | Gene isoform length information |
| protein_coding_genes.txt | list of protein coding genes determined by GENCODE |


</details>

<details>
<summary>gencode_db</summary>
Output directory: outdir/name/gencode_db

| filename | description |
|----------|-------------|
| gencode_isoname_cluster.tsv | information of GENCODE isonames that create the same proteins. Reference isoname and clustered isonames provided |
| gencode_protein.fasta | protein sequence of GENCODE isonames, reference isonames only|

</details>

<details>
<summary>isoseq3</summary>
Output directory: outdir/name/isoseq3

| filename | description |
|----------|-------------|
| name.collapsed.abundance.txt | - |
| name.collapsed.fasta | - |
| name.collapsed.gff | - |
| name.collapsed.report.json | - |
| name.demult.lima.summary | - |
| name.flnc.bam | - |
| name.flnc.bam.pbi | - |
| name.flnc.filter_summary.json | - |
</details>

<details>
<summary>star_index</summary>
Output directory: outdir/name/star_index

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>star</summary>
Output directory: outdir/name/star

| filename | description |
|----------|-------------|
| name | - |

</details>


<details>
<summary>sqanti3</summary>
Output directory: outdir/name/sqanti3

| filename | description |
|----------|-------------|
| name_classification.txt | - |
| name_corrected.fasta | - |
| name_corrected.gtf | - |
| name_junctions.txt | - |
| name_sqanti_report.pdf | - |
| name.params.txt | - |

</details>

<details>
<summary>sqanti3-filtered</summary>
Output directory: outdir/name/sqanti3-filtered

| filename | description |
|----------|-------------|
| filtered_name_classification.tsv | SQANTI classification filtered based on protein coding, percent polyA downstream, RTS stage|
| filtered_name_corrected.fasta | SQANTI fasta filtered based on protein coding, percent polyA downstream, RTS stage |
| filtered_name_corrected.gtf | SQANTI gtf filtered based on protein coding, percent polyA downstream, RTS stage |
| name_classification.5degfilter.txt | SQANTI classification for filtered_ criteria and additionally for 5' degregation |
| name_corrected.5degfilter.fasta | SQANTI fasta for filtered_ criteria and additionally for 5' degregation |
| name_corrected.5degfilter.gtf | SQANTI gtf for filtered_ criteria and additionally for 5' degregation |

</details>

<details>
<summary>pacbio_6frm_gene_grouped</summary>
Output directory: outdir/name/pacbio_6frm_gene_grouped

| filename | description |
|----------|-------------|
| name.6frame.fasta | all possible frames (3+, 3-) of PacBio translated |

</details>

<details>
<summary>transcriptome_summary</summary>
Output directory: outdir/name/transcriptome_summary

| filename | description |
|----------|-------------|
| gene_level_tab.tsv | CPM (long-read) and TPM (short-read) info provided on gene level |
| pb_gene.tsv | PacBio to gene mapping |
| sqanti_isoform_info.tsv | simplified SQANTI classification info |

</details>


<details>
<summary>cpat</summary>
Output directory: outdir/name/cpat

| filename | description |
|----------|-------------|
| CPAT_run_info.log | CPAT logging file |
| name_cpat.error | CPAT error / logging info |
| name_cpat.output | CPAT output info |
| name.no_ORF.txt | list of PacBio isoforms that did not produce a valid ORF |
| name.ORF_prob.best.tsv | ORF file, best defined by CPAT |
| name.ORF_prob.tsv | All ORFs found and scored by CPAT |
| name.ORF_seqs.fa | All ORF nucleotide sequences found by CPAT |
| name.r | code run by CPAT to produce ORFs |

</details>

<details>
<summary>orf_calling</summary>
Output directory: outdir/name/orf_calling

| filename | description |
|----------|-------------|
| name_best_orf.tsv | Best ORF for each PacBio accession, as determined by algorithm |

</details>

<details>
<summary>refined_database</summary>
Output directory: outdir/name/refined_database

| filename | description |
|----------|-------------|
| name_orf_refined.fasta | protein sequence of ORFs after collapsing based on transcripts producing same protein sequence |
| name_orf_refined.tsv | ORF info, transcripts producing same protein collapsed |

</details>

<details>
<summary>pacbio_cds</summary>
Output directory: outdir/name/pacbio_cds

| filename | description |
|----------|-------------|
| name_no_transcript_with_cds.gtf | PacBio gtf with CDS info added, transcript line not included |
| name_with_cds.gtf | PacBio gtf with CDS info added |
| make_pacbio_cds.log | logging file |

</details>

<details>
<summary>rename_cds</summary>
Output directory: outdir/name/rename_cds

| filename | description |
|----------|-------------|
| gencode.cds_renamed_exon.gtf | GENCODE gtf file, exons removed and CDS renamed to exon |
| gencode.transcript_exons_only.gtf | GENCODE gtf file, exons and transcript only |
| jurkakt.cds_renamed_exon.gtf | GENCODE gtf file, exons removed and CDS renamed to exon |
| jurkat.transcript_exons_only.gtf | GENCODE gtf file, exons and transcript only |


</details>

<details>
<summary>sqanti_protein</summary>
Output directory: outdir/name/sqanti_protein

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>protein_classification</summary>
Output directory: outdir/name/protein_classification

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>protein_gene_rename</summary>
Output directory: outdir/name/protein_gene_rename

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>protein_filter</summary>
Output directory: outdir/name/protein_filter

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>hybrid_protein_database</summary>
Output directory: outdir/name/hybrid_protein_database

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>metamorpheus</summary>
<details>
<summary>gencode</summary>
Output directory: outdir/name/metamorpheus/gencode

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>uniprot</summary>
Output directory: outdir/name/metamorpheus/uniprot

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>pacbio</summary>
<details>
<summary>refined</summary>
Output directory: outdir/name/metamorpheus/pacbio/refined

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>filtered</summary>
Output directory: outdir/name/metamorpheus/pacbio/filtered

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>hybrid</summary>
Output directory: outdir/name/metamorpheus/pacbio/hybrid

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>rescue_resolve</summary>
Output directory: outdir/name/metamorpheus/pacbio/rescue_resolve

| filename | description |
|----------|-------------|
| name | - |
</details>
</details>
</details>
<details>
<summary>peptide_analysis</summary>
Output directory: outdir/name/peptide_analysis

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>track_visualization</summary>
<details>
<summary>reference</summary>
Output directory: outdir/name/track_visualization/reference

| filename | description |
|----------|-------------|
| name | - |
</details>
<details>
<summary>refined</summary>
Output directory: outdir/name/track_visualization/refined

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>filtered</summary>
Output directory: outdir/name/track_visualization/filtered

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>hybrid</summary>
Output directory: outdir/name/track_visualization/hybrid

| filename | description |
|----------|-------------|
| name | - |

</details>
</details>

<details>
<summary>accession_mapping</summary>
Output directory: outdir/name/accession_mapping

| filename | description |
|----------|-------------|
| name | - |

</details>

<details>
<summary>protein_group_compare</summary>
Output directory: outdir/name/protein_group_compare

| filename | description |
|----------|-------------|
| name | - |

</details>
<details>
<summary>novel_peptides</summary>
Output directory: outdir/name/novel_peptides

| filename | description |
|----------|-------------|
| name | - |

</details>