## Welcome!
Hello and welcome to the OpenMemDB wiki.

This will serve as the starting point to some useful resources and documentation on this DBMS.

## What exactly is OpenMemDB?
OpenMemDB is an open-source (MIT license) implementation of a non-blocking, in-memory database engine. Created by a senior design group from the University of Central Florida(UCF), it utilizes a multiprocessing framework ([Tervel](http://ucf-cs.github.io/Tervel/index.html)) created by the Scalable and Secure Systems Lab within the College of Engineering and Computer Science at UCF.

## Goal for the project
An ANSI SQL compliant, performant, and wait-free database engine.

## Developers
Explanation of some decisions as well as internal design of the DBMS data objects can be found on the [Internals](internals) page.
Also make sure to check out the [Resources](resources) page as you get up to speed or want ideas on features to integrate into the project.

##### Quick-build
1. Pull the repo
  1. git checkout experiment_hw
2. git submodule init
3. git submodule update
4. install gflags with headers
  4. confirm gflags is version 2.1+
5. cd to Tervel/tervel/tests
6. make allTervel
7. Cry at warnings (VERY IMPORTANT)
8. cd ../../../database
9. make
10. ./openmemdb