## Example repository

We will provide an example repository on GitHub with an implementation of a (modified) BSREM algorithm of [5]. This example can be used as a template for your own modifications and give some indication of how fast your own algorithm is. A Docker container with all installed code will also be made available.

Submission via GitHub

The code must be in Python 3.11, using SIRF. We will provide a private repository for each team which will be used to share the code with us and can store data to be used by the algorithm.



The teams can submit maximum 3 reconstruction algorithms to the challenge; however, all algorithms must be in a single repository (e.g. on separate branches) .

Your repository must contain a README.md file with at least the following sections:

    Authors, institution, location.

    Brief description of your algorithm and a link to the webpage of the competition.

The repository must contain a main.py file containing a class called Submission which inherits from the CIL Algorithm class (as provided in the example script) such that we apply your algorithm automatically to given data sets.

During the challenge, your code will be used via GitHub Actions to evaluate its performance according to our metrics. These results will be posted on a public leaderboard. This also allows you to troubleshoot your code. If you discover problems with our set-up, please create an 'Issue’ on the example repository. For the final evaluation, we will consider only the latest commit on each branch of your repository.


Computational Resources

We will run all reconstruction algorithms on the [STFC cloud computing services](https://www.scd.stfc.ac.uk/Pages/STFC-Cloud-Operations.aspx) platform. Each server will have a GPU and run under Ubuntu 22.04 with CUDA 12.3. The exact configuration of the computing services will be made available to the participants. Data (e.g. weights of a pre-trained network) can be downloaded before running the reconstruction algorithm but will be limited to 1 GB.


Evaluation

Among all entries we will determine the fastest algorithm to reach target image quality. To this end, all algorithms will be run until their solution obtains a specific relative error on all selected metrics or their runtime exceeds 1 hour. For every metric, results from all teams will be ranked according to the wall-clock time it took them to reach the threshold on our standard platform (ranking is from worst (1) to best (N), with best means “fastest to reach threshold”). The overall rank for each algorithm is the sum of all ranks for the individual metrics on each dataset. The algorithm with the highest overall rank wins the challenge. Note that due to difficulties with wall-clock timing as well as use of stochastic algorithms, each reconstruction will be run 10 times, and the median of wall-clock time will be used.

Optimisation Problem Details

The optimisation problem is a maximum a-posteriori estimate (MAP) using the smoothed relative difference prior (RDP), i.e.

[Equation]

(Note that SIRF defines the objective function as above, but CIL algorithms minimise a function). The log-likelihood (up to terms independent of the image) is

[Equation]

with [Equation] a vector with the acquired data (histogrammed), and [Equation] the estimated data for a given image [Equation]

[Equation]

with [Equation] multiplicative factors (corresponding to detection efficiencies and attenuation), [Equation] an “additive” background term (corresponding to an estimate of randoms and scatter, precorrected with [Equation]), [Equation] an approximation of the line integral operator [6], and [Equation] an operator converting a vector to a diagonal matrix.

Due to PET conventions, for some scanners, some data bins will always be zero (corresponding to “virtual crystals”), in which case corresponding elements in [Equation] will also be zero. The corresponding term in the log-likelihood is defined as zero. Other elements in [Equation] are guaranteed to be (strictly) positive ([Equation]).

The smoothed Relative Difference Prior is given by:

[Equation]

with

    [Equation] the number of voxels,

    [Equation] the neighbourhood of voxel [Equation] (here taken as the 8 nearest neighbours in the 3 directions),

    [Equation] weight factors (here taken as “horizontal” voxel-size divided by Euclidean distance between the [Equation] and [Equation] voxels),

    [Equation]   an image to give voxel-dependent weights (here predetermined as the row-sum of the Hessian of the log-likelihood at an initial OSEM reconstruction, see eq. 25 in [7])

    [Equation] an edge-preservation parameter (here taken as 2),

    [Equation]   a small number to ensure smoothness (here predetermined from an initial OSEM reconstruction)

Metrics and thresholds

Every phantom dataset will be complemented by

    One or more ROIs for “objects of interest” (e.g. “tumours”, “spheres”, “white/grey matter”) [Equation]

    One “background ROI” [Equation]

    One “whole phantom ROI” (marginally eroded) [Equation]

    [Equation]: reference image (converged BSREM)

    [Equation]: candidate reconstructed image

ROI calculations

    [Equation]: Root mean squared error of [Equation]with respect to the reference [Equation] computed in region [Equation] (similar for region [Equation])

    [Equation]: ROI mean for region [Equation] computed for image [Equation] (similar for region [Equation] and reference [Equation])

All metrics are related to how close they are to the reference value, normalised by the mean of the background region.

Please note that exact values of the thresholds are still to be determined.

    [Equation]

    [Equation]

    [Equation]

Summary

    Prizes are available for the top ranked 3 teams.

    Submitted algorithms may use 1 GB amount of data included in the repository

    Submissions need to be based on SIRF and use Python

    Submissions are via a private GitHub repository

    The evaluation will be performed as described above.

Appendix: Contributing extra phantom data

We hope to be able to handle data GE, Siemens and Mediso PET/CT and PET/MR scanners. Specific models are to be confirmed, but talk to us. We will need:

    List-mode data

    CT images or MRAC in DICOM (other MR images appreciated but optional)

    PET images reconstructed on the scanner

    ROIs (see above). Format to be determined soon.

    A description of the data

Data will have to be uploaded to Zenodo or a similar platform using the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

See the [SyneRBI zenodo community](https://zenodo.org/communities/synerbi/records?q=&f=resource_type%3Adataset&l=list&p=1&s=10&sort=newest) for current data-sets.
