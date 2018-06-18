Welcome to the **Jsundials** wiki!

The **Jsundials** project aims at facilitate the use of the [sundials libraries](https://computation.llnl.gov/projects/sundials) to the Java developers. 

The Sundials suite is a collection of solvers of Ordinary Differential Equations (ODE) and Differential Algebraic Equations (DAE) written in C. 

The Jsundials project was born when we designed an extension of the tool **ERODE** ([git](https://github.com/IMTAltiStudiLucca/ERODE) , [distribution](http://sysma.imtlucca.it/tools/erode/)) , originally designed for the evaluation and reduction of systems of ODEs ERODE now supports the evaluation and reduction of systems of semi-explicit DAEs. 

The tool is written in Java and we decided to integrate two sundials solvers: **CVODE** for the evaluation of ODEs and **IDA** for the evaluation of DAEs.

Originally ERODE featured a widely-known solver, namely, the Commons Apache. We provide in Jsundials a faster solver for ODEs that has a very similar Java interface to the one which is used in the Apache library. Ultimately, if you've been writing code that relies on the Commons Apache library it will be very easy to switch to our brand new library that relies on the CVODE solver. 

PLEASE NOTE: in order to work properly some dynamic libraries are needed and you can find some pre-compiled dynamic libraries for the most common architectures [here](https://github.com/stefanotognazzi/Jsundials/tree/master/libraries).