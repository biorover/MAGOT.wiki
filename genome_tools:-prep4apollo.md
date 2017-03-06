This tool is likely the most immediately useful in GenomePy v0 as most tools are still being developed. This tool essentially takes input in the form of protein sequences (fasta file if unmapped, blast-csv or exonerate output if already mapped), maps them using blast and exonerate if they are not already mapped, and then uses the data to create apollo-readable gff files. The main purpose is to aid in manual annotation of difficult genes.

Usage: python {path-to}genome_tools.py prep4apollo genome_sequence={path to genome fasta} [exon_fasta={path to exon (amino acid) fasta} [blast_evalue={evalue cutoff}]] [full_length_seqs={path to full length sequence (amino acid) fasta} [exonerate_percent={exonerate percentage cutoff (0-100)}] [exonerate_intron_steps={comma separated integers in quotes, e.g. '"2000,5000,200000"'}]] [exon_blast_csv={path to blast csv output (run blast with "-outfmt 10")}] [exonerate_output={path to exonerate output}] [other_gff={path to other gff3 file to bundle into apollo gffs}] [output_empty_scaffolds={True/False}]

Example 1 (recommended use case): Take blast output (in csv format, "-outfmt 10") and exonerate output and make gffs.   
blast_output.csv = path to csv format blast output   
exonerate_output.txt = path to exonerate output (default output format fine; results of multiple exonerate runs can be concatenated using "cat" and then the cat output given here)  

    python {path-to}genome_tools.py prep4apollo exon_blast_csv=blast_output.csv exonerate_output=exonerate_output.txt