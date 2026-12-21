Algorithm selection guide
==============================

This page provides a quick overview of the available algorithms in `iMML`, the
supported input modalities, the missing data support and weather it can be used on unseen data.
Use this table to choose an appropriate method for your task and check whether additional modules
or dependencies are required.

.. list-table::
   :header-rows: 1
   :align: center

   * - Task
     - Algorithm
     - Input modalities
     - Missing data support
     - Model new data
     - Module
     - Extra dependencies
   * - Classification
     - :class:`~imml.classify.M3Care`
     - Numeric | Image | Text
     - Modality-wise
     - Yes
     - deep
     -
   * - Classification
     - :class:`~imml.classify.MUSE`
     - Numeric | Text | Time series
     - Modality-wise
     - Yes
     - deep
     -
   * - Classification
     - :class:`~imml.classify.PAPPS`
     - Numeric
     - Modality-wise
     - Yes
     - deep
     -
   * - Classification
     - :class:`~imml.classify.RAGPT`
     - Image & Text
     - Modality-wise
     - Yes
     - deep
     -
   * - Clustering
     - :class:`~imml.cluster.DAIMC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.EEIMVC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.IMSCAGL`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.IMSR`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.IntegrAO`
     - Numeric
     - Modality-wise
     - No
     - deep
     -
   * - Clustering
     - :class:`~imml.cluster.LFIMVC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.MKKMIK`
     - Numeric
     - Modality-wise
     - No
     - octave
     - octave
   * - Clustering
     - :class:`~imml.cluster.MLMF`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.MONET`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.MRGCN`
     - Numeric
     - Modality-wise
     - No
     - deep
     -
   * - Clustering
     - :class:`~imml.cluster.NEMO`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.OMVC`
     - Numeric
     - Modality-wise
     - No
     - octave
     - octave
   * - Clustering
     - :class:`~imml.cluster.OPIMC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.OSLFIMVC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.PIMVC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.SIMCADC`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Clustering
     - :class:`~imml.cluster.SUMO`
     - Numeric
     - Modality-wise
     - No
     -
     -
   * - Decomposition
     - :class:`~imml.decomposition.DFMF`
     - Numeric
     - All
     - Yes
     -
     -
   * - Decomposition
     - :class:`~imml.decomposition.MOFA`
     - Numeric
     - All
     - Yes
     -
     -
   * - Decomposition
     - :class:`~imml.decomposition.JNMF`
     - Numeric
     - All
     - No
     -
     -
   * - Feature selection
     - :class:`~imml.feature_selection.JNMFFeatureSelector`
     - Numeric
     - All
     - Yes
     -
     -
   * - Attention fusion
     - :class:`~imml.fuse.AttentionFusion`
     - Numeric
     - All
     - Yes
     - deep
     -
   * - Concat fusion
     - :class:`~imml.fuse.ConcatFusion`
     - Numeric
     - All
     - Yes
     - deep
     -
   * - EmbraceNet
     - :class:`~imml.fuse.EmbraceNet`
     - Numeric
     - All
     - Yes
     - deep
     -
   * - Max fusion
     - :class:`~imml.fuse.MaxFusion`
     - Numeric
     - All
     - Yes
     - deep
     -
   * - Mean fusion
     - :class:`~imml.fuse.MeanFusion`
     - Numeric
     - All
     - Yes
     - deep
     -
   * - Sum fusion
     - :class:`~imml.fuse.SumFusion`
     - Numeric
     - All
     - Yes
     - deep
     -
   * - Impute
     - :class:`~imml.impute.DFMFImputer`
     - Numeric
     - All
     - No
     -
     -
   * - Impute
     - :class:`~imml.impute.MOFAImputer`
     - Numeric
     - All
     - No
     -
     -
   * - Impute
     - :class:`~imml.impute.JNMFImputer`
     - Numeric
     - All
     - Yes
     -
     -
   * - Statistics
     - :class:`~imml.statistics.pid`
     - Numeric
     - None
     - No
     -
     -
   * - Survival
     - :class:`~imml.survival.MultiSurv`
     - Numeric
     - Modality-wise
     - Yes
     - deep
     -

How to install an additional module
----------------------------------------------------------

See our `page <https://imml.readthedocs.io/stable/main/installation.html#optional-dependencies>`__ on
how to install a module.

How to install extra dependencies
----------------------------------------------------------

Extra dependencies when using "octave" module
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In order to use 'octave' as an engine, you will need to have `Octave` in your machine. In linux, you can
install it using the following commands:

.. code:: bash

    sudo apt install octave

For other platforms, please refer to the `official guides <https://octave.org/download>`__.

Additionally, to install extra dependencies, execute the following commands in a terminal:

.. code:: bash

    sudo apt install octave-control
    sudo apt install octave-statistics

Extra dependencies when using "r" module
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In order to use 'r' as an engine, you will need to have R in your machine. In linux, you can install it using the
following commands:

.. code:: bash

    sudo apt install r-base r-base-dev -y

For other platforms, please refer to the `official guides <https://cran.r-project.org/doc/manuals/r-patched/R-admin.html>`__.

Additionally, to install extra dependencies, execute the following commands in R:

.. code:: R

    install.packages("nnTensor")
