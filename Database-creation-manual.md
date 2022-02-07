Database create for advanced users.
=================
PSI-Sigma will, by default, read the `--name` + `.db` as database name. This manual guides how to create database *before* running PSI-Sigma. This will save computing time by at least 20 mins. Also, this will allow people to skip novel junctions in `.SJ.out.tab` files.
### Step 1: collect file names of `.SJ.out.tab` files and save them to groupa.txt and groupb.txt.
* `Note`: Empty groupa.txt and groupb.txt will skip novel junctions in `.SJ.out.tab` (which means that you totally rely on .gtf annotation)
```
total=$(ls *.SJ.out.tab|wc -l)
counta=$(printf "%.0f" $(($total/2)))
countb=$((total-counta))
ls *.SJ.out.tab|sed 's/.SJ.out.tab//'|head -n $counta > groupa.txt
ls *.SJ.out.tab|sed 's/.SJ.out.tab//'|tail -n $countb > groupb.txt
```

### Step 2: generate `.db.tmp` for each Chromosome and combine them. This example is using `--irmode 0`.
* `Note`: The `&` sign is optional and will allow processing Chromosomes in parallel (will initiate multiple Perl processes).
```
#PSIsigma-db-v.1.0.pl [sorted gtf] [Chromosome name] [minimal number for novel junction] [short read] [irmode]
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 1 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 2 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 3 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 4 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 5 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 6 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 7 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 8 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 9 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 10 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 11 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 12 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 13 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 14 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 15 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 16 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 17 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 18 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 19 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 20 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 21 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf 22 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf X 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf Y 5 1 0 &
perl ~/PSI-Sigma-1.9r/PSIsigma-db-v.1.0.pl Homo_sapiens.GRCh38.100.sorted.gtf MT 5 1 0 &
wait
cat *.db.tmp > PSIsigma1d9r.db
cat *.bed.tmp > PSIsigma1d9r.bed
rm *.db.tmp
rm *.bed.tmp
```
### Step 3: `--name PSIsigma1d9r` will make PSI-Sigma believe that `PSIsigma1d9r.db` has been generated.
```
perl ~/PSI-Sigma-1.9r/dummyai.pl --gtf Homo_sapiens.GRCh38.100.sorted.gtf --nread 10 --name PSIsigma1d9r --type 1 --fmode 3
```
