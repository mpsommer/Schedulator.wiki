# Running a simulation
Running a simulation involves invoking the Job_Submitter.py script with the required command line arguments:

python Job_Submitter.py (workload file(.swf)) (dag_config file) (submit time of first dag job) (total sys procs)

# DAG config file

A DAG config file format looks like this:

t: 0 100 100 1  
t: 1 200 200 1  
t: 2 200 200 1  
t: 3 300 300 1  
e: 1 3  
e: 0 1  
e: 0 2  
e: 2 3  

where T indicates a task(in this case a job) and a node on a Networkx graph, and E indicates an edge between two nodes.  
task: id req act #procs  
edge: from to  

For the tasks, id = job id, req = requested time, act = actual time, and #procs = # of procs the job requires.
For the edges, the numbers correspond to the job id's of the tasks


