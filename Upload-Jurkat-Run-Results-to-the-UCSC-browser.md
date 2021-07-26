## Upload Jurkat Run Results to the UCSC browser.

Using the **`4`** files [`downloaded from the Lifebit CloudOS Jurkat Run`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Download-Lifebit-CloudOS-Jurkat-Run-Results):

* **`jurkat/reference/gencode_shaded.bed12`**
* **`jurkat/hybrid/jurkat_high_confidence_ucsc_multiregion.bed`**
* **`jurkat/hybrid/peptide/jurkat_hybrid_shaded_peptides.bed12`**
* **`jurkat/hybrid/protein/jurkat_hybrid_shaded_protein_class.bed12`**

we now upload those files to the UCSC Browser.

### Navigate to [`UCSC Genome Browser`](https://genome.ucsc.edu/)

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Genome_Browser.png" width=750>

First we navigate to the [`UCSC Genome Browser`](https://genome.ucsc.edu/).   

### Select [`My Data/Custom Tracks`](https://genome.ucsc.edu/cgi-bin/hgCustom)

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_NavigateTo_MyData_CustomTracks.png" width=750 height=600>

From the [`UCSC Genome Browser`](https://genome.ucsc.edu/) landing page we navigate to the [`My Data/Custom Tracks`](https://genome.ucsc.edu/cgi-bin/hgCustom)

### Upload the custom **`gencode_shaded.bed12`**

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Custom_Track_gencode_shaded.bed12.gif" width=750>

The gif shows how to navigate and upload the **`gencode_shaded.bed12`** file using the following steps:

Select **`choose file`**, browse to the Jurkat Run Results downloaded **`gencode_shaded.bed12`** file and select **`Submit`**

### Upload the **`jurkat_peptides_shaded.bed12`**

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Custom_Track_jurkat_hybrid_shaded_peptides.bed12.gif" width=750>

The gif shows how to navigate and upload the **`jurkat_peptides_shaded.bed12`** file using the following steps:

Select **`choose file`**, browse to the Jurkat Run Results downloaded **`jurkat_peptides_shaded.bed12`** file and select **`Submit`**

### Upload the **`jurkat_shaded_protein_class.bed12`**

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Custom_Track_jurkat_hybrid_shaded_peptides.bed12.gif" width=750>

The gif shows how to navigate and upload the **`jurkat_shaded_protein_class.bed12`** file using the following steps:

Select **`choose file`**, browse to the Jurkat Run Results downloaded **`jurkat_shaded_protein_class.bed12`** file and select **`Submit`**

### Configure the **`jurkat_high_confidence_ucsc_multiregion.bed`**

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Genome_Browser_Navigate_to_Multiregion.gif" width=750>

Navigate to the UCSC Genome Browser and select **`multi-region`**.

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Genome_Browser_Use_TextEdit_Copy_Paste_Multiregion_Bed.gif" width=750>

Using on a MacBook the **`TextEdit`** application.  Open the **`jurkat_high_confidence_ucsc_multiregion.bed`** file.  Select the entire contents of the file and **`Copy`** from the **`TextEdit`** application and then **`Paste`** into the **`multi-region`** window of the **`UCSC Genome Browser`**.  

### Clean up Display

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Genome_Browser_Minimizing_All_Views.gif" width=750>

The files provided replace the standard reference and provide the sample-matched reference for exploring genes.   To use the custom tracks loaded, we hide from view the other reference materials.    

Sometimes after restarting your session, there still may be the need to **`hide`** standard references.

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/UCSC_Genome_Browser_Cleanup_Display.gif" width=750>

### **`Finish Upload Jurkat Run Results to the UCSC browser`**

Now that the UCSC Browser contains our **`3`** files and our **`jurkat_high_confidence_ucsc_multiregion.bed`** we now can proceed to reproduce **`Figure 4d, 4e and 4f`** proceed to [`Reproduce Figure 4d`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Reproduce-Figure-4d), [`Reproduce Figure 4e`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Reproduce-Figure-4e) and/or [`Reproduce Figure 4f`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Reproduce-Figure-4f)

