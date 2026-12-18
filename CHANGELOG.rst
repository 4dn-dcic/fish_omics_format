==================================================
FISH Omics Format - Chromatin Tracing (FOF-CT)
==================================================

---------
Changelog
---------

2.1.0
-----

* Replaced the term "Single Molecule (SM) Localization" with "Localization event" throughout the documentation, column and header definitions, worked examples and templates.
* Renamed the ``#Software_Type`` allowed value "Single Molecule Localization" to "Sub-pixel Localization". Data files using the old value must be updated.
* Format version (``##FOF-CT_Version=``) updated from v2.0 to v2.1 in the header definitions, worked examples and templates; the ``demultiplexing`` and ``undecoded`` templates, which still declared v1.0, now declare v2.1.
* Harmonized the ``Photon_Count`` definition ("Number of photons detected for a Localization event or Spot") across the Spot Quality, RNA Spot Quality and Localization Quality tables and templates.
* Replaced "single molecule localization" with "sub-pixel localization" in the descriptions of the parameters used to assess precision.
* Reworded the ``Centroid_Intensity`` and ``Goodness_of_Fit`` descriptions in the Spot Demultiplexing example, and restored the ``Centroid_Intensity`` entry in the ``vol_quality`` template.
* Worked examples now use only allowed ``#Software_Type`` values.
* Added the new Figure 1 (FOF-bas-CT and FOF-vol-CT overview) using the "Localization event" terminology; the previous figures were moved to ``images/deprecated``.
* Added a note to the FOF-bas-CT tables page explaining that the ``4dn_`` prefix is retained in table namespaces for historical reasons.

2.0.0
-----

* Major format and documentation updates.

1.0.0
-----

* Major format and documentation updates.

0.1.2
-----

`PR 37 <https://github.com/4dn-dcic/fish_omics_format/pull/37>`_

* Minor documentation updates.

0.1.1
-----

`PR 36 <https://github.com/4dn-dcic/fish_omics_format/pull/36>`_
`PR 29 <https://github.com/4dn-dcic/fish_omics_format/pull/29>`_

* Add this ``CHANGELOG.rst``.
* Fix various errors in some examples.

0.1.0
-----

* Initial version of FOF-CT as approved by the 4DN Steering Committee and used
  in the 4DN data portal https://data.4dnucleome.org.
