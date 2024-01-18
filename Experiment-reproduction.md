All experimental results in the manuscript of NeuralTE can be reproduced step by step.

### Step 1: Generate the dataset based on the Repbase database. 
The dataset comprises TEs corresponding to different superfamilies and non-TEs, including tandem repeats, satellites, microsatellites, simple repeats, multi-copy genes, and pseudogenes (a total of 733 sequences), along with 1000 random sequences.

```bash
# preprocess repbase database (including merging repbase subfiles, connecting LTR termini and internal sequences, filtering incomplete LTR transposons, etc.)
# Inputs:
#        repbase_dir: directory containing all Repbase files
#        out_dir: output directory containing the preprocessed results
# Outputs:
#        all_repbase.ref: all Repbase database sequences
python ${pathTo}/utils/preprocess_repbase.py \
--repbase_dir ${pathTo}/RepBase${version}.fasta \
--out_dir ${out_dir}
# e.g., my command: 
# python /home/hukang/NeuralTE/utils/preprocess_repbase.py \
# --repbase_dir /home/hukang/RepBase28.06.fasta/ \
# --out_dir /home/hukang/NeuralTE_experiment/Dataset1

# Program Output:
# non_TE_count: 733
# pre-processed Repbase database sequence size: 55767, total species num: 1531
```


### Step 2: Obtain information such as TSDs, domains, and termini.
Align the `all_repbase.ref` from the output directory of the previous step to the downloaded genome assemblies. Since our `Trainer.py` includes these preprocessing steps, we can directly call the training script.

```bash
# Data preprocess
# Inputs:
#        all_repbase.ref: all sequences produced by Step 1
#        genome.info: Modify the 'genome.info' file in the ${pathTo}/NeuralTE/data directory. Ensure that 'Scientific Name' corresponds to the species names in ` all_repbase.ref`, and 'Genome Path' should be an absolute path.
# Outputs:
#        all_repbase.ref: dataset containing TSD and termini information
#        all_repbase.ref.domain: mapping file indicating the positions of TEs and domains
python ${pathTo}/NeuralTE/src/Trainer.py \
--data ${Step1_out_dir}/train.ref \
--genome ${pathTo}/NeuralTE/data/genome.info \
--is_train 1 \
--is_predict 0 \
--use_TSD 1 \
--use_domain 1 \
--use_terminal 1 \
--only_preprocess 1 \
--outdir ${outdir} \
--thread ${threads_num}
# e.g., my command: 
# python /public/home/hpc194701009/NeuralTE/src/Trainer.py \
# --data /public/home/hpc194701009/NeuralTE/data/all_repbase.ref \
# --genome /public/home/hpc194701009/NeuralTE/data/genome.info.bak \
# --is_train 1 \
# --is_predict 0 \
# --use_TSD 1 \
# --use_domain 1 \
# --use_terminal 1 \
# --only_preprocess 1 \
# --outdir /public/home/hpc194701009/NeuralTE/NeuralTE_experiment/Dataset1 \
# --thread 40
```

### Step 3: Reproduction of Experiment for Dataset 1. 
The all_repbase.ref generated in Step 2 is split into training and testing sets in a ratio of 8:2. The NeuralTE model is trained using the training set, and the trained model is subsequently tested.

```bash
# 3.1. Split train and test datasets
# Inputs:
#        data_path: all_repbase.ref
#        out_dir: Output directory for the divided dataset
#        ratio: Ratio of training set to test set
# Outputs:
#        train.ref: 80% of all_repbase.ref forming the training set
#        test.ref: 20% of all_repbase.ref forming the test set
python ${pathTo}/utils/split_train_test.py \
 --data_path ${Step1_out_dir}/all_repbase.ref \
 --out_dir ${out_dir} \
 --ratio 0.8
# e.g., my command:
# python /home/hukang/NeuralTE/utils/split_train_test.py \
# --data_path /home/hukang/NeuralTE_experiment/Dataset1/all_repbase.ref \
# --out_dir /home/hukang/NeuralTE_experiment/Dataset1/ \
# --ratio 0.8

# Program output:
# Train dataset sequence size: 34043, total species num: 473
# Test dataset sequence size: 8523, total species num: 390

# 3.2 Skip re-identifying domain information in train.ref and test.ref
cp ${outdir}/all_repbase.ref.domain ${outdir}/train.ref.domain
cp ${outdir}/all_repbase.ref.domain ${outdir}/test.ref.domain
# e.g., my command:
# cp /home/hukang/NeuralTE_experiment/Dataset1/all_repbase.ref.domain /home/hukang/NeuralTE_experiment/Dataset1/train.ref.domain
# cp /home/hukang/NeuralTE_experiment/Dataset1/all_repbase.ref.domain /home/hukang/NeuralTE_experiment/Dataset1/test.ref.domain

# 3.3 Train NeuralTE model
# Inputs:
#        data: train.ref
# Outputs:
#        model_${time}.h5: Generate an h5 format file in the ${pathTo}/NeuralTE/models directory
python ${pathTo}/NeuralTE/src/Trainer.py \
 --data ${Step3.1_out_dir}/train.ref \
 --is_train 1 \
 --is_predict 0 \
 --use_TSD 1 \
 --outdir ${outdir} \
 --thread ${threads_num}
# e.g., my command:
# python /home/hukang/NeuralTE/src/Trainer.py \
# --data /home/hukang/NeuralTE_experiment/Dataset1/train.ref \
# --is_train 1 \
# --is_predict 0 \
# --use_TSD 1 \
# --outdir /home/hukang/NeuralTE_experiment/Dataset1 \
# --thread 40

# Program output:
# Trained model is stored in: /home/hukang/NeuralTE/configs/../models/model_2024-01-11.10-21-0.h5
# Running time of model Trainer: 307.9433 s

# 3.4 Test NeuralTE model
# Inputs:
#        data: test.ref
#        model_path: NeuralTE model generated in Step 3.3
# Outputs:
#        classified.info: Classification labels corresponding to TE names
#        classified_TE.fa: Classified TE library
python ${pathTo}/NeuralTE/src/Classifier.py \
 --data ${Step3.1_out_dir}/test.ref \
 --model_path ${pathTo}/NeuralTE/models/model_${time}.h5 \
 --use_TSD 1 \
 --is_predict 0 \
 --outdir ${outdir} \
 --thread ${threads_num}
# e.g., my command:
# python /home/hukang/NeuralTE/src/Classifier.py \
# --data /home/hukang/NeuralTE_experiment/Dataset1/test.ref \
# --model_path /home/hukang/NeuralTE/models/model_2024-01-11.10-21-0.h5 \
# --use_TSD 1 \
# --is_predict 0 \
# --outdir /home/hukang/NeuralTE_experiment/Dataset1 \
# --thread 40
```
#### Program output:
![image](https://github.com/CSU-KangHu/NeuralTE/assets/22925278/3aa0a08d-180a-435c-9662-64e322fcc02a)

### Step 4: Replication of NeuralTE ablation experiments based on Dataset 1. 
Input the all_repbase.ref generated in Step 2 into CrossValidator.py. Conduct ablation experiments for a specific feature by setting `--use_TSD`, `--use_terminal`, `--use_domain`, `--use_ends`, and `--use_kmers` to `0`, respectively.

```bash
# Inputs:
#        data: all_repbase.ref
# Outputs:
#        Evaluation of metrics
python ${pathTo}/NeuralTE/src/CrossValidator.py \
 --data ${Step1_out_dir}/all_repbase.ref \
 --use_TSD 1 \
--use_terminal 1 \
--use_domain 1 \
--use_ends 1 \
--use_kmers 1 \
--is_predict 0 \
--threads 40 
# e.g., my command: 
# python /home/hukang/NeuralTE/src/CrossValidator.py \
# --data /home/hukang/NeuralTE_experiment/Dataset1/all_repbase.ref \
# --use_TSD 1 \
# --use_terminal 1 \
# --use_domain 1 \
# --use_ends 1 \
# --use_kmers 1 \
# --is_predict 0 \
# --threads 40
```

### Step 5: Replication of experiments on Dataset 2. 
Dataset 2 is derived from Dataset 1 by filtering out superfamilies that ClassifyTE cannot recognize. The implementation steps are identical to Step 3, and therefore, not elaborated further.

### Step 6: Replication of Dataset 3 Experiment. 
Dataset 3 is created by partitioning the species from all_repbase.ref into training and testing sets in an 8:2 ratio. The implementation steps mirror those of Step 3 and are, therefore, not further elaborated. 
#### Program output:
![image](https://github.com/CSU-KangHu/NeuralTE/assets/22925278/28107290-688d-4fdc-b96a-c0ea96b56cbf)

### Step 7: Replication of NeuralTE ablation experiment based on Dataset 4. 
Non-autonomous DNA transposons were extracted from all_repbase.ref generated in Step 2, following the same procedures as in Step 4, and are thus not reiterated. The command for extracting non-autonomous DNA transposons is provided below.

```bash
# Inputs:
#        data_path: all_repbase.ref
#        outpath: all_repbase.non_auto.ref
python ${pathTo}/NeuralTE/utils/extract_non_auto_DNA.py \
 --data ${Step1_out_dir}/all_repbase.ref \
 --out_path ${out_dir}/all_repbase.non_auto.ref
# e.g., my command: 
# python /home/hukang/NeuralTE/utils/extract_non_auto_DNA.py \
# --data /home/hukang/NeuralTE_experiment/Dataset1/all_repbase.ref \
# --out_path /home/hukang/NeuralTE_experiment/Dataset4/all_repbase.non_auto.ref
```

#### Program Output:
```
Non-autonomous DNA number: 5167
Non-autonomous DNA type:
{'Tc1-Mariner': 911, 'Mutator': 760, 'PIF-Harbinger': 836, 'hAT': 2111, 'P': 77, 'Transib': 54, 'CACTA': 354, 'Merlin': 64}
```

### Step 8: Reproduction of Dataset 5 Experiment. 
Extract the rice species from all_repbase.ref generated in Step 2 as the test set, with the remaining species serving as the training set. The implementation steps mirror those of Step 3 and are therefore not further elaborated. The commands for extracting individual species are provided below.

Commands:
```bash
# 8.1 Extract rice transposons from all_repbase.ref as the test set, with the remaining species as the training set
python ${pathTo}/NeuralTE/utils/extract_species.py \
 --data_path ${Step1_out_dir}/all_repbase.ref \
 --out_dir ${out_dir} \
 --species 'Oryza sativa'
# e.g., my command:
# python /home/hukang/NeuralTE/utils/extract_species.py \
# --data_path /home/hukang/NeuralTE_experiment/Dataset1/all_repbase.ref \
# --out_dir /home/hukang/NeuralTE_experiment/Dataset5/ \
# --species 'Oryza sativa'
```

#### Program Output: 
![image](https://github.com/CSU-KangHu/NeuralTE/assets/22925278/f0c58e07-586b-47a2-ab88-db4ec567d623)

When calculating macro-averaged metrics, we exclude categories with `support=0`.

### Step 9: Replication of the Experiment with Dataset 6. 
Following the same experimental replication process as in Step 8 with Dataset 5, which is not reiterated here. When extracting transposons for maize, the parameters were configured as --species 'Zea mays'.

### Step 10: Replication of the Experiment with Dataset 7. 
Following the same experimental replication process as in Step 3, which is not reiterated here. The training set comprises transposons from Dataset 1, excluding the species Oryza sativa, Danio rerio, and Zea mays.
