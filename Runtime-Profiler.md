This document aims to explain this branch's implementation (Runtime-Profiler). This container-based profiler captures system resource data within the container and the code base profile with TAU.

# Installation and Usage

This step is needed to access the directory of the runtime-profiler.

`cd runtime-profiler`


Build the docker container in this example the container name is tagged as app-example:latest.

`docker build -t app-example:latest .`

To run profiler, specify container name and image name as arguments.

`sh profile.sh profiler app-example:latest`

# How to profile your plugin

To profile to your application edit the entrypoint of the Dockerfile to reflect the command to run the program. For example, the profiler.py accepts two arguments [application command] and [where to store data] data can be stored in a locally mounted directory by choosing "local" or sent to beehive directly using "beehive".

This example below profiles python code `firstprime.py` while also using TAU `tau_python -ebs -T serial,python [python code filename]`. For more information on using TAU refer to this [documentation](https://www.cs.uoregon.edu/research/paracomp/tau/tauprofile/docs/usersguide.pdf)

`CMD ["sh", "-c", "python profiler.py 'tau_python -ebs -T serial,python firstprime.py’ local”]`

### Example of TAU Profiling

Refer to the `firstprime.py` sample code. The code block below captures a snapshot of functions executed before. Including snapshots generates output files profile.0.0.0 and snaphot.0.0.0 . 

```
import pytau

pytau.snapshot("before func")
def firstPrimeAfter(x):
        import math
        current = x + 1
        sqrtno = math.sqrt(current)
        while True:
                #search for primes starting at x until it finds one
                #break once found a prime
                for potentialfactor in range(2,current):
                        # start at 2 because 1 will always be a factor
                        # go all the way up to the sqrt of current looking for a factor
                        if current % potentialfactor == 0:
                                # Found factor. not prime
                                break # move on to next number
                        elif potentialfactor >= sqrtno:
                                #print("The first prime number after {} is {}".format(x,current))
                                return current
                current += 1
pytau.snapshot("mid func")

for i in range(100000):
    firstPrimeAfter(i)
```

### Visualizing Profile Data 

To visualize the profile files generated you run `plot.py` in the same directory the files are generated. `plot.py` is not fully developed to a stable version yet. 

Refer to the [tau profile visualization](https://www.cs.uoregon.edu/research/tau/docs/paraprof/ch01.html#paraprof.usage) because paraprof needs to be installed locally on the machine.

```python plot.py```

These screenshots show visual outputs of running `plot.py`

<img width="400" alt="Screen Shot 2022-07-27 at 4 41 58 AM" src="https://user-images.githubusercontent.com/23488479/181825961-04727015-9647-4f82-b9f7-8ba38f49898b.png">
<img width="400" alt="Screen Shot 2022-07-27 at 4 37 52 AM" src="https://user-images.githubusercontent.com/23488479/181826005-220d5550-6ade-4d57-9841-639c72989a97.png">

<img width="270" alt="image" src="https://user-images.githubusercontent.com/23488479/181827142-cd128bd8-daa5-461a-a8cd-4367af0be6ae.png">




