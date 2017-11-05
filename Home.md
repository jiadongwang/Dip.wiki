Welcome to the Dip wiki!

Jiadong's TODOs: 
 1. Finish up the part of distributed parallel: r967, r970, r971, r972, r973, r1012 
 1. Do DFS to find disconnected components when finding set-partitioning constraints: r976, r978, r984, r1013
 1. presolve+cuts, then hmetis
 1. Presolve: consider the differences of presolve when users provide
 1. Miscellaneous bug fix and improvement: r1032 (causes conflicts)
 1. Deal explicitly with the case of infeasibility of the subproblems.
 1. Implementing the OSI interface on top of DIP.

Medium-term TODOs:
 1. Make it possible to abort solves in other threads once one thread fins a solution.
 1. Add automatic parsing of extra include directories to setup.py (same as libraries)
 1. Make path conversion work correctly in MSys (with or without Cygpath)
 1. Move !createMasterProblem and initSetup out of !DecompAlgo base class.
 1. Move functions that !DipPy over-rides into !DecompApp.
 1. Make sure time limits are imposed on subproblem solves in a uniform way.
 1. Make it possible to pass different parameters to LP and MIP solver, as well as different parameters to MIP solver in different contexts.
 1. Make direct parameter passing work for other solvers.
 1. Add method for gradually changing mip gap and time limit on solving subproblems (at first, use mip gap of 0.1 and/or a time limit and adjust when necessary to find exact optimum. We also might want to try using the option to stop on first feasible.
 1. Add time limit to user subproblem solution method.
 1. Make it possible to run multiple algorithms in parallel and have the whole thing stop when the first one finishes.
 1. User-defined "next node" callback and more callbacks in general.

Longer-term TODOs:
 1. Aggregate master to deal with identical blocks
 1. Finishing the LR part of the code (branching, in particular).
 1. Add support for more sophisticated search and branching strategies
  -- Pseudo-cost branching, strong branching, reliability branching
  -- Vanderbeck branching
  -- Ryan-Foster branching
  -- Branching for LR
  -- Multi-way branching (> 2 children) (orbital branching, interdiction branching)
  -- Branching on general disjunctions
  -- Hybrid search strategies 
 1. Improve Master problem solution time
  -- Warm-start in master problem solve from parent basis (test whether this helps)
  -- Allow interior point solve of master (parallelize the solve?)
  -- Allow use of Volume algorithm to solve master
  -- Better stabilization of master solution
 1. Addition of tableau-based cuts to Dantzig-Wolfe (Gomory, L&P)
 1. Addition of pre-processing (before or after block detection?) and heuristics
 1. Exploit distributed parallel mode of ALPS.
 1. Aggregate master to deal with identical blocks
 1. Implement OSI interface on top of DIP to make it easier to embed and improve API
 1. Improve auto-detection of block structure.
   -- Implement natively rather than dependending on hMetis, which is not readily available.
   -- Implement auto detection of special structures (set-partitioning, etc.).
 1. Improve the Lagrangian Relaxation part of the code (finish branching and increase sophistication of Lagrangian Dual solve).
 1. Remove requirement of compact formulation in column generation.
 1. Improve parallel modes:
  -- Tune parameters to choose number of threads devoted to parallel solution of subproblems versus simultaneous solution of multiple subproblems versus multiple decompositions in parallel, etc.
  -- For testing multiple decompositions, make it possible to abandon solves before finishing. 
 1. Exploit warm-starting of subproblem solves. 
  
Mike's TODOs
 1. Embedding constraint programming at nodes, e.g., presolve at each node;
 1. Solving dual LP at nodes when appropriate (?)
 1. Looking for ways to automatically deal with problem symmetry.

= Finished items =

 1. Add script and test instances to DIP: r1036 
    {{{svn merge -c 1036 https://projects.coin-or.org/svn/Dip/branches/jiadong/Dip/scripts}}} .)
 1. Pisinger compatibility issue with mac: r1086, r1087
 1. special treatment of master-only variables: r945, r946, r953, r955, r956, r957, r958, r959, r962, r966, r977
 1. Finish up the part of adding rays: r948, r949, r1053, r1054
 1. Adding symphony to DIP: r873, r874, r886, r988, r989, r990, r991, r1002, r1030 
 1. Example fixing: 
    * SDPUC: r1081
    * MILPBLOCK: r1082
    * SmallIP: r1089
 1. Miscellaneous bug fix and improvement : r880:881, r884:901, r903:909, r914, r921:925, r928, r929, r931, r934:937, r939:942, r961, r965, r968, r969, r974, r1014, r1015, r1017:1029, r1031, r1033
 1. Add support for Gurobi

//Wish List From Matt
= DECOMP Wish List =
 * parallelize multiple-polytope pricing
 * hook into a modelling language - ampl or gmpl
 
== Applications ==
 * remove any dependence on boost - use CGC for graph stuff?

=== TSP ===
 * make concorde dependence optional 