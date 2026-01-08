# SRA-Toolkit
I will share how I downloaded SRA data from NCBI on Linux. Feel free to check it out if you are a complete beginner and lost. 


The first thing to do is to have a Linux operating system because the commands and steps I provide are based on that. \
So, you should first download the SRA toolkit from this website: https://github.com/ncbi/sra-tools/wiki/02.-Installing-SRA-Toolkit  \
Go for the option of doing "wget" so the tool gets directly downloaded in your linux server and does not take space of your laptop or PC. 


If you have saved the tool in a folder then make sure to give it a PATH so it can be accessbile in any different directory if you are working elsewhere. 
To export your path you should now the path where it is saved: for instance PATH=your_path/sratoolkit.3.3.0-ubuntu64/bin:$PATH \
And to premantantely make it accesbile you can do the following: 
```bash
nano ~/.bashrc
export PATH=yourpath/sratoolkit.3.3.0-ubuntu64/bin:$PATH
# now press crtl + s and crtl + x to save the file and to reload: 
source ~/.bashrc
```
Now you can easily perform: 
```bash
fasterq-dump SRRxxxx
```
You can try and see this command too: 
```bash
fastq-dump --stdout -X 2 SRR390728
```
Which will produce only this and nothing else: 
```bash 
Read 2 spots for SRR390728
Written 2 spots for SRR390728
@SRR390728.1 1 length=72
CATTCTTCACGTAGTTCTCGAGCCTTGGTTTTCAGCGATGGAGAATGACTTTGACAAGCTGAGAGAAGNTNC
+SRR390728.1 1 length=72
;;;;;;;;;;;;;;;;;;;;;;;;;;;9;;665142;;;;;;;;;;;;;;;;;;;;;;;;;;;;;96&&&&(
@SRR390728.2 2 length=72
AAGTAGGTCTCGTCTGTGTTTTCTACGAGCTTGTGTTCCAGCTGACCCACTCCCTGGGTGGGGGGACTGGGT
+SRR390728.2 2 length=72
;;;;;;;;;;;;;;;;;4;;;;3;393.1+4&&5&&;;;;;;;;;;;;;;;;;;;;;<9;<;;;;;464262
```




