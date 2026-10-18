.. meta::
   :description: Read and write DWD AKTerm files (Ausbreitungsklassen-
      Zeitreihe, dispersion class time series for AUSTAL) in Python with
      readmet.akterm, including effective anemometer heights.
   :keywords: AKTerm, AKT, DWD, Deutscher Wetterdienst,
      Ausbreitungsklassen-Zeitreihe, Ausbreitungsklasse, Klug/Manier,
      AUSTAL, AUSTAL2000, TA Luft, Anemometerhöhe, Python, pandas

AKTerm – DWD dispersion class time series
=========================================

The module :mod:`readmet.akterm` reads and writes **AKTerm** files
(*Ausbreitungsklassen-Zeitreihe*) as provided by the German weather
service `DWD <https://www.dwd.de>`_. AKTerm files contain hourly
wind direction, wind speed, stability class after Klug/Manier
(Ausbreitungsklasse) and optionally precipitation, and serve as
meteorological input for the dispersion models AUSTAL and AUSTAL2000.

The module also computes the effective anemometer heights for the
nine AUSTAL roughness-length classes and converts precipitation
amounts to and from SYNOP code.

Example
-------

.. code-block:: python

   from readmet import akterm

   a = akterm.DataFile("testfile.akterm")
   print(a.data[["FF", "DD", "KM"]].head())
   print(a.heights)                  # effective anemometer heights in m

   # effective anemometer heights for a site
   print(akterm.h_eff(z0s=0.2, has=10.))

   a.write("copy.akterm")

API reference
-------------

.. automodule:: readmet.akterm
   :members:
