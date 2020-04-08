# Part 1 - Local Machine

## Install

```console
foo@mylaptop:~> mkdir sandbox
foo@mylaptop:~> cd sandbox/
foo@mylaptop:~/sandbox> conda create -n dh-env python=3.7
foo@mylaptop:~/sandbox> source activate dh-env
(dh-env) foo@mylaptop:~/sandbox> pip install 'deephyper[analytics]'
```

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