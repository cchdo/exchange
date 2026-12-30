.. _Quality Codes:

Quality Codes
=============

Most parameters may also have an associated column of numeric quality flags.
Quality flag columns appear as a normal parameter in the :ref:`parameter and unit lines`, they MUST NOT have any associated units.
The quality flag parameter name are constructed and require parsing to determine which parameter they need to be associated with.

The basic formula for constructing a quality flag parameter name is:

  .. code::
    
    <PARAMETER_NAME>_FLAG_W

where ``<PARAMETER_NAME>`` is the parameter for which the quality flags are for.

For example, the quality column for the parameter :ref:`CTDOXY` would be ``CTDOXY_FLAG_W``.

The meaning of the flags is determined by the type of measurement it is.
Bottles have `Bottle Quality Codes`_, measurements from CTD based instruments use the `CTD Quality Codes`_, and discrete measurements from bottle use the `Water Quality Codes`_.
The quality codes to use for any specific parameter is also :ref:`listed with each parameter <Parameters>` in the parameters section.

All quality flag codes are single digit integers.

The following descriptions of each quality code is taken from the WOCE manual.

.. _Bottle Quality Codes:

WOCE Bottle Quality Codes
-------------------------

.. raw:: html

  <style>
  dl.woce-flags {
    display: grid;
    grid-gap: 0 0.25rem;
    grid-template-columns: max-content;
  }
  dl.woce-flags dd {
    margin: 0;
    grid-column-start: 2;
  }
  </style>

.. rst-class:: woce-flags

:1: Bottle information unavailable.
:2: No problems noted.
:3: Leaking.
:4: Did not trip correctly.
:5: Not reported.
:\(6\): (Significant discrepancy in measured values between Gerard and Niskin bottles.)
:\(7\): (Unknown problem.)
:\(8\): (Pair did not trip correctly. Note that the Niskin bottle can trip at an unplanned depth while the Gerard trips correctly and vice versa.)
:9: Samples not drawn from this bottle.

.. _Water Quality Codes:

WOCE Water Sample Quality Codes
-------------------------------

.. rst-class:: woce-flags

:1: Sample for this measurement was drawn from water bottle but analysis not received. 
:2: Acceptable measurement.
:3: Questionable measurement.
:4: Bad measurement.
:5: Not reported.
:6: Mean of replicate measurements (Number of replicates should be specified in the .DOC file and the replicate data tabulated there).
:7: Manual chromatographic peak measurement.
:8: Irregular digital chromatographic peak integration.
:9: Sample not drawn for this measurement from this bottle.

.. note::
  Note that if water is drawn for any measurement from a water bottle, the quality code for that parameter should be set equal to 1 initially to help ensure that all water samples are accounted for.

.. _CTD Quality Codes:

WOCE CTD Quality Codes
----------------------

.. rst-class:: woce-flags

:1: Not calibrated.
:2: Acceptable measurement.
:3: Questionable measurement.
:4: Bad measurement.
:5: Not reported.
:6: Interpolated over a pressure interval larger than 2 dbar.
:7: Despiked.
:\(8\): Not used for CTD data.
:9: Not sampled.

.. _Quality Code Mappings:

Quality Code Mappings
---------------------

CSIRO to WHP Quality Flags
``````````````````````````

The table below describes the one-way mapping from CSIRO 8-bit quality flags
(unsigned integer values ``0`` through ``255``, or ``NaN`` for missing values)
to :ref:`WOCE CTD Quality Codes <CTD Quality Codes>` (WHP flags). Because
multiple CSIRO flag values collapse onto a single WHP flag, this mapping is not
reversible.

If CSIRO quality flags are stored or read as signed 8-bit integers (``-128`` to
``127``), convert negative values to unsigned ``0``–``255`` values by adding
``256`` before applying the mapping.

An unsigned 8-bit CSIRO flag ``q`` encodes three fields:

* **State** (top 2 bits, ``floor(q / 64)``, values ``0``–``3``): overall
  quality state (``0`` = good, ``1`` = suspect, ``2`` = bad, ``3`` = no QC).
* **Operation** (middle 2 bits, ``floor((q mod 64) / 16)``, values ``0``–``3``):
  processing modifier; within the suspect state (``64``–``127``), operation
  ``1`` (values ``80``–``95``) denotes interpolated data.
* **Error code** (low 4 bits, ``q mod 16``, values ``0``–``15``): specific
  diagnostic code.

When translating a CSIRO flag to a WHP flag, apply the rules in the following
precedence order:

1. If the flag is ``NaN`` (missing), assign WHP flag **9** (*Not sampled*).
2. Otherwise, if the low 4-bit error code equals ``13`` (``q mod 16 == 13``,
   i.e., ``13, 29, 45, 61, 77, 93, 109, 125, 141, 157, 173, 189, 205, 221,
   237, 253``), assign WHP flag **5** (*Not reported*). This rule overrides the
   range-based rules below.
3. Otherwise, assign the WHP flag according to the unsigned value range:

.. list-table:: One-way mapping from CSIRO 8-bit quality flags to WHP CTD quality flags
   :header-rows: 1

   * - CSIRO Flag Value (unsigned)
     - CSIRO Meaning
     - WHP Flag
     - WHP CTD Meaning
   * - ``0``–``63`` (excluding ``q mod 16 == 13``)
     - Good
     - ``2``
     - Acceptable measurement
   * - ``64``–``79`` (excluding ``77``)
     - Suspect
     - ``3``
     - Questionable measurement
   * - ``80``–``95`` (excluding ``93``)
     - Interpolated
     - ``6``
     - Interpolated over a pressure interval larger than 2 dbar
   * - ``96``–``127`` (excluding ``109``, ``125``)
     - Suspect
     - ``3``
     - Questionable measurement
   * - ``128``–``191`` (excluding ``q mod 16 == 13``)
     - Bad
     - ``4``
     - Bad measurement
   * - ``192``–``255`` (excluding ``q mod 16 == 13``)
     - No QC
     - ``1``
     - Not calibrated
   * - Any value with ``q mod 16 == 13`` (overrides ranges above)
     - Error code 13 (not reported)
     - ``5``
     - Not reported
   * - ``NaN``
     - Missing
     - ``9``
     - Not sampled


..
    .. _CTD Quality Codes:
    
    Time Quality Codes
    ------------------
    
    .. warning::
      Time flags are a proposed way of disambiguating the source of time information.
      They are not final, do not use time flags until this warning is removed.
    
    ============= =============
    Flag Value    Definition
    ============= =============
    1             Time is cast start (typical for CTD files)
    2             Time is cast bottom (typical for Bottle files)
    3             Time reference is unknown (probably ok, do not use for time resolutions less than 6 hours)
    4             Times might be bad (don't use for applications needing exact time)
    5             No time in original (times set to 0000, times not to be used)
    6             Time is cast end (uncommon)
    7             Time is bottle close
    ============= =============
    
    Quality Code Mappings
    ---------------------
