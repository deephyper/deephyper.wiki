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

## Some tips

### Documentation

The documentation can be accessed at [deephyper.readthedocs.io](https://deephyper.readthedocs.io/)

### Transfering data between Theta and your local machine

From Theta to your laptop:
```console
foo@mylaptop:~> scp -r username@theta.alcf.anl.gov:/path_to_file /path_on_local_machine
```

From your laptop to Theta:
```console
foo@mylaptop:~> scp -r /path_on_local_machine username@theta.alcf.anl.gov:/path_to_file
```

### Contacts

* Prasanna - [pbalapra@anl.gov](mailto:pbalapra@anl.gov)
* Romain - [romainegele@gmail.com](mailto:romainegele@gmail.com)
* Misha - [msalim@anl.gov](mailto:msalim@anl.gov)
* Romit - [rmaulik@anl.gov](mailto:rmaulik@anl.gov)

# Part 1 - Local Machine

## Install

Before starting it is required to have Anaconda/Conda available at [Anaconda installation](https://docs.anaconda.com/anaconda/install/). We also recommend you to use the [Visual Studio Code Editor](https://code.visualstudio.com/) for some visualization part of this tutorial. If you install Visual Studio Code we are going to use two plugins that you can install:
* Rainbow CSV - [link for installation](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv)
* SandDance - [link for installation](https://marketplace.visualstudio.com/items?itemName=msrvida.vscode-sanddance)

```console
foo@mylaptop:~> mkdir sandbox
foo@mylaptop:~> cd sandbox/
foo@mylaptop:~/sandbox> conda create -n dh-env python=3.7
foo@mylaptop:~/sandbox> source activate dh-env
(dh-env) foo@mylaptop:~/sandbox> pip install 'deephyper[analytics]'
```

Create a deephyper project. It is just a Python package where your different problems will be defined.

```console
(dh-env) foo@mylaptop:~/sandbox> deephyper start-project dh_projects
(dh-env) foo@mylaptop:~/sandbox> cd dh_projects/dh_projects/
```

## Example 1 - AutoML with the Breast Cancer Wisconsin dataset 

We are going to start by looking at the famous [breast cancer Wisconsin dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html) available in Scikit-learn.


|  Characteristics  |     Values     |
|-------------------|:--------------:|
| Classes           |        2       |
| Samples per class |  212(M),357(B) |
| Samples total     |       569      |
| Dimensionality    |       30       |
| Features          | real, positive |

After looking at the characteristics of our dataset let us try a baseline classifier to evaluate the difficulty of our problem. Execute the following commands in your Python shell:

```python
>>> from sklearn.neighbors import KNeighborsClassifier
>>> from deephyper.baseline import BaseClassifierPipeline
>>> from sklearn.datasets import load_breast_cancer
>>> load_data = lambda : load_breast_cancer(return_X_y=True)
>>> baseline_classifier = BaseClassifierPipeline(KNeighborsClassifier(), load_data)
>>> baseline_classifier.run()
Not Weighted Accuracy:  0.9521276595744681
```

Now that we have a baseline let us see if we can find something better. We are going to create our first deephyper problem called `breast_cancer`. First, verify that you are inside the `dh_projects/dh_projects/` folder, then create the problem with the deephyper command line:

```console
(dh-env) foo@mylaptop:~/sandbox/dh_projects/dh_projects> deephyper new-problem breast_cancer
(dh-env) foo@mylaptop:~/sandbox/dh_projects/dh_projects/breast_cancer> cd breast_cancer/
```

By curiosity, you can check the content of the files in this folder. You should have 3 files: `load_data.py`, `problem.py` and `run.py`. We advise you to follow this organization but if you feel confident enough with Python modify is as you which. For this first example, we are lucky because we need only to edit one file, open `run.py` and replace the present code by the following one:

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

Now run the following command line to execute the previous problem:
```console
(dh-env) foo@mylaptop:~/sandbox/dh_projects/dh_projects/breast_cancer> python -m deephyper.search.hps.ambs --problem deephyper.benchmark.hps.autosklearn1.Problem --run dh_projects.breast_cancer.run.run --evaluator subprocess --max-evals 200
```

You should quickly start seeing outputs in your terminal with the prefix `DH-OUTPUT`. While you can wait for the execution to reach the 200 evaluations defined by the `--max-evals` argument you can also download a result file we provide you at LINK. You can also open the local `results.cv` file you have located at `dh_projects/dh_projects/breast_cancer/results.csv`. Open this file with Visual Studio Code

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