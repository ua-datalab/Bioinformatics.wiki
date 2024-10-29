## Exploring Tools for Data Analysis and AI Applications in Biosciences and Genomics

<img src="https://raw.githubusercontent.com/ua-datalab/Bioinformatics/main/images/leaf-dna-code.jpg" width=1200>

***
## Fall 2024 Workshop: Bioinformatics & Genomics: From Data Analysis to AI Applications

This workshop provides graduate students in public universities with the necessary skills and tools to analyze biological data using high-performance computing resources.

Participants will acquire hands-on experience with industry-standard command-line tools (CLI) for DNA and RNA sequencing analysis, sequence manipulation and alignment, and pipeline management for automating complex workflows. They will also learn about differential expression analysis for identifying genes with altered expression levels, data visualization techniques for effectively presenting results, and the basics of artificial intelligence (AI) and machine learning (ML) in bioinformatics.

Upon completion of this workshop, graduates will be capable of using these powerful tools and methods to address real-world biological challenges and make significant contributions to bioinformatics research.

**Required Skills**


Skill | Description |
:-- | :--
Basic understanding of biology | This workshop assumes a basic understanding of biological concepts, such as DNA, RNA, genes, and genomes. |
Familiarity with the command line (optional, but helpful) | While not required, familiarity with the command line will help navigate the tools covered in the workshop.|
Enthusiasm for learning new computational skills | A strong interest in learning new computational skills is essential for success in this workshop. |




****

### Workshop Program 

Time: Tuesdays @3PM (for Zoom link/in person information, please sign up at the [U of A Data Science Institute DataLab website](https://datascience.arizona.edu/education/uarizona-data-lab))

All sessions are recorded and uploaded to the [University of Arizona's DataLab YouTube channel](https://www.youtube.com/watch?v=yrrVcYYcyJQ&list=PLohiBOvMMwCv5MJHC4kcb5QyYU_iZrbG3), where you can also find the other DataLab series: [Natural Language Processing (NLP)](https://www.youtube.com/watch?v=u8jtce4JE40&list=PLohiBOvMMwCt0ZobLYsFx3V2oSh08f_W-&pp=iAQB), [Generative AI](https://www.youtube.com/watch?v=IJn9r6pJykw&list=PLohiBOvMMwCtJ7HffroNxWuVK9fg4iquN&pp=iAQB), [NextGen Geospatial](https://www.youtube.com/watch?v=iUSHoGPbKqo&list=PLohiBOvMMwCt1UL1xFPOsvTzsdoRnTzIB&pp=iAQB).

| Date | Title | Topic | Description | Instructors | Material Link/Recording |
| :--: | :-- | :-- | :-- | :-- | :--|
|(09/03) | Exploring Analysis  Platforms and High-Performance Computing Resources for Bioinformatics  | Platforms and high-performance computing resources for bioinformatics ([HPC](https://it.arizona.edu/research-resources)/[CyVerse](https://cyverse.org/)) | Learn about the infrastructure behind bioinformatics analysis - high-performance computing ([HPC](https://hpcdocs.hpc.arizona.edu/)) clusters; [Explore CyVerse](https://learning.cyverse.org/), a user-friendly platform for accessing HPC resources and running bioinformatics analyses.| Michele Cosi / Carlos Lizárraga | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/Platforms-and-High%E2%80%90Performance-Computing-Resources-for-Bioinformatics), [Recording](https://www.youtube.com/watch?v=yrrVcYYcyJQ&list=PLohiBOvMMwCv5MJHC4kcb5QyYU_iZrbG3) |
|(09/10) | Intro to Essential Tools for Every Bioinformatician | CLI Tools for DNA and RNA-seq ([BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi), [SAMtools](https://www.htslib.org/), [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)/[MultiQC](https://multiqc.info/), [STAR](https://bioinformaticshome.com/tools/rna-seq/descriptions/STAR.html#gsc.tab=0)/[TopHat](https://ccb.jhu.edu/software/tophat/index.shtml)/[Bowtie2](https://bowtie-bio.sourceforge.net/bowtie2/index.shtml), [BWA](https://github.com/lh3/bwa), [HISAT2](https://daehwankimlab.github.io/hisat2/), [GATK](https://gatk.broadinstitute.org/hc/en-us), [BUSCO](https://busco.ezlab.org/)) | Master the CLI, a bioinformatics fundamental; Learn essential tools such as BLAST, SAMtools, FastQC/MultiQC, and aligners like STAR, TopHat, Bowtie2, BWA, HISAT2; Become proficient in GATK for variant calling and BUSCO for genome completeness assessment. | Michele Cosi | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/CLI-Tools-for-DNA-and-RNA%E2%80%90seq), [Recording](https://www.youtube.com/watch?v=sriFwjRgaTo) |
| (09/17) | An Introduction to Sequence Manipulation, Alignment, and Assessment for Bioscience Analyses | Sequence manipulation, alignment, and assessment (BLAST, BWA, SAMtools, STAR/TopHat/Bowtie2, FastQC/MultiQC) | Enhance your knowledge of sequence manipulation for sequencing data preparation; Improve your alignment skills using various tools, and understand the assessment of alignment quality. | Michele Cosi | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/Sequence-manipulation,-alignment,-and-assessment), [Recording](https://www.youtube.com/watch?v=4BImmAxl04Y&list=PLohiBOvMMwCv5MJHC4kcb5QyYU_iZrbG3&index=3) |
| (09/24) | Using Nextflow for Streamlining Bioscience Analysis Pipelines | Pipeline management: [NextFlow](https://bioinformaticsworkbook.org/dataAnalysis/nextflow/01_introductionToNextFlow.html#gsc.tab=0) | Learn automation with Nextflow, tools that simplify complex bioinformatics analyses; Acquire the skills to design and run efficient pipelines, saving time and reducing errors. | Michele Cosi | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/Pipeline-management:-NextFlow), [Recording](https://www.youtube.com/watch?v=cgwlzvlqQ0M)|
| (10/01) | Using Snakemake for Streamlining Data Analysis Pipelines | Pipeline management: [SnakeMake](https://snakemake.readthedocs.io/en/v8.13.0/) | Doing the previous tasks, with SnakeMake option.  | Michele Cosi | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/Pipeline-management:-SnakeMake), [Recording](https://www.youtube.com/watch?v=I0_nxHOySc8) |
| (10/08) | A Beginners Guide to  Gene Expression: Diving into DESeq Analysis | Differential Expression Analysis ([DESeq](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)) | Master DESeq to identify genes with significant expression changes between biological conditions; Learn to interpret results for biological insights. | Michele Cosi, Carlos Lizárraga | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/Differential-Expression-Analysis), [Recording](https://www.youtube.com/watch?v=GcCvJGgINSg) |
| (10/15) | Fundamentals of Data Visualization | Presenting and reading data ([PCA plot](https://blog.bioturing.com/2018/06/14/principal-component-analysis-explained-simply/), [Volcano plot](https://bioinformatics.ccr.cancer.gov/docs/data-visualization-with-r/Lesson3_plotcustomization/#creating-a-publication-ready-volcano-plot), [heatmap](https://bioinformatics.ccr.cancer.gov/docs/data-visualization-with-r/Lesson5_intro_to_ggplot/), [ggplot2](https://bioinformatics.ccr.cancer.gov/docs/data-visualization-with-r/Lesson2_intro_to_ggplot/)) | Create compelling data visualizations using powerful tools like PCA plots, volcano plots, heatmaps, and ggplot; Effectively present your bioinformatics findings. | Carlos Lizárraga | [Material](https://github.com/ua-datalab/Bioinformatics/wiki/Fundamentals-of-Data-Visualization), [Recording](https://www.youtube.com/watch?v=1rdjedFNoS4) |
| (10/22) | Explore Current AI/ML Trends and Tools in Bioinformatics | [AI/ML in Bioinformatics](https://github.com/ua-datalab/Bioinformatics/wiki/AI-ML-in-Bioinformatics)  | Explore AI and ML applications in bioinformatics; Understand their role in revolutionizing biological research and solving complex challenges. | Carlos Lizárraga | [Link](https://github.com/ua-datalab/Bioinformatics/wiki/AI-ML-in-Bioinformatics) |
|(10/29) | Using MLFlow to Track Machine Learning Projects in Bioinformatics | [MLFlow](https://mlflow.org/)  |  Explore MLFlow, a platform for managing the machine learning lifecycle; Learn practical skills for experiment tracking, model deployment, and collaboration in bioinformatics research. |  Artin Majdi / Carlos Lizárraga | [Link](https://github.com/ua-datalab/Bioinformatics/wiki/MLFlow-in-Bioinformatics) |


***



## References:

* [A Bioinformatics Wiki](https://github.com/clizarraga-UAD7/Bioinformatics/wiki). C. Lizarraga. Data Science Institute. UArizona. 
* [Artificial Intelligence and Machine Learning in Bioinformatics](https://link.springer.com/chapter/10.1007/978-981-99-8401-5_16). 
* [A survey of best practices for RNA-seq data analysis](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0881-8). Conesa, A., Madrigal, P., Tarazona, S. et al. A survey of best practices for RNA-seq data analysis. Genome Biol 17, 13 (2016). https://doi.org/10.1186/s13059-016-0881-8.
* [awesome-bioinformatics](https://awesomelists.top/#/danielecook/Awesome-Bioinformatics)
* [awesome-biological-visualizations](https://awesomelists.top/#/keller-mark/awesome-biological-visualizations)
* [From FastQ data to high confidence variant calls: the Genome Analysis Toolkit best practices pipeline](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4243306/). Van der Auwera GA, Carneiro MO, Hartl C, Poplin R, Del Angel G, Levy-Moonshine A, Jordan T, Shakir K, Roazen D, Thibault J, Banks E, Garimella KV, Altshuler D, Gabriel S, DePristo MA. From FastQ data to high confidence variant calls: the Genome Analysis Toolkit best practices pipeline. Curr Protoc Bioinformatics. 2013;43(1110):11.10.1-11.10.33. doi: 10.1002/0471250953.bi1110s43. PMID: 25431634; PMCID: PMC4243306.
* [Genome Browser](https://genome.ucsc.edu/index.html)
* [RNA-seq and Differential Expression](https://github.com/ua-datalab/Bioinformatics/blob/main/docs/UofA-RNAseq-and-DifferentialExpression.pdf). High Performance Research Computing. Texas A&M University.
* [TeSS (Training eSupport System)](https://tess.elixir-europe.org/). 
 
***

Updated: 08/22/2024 (M. Cosi)

[UArizona Data Lab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona.

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
