# Fast and Accurate Tool for Taxonomic Annotation of Metagenomic Data

### MetaAnnotator is a fast tool for taxonomic annotation of shortgun metagenomic reads with help of assembly and clustering techniques. In simulated experiments, it's able to achieve  stable accuracy even when no species-level reference is available. By counting sharing k-mers between assemble contigs and coding regions on Bacteria genome and annotating by clade-independent probabilistic model built from reference genome database, MetaAnnotator can determine the taxonomy level that is most likely to be accurate for a cluster of contigs. To support fast k-mer exact match, we constuct bwt index from genome sequences.

## Install

1) Download and unzip the source archive

2) make

## Usage
### excutables
1) MetaAnnotator:
   main program to assign query reads (after assembly) to taxonomy

2) genBWTofCG:
   construct bwt index for all sequences in database

3) calMTXofCg: 
   construct probabilistic model for each clade on each taxonomy for(species,genus,family,order,class,phylum,kingdom)

### prepare contig.fa
We recommend to use IDBA-UD or Megahit to assemble metagenomic short reads. MetaAnnotator will refer to both query reads and assembled contigs for annotation.

idba-ud:

Megahit:

### prepare initial read group
We use MetaCluster5.0 to create read groups. In the clustering step, MetaAnnotator will assign assembled contigs to the read groups and then group into larger clusters. We just execute first phase of Metacluster.

### construct index (once for a genome database)

### execute query

### output format

 

