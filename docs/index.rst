.. meta::
   :description: readmet is a Python library for reading and writing
      vendor-specific meteorological data files: Campbell Scientific
      TOA5, Halo Photonics Doppler lidar .hpl, Scintec SODAR FORMAT-1,
      AUSTAL / LASAT DMNA and DWD AKTerm, loaded into pandas DataFrames.
   :keywords: meteorology, Python, TOA5, Campbell Scientific, Halo Photonics,
      Doppler lidar, hpl, Scintec, SODAR, scintillometer, AUSTAL, LASAT,
      DMNA, AKTerm, DWD, pandas

readmet – Python readers for meteorological data file formats
=============================================================

**readmet** reads (and partly writes) less popular or vendor-specific
data file formats used in meteorology and neighboring sciences
and returns the data as `pandas <https://pandas.pydata.org>`_ objects
or numpy arrays.

Supported file formats
----------------------

.. list-table::
   :header-rows: 1
   :widths: 18 42 22 18

   * - Module
     - Format / origin
     - Typical files
     - Read / write
   * - :doc:`toa5`
     - TOA5 – Campbell Scientific dataloggers (CR1000, CR3000, CR6, …),
       LoggerNet
     - ``*.dat``
     - read & write
   * - :doc:`hpl`
     - Halo Photonics StreamLine Doppler wind lidar raw scans and
       processed wind profiles
     - ``*.hpl``
     - read
   * - :doc:`scintec1`
     - Scintec FORMAT-1 / FORMAT-1.1 – Scintec SODAR / RASS (APRun) and
       scintillometers (SRun)
     - ``*.mnd`` and other Scintec output
     - read
   * - :doc:`dmna`
     - DMNA – AUSTAL / AUSTAL2000 / LASAT dispersion model
       (Ingenieurbüro Janicke) grids and time series
     - ``*.dmna``, ``*.dmnb``, ``*.dmna.gz``
     - read & write
   * - :doc:`akterm`
     - AKTerm – DWD Ausbreitungsklassen-Zeitreihe (dispersion-class
       time series), meteorological input for AUSTAL
     - ``*.akterm``, ``*.akt``
     - read & write

Installation
------------

From `PyPI <https://pypi.org/project/readmet/>`_:

.. code-block:: bash

  pip install readmet

or as normal user:

.. code-block:: bash

  pip install --user readmet

readmet requires ``numpy`` and ``pandas``.
The sources are available from
`GitHub <https://github.com/cdruee/python-readmet>`_.

Quick example
-------------

.. code-block:: python

   from readmet import toa5

   header, df = toa5.read("TOA5_CR3000.data.dat")
   print(header["station_name"])
   print(df.head())

See the page of each format for more examples and the full API.

.. toctree::
   :maxdepth: 2
   :caption: File formats

   toa5
   hpl
   scintec1
   dmna
   akterm

.. toctree::
   :maxdepth: 1
   :caption: Reference

   package
   references

Indices and tables
------------------

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
