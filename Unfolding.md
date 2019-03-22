This page is work in progress. 
It will represent the status of the code after 102x PR is merged.

Unfolding with combine
======================

## General introduction
Many other resources are available to define in more detail what is unfolding when to use it (or not), and what are the associated problematics. A useful summary is available at the [StatComm](https://twiki.cern.ch/twiki/bin/view/CMS/ScrecUnfolding) page.

Unfolding or usmearing is the ``art'' of undoing detector induced smearing effects, 
in order to bring the observation to a prior theory level.

The basic idea behind unfolding techniques is linearity, i.e., the possibility of describing changes induced by the detector in the truth bin ![xi](http://chart.apis.google.com/chart?cht=tx&chl=x_i) through a linear relation of what happens in the nearby truth-bins. Or in other words that we can model through probability ![pj](http://chart.apis.google.com/chart?cht=tx&chl=p_j) (independent of e.g. the content) 
the changes that the event falling in the truth bin ![xi](http://chart.apis.google.com/chart?cht=tx&chl=x_i) is reconstructed in the bin ![yj](http://chart.apis.google.com/chart?cht=tx&chl=y_j) (![](http://chart.apis.google.com/chart?cht=tx&chl=p_j=\tilde{R}_{ij}) )

![y=Rtx+b](http://chart.apis.google.com/chart?cht=tx&chl=y_{\mathrm{obs}}=\mathbf{\tilde{R}}\cdot{}x_{\mathrm{true}}%2Bb)

Or, if R contains the expected yields with respect to a particular mc. We will use this formalism.
![y=Rm+b](http://chart.apis.google.com/chart?cht=tx&chl=y_{\text{obs}}=\mathbf{R}\cdot\mu{}%2Bb)

Unfolding aims to find the truth distribution x, given the observation y.

## External software
There are many software tools to perform unfolding and each of them as pro and contra.
* RooUnfold. Extension to ROOT, simple to use, can easily switch across regularization types
* TUnfold. Embedded in ROOT.

## Likelihood-based unfolding
Why? 
* because we want, because we can
* because background subtraction and/or signal extraction are non-trivial
* because nuisances and correlations are non-trivial 
* because we want to profile nuisances ...

How?

Combine minimize the likelihood function for you! 
Given the true content induced by the bin ![i](http://chart.apis.google.com/chart?cht=tx&chl=i), the expected events for the true-bin ![i](http://chart.apis.google.com/chart?cht=tx&chl=i) in the reco-bin ![j](http://chart.apis.google.com/chart?cht=tx&chl=j).
and ![P](http://chart.apis.google.com/chart?cht=tx&chl=\mathcal{P}) is the poisson distribution/likelihood:

![L](http://chart.apis.google.com/chart?cht=tx&chl=L=\prod_{j}\mathcal{P}(y_{j}|\sum_{i}x_{i}R_{ij}%2Bb_j))

In more complex signal extraction, the likelihood may be written as a function of ancillary variables indexed through k (e.g. the invariant mass of something):

![L](http://chart.apis.google.com/chart?cht=tx&chl=L=\prod_j\prod_k\mathcal{P}(y_{jk}|\sum_{i}%20x_{ik}%20R{ijk}%2Bb_j)) (TO CHECK)

In practice we need to construct the ``response matrix'' and unroll it in the reconstructed bins:
* Generator distribution, after the generator-cut only. ![xtrue](http://chart.apis.google.com/chart?cht=tx&chl=x_{\text{true}})
* For each bin of the Generator distribution, the propagation to the reconstructed bins (corrected for efficiencies ...).
* The propagation of the out-of-acceptance terms to the reconstructed level (if it is a fiducial measurement).

For simple extraction and simple regularization, multiple reconstructed bins can be patched together in a 1D distribution. (Reco-level plot)

The observations are now extracted through likelihood ratio profile:
~~~bash
text2workspace.py -m 125 --X-allow-no-background -o datacard.root datacard.txt
   -P HiggsAnalysis.CombinedLimit.PhysicsModel:multiSignalModel --PO map='.*GenBin0.*:r_Bin0[1,-1,20]' --PO map='.*GenBin1.*:r_Bin1[1,-1,20]' --PO map='.*GenBin2.*:r_Bin2[1,-1,20]' --PO map='.*GenBin3.*:r_Bin3[1,-1,20]' --PO map='.*GenBin4.*:r_Bin4[1,-1,20]'

## combine -M MultiDimFit --setParameters=r_Bin0=1,r_Bin1=1,r_Bin2=1,r_Bin3=1,r_Bin4=1 -t -1 -m 125 datacard.root
## combine -M MultiDimFit --setParameters=r_Bin0=1,r_Bin1=1,r_Bin2=1,r_Bin3=1,r_Bin4=1 -t -1 -m 125 --algo=grid --points=100 -P r_Bin1 --setParameterRanges r_Bin1=0.5,1.5 --floatOtherPOIs=1 datacard.root
~~~

Notice that switching to the so called bin-by-bin (strongly discouraged except for tests) it is also quite easy:
for bin by bin use:
~~~bash
  -P HiggsAnalysis.CombinedLimit.PhysicsModel:multiSignalModel --PO map='.*RecoBin0.*:r_Bin0[1,-1,20]' --PO map='.*RecoBin1.*:r_Bin1[1,-1,20]' --PO map='.*RecoBin2.*:r_Bin2[1,-1,20]' --PO map='.*RecoBin3.*:r_Bin3[1,-1,20]' --PO map='.*RecoBin4.*:r_Bin4[1,-1,20]'
~~~

Usually, the observations are extracted for each bin, profiling all the others, and using a 1-parameter MINOS approach for each bin.
2D or 3D (or 100D if you have CPU power!) likelihood may also be possible. 
Hesse can be run on the best fit to derive an approximate correlation matrix.

Given the true spectrum with the same MC ![xtrue](http://chart.apis.google.com/chart?cht=tx&chl=x_{\text{true}}), the observations are now, remembering that R includes corrected efficiency and acceptance factors:

![xobs](http://chart.apis.google.com/chart?cht=tx&chl=x_{\text{obs}}=x_{\text{true}}*\mu_{\text{obs}})

Nuisances can be added to the likelihood function and profiled in the usual way (like the mass of the resonance, ...). Theory uncertainty on the inclusive cross section is not present in ![xobs](http://chart.apis.google.com/chart?cht=tx&chl=x_{\text{obs}}) but they are on ![muobs](http://chart.apis.google.com/chart?cht=tx&chl=\mu_{\text{obs}}), due to cancellation (correlation). 
This is why it is important to use the same MC-truth for the response matrix and the last rescaling. 

## Regularization 
Regularization is used to stabilized unfolding. 
The study of the regularization parameter needs to be performed with external software that thanks to some simplification are likely to be much faster.

In order to apply regularization the simplest way in this framework is to apply a penalization term in the likelihood function (Tickonov regularization):

![L](http://chart.apis.google.com/chart?cht=tx&chl=-2\ln%20L=-2\ln%20\mathcal{L}%2BP)

where P is a linear operator. 
Two different approaches are present.

### SVD

In the SVD approach -- described in the SVD paper -- the penalization term is put directly on the strength:
![P](http://chart.apis.google.com/chart?cht=tx&chl=P=\tau\left\|A\cdot\vec{\mu}\right\|^2)
where A is usually the discrete curvature matrix. The penalization on the first derivatives for the first and last bin may be included or not. 

![A](http://chart.apis.google.com/chart?cht=tx&chl=A=\left[\begin{array}{cccc}-1%26+1%26%26\\\\1%26-2+%26+1%26\\\\%26\dots%26\end{array}\right])

In order to implement such a regularization technique, we modify the likelihood in order to have a constraint (one for each row of the product) ![Amu](http://chart.apis.google.com/chart?cht=tx&chl=A\cdot\mu), by adding to the datacards:

~~~
constr1 constr r_Bin0+r_Bin2-2*r_Bin1 0.001
~~~

The valid syntax are:

~~~
nuis_name constr formula [dependents] value
nuis_name constr formula [dependents] variable
~~~

The formula can be specified with the parameters or the positional calculation, the dependents (optional) can be defined with or w/o the graphs, and the strength as a variable/new variable or value.

The possibility of specifying the dependands is kept for complicate cases, 
where potentially the scripts do not figure them out automatically or when the positional formula is preferred. Examples of the syntax are:

~~~
constr1 constr r_bin0-r_bin1 0.01
constr1 constr r_bin0-r_bin1 delta[0.01]
constr1 constr r_bin0+r_bin1 r_bin0,r_bin1 0.01
constr1 constr r_bin0+r_bin1 {r_bin0,r_bin1} delta[0.01]
constr1 constr @0-2*@2+@1 r_Bin0,r_Bin1,r_Bin2 delta[0.03]
~~~

The strength of the regularization is here in the form of ![sigma](http://chart.apis.google.com/chart?cht=tx&chl=\sigma=\frac{1}{2.\tau})(TOCHECK)

### TUnfold

The Tikhonov regularization as implemented in TUnfold uses the MC information or the densities (prediction over bin width) as a bias vector. In order to give to combine with the necessary information, each reco-bin needs to be implemented independently to access the observed normalization in the minimization (![xobs](http://chart.apis.google.com/chart?cht=tx&chl=x_{\text{obs}})). 
In this case the bias vector is ![xobs-xtrue](http://chart.apis.google.com/chart?cht=tx&chl=x_{\text{obs}}-x_{\text{true}})

An example of this implementation can be:

~~~
constr1 constr (r_Bin0-1.)*(shapeSig_GenBin0_RecoBin0__norm+shapeSig_GenBin0_RecoBin1__norm+shapeSig_GenBin0_RecoBin2__norm+shapeSig_GenBin0_RecoBin3__norm+shapeSig_GenBin0_RecoBin4__norm)+(r_Bin2-1.)*(shapeSig_GenBin2_RecoBin0__norm+shapeSig_GenBin2_RecoBin1__norm+shapeSig_GenBin2_RecoBin2__norm+shapeSig_GenBin2_RecoBin3__norm+shapeSig_GenBin2_RecoBin4__norm)-2*(r_Bin1-1.)*(shapeSig_GenBin1_RecoBin0__norm+shapeSig_GenBin1_RecoBin1__norm+shapeSig_GenBin1_RecoBin2__norm+shapeSig_GenBin1_RecoBin3__norm+shapeSig_GenBin1_RecoBin4__norm) {r_Bin0,r_Bin1,r_Bin2,shapeSig_GenBin1_RecoBin0__norm,shapeSig_GenBin0_RecoBin0__norm,shapeSig_GenBin2_RecoBin0__norm,shapeSig_GenBin1_RecoBin1__norm,shapeSig_GenBin0_RecoBin1__norm,shapeSig_GenBin2_RecoBin1__norm,shapeSig_GenBin1_RecoBin2__norm,shapeSig_GenBin0_RecoBin2__norm,shapeSig_GenBin2_RecoBin2__norm,shapeSig_GenBin1_RecoBin3__norm,shapeSig_GenBin0_RecoBin3__norm,shapeSig_GenBin2_RecoBin3__norm,shapeSig_GenBin1_RecoBin4__norm,shapeSig_GenBin0_RecoBin4__norm,shapeSig_GenBin2_RecoBin4__norm} delta[0.03]
~~~

An example of the two methods can be found in:
[data/tutorials/regularization](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit/tree/81x-root606/data/tutorials/regularization)
where two scripts:

~~~bash
python createWs.py [-r]
~~~
demonstrate a simple datacard creation and fit with and without regularization, while:

~~~bash
python makeModel.py
~~~
create a more complex datacard with the two regularization scheme implemented (but needs to be activated/uncomment)

## Limitations
Currently, no automatic study of the regularization strength is implemented. 

## Presentations
* [Stat.Comm.Workshop](https://indico.cern.ch/event/320358/contributions/742080/attachments/617926/850234/2014_05_26_UnfoldingWorkshopHgg.pdf)
* [LHCHGXSWG](https://indico.cern.ch/event/399923/contributions/956409/attachments/800899/1097609/2015_06_24_LHCXSWG.pdf#search=Marini%20AND%20StartDate%3E%3D2015-06-24%20AND%20EndDate%3C%3D2015-06-24) [LHCHGKSWG](https://indico.cern.ch/event/460180/contributions/1974526/attachments/1195499/1737116/2015_11_27_LHCXSWG.pdf#search=Marini%20AND%20StartDate%3E%3D2015-11-27%20AND%20EndDate%3C%3D2015-11-27)
* [Statcom](https://indico.cern.ch/event/677948/contributions/2776486/)