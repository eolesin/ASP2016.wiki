## Pipeline for ITS1 amplicon sequence data processing

```
qiime tools import --type MultiplexedPairedEndBarcodeInSequence --input-path RAW_DATA/ --output-path multiplexed-seqs.qza

qiime cutadapt demux-paired --i-seqs multiplexed-seqs.qza --m-forward-barcodes-file MetaPn.tsv --m-forward-barcodes-column BarcodeSequence --p-error-rate 0 --o-per-sample-sequences demulitplexed-seqs.qza --o-untrimmed-sequences untrimmed.qza --verbose

qiime demux summarize --i-data demulitplexed-seqs.qza --o-visualization demux-seqs.qzv

qiime tools view demux-seqs.qzv

qiime cutadapt trim-paired --i-demultiplexed-sequences demulitplexed-seqs.qza --p-adapter-f ^TCWGTCTTCATTGTGAAT...ADCCAAATGACCTAAAG --p-adapter-r ^CTTTAGGTCATTTGGDT...ATTCACAATGAAGACWGA --p-error-rate 0 --output-dir noprim-seqs2.qza --verbose --p-cores 8

qiime demux filter-samples --i-demux demulitplexed-seqs.qza --m-metadata-file MetaPn.tsv --p-where "\"sample-id\" IN ('AHAB.St503Nest', 'GOMECC.St14Nest')" --p-exclude-ids --output-dir demux-nonest.qza
```

