# Resources and onspiration from other simulation packages and modelers


## Python based DES packages

SimPy
-----

According to https://gitlab.com/team-simpy/simpy/-/issues/152, it appears that the maintainer will try to make sure that SimPy remains compatible with future Python releases (including type annotations) but that new features will have to be added by others and that there would be a high bar for merging them - (1) not complicating core SimPy; and (2) not regressing simulation performance.

So, if the core engine provided by SimPy is sufficient for obflowsim, then I could use it knowing I'd have to build supporting tools around it (e.g. output analysis, animation, logging, ...). 

Obviously, I have a decent amount of experience with SimPy and there is a decent amount of activity in the Google Group and on Stack Overflow.

The Grotto Networking page - https://www.grotto-networking.com/DiscreteEventPython.html, has some nice examples of creating higher level abstractions on top of SimPy to make modeling easier.

- https://gitlab.com/team-simpy/simpy
- https://simpy.readthedocs.io/en/latest/
= https://www.grotto-networking.com/DiscreteEventPython.html
- https://bitsofanalytics.org/posts/simpy-getting-started-patflow-model/simpy-getting-started
- https://bitsofanalytics.org/posts/simpy-oo-patflow-model/simpy-oo-patflow-model
- https://bitsofanalytics.org/posts/simpy-vaccine-clinic-part1/simpy_getting_started_vaccine_clinic
- https://bitsofanalytics.org/posts/simpy-vaccine-clinic-part2/simpy_vaccine_clinic_improvements

desmod
-------

This package relies on SimPy under the hood for the simulation kernel. It's goal is to make it easier to create large scale simulation models by introducing a component architecture with connection objects between components. It also adds some simulation niceties such as configuration management, logging, monitoring and probes. 

The main developer is also the current maintainer of SimPy.

salabim
-------

https://www.salabim.org/

This is a "batteries included" Python based DES package. 

DESpy
------

Arnie Buss's port of SimKit from Java to Python. See my email exchange with him.

- https://pypi.org/project/DESpy/
- https://github.com/ahbuss/DESpy

Py-DES
------

This is a new Python based DES package.

- https://github.com/vitostamatti/pydes
- https://pydes.readthedocs.io/en/latest/
- https://medium.com/@vitostamatti1995/discrete-event-simulation-in-python-8baf9694948f

DE-Sim
------

This is another new (2020) based package. There is a paper in JOSS. However, there have been no commits since 2020. The developers seem to be from the medical community and have used this for "whole cell simulation". They position this package as being better integrated with the Python data science world (?) and as being the only OO DES package in Python (?).

- https://github.com/KarrLab/de_sim
- https://joss.theoj.org/papers/10.21105/joss.02685
- https://docs.karrlab.org/de_sim/master/1.0.5/source/de_sim.html

Simulus
--------

This is another new (2019) based package. No commits in 5 years.

- https://github.com/liuxfiu/simulus
- https://simulus.readthedocs.io/en/latest/index.html

## Simbits - modeling ideas

- [Grotto networking](https://www.grotto-networking.com/DiscreteEventPython.html#Intro) - nice collection of blog posts and code related to using SimPy for computer network modeling. 
- [Creating custom resources in SimPy](http://simpy.readthedocs.io/en/latest/examples/latency.html) - example from the SimPy docs
- [desmod examples](https://desmod.readthedocs.io/en/latest/examples/index.html) - focuses on more complex, larger scale models than the SimPy examples
- [monitoring a fridge in SimPy](https://bitbucket.org/snippets/benhowes/MKLXy/simpy30-fridge) - simulating, controlling and observing a fridge

## Logging and tracing

In [ns-3](https://www.nsnam.org/), *tracing* is for simulation output and *logging* for debugging, warnings and errors.

- https://www.nsnam.org/docs/release/3.29/manual/html/tracing.html
- https://www.nsnam.org/docs/release/3.29/manual/html/data-collection.html

SimPy does not have any monitoring or logging built in. Here are some examples:

- [monitoring a fridge in SimPy](https://bitbucket.org/snippets/benhowes/MKLXy/simpy30-fridge) - simulating, controlling and observing a fridge

General logging resources:

- https://docs.python.org/3/library/logging.html
- https://guicommits.com/how-to-log-in-python-like-a-pro/
- [Strong opinions on how to do logging](https://www.palkeo.com/en/blog/python-logging.html) - The ``extra=<dict>`` param lets you add contextual info to log message.
- [Loguru](https://github.com/Delgan/loguru) - builds on top of standing logging module
    * uses notion of sinks which seem to be used in simulation tracing
    * adds a TRACE level
- [structlog]() is another option for structured logging (dicts instead of just string messages)
- [Open Telmetry](https://opentelemetry.io/docs/instrumentation/python/) - "an observability framework – an API, SDK, and tools that are designed to aid in the generation and collection of application telemetry data such as metrics, logs, and traces"

## Other open source simulation projects

- [Vehicle traffic simulation with SUMO](http://www.sumo.dlr.de/userdoc/Sumo_at_a_Glance.html) - includes [tutorials](http://sumo.dlr.de/wiki/Tutorials)

## Visualization tools

- [Tidygraph](http://www.data-imaginist.com/2017/Introducing-tidygraph/) - maybe for representing flow networks visually?



