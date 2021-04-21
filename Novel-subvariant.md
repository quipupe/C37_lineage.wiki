# Script to reconstruct the tree of the novel subvariant from 

1. Download the fasta and tsv files from GISAID. The mutations that are synapomorphic to this novel subvariant are Spike_L452Q, Spike_ F490S, Spike_T859N. On April, 21st there are 357 sequences.

2. Install Nextstrain and Auspice environments using conda
https://docs.nextstrain.org/en/latest/guides/install/augur_install.html

3. Run the script
```
#Activate nexstrain environment
conda activate nextstrain;

#Count the number of sequences
grep -c ">" data/sequences.fasta;

#Align sequences
augur align --sequences data/sequences.fasta --reference-sequence config/coronavirus.gb --output results/aligned.fasta --nthreads 8;

#Tree reconstruction
augur tree --alignment results/aligned.fasta --output results/tree_raw.nwk --nthreads 8;

#Tree calibration
augur refine --tree results/tree_raw.nwk --alignment results/aligned.fasta --metadata data/metadata.tsv --output-tree results/tree.nwk --output-node-data results/branch_lengths.json --timetree --coalescent opt --clock-rate 0.0008 --clock-std-dev 0.0002 --date-confidence --date-inference marginal --clock-filter-iqd 4 --divergence-units mutations;

#Frequencies
augur frequencies --metadata data/metadata.tsv --tree results/tree.nwk --method kde -o auspice/coronavirus_tip-frequencies.json --proportion-wide 0.1 --pivot-interval 1 --minimal-frequency 0.1 --minimal-clade-size 1;

#Traits
augur traits --tree results/tree.nwk --metadata data/metadata.tsv --output results/traits.json --columns country --confidence;

#Ancestral reconstruction 
augur ancestral --tree results/tree.nwk --alignment results/aligned.fasta --output-node-data results/nt_muts.json --inference joint; 

#Translation
augur translate --tree results/tree.nwk --ancestral-sequences results/nt_muts.json --reference-sequence config/coronavirus.gb --output results/aa_muts.json;

#Dectivate nexstrain environment
conda deactivate;

#Activate auspice environment
conda activate auspice;

auspice.js view --datasetDir auspice/;
```

### Some important output
```
357                                                                                                                                                                                                                                                                                                               
21bp insertion at ref position 22297
pruning leaf  hCoV-19/Ecuador/UEES-12976/2021
                                                                                         
```