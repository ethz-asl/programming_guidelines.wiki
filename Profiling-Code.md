### GProf: non intrusive overall timing.
Install google performance tools:
```
sudo apt-get install google-perftools
```

Then when you run your code, you need to define CPUPROFILE and LD_PRELOAD

```
CPUPROFILE=/tmp/your_executable.prof LD_PRELOAD=/usr/lib/libprofiler.so.0 /path/to/executable
```

Finally, generate the call-graph pdf:

```
google-pprof --pdf /path/to/executable /tmp/executable.prof > tmp.pdf
```

Gprof is sampling based, so you can change the frequency to get higher precision:
```
CPUPROFILE_FREQUENCY=x
```
where the default x = 100 (value is in Hz).