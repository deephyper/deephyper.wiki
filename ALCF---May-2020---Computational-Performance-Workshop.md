# Introduction

## Idea and Spirit

* Know what you are doing and what you want to do
* Reduce the effort required to find a good predictive model
* For AI amateurs:
  * Providing a tool to explore more about the complexity of these technics
* For AI users but not experts:
  * Providing a tool to use AI capabilities quickly and efficiently


## What are we going to do?

Over 4 examples we are going to discover the different ideas used in automatic machine and deep learning.

* Example 1 - AutoML with the Breast Cancer Wisconsin dataset 

* Example 2 - Hyperparameter search for Deep Neural Networks

* Example 3 - AutoDL with Neural Architecture Search for Deep Neural Networks

## Good Practice

* Always have a baseline model before using DeepHyper
* Always test on your local machine first
* Always test in a debug-queue first: `debug-cache-quad` or `debug-flat-quad`
* Always take the time to analyze and understand the results of each experiment before submitting many

# Part 1 - Local Machine

## Install

```console
foo@mylaptop:~> mkdir sandbox
foo@mylaptop:~> cd sandbox/
foo@mylaptop:~/sandbox> conda create -n dh-env python=3.7
foo@mylaptop:~/sandbox> source activate dh-env
(dh-env) foo@mylaptop:~/sandbox> pip install 'deephyper[analytics]'
```

```console
(dh-env) foo@mylaptop:~/sandbox> deephyper start-project dh_projects
(dh-env) foo@mylaptop:~/sandbox> cd dh_projects/dh_projects/
```

## Example 1 - AutoML with the Breast Cancer Wisconsin dataset 

```python
>>> from sklearn.neighbors import KNeighborsClassifier
>>> from deephyper.baseline import BaseClassifierPipeline
>>> from sklearn.datasets import load_breast_cancer
>>> load_data = lambda : load_breast_cancer(return_X_y=True)
>>> baseline_classifier = BaseClassifierPipeline(KNeighborsClassifier(), load_data)
>>> baseline_classifier.run()
Not Weighted Accuracy:  0.9521276595744681
```

```console
(dh-env) foo@mylaptop:~/sandbox> deephyper new-problem breast_cancer
```

In a `run.py` file:

```python
import numpy as np

from deephyper.search.hps.automl.classifier import autosklearn1


def load_data():
    from sklearn.datasets import load_breast_cancer

    X, y = load_breast_cancer(return_X_y=True)
    print(np.shape(X))
    print(np.shape(y))
    return X, y


def run(config):
    return autosklearn1.run(config, load_data)
```

```console
(dh-env) foo@mylaptop:~/sandbox> python -m deephyper.search.hps.ambs --problem deephyper.benchmark.hps.autosklearn1.Problem --run deephyper.benchmark.hps.autosklearn1.run_breast_cancer.run --evaluator subprocess
```

```console
deephyper-analytics hps -p results.csv
```

## Example 2 - Hyperparameter search for Deep Neural Networks

## Example 3 - AutoDL with Neural Architecture Search for Deep Neural Networks

# Part 2 - Theta

## Install

```console
foo@thetalogin:~> cd /projects/datascience/foo/
foo@thetalogin:/projects/datascience/foo> mkdir sandbox
foo@thetalogin:/projects/datascience/foo> cd sandbox/
foo@thetalogin:/projects/datascience/foo/sandbox> echo "module load miniconda-3.6/conda-4.5.12" >> ~/.bashrc
foo@thetalogin:/projects/datascience/foo/sandbox> source ~/.bashrc
foo@thetalogin:/projects/datascience/foo/sandbox> python -m venv --system-site-packages dh-env
foo@thetalogin:/projects/datascience/foo/sandbox> source dh-env/bin/activate
(dh-env) foo@thetalogin:/projects/datascience/foo/sandbox> pip install 'deephyper[analytics]'
(dh-env) foo@thetalogin:/projects/datascience/foo/sandbox> balsam init dh_db
(dh-env) foo@thetalogin:/projects/datascience/foo/sandbox> source balsamactivate dh_db
[BalsamDB: dh_db] (dh-env) foo@thetalogin:/projects/datascience/foo/sandbox> balsam app --name EVO --exec "$(which python) -m deephyper.search.nas.regevo"
```

## Create and Submit a Job
```console
[BalsamDB: dh_db] (dh-env) foo@thetalogin:/projects/datascience/foo/sandbox> balsam job --name adrp_debug --workflow adrp_debug --app EVO --num-nodes 1 --args "--evaluator balsam --problem covid19NAS.adrp_p1.problem.Problem" 
[BalsamDB: dh_db] (dh-env) foo@thetalogin:/projects/datascience/foo/sandbox> balsam submit-launch --job-mode mpi -n 4 -t 30 -q debug-cache-quad -A datascience --wf-filter adrp_debug
```