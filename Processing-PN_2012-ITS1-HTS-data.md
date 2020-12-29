## Pipeline for ITS1 amplicon sequence data processing
```
# Create a python2.7 environment to work within.
# You will need to configure the bioconda plus other required channels for the
# env to get qiime1 package to install.
# In QIIME1 (just cd into the qiime1/bin directory and run the program files from there. 
# Install ea-utils to get fastq joining dependencies...
sudo apt-get install ea-utils

# This sequencing data was created by MR DNA in Texas. It is impossible to run these data as
# forward and reverse reads, there are a mix
# of orientations. Therefore running the pipeline through without joining the pairs will 
# create around double the number of representative sequences, that are exact 
# reverse-complements of each other. 

# Join read pairs

python join_paired_ends.py -f ~/Desktop/RAW_DATA/R1.fastq \
 -r ~/Desktop/RAW_DATA/R2.fastq -o ~/Desktop/Joined_Pairs_Seqs

# Extract the barcodes from the reads

python extract_barcodes.py -f ~/Desktop/Joined_Pairs_Seqs/fastqjoin.join.fastq \ 
-c barcode_paired_stitched --attempt_read_reorientation --bc1_len 8 --bc2_len 8 \
--rev_comp_bc2 -m ~/Desktop/MetaPn.txt -o ~/Desktop/extracted_bc_seqs/
###############################################################################
# These steps should probably be done in QIIME2, but here's how to do them in 
# QIIME1. I don't think there's a good way to import it into QIIME2 after this point.

# Demultiplex sequences

python split_libraries_fastq.py -i ~/Desktop/extracted_bc_seqs/reads.fastq -b ~/Desktop/extracted_bc_seqs/barcodes.fastq -m ~/Desktop/MetaPn.txt --barcode_type 8 -o ~/Desktop/Split_Lib --store_demultiplexed_fastq

# Split the sequences into separate files based on samples

python split_sequence_file_on_sample_ids.py \
-i ~/Desktop/Split_Lib/seqs.fastq -o ~/Desktop/Split_Lib/Sep_Files --file_type fastq

################################################################################
# In QIIME2

# Demultiplex the joined pair data as if it was single end data.
qiime demux emp-single --i-seqs emp-sing-end.qza \
--m-barcodes-file MetaPn.tsv --m-barcodes-column BarcodeSequence \
--o-per-sample-sequences demux-sing.qza \
--o-error-correction-details demux-details-sing.qza \
--p-no-golay-error-correction


# Trim PCR primers with Cutadapt. Anchor the 5' primer and require the 3' primer
# We need the 3' primer detection because we are using length-sensitive analysis.
qiime cutadapt trim-single --i-demultiplexed-sequences demux-sing.qza \
--p-adapter "^TCWGTCTTCATTGTGAAT...ADCCAAATGACCTAAAG;required" \
--p-error-rate 0 --output-dir noprim-sing4.qza --verbose \
 --p-cores 8 --p-discard-untrimmed


# Check out what the data that passed the filters now looks like.
qiime tools extract --output-path . --input-path noprim-sing4.qza/trimmed_sequences.qza 
cd f8a4ed75-dbc1-448d-8b5b-5c00c78aae5f/data/ # enter the folder called "data" within the automatically generated directory
gunzip AHAB.St503_13_L001_R1_001.fastq.gz
head -100000 AHAB.St503_13_L001_R1_001.fastq


#################################################################################
# If, in a fantasy world where we DIDN'T have to use MR DNA data, this is what you would rather do 
# within QIIME2, from raw multiplexed sequence data.

# import the data. Annoyingly the files need to be gzipped and named forward and reverse.
qiime tools import --type MultiplexedPairedEndBarcodeInSequence \
 --input-path RAW_DATA/ --output-path multiplexed-seqs.qza

# demultiplex on barcode sequence
qiime cutadapt demux-paired --i-seqs multiplexed-seqs.qza \
--m-forward-barcodes-file MetaPn.tsv --m-forward-barcodes-column BarcodeSequence \
--p-error-rate 0 --o-per-sample-sequences demulitplexed-seqs.qza \
--o-untrimmed-sequences untrimmed.qza --verbose

# create a summary of the data
qiime demux summarize --i-data demulitplexed-seqs.qza --o-visualization demux-seqs.qzv
# visualize it. might need to download locally and view in the Qiime2 viewer.
qiime tools view demux-seqs.qzv

# trim the PCR primers. They are *linked* for forward and reverse reads, which are actually in 
# both orientations in both files of the dataset, because the data i provide are just R1 and R2 files.
qiime cutadapt trim-paired --i-demultiplexed-sequences demulitplexed-seqs.qza \
--p-adapter-f ^TCWGTCTTCATTGTGAAT...ADCCAAATGACCTAAAG \
--p-adapter-r ^CTTTAGGTCATTTGGDT...ATTCACAATGAAGACWGA \
--p-error-rate 0 --output-dir noprim-seqs2.qza --verbose --p-cores 8

# Filter out the nested samples since we won't be using this data we decided.
qiime demux filter-samples --i-demux demulitplexed-seqs.qza \
--m-metadata-file MetaPn.tsv \
--p-where "\"sample-id\" IN ('AHAB.St503Nest', 'GOMECC.St14Nest')" \
--p-exclude-ids --output-dir demux-nonest.qza

###############################################################################################
# OK let's see if QIIME2 can actually fix the problem we have....
###############################################################################################

# Try just removing the 3' ends of each sequence and see if we can merge pairs gracefully later.
# ITSx authors suggest running ITSx with 5' PCR primer still attached...

qiime cutadapt trim-paired --i-demultiplexed-sequences PE_NotPrejoined/demulitplexed-seqs.qza \
--p-adapter-f AHCCAAATGACCTAAAG$ --p-adapter-r ATTCACAATGAAGACWGA \ # anchoring the primer on f read seems to work well.
--p-error-rate 0 --output-dir PE_NotPrejoined/ThreePrimOff  \
--verbose --p-cores 8 --p-minimum-length 75





```


