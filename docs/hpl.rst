.. meta::
   :description: Read Halo Photonics StreamLine Doppler wind lidar .hpl
      files (VAD, RHI, Stare, wind profile scans and processed wind
      profiles) in Python with readmet.hpl into pandas DataFrames.
   :keywords: Halo Photonics, StreamLine, Doppler lidar, wind lidar, hpl,
      hpl file, VAD, RHI, PPI, Stare, wind profile, radial velocity,
      backscatter, Python, pandas

HPL – Halo Photonics Doppler wind lidar files
=============================================

The module :mod:`readmet.hpl` reads ``.hpl`` files written by
`Halo Photonics <https://halo-photonics.com>`_ StreamLine scanning
Doppler wind lidars.
Both variants are supported:

* **regular scan files** (VAD, RHI, PPI, Stare, Wind Profile and
  user-defined scans) with per-ray time, azimuth, elevation,
  pitch and roll and per-gate Doppler (radial) velocity, intensity
  (SNR + 1) and attenuated backscatter beta, and
* **Processed Wind Profile** files with height, wind direction and
  wind speed.

Example
-------

.. code-block:: python

   from readmet import hpl

   # one scan file
   scan = hpl.DataFile("Wind_Profile_00_20260919_121707.hpl")
   print(scan.type, scan.mode, scan.timestamp)
   ray = scan.rays[0]
   print(ray.azimuth, ray.elevation)
   print(ray.data.head())          # Range Gate, Doppler, Intensity, Beta

   # processed wind profile
   wp = hpl.DataFile("Processed_Wind_Profile_77_20260919_121707.hpl")
   print(wp.profile.head())        # direction, speed indexed by height

   # many files at once, optionally filtered by ray angles
   data = hpl.read("Wind_Profile_*.hpl", elevation=85.)
   print(data["Doppler"])

API reference
-------------

.. automodule:: readmet.hpl
   :members:
