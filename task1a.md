# Please write your answers for Task 1A here ...

Activity 1: vboxuser

Activity 2: /home/vboxuser/Downloads

Activity 3:

mkdir task1
cd task1
sudo apt install pipx
pipx install gdown
pipx ensurepath
source ~/.bashrc
gdown "https://drive.google.com/uc?export=download&id=1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh" -O myfirsttask.xlsx

Activity 4:

sudo apt install xlsx2csv
xlsx2csv myfirsttask.xlsx
sudo apt install csvkit
in2csv myfirsttask.xlsx > scores-1.csv
csvcut -C srl scores-1.csv > cleaned.csv

Activity 5:

In Scores-1 ---> 40722

In all files(i.e. Scores-1, Scores-2, Scores-3)----> 95159

code:

xlsx2csv myfirsttask.xlsx . -a
grep -i "Tamil Nadu" Centres.csv | cut -d',' -f1 > tn_codes.txt
while read code; do   grep "$code" Scores-*.csv; done < tn_codes.txt | sort | uniq > tn_unique_matches.csv
wc -l tn_unique_matches.csv

for Just counting Scores-1:

while read code; do   grep "$code" Scores-1.csv; done < tn_codes.txt | wc -l



