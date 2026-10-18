.. meta::
   :description: Read Scintec FORMAT-1 and FORMAT-1.1 files from Scintec
      SODAR / RASS wind profilers (APRun) and scintillometers (SRun) in
      Python with readmet.scintec1 into pandas DataFrames.
   :keywords: Scintec, FORMAT-1, FORMAT-1.1, SODAR, RASS, wind profiler,
      MFAS, SFAS, scintillometer, APRun, SRun, mnd, Python, pandas

Scintec FORMAT-1 – SODAR and scintillometer files
=================================================

The module :mod:`readmet.scintec1` reads files in the
**Scintec FORMAT-1** and **FORMAT-1.1** text formats written by
`Scintec <https://scintec.com>`_ software: APRun for SODAR / RASS
acoustic wind profilers [APRu127]_ and SRun for scintillometers
[SRun115]_.

Height-resolved (profile) variables are returned as
:class:`pandas.DataFrame` objects with date/time as index and height
as columns; variables without height dependence are collected in one
table.

Example
-------

.. code-block:: python

   from readmet import scintec1

   # a single file
   f = scintec1.DataFile("sodar_20240601.mnd")
   print(f.vars)                    # variable names, units, ...
   print(f.nonprofile.head())       # time series without height
   print(f.profile.keys())          # one DataFrame per profile variable

   # many files at once, merged along time
   data = scintec1.read("sodar_202406*.mnd")

API reference
-------------

.. automodule:: readmet.scintec1
   :members:
