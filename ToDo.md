1. Populate this Wiki
2. FitterGui and fitter need to be tested for arbitrary Text file input for use with non-XMM fitting. It should work.
3. AMD class needs to handle distributions of NH withing Xi bins, and implement non-default binning.
4. Auto placement and dragging of annotations and legend can use work.
5. Need to parallelize fitting, <cancel>and consider interfacing directly to XSPEC models in C.</cancel> - consider using `numexpr` - https://numexpr.readthedocs.io/en/latest/.