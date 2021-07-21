## Visualization of tracks using [UCSC Genome Browser](https://genome.ucsc.edu/)

<details>
<summary><b>Purpose</b></summary>
This is a guide on how to upload data to the UCSC Genome Browser in order to view PacBio protein and peptide data in a visually appealing manner

![Example Track Image](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_example_track.png)

**Steps**
* Upload data
* Create multiregion
* Configure settings
* Save session
</details>


<details>
<summary><b>Navigate To Data</b></summary>

* Under ”My Data” tab click “Custom Tracks”

* Click “Browse” to upload file 

![Navigate to data](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_navigate_to_data.png)
</details>


<details>
<summary><b>Add Protein</b></summary>

* Find and select protein isoform bed file to upload

* Click Open

* Click Submit

Location : track_visualization/hybrid/protein/jurkat_hybrid_shaded_protein_class.bed12


![Add Protein Bed](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_add_protein_bed_file.png)
</details>

<details>
<summary><b>Add Peptide</b></summary>

Location : track_visualization/hybrid/peptide/jurkat_hybrid_shaded_peptides.bed12

![Peptide Bed](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_add_peptide.png)

</details>

<details>
<summary><b>Add Reference</summary>

Location : track_visualization/reference/gencode_shaded.bed12

![Reference protein](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_add_reference.png)

</details>

<details>
<summary><b>Add Multiregion</b></summary>

* At the top of the browser click multi-region

* Click button for “Enter custom regions as BED…”

* Open multiregion bed file in text editor

* Select all text and copy

* Paste text into text box

* Click submit

![Multiregion Image](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_multiregion.png)

</details>

<details>
<summary><b>Configuration</b></summary>

* Click “configure” in panel below browser tracks

* **Configure Image**
  * Edit font, text size, etc
  * Click submit

* **Configure tracks**
  * GENCODE : full
  * PacBio protein : full
  * PacBio peptides : pack
  * Click submit

![Configure Image](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_configure.png)

</details>

<details>
<summary><b>Save Session</b></summary>

* Check to make sure in forward direction

* Under “My Data” tab click “My Sessions”

* Save current settings as named session

![Save Session Image](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/docs/docs/images/ucsc_save_session.png)
</details>