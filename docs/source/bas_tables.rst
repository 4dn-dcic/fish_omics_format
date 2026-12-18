.. _BAS-table-reference-label:

FOF-bas-CT tables
------------------

.. note:: The FOF-bas-CT namespaces intentionally retain the ``4dn_`` prefix (e.g., ``4dn_FOF-CT_core``) for historical reasons, even though the format has since been adopted by the broader community beyond 4DN.

.. list-table::
  :header-rows: 1

  * - Number
    - Extended Name
    - Short Name
    - Namespace
    - Requirement Level
    - Recommended
  * - 1
    - :ref:`core`
    - core
    - 4dn_FOF-CT_core
    - **required**
    - not applicable
  * - 2
    - :ref:`demultiplexing`
    - demultiplexing
    - 4dn_FOF-CT_demultiplexing
    - optional
    - **Yes**
  * - 3
    - :ref:`quality`
    - quality
    - 4dn_FOF-CT_quality
    - optional
    - **Yes**
  * - 4
    - :ref:`trace`
    - trace
    - 4dn_FOF-CT_trace
    - optional
    - **Yes**
  * - 5
    - :ref:`bio`
    - bio
    - 4dn_FOF-CT_bio
    - optional
    - **Yes**
  * - 6
    - :ref:`rna`
    - rna
    - 4dn_FOF-CT_rna
    - optional
    - **Yes** (depending on experimental design)
  * - 7
    - :ref:`rna_quality`
    - rna_quality
    - 4dn_FOF-CT_rna_quality
    - optional
    - **Yes** (if rna present)
  * - 8
    - :ref:`rna_bio`
    - rna_bio
    - 4dn_FOF-CT_rna_bio
    - optional
    - **Yes** (if rna present)    
  * - 9
    - :ref:`cell`
    - cell
    - 4dn_FOF-CT_cell
    - optional
    - **Yes** (if segmentation performed)
  * - 10
    - :ref:`extracell`
    - extracell
    - 4dn_FOF-CT_extracell
    - optional
    - **Yes** (if segmentation performed)
  * - 11
    - :ref:`subcell`
    - subcell
    - 4dn_FOF-CT_subcell
    - optional
    - **Yes** (if segmentation performed)    
  * - 12
    - :ref:`mapping`
    - mapping
    - 4dn_FOF-CT_mapping
    - *conditionally required*
    - not applicable
