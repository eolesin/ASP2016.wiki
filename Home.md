## Pipeline for ITS1 amplicon sequence data processing

```
# In QIIME2

# import the data. Annoyingly the files need to be gzipped and named forward and reverse.
qiime tools import --type MultiplexedPairedEndBarcodeInSequence --input-path RAW_DATA/ --output-path multiplexed-seqs.qza

# demultiplex on barcode sequence
qiime cutadapt demux-paired --i-seqs multiplexed-seqs.qza --m-forward-barcodes-file MetaPn.tsv --m-forward-barcodes-column BarcodeSequence --p-error-rate 0 --o-per-sample-sequences demulitplexed-seqs.qza --o-untrimmed-sequences untrimmed.qza --verbose

# create a summary of the data
qiime demux summarize --i-data demulitplexed-seqs.qza --o-visualization demux-seqs.qzv
# visualize it. might need to download locally and view in the Qiime2 viewer.
qiime tools view demux-seqs.qzv

# trim the PCR primers. They are *linked* for forward and reverse reads, which are actually in 
# both orientations in both files of the dataset, because the data i provide are just R1 and R2 files.
qiime cutadapt trim-paired --i-demultiplexed-sequences demulitplexed-seqs.qza --p-adapter-f ^TCWGTCTTCATTGTGAAT...ADCCAAATGACCTAAAG --p-adapter-r ^CTTTAGGTCATTTGGDT...ATTCACAATGAAGACWGA --p-error-rate 0 --output-dir noprim-seqs2.qza --verbose --p-cores 8

# Filter out the nested samples since we won't be using this data we decided.
qiime demux filter-samples --i-demux demulitplexed-seqs.qza --m-metadata-file MetaPn.tsv --p-where "\"sample-id\" IN ('AHAB.St503Nest', 'GOMECC.St14Nest')" --p-exclude-ids --output-dir demux-nonest.qza
```

