## California State University, Los Angeles <br />
Department of Biological Sciences <br />
Applied and Environmental Microbiology MICR3900-02,03 <br />
Spring 2023, Professors Ramírez and Xu <br />

Welcome to the **MICR3900 Bioinformatics Wikipage**!

## Business for today *March 13th and 15th, 2023*<br />
## Sub-modules i and ii*<br />
i) Very brief introduction to Unix<br />
ii) Important file structures<br />
iii) Basic Amplicon Analysis Concepts<br />
iv) Statistical Analysis<br />
v) Command line BLAST<br />
vi) Phylogenomics<br />
vi) Comparative genomics<br />

All questions regarding this work can be directed to:  

**Prof. Gustavo A. Ramírez**<br />
email: gramir157@calstatela.edu<br />
Twitter: @zombiephylotype<br />
https://orcid.org/0000-0001-8122-4898 <br />

Brief intro: <br />
Today I will provide you with your first introduction to 16S rRNA gene "amplicon" sequence analyses. <br />

# Binder

[![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/bassiousmaximus/bvcn-binder-gtotree/master?urlpath=lab)<br />
Just click the launch/binder icon and enter a fully-functional UNIX working environment! -fyi: it may take a few mins to load. Briefly, this is a "remote environment" where you access time and computing resources on a real machine running unix that you access remotely through your browser binder window. This environment contains all the necessary program and files for this MIC3900 lab tutorial. Welcome to high performance computing at your fingertips :)

## 1. Very brief introduction to Unix


<details>
<summary> Welcome to Unix </summary>
<br>
Unix environment basics
<br><br>

When starting a unix window in a computer, you get "dumped" into a folder (**folders are also called "directories" in computer science**) that is called your "home directory".
You can think of your home directory as your "permanent address"; every time you enter the computer, this will be where you start. <br>
Any file you want to find in a unix environment also has an "**path**" or "**full address**". Let's explore:
To print your "home directory" or starting address in the computer simply try the Print Working Directory (pwd)command as follows:
```{!, cache=TRUE}
pwd
```

Next we probably want to look at other contents of our home directory (starting folder) <br />

To list our directory contents we type:

```{!}
ls
```

The next order of business will be to navigate into a directory in the environment <br />
Lets move into the For3900Binder directory with the change directory (cd) command as follows:

```{!}
cd For3900Binder
```

You may see your address change here <br />
List the contents of this directory as before:

```{!}
ls
```
To move back up to the directory we came from (our home directory) execute the following:

```{!}
cd ..
```
Now you are back where we started :)

Next we will attempt to read a file containing called Alpha_bin65.fasta representing a genome of an Alphaproteobacteria assembled from a metagenome of marine sponges. This file is in a folder called "Known_Genomes" which is itself in a folder called "Phylogenomics"<br />

listing the contents of our current location (home directory) we can see the directory called "Phylogenomics":

```{!}
ls
```

Moving into that directory is done as follows:

```{!}
cd Phylogenomics
```
Listing the contents of this directory we see the other "Known_Genomes" directory. Let's move into it and list the contents, keeping an eye out for a file called "Alpha_bin65.fasta" as follows:

```{!}
cd Known_Genomes
ls
```
and there it is! <br />

To have a sneak peak into the contents of the file use the following command, which list, by default, the first 10 lines of the file:
```{!}
head Alpha_bin65.fasta
```

Say, you want to see the first 100 lines of the file? Fine, use the same command with the following modifier:
```{!}
head -100 Alpha_bin65.fasta
```

If the screen gets messy, which is should, clear the contents of your unix terminal screen with: 
```{!}
clear
```
Take a min to explore the contents of the other genomes using the head command. 

Now, return to your home directory. We can do this directly:
```{!}
cd
```
or indirectly (step wise):
```{!}
cd ..
cd ..
```

check that you are home: 
```{!}
pwd
ls
```

Finally, we will make a new directory and populate it: 
This command makes a new folder called "myFolder" or whatever you want to call it:
```{!}
mkdir MyFolder
```

Move into the new folder MyFolder and list the contents:
```{!}
cd MyFolder
ls
```

Unsurprisingly, it is empty! Let's make a new file called "NewFile" as follows:
```{!}
touch NewFile
```
By listing the contents we can confirm the file has been made:
```{!}
ls
```
Now, let's delete this new file using the remove (rm) as follows"
```{!}
rm NewFile
```
and move out of this directory:
```{!}
cd ..
```
Finally, we will delete the directory we just created as follows:

and move out of this directory (note that the argument "-r" in between the command and file to be canned:
```{!}
rm -r MyFolder
```

NOW YOU CAN AT THE VERY LEAST NAVIGATE AROUND A UNIX ENVIRONMENT, NOT A BAD START 👏👏👏 :)<br />
Please check out this link for additional beginner UNIX practice/resources:<br />
https://astrobiomike.github.io/unix/

# Takehome points: <br />
i) ENTERING A UNIX ENVIRONMENT STARTS YOU OFF IN YOUR HOME DIRECTORY OR FOLDER: use pwd to print your current directory.<br />
ii) MOVIGN AROUND DIRECTORIES CAN BE DONE WITH THE cd COMMAND. <br />
iii) THE COMMAND head CAN LET YOU READ FILES. <br />
iv) DIRECTORIES AND FILES CAN BE MADE OR DELETED AS YOU PLEASE. <br />


</pre>
</details>

## 2. Important file structures


<details>
<summary> The fastq/fasta file structure </summary>
<br>
After confirming our 16S rRNA gene amplicons they will be sequenced in an Illumina MiSeq machine: https://www.illumina.com/content/dam/illumina-marketing/documents/products/illumina_sequencing_introduction.pdf <br />

The sequencing center will give us the data in files called fastq files. <br />
  <br />
-What are fastq files? A standard file structure containing 3 key pieces of information over 4 line entrees: <br />
<br />
Field 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a [FASTA](https://en.wikipedia.org/wiki/FASTA_format) title line).<br />
Field 2 is the raw sequence letters.<br />
Field 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.<br />
Field 4 encodes the quality values for the sequence in Field 2, and must contain the same number of symbols as letters in the sequence.
<br><br>

From your home directory navigate into the "For3900Binder" directory and list the contents to identify two fastq files (each ending with .fastq)
```{!, cache=TRUE}
cd For3900Binder
ls
```
These files represent "paired-end" reads of DNA molecules (read bi-directionally). Most importantly, note the name of the sequence, the raw sequence letters, and the "quality scores". <br />
Explore these files using head as follows for the forward file:<br />
```{!, cache=TRUE}
head forward_sub.fastq
```
And the reverse file:
```{!, cache=TRUE}
head reverse_sub.fastq
```
Don't forget to clear your screen with "clear" if needed.
```{!, cache=TRUE}
clear
```
- Note that in paired end sequencing, each physical DNA molecule is read from each end. Here, the quality score is use to keep or cull each sequence. If the forward read of a sequence is culled, the reverse, wether its high or low quality, is also culled. Ultimately, the pairs that remain are overlapped to generate contigs.<br />

Contigs are then further scrutinized to generate "clouds" of similar sequences (usually 97% similarity) called operational taxonomic units (OTUs) or, using a state-of-the-art program called DADA2 exact amplicon sequence variants (ASVs) of each sequence, rather than groups of very similar sequences, can be identified. Both ASVs and OTUs are functional definitions of species present in the dataset, although an argument exists that this statement is most "real" for ASVs...

This results in 3 classic analysis files: 1) a fasta file containing the ASV sequences, 2) a count table tabulating the number of times each sequence was observed in the dataset, and 3) a taxonomy table, containing the taxonomy assigned to each sequence. <br />
Let's explore an example of each one of these file types:<br />

Have a look at the first 50 lines of an ASV.fasta file:
```{!, cache=TRUE}
head -50 subsamp_ASVs.fa
```
Note that the fasta file format differs from that of the fastq file. <br />
Here the name line begins with a carrot ">" and there are no more quality scores retained!<br />

Next we will explore a count table with the a new command called less. Since less prints out more information than the standard head output, it is said that "less is more" lol. Try the following:<br />

```{!, cache=TRUE}
less -S subSamp_ASVs_counts.txt
```
Note that you can scroll through as many lines of the file as you please. The -S flag allows us to organize the data structure by column, where each column header is a sample, and each row headers is an ASV. The frequency of each ASVWhen you are satisfy, you must exit the less window by pressing the "q" key. I think of it as "q" = quit. <br />

Finally, we can have a look at a taxonomy table with the following command:

```{!, cache=TRUE}
less -S subSamp_ASVs_taxonomy.txt
```
Here, each ASV (species) is given its closest taxonomy based on how closely the ASV sequence matches other 16S sequences with known provenance (from identified microbes). NOTE: You must again press "q" to exit this taxonomy window. 

The information in these three files is all that will be needed to run an R program called **phyloSeq** where we will analyze these data to provide very fancy statistics (alpha and beta diversity, multivariate analysis, differential enrichments) and their visualization in a few weeks! <br />

# Takehome points: <br />
i) fastq format differs from fasta format by the identifier before the sequence name ("@" vs. ">") and based on an additional line for read quality scores. <br />
ii) High quality reads can undergo further analysis by being clustered into species equivalents (OUTs or ASVs). <br />
iii) The sequence, frequency in the dataset, and taxonomy of ASVs is summarized in the ASV.fasta, count table, and taxonomy files. <br />
iv) The three files are used as input to down stream statistical programs to generate ecological statistics and visualization of the dat summaries. <br />

This will wrap up today! <br />

Thanks 


</pre>
</details>

## 3. Amplicon Analysis Concepts


<details>
<summary> Amplicon analysis file types </summary>
<br>
Explore the contents of the BLAST directory. 
<br><br>

to enter the directory, type the following command.
```{!, cache=TRUE}
ls
cd BLAST
ls
```

In this directory you will see two other directories titled "Genome" and "Metagenome" and a single document containing a recA nucleic acid sequence. <br />

To have a look at the recA.fasta file try this:

```{!}
less recA.fasta
```

# Takehome points: <br />
i) Blast is easy to use in a command line format!<br />
ii) Just make a db and execute the command. <br />
iii) Today we only BLASTed a single gene but this can also be done with a library of genes. This is particularly useful when the query sequences are gene markers for known functions/metabolism (eg: methanogenesis, photosynthesis, antimicrobial resistance, etc.)! <br />
iv) Your custom db can be anything you want.<br />
v) Gold mine for very specific hypothesis generation and testing, as we'll further discuss briefly. <br />


</pre>
</details>



## 4. BLAST: The most universal tool in bioinformatics


<details>
<summary> Command line BLAST! </summary>
<br>
Explore the contents of the BLAST directory. 
<br><br>

to enter the directory, type the following command.
```{!, cache=TRUE}
ls
cd BLAST
ls
```

In this directory you will see two other directories titled "Genome" and "Metagenome" and a single document containing a recA nucleic acid sequence. <br />

To have a look at the recA.fasta file try this:

```{!}
less recA.fasta
```
Note: press the lowercase letter "q" on your keyboard to exit the "less" view...

We will look for this gene in the genome and metagenome stored in the other folders!<br />
So, lets place a copy of this file (recA.fasta) into each one of those directories as follows:

```{!}
cp recA.fasta Genome
cp recA.fasta Metagenome
```
# Using BLAST to find a gene within a Genome
Now, navigate into the **Genome** directory to BLAST the recA gene against a complete genome: 

```{!}
cd Genome
ls
```
You should see two files here: "bin40.fasta", a genome of a Gamma-proteobacterium that is a marine Sponge symbiont  :ocean: :microbe: , and "recA.fasta" which we copied over in the last step!<br />

Now, build a BLAST database:

```{!}
makeblastdb -in bin40.fasta -dbtype nucl -out Gdb -max_file_sz 100000000 -parse_seqids
```
-That was fast!<br />

Let's have a look at the output: <br />
```{!}
ls
```
Note that the "database" is split into different files that all start with "Gdb."

Next, we can finally execute the BLAST command! <br />
(which blast algorithm and why?)... <br />

Also, this is you most complex command thus far. What do you think the options mean?

```{!}
tblastx -query recA.fasta -db Gdb -evalue 1e-60 -max_target_seqs 50 -outfmt "6 qseqid sseqid qlen length pident evalue bitscore qstart qend sstart send" -out GBlast_RecA.txt
```
The output is stored here: GBlast_RecA.txt <br />

Let's have a look:
```{!}
ls
less GBlast_RecA.txt
```
Note: pressing lowecase "q" will get you out of view mode.

To interpret the output, we have to recall this: <br />

qseqid sseqid qlen length **pident** **evalue** bitscore qstart qend sstart send<br />

which matches to this:
MG194538.1 gb|MPMQ01000015.1| 618 206 **76.214 1.98e-96** 346 1 618 24238 2362<br />

**Final interpretation**: A RecA homologue is present in this genome!<br />


# Using BLAST to find a gene within a Metagenome <br />

Let's go back to the home directory with:

```{!}
cd 
```
Look around [ie: "list" (ls) the contents]:
```{!}
ls
```
Now, navigate into the **Metagenome** directory to within the BLAST directory as before: <br />

Can be done in one step: 

```{!}
cd BLAST/Metagenome/
```

or two steps:

```{!}
cd BLAST
cd Metagenome
```

List the contents:
```{!}
ls
```
You should see two files here: "ChickenGutMG.fasta", sequences for all the DNA collected from chicken ceca, and "recA.fasta" which we copied over earlier! :chicken: <br />

Now, build a BLAST database, as before:<br />

Note: Keep in mind what changes below (input file name & your db's prefix):

```{!}
makeblastdb -in ChickenGutMG.fasta -dbtype nucl -out MGdb -max_file_sz 100000000 -parse_seqids
```

-That was fast! (It almost always is, else, why use a computer... lol) <br />

Please note we that, for human-reader purposes, we changed the db's to MGdb for "MetaGenome". <br />

have a look:
```{!}
ls
```

Moving on to the alignment(s):<br />

Take a second to understand what's changed this time around...

```{!}
tblastx -query recA.fasta -db MGdb -evalue 1e-60 -max_target_seqs 50 -outfmt "6 qseqid sseqid qlen length pident evalue bitscore qstart qend sstart send" -out MGBlast_RecA.txt
```
Cool! - do we see an output file?:

```{!}
ls
```
There it is!<br />

Let's have a inside look:

```{!}
less MGBlast_RecA.txt
```

How many homologues do we have significant alignments against?<br />

Given that we are working with a metagenome, does this result make sense?<br />

Note: press "q" to exit view mode. <br />

Clear your screen if you haven't already...

```{!}
clear
```
And... remember, all of your activity during the session is stored and may be accessed as follows:


```{!}
history
```
and cleared again...

```{!}
clear
```

**Final interpretation**: A RecA homologues are present in this metagenome!<br />



# Takehome points: <br />
i) Blast is easy to use in a command line format!<br />
ii) Just make a db and execute the command. <br />
iii) Today we only BLASTed a single gene but this can also be done with a library of genes. This is particularly useful when the query sequences are gene markers for known functions/metabolism (eg: methanogenesis, photosynthesis, antimicrobial resistance, etc.)! <br />
iv) Your custom db can be anything you want.<br />
v) Gold mine for very specific hypothesis generation and testing, as we'll further discuss briefly. <br />



</pre>
</details>

## 6. Phylogenomics: Exploring evolutionary relationships of organisms


<details>
<summary> Let's start your first phylogenomic tree! </summary>
<br>
Please check if your binder instance is still responsive.<br />
-If it is: great! <br />
-If not: start a new one now by scrolling up and clicking on the Binder icon.<br />

Whether you re-starting binder or not, let's got to our home directory with the following command:

```{!, cache=TRUE}
cd
```
List the files here and you will see a folder titled "Phylogenomics". <br />

Let's "change directories" (cd) into as follows and then lists its contents:

```{!, cache=TRUE}
cd Phylogenomics/
ls
```
Here, you'll find two directories titled: "Known_Genomes" and "Unknowns_Genomes" <br />

Note: "Known" or "unknown" refers to the taxonomic affiliation of each genome within each library.<br />

# Constructing a phylogenomic tree comprised of genomes with known taxonomic assignments <br />

Let's move into the Known_Genomes directory and list contents:

```{!, cache=TRUE}
cd Known_Genomes
ls
```
Each file with a with a .fasta "extension" (last part of its name) is a metagenome amplified genome (random assortment from Sponge and Chicken Gut microbiomes). <br />

The files ending with .txt extension are just a list of all the names of all the genomes in this directory and all the genomes of this directory + 1 unknown (we will transfer that genome in later....).  <br />

Check for yourself!:
```{!, cache=TRUE}
less fasta_names.txt
```
Exit view mode with "q".<br />

```{!, cache=TRUE}
less fasta_names2.txt
```
Exit view mode with "q".<br />

These text files listing the names of the genome files are required by GToTree...<br />

Let's make sure GToTree is running well here by having a look at it's help page: 

```{!, cache=TRUE}
GToTree -h
```
Note: GToTree can do way more than what we will make it do here!<br />
Read all GToTree details in its official release publication here: https://academic.oup.com/bioinformatics/article/35/20/4162/5378708 <br />

This shows us that, basically, there are "required" and "mandatory" inputs to run GToTree.<br />
i) You must give GToTree the names of files with genome sequences or access numbers to genome sequences in a database.<br />
ii) You must give GToTree a set of targets (in the form of HMM or hidden Markov models): these can be taxonomically specific: <br />Actinobacteria, Gammaproteobacteria; broad: Bacteria, Archaea, or as broad as possible: Universal. <br />

Let's have a look at these "HMMs" to see what I mean:

```{!, cache=TRUE}
gtt-hmms
```

Thus, for this second mandatory input, we will use "Bacteria.hmm". <br />

Now, there are many optional inputs. We will use a single one "-o " which lets our output (results) be stored in a new directory that we get to name. 

Here is the command to finally generate a phylogenomic tree of all the genomes in this directory: <br />

```{!, cache=TRUE}
GToTree -f fasta_names.txt -H Bacteria -o PhyloGenTree
```
Watch it run (~7 mins) 😃 💻 ! <br />

Done?<br />

If we list items in the directory, we should see a new directory storing our GToTree results. <br />
```{!, cache=TRUE}
ls
```

Change directory to "PhyloGenTree" and list items there:

```{!, cache=TRUE}
cd PhyloGenTree
ls
```
This is our phylogenomic tree: PhyloGenTree.tre <br />

Next, click on the folder icon in the left panel of the binder screen and nagivate to the Phylogenomics/Known_Genomes/PhyloGenTree directory. There you will find our tree file: PhyloGenTree.tre. Right click on it and select download to an easily accessible place in your computer (eg: Desktop). <br />

Now copy and paste the following link to your browser: https://itol.embl.de/upload.cgi<br />
Under "Tree file:", click "Choose File". Navigate to where the PhyloGenTree.tre file was downloaded in your computer (eg: the Desktop in my case). <br />

Select the PhyloGenTree.tre file, once back on the upload page, select "Upload". <br />

Modify the tree aesthetics to your needs/liking!: Here we may want to color the branches as a function of taxonomic clade <br />
When ready, go to the "Export" tab, select your file format (SGV, pdf, etc), and, FINALLY, click export. <br />

Congrats- you've made a phylogenomic tree from scratch! 👍🏽 💻 🧬 !!!! <br />


# Placing an unknown genome into our phylogenomic to infer taxonomy of the unknown <br />

Let's move directly from here to the Unknown_Genomes folder and lists its contents: 

```{!, cache=TRUE}
cd /home/jovyan/Phylogenomics/Unknowns_Genomes/
ls
```
-if you got lost here, you can also arrive by going to the home directory first, as follows:

```{!, cache=TRUE}
cd
cd Phylogenomics/Unknowns_Genomes/
ls
```

The following: "Unknown1.fasta  Unknown2.fasta  Unknown3.fasta  Unknown4.fasta  Unknown5.fasta" are all genomes with unknown taxonomic assignments. 

Next, we will copy (cp) one of these to the Known_Genomes directory from here as follows:

```{!, cache=TRUE}
cp Unknown5.fasta ~/Phylogenomics/Known_Genomes/ 
```

Let's change directories back to "Known_Genomes" and confirm that we have a copy of Unknown5.fasta there!
```{!, cache=TRUE}
cd ~/Phylogenomics/Known_Genomes/
```
There it is! - We are ready to re-run GToTree. This time we give it "fasta_names2.txt", which also includes Unknown5.fasta) as the required list of genomes we want treed. The other required option will remain the same "-H Bacteria". Why?. Lastly, we will have GToTree direct our output (results) to another new folder in this directory that we'll call "PhyloGenTree_Unknown5"<br />

Here it goes!: <br />

```{!, cache=TRUE}
GToTree -f fasta_names2.txt -H Bacteria -o PhyloGenTree_Unknown5
```
Watch it run AGAIN (~7 mins) 😃 💻 ! (doesn't get old to me lol).  <br />

Done?<br />

As before, if we list items in the directory, we should see a new directory storing our GToTree results. <br />
```{!, cache=TRUE}
ls
```

Change directory to "PhyloGenTree_Unknown5" and list items there:

```{!, cache=TRUE}
cd PhyloGenTree
ls
```
This is our phylogenomic tree: PhyloGenTree_Unknown5.tre <br />

Now: Follow the same steps as above: <br />
i) download PhyloGenTree_Unknown5.tre from the binder to your computer. <br />
ii) go to this website: https://itol.embl.de/upload.cgi <br />
iii) upload your PhyloGenTree_Unknown5.tre<br />
iv) play with the options on the GUI.<br />
v) export!<br />


**What is the phylogenetic relationship of our chosen unknown to the other genomes/clades in the tree?**
-As you can see our Unknown is a member of the Chloriflexi, yet another microbial marine sponge 🦠 🌊 🧽 MAG. 

# In sum <br />
Today you learned the basics behind command line BLAST (making a db and BLASTing a query against it) and how to use phylogenomic treeing software (GToTree) to ask a meaningful biological questions. <br />

These are useful tools that allow us to answer simple yet important questions about i) microorganisms and their evolutionary relationships to each other (phylogenomics), ii) gene (... and depending on the gene: function/metabolism) presence or absence in an organism or organisms (genomes) or in a particular environment (metagenomes), and many possible iterations of these simple yet powerful core concepts in biology. <br />


** This will be it for today... For the rest our class time, let's talk about potential project ideas given the concepts/tools you've been exposed to so far! Many more new tools coming!<br />

Sneak peak:
Next class: We will use **machine learning** (AI) approaches to look for viruses in medical and environmental metagenomes: Stay tuned!<br />
Nerd Mode 1000: Activated! 🤓 💻 🧬 🧪 🦠 !!!







</pre>
</details>

