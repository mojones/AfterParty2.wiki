To generate BLAST annotation locally (which is probably much quicker than letting afterparty do it):

    blastx -query my_contigs.fasta -db /path/to/uniprot_sprot.fasta -o my_contigs.out -outfmt 5 -max_target_seqs 10
    gzip my_contigs.out

If you are using Sujai's `sge_blast` script on EDDIE:

    sge_blast -num_jobs 200 blastx -query crassus.fasta -db /exports/work/blast/uniprot_sprot.fasta -o crassus.out -outfmt 5 -max_target_seqs 10 &


If you need to concatenate a bunch of BLAST XML files (e.g. as produced by the above script):

    # create a file that contains the opening XML elements
    echo '<?xml version="1.0"?>
    > <\!DOCTYPE BlastOutput PUBLIC "-//NCBI//NCBI BlastOutput/EN" "NCBI_BlastOutput.dtd">
    > <BlastOutput>' >blasthead.xml
    
    # create a file that contains the closing XML elements
    echo '</BlastOutput>' >blasttail.xml
    
    # make stripped versions of all the output files by remove the first and last few lines
    for i in *.blastout
    do
        echo $i
        cat $i | tail -n +4 | head -n -1 > $i.stripped
    done

    # make the final file by concatenating everything together
    cat blasthead.xml *.blastout.stripped blasttail.xml >all.xml





