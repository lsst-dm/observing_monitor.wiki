Data monitoring system
============================

Goals and issues
-----------------------------------

- Sources of truth
  - EFD (Engineering Facilities Database) should have a record of observations occurring and should now be replicated to NCSA with a low latency (reportedly it is seconds) it should be possible to use the EFD as a source of truth for observations being made.
  - DBBM

- Is the method of determining data ingestion sustainable/scalable?

- Time information is unreliable. What are the uncertainties on temporal metrics (data file creation times, transfer times, etc.)

- Data visualization
  - Each instrument creates different numbers and type of files for each data acquisition event. Viewing details about each requires a flexible rendering design on webpages.
  - Incorporate plots of metrics in addition to tables and text visualizations.

Links
-----------------------------------

* https://github.com/lsst-dm/observing_monitor
* https://confluence.lsstcorp.org/pages/viewpage.action?spaceKey=~emorganson&title=File+Transfer+and+Ingest+Pages
* https://confluence.lsstcorp.org/display/DM/Data+Transfer+to+the+LDF
* https://dmtn-154.lsst.io/

2020/03/18 Meeting
------------------------------------

The information sources required for the data monitor are:

  - Primary source: 
    - DBB Endpoint Manager DB (ingestion information and file details)
  - Additional sources:
    - Copy of EFD at NCSA 
    - DBB Handoff Manager DB (has some file transfer info)

More questions to answer:

  - Does the EFD have information about file transfers to NCSA/USDF?
  - What is the fidelity/lag of the EFD copy? 
  - How do you query the EFD?
  
Action items:

  - Find a k8s cluster with network access to the DBB Endpoint Manager DB and deploy the data monitor to demonstrate existing functionality.

2020/03/16 Meeting
------------------------------------

The information sources required for the data monitor are:

  - Copy of EFD at NCSA
  - DBBM (postgres db)
  - Currently there are some LSST GPFS volumes that are read, but this info can be added to the DBBM and queried there instead.

We want to move the system to Kubernetes for continued development. The Rubin Science Platform k8s cluster is a candidate. Questions to answer:

  - Can the DBBM and EFD@NCSA be accessed from the RSP?
  - Can webpages deployed on RSP be publicly visible?
  - What GPFS volumes need to be accessed and are they mountable on RSP deployments?