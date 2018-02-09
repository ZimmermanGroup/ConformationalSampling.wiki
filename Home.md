Welcome to the ConformationalSampling wiki!

Here is an example (/conformer_template) showing how to get the lowest energy structures by using Conformation Sampling scheme.

1. Prepare the Cartesian coordinates of the input structure in working directory (/conformer_template/test.xyz)
2. Run the "qmake" script file to set up the environment for Open Babel and MOPAC calculation and the "run.qsh" file will be generated automatically in /conformer_template/run.qsh.
3. Submit run.qsh
4. All the MOPAC calculated results will be saved in /conformer_template/script/
5. Once your MOPAC optimization calculations finished, you then need to look at the output. Output files name is "progress.log"


   