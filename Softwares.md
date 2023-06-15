## Server details

```
ip-address : 172.18.0.91
username: nanobioinfo22
pwd:123456
Example: 
ssh –X [nanobioinfo22@172.18.0.91](mailto:nanobioinfo22@172.18.0.91)
pwd:123456


Availability of tools at server and their Running

1. SRA toolkit
nanobioinfo22@server1:$/Bioinfo/sratoolkit.3.0.1-ubuntu64/bin/fastq-dump -h


2. Fastqc
nanobioinfo22@server1:$fastqc


3. Trimmomatic
nanobioinfo22@server1:~$ java -jar /Bioinfo/Trimmomatic-0.39/trimmomatic-0.39.jar –help


4. Spades
nanobioinfo22@server1:~$ spades.py -h
$ spades.py


5. prokka
nanobioinfo22@server1:~$ prokka -h
 $prokka GCF_000005845.2_ASM584v2_genomic.fna


6. QUSAT
nanobioinfo22@server1:~$ quast.py -h
$quast.py GCF_000005845.2_ASM584v2_genomic.fna

```