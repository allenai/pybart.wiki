# Introduction
pyBART's evaluation procedure is mentioned in the Evaluation section of [pyBART: Evidence-based Syntactic Transformations for IE](https://arxiv.org/abs/2005.01306).

Basically we extract patterns (i.e. shortest labeled path between entity pairs of a Relation Extraction dataset, and trigger words) from training examples and then apply them on dev set, and filter those who hurt performance and apply the remaining ones on the test set to achieve scores. We repeat this procedure for each type of representation (basic UD / EnhancedUD / BART) and compare the results.

{We also compared the economy level (that is, the amount of patterns needed per recall level), but we needed to tweak some of the internals of Spike and it is not part of the attached lib. (TBD?)}

# Prerequisites
Accordingly, the following are the things you will need for this evaluation:

* First, you'll need the specific version of spike that is compliance with the evaluation code and which is located in the [Spike repo](https://github.com/allenai/spike/tree/197106a2fe28c6f62cd99a3c36db6c83dabb2217) (or downloadable from the [archive](https://github.com/allenai/spike/archive/197106a2fe28c6f62cd99a3c36db6c83dabb2217.zip)). {Yes, you'll need permissions to view this, but in the future we aim to add a sliced version which can be publicized. (TBD?)}
* for Spike to work you'll need [odinson](https://github.com/lum-ai/odinson)
* for Odinson to work you'll need [sbt](https://www.scala-sbt.org/index.html) (good luck!).

# Running the evaluation
This procedure consists of the following steps:
1. run an odinson backend and bringing up odin-wrapper
2. Generating patterns from train dataset
3. Annotating dev/test datasets (for indexing)
4. indexing the annotated data by Spike
5. evaluating

We have a python module (named rule_based.py, located in the [rule_based branch](https://github.com/allenai/pybart/blob/rule_based/rule_based.py)) that implements all of the steps, and a bash scripts to run each step at a time.

The following is the bash script which combines all the steps needed in order to run the evaluation, except for some parameters that should be adjusted (uppercased for clarity). {proper disclosure: I didn't check this script as a whole, rather I used parts of it in the past and for the sake of preservation combined it here. (TBD?)}

```bash
#!/bin/bash

cd spike/server

### let's start with bringing up odin-wrapper
sudo docker-compose up odin-wrapper &

### Generate (for train) and Annotate (for dev/test):
python rule_based.py -a generate SOME_PARAM_LIST
python rule_based.py -a annotate -d dev &
python rule_based.py -a annotate -d test &

wait
echo "finished annotating"

### (you might need to do the following instructions, for each odinson folder you want to use e.g. train/test or UD/enhancedUD/BART-config1/etc).
### copy the annotated data to the odinson folder
cp -r spike/server/resources/datasets/SPECIFIC_NAME/ann ODINSON_LOCATION/docs


cd ODINSON_LOCATION
### before running the indexing you should fix some things in the odinson folder (just replace FILL1/FILL2 with the strings to replace,
###		notice that we want to replace whatever they have there (something like ${user.home}/data/odinson) to our ODINSON_LOCATION):
sed -i "s/FILL1/FILL2/g" extra/src/main/resources/application.conf
sed -i "s/FILL1/FILL2/g" core/src/main/resources/reference.conf

### to run the indexing process:
sbt "extra/runMain ai.lum.odinson.extra.IndexDocuments"


### Choose a port for the backend e.g. 9000
### to run an odinson backend:
sbt "project backend" "run $PORT_NUMBER"

### but if you don't want it to block, use:
# screen -d -m sbt "project backend" "run $PORT_NUMBER"

### evaluate:
cd ../spike/server
python rule_based.py -a eval SOME_PARAM_LIST_2
```

# Citing:
If you use the evaluation please cite
```bibtex
@misc{tiktinsky2020pybart,
    title={pyBART: Evidence-based Syntactic Transformations for IE},
    author={Aryeh Tiktinsky and Yoav Goldberg and Reut Tsarfaty},
    year={2020},
    eprint={2005.01306},
    archivePrefix={arXiv},
    primaryClass={cs.CL}
}
```