.. meta::
   :description: Read and write DMNA / DMNB files of the AUSTAL,
      AUSTAL2000 and LASAT atmospheric dispersion models (Ingenieurbüro
      Janicke) in Python with readmet.dmna – concentration grids and
      time series as numpy arrays.
   :keywords: DMNA, DMNB, AUSTAL, AUSTAL2000, LASAT, Janicke,
      dispersion model, Ausbreitungsrechnung, TA Luft, concentration grid,
      Python, numpy

DMNA – AUSTAL / LASAT dispersion model files
============================================

The module :mod:`readmet.dmna` reads and writes the **DMNA** data
format of the atmospheric dispersion models AUSTAL, AUSTAL2000
and LASAT by `Ingenieurbüro Janicke <https://www.janicke.de>`_
[JAN2011]_ (Ausbreitungsrechnung nach TA Luft).
Both gridded output (e.g. concentration or deposition fields,
``*-j00z.dmna``, ``*-y00a.dmna``) and time series
(e.g. ``zeitreihe.dmna``) are supported, with text or binary data
blocks (``.dmnb``) and gzip compression.

Example
-------

.. code-block:: python

   from readmet import dmna

   # gridded concentration field
   g = dmna.DataFile("so2-y00a.dmna")
   print(g.filetype, g.variables, g.dims)   # grid ['con'] 3
   x = g.axes("x")                           # grid coordinates in m
   con = g.data["con"]                       # numpy array

   # time series
   t = dmna.DataFile("zeitreihe.dmna")
   print(t.filetype, t.variables)            # 'timeseries', [...]

   # write back
   g.write("copy.dmna")

API reference
-------------

.. automodule:: readmet.dmna
   :members:
