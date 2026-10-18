.. meta::
   :description: Read and write Campbell Scientific TOA5 datalogger files
      (CR1000, CR3000, CR6, LoggerNet .dat) in Python with readmet.toa5,
      returning the data as a pandas DataFrame.
   :keywords: TOA5, Campbell Scientific, datalogger, CR1000, CR1000X,
      CR3000, CR6, LoggerNet, dat file, Python, pandas

TOA5 – Campbell Scientific datalogger files
===========================================

The module :mod:`readmet.toa5` reads and writes files in the
**TOA5** ("Table Oriented ASCII") format written by
`Campbell Scientific <https://www.campbellsci.com>`_ dataloggers
(e.g. CR1000, CR1000X, CR3000, CR6) and the LoggerNet / PC400 software.
TOA5 files are comma-separated text files with a four-line header
(station and logger information, field names, units and processing)
and usually have the extension ``.dat``.

The data table is returned as a :class:`pandas.DataFrame` indexed by
``TIMESTAMP``; the header is returned as a :class:`readmet.toa5.Header`
that can be used like a ``dict``.
When writing, numbers are formatted the same way the Campbell
Scientific software does, so the files can be read back by LoggerNet
tools.

Example
-------

.. code-block:: python

   from readmet import toa5

   # read header and data
   header, df = toa5.read("TOA5_CR3000.data_2015_06_17_0010.dat")
   print(header["station_name"], header["logger_name"])
   print(df[["AirTC_Avg", "RH_Avg"]].head())

   # check whether a file is TOA5 before reading
   if toa5.check_file("somefile.dat"):
       df = toa5.get_data("somefile.dat")

   # write (checks header and data for consistency first)
   toa5.write("copy.dat", header, df)

API reference
-------------

.. automodule:: readmet.toa5
   :members:
