## Writing Theses - some easy rules to improve the quality of the text

### Language

- *Introduce every* technical/physics/statistical/scientific/... *term once* and stick to this meaning throughout the entire thesis
- *Avoid synonyms*: Use one, introduced term for once certain thing and repeat this term everywhere you want to talk about the same thing. Synonyms just confuse the reader, who might expect a subtle detail to be changed if the term is varied.
- *Avoid "lyric" or "bloomy" language*. You write a clear scientific document and not a novel. Avoid every formulation, that only blows up the text but does not support its clearness.
- *Introduce and explain every symbol in formulae* and do not vary symbols for the same things throughout the thesis.
- *Avoid CMS slang* (e.g. "statistics" when you talk about statistical precision or sizes of datasets)
- *Prefer passive forms* instead of e.g. "I/we do ..." or "a figure/table shows ..."
- *Get causalities right* (also in the right order). E.g. in "thing A is like that because of reason B" the reason for A must really be B and not vice versa (or without clear dependency). You can avoid troubles with that by writing less sentences containing "because", "since" or "therefore".
- *Everything can be formulated positively.* E.g. write "multiple approaches leading to the same results prove the robustness of the results" instead of "... show that the results are not wrong."
- [CMS Guidelines for Authors](https://twiki.cern.ch/twiki/bin/viewauth/CMS/Internal/PubGuidelines)

### Physics

- *Write understandable for colleagues that are on the level you where at the beginning of the time working on your thesis.*
- It helps to *start with inserting the result plots and their captions* in order to structure the result of the text to support the message you want to transfer with your results.
- *Write intruction and conclusion chapters at last*, when it is absolutely clear, what you want to communicate. Put the most efforts in these chapters, which are always read. 
- *Describe and evaluate your results*. Do not leave the interpretation of results (formulae, figures, tables, ...) to the reader but show your understanding and expertise.
- *Describe and evaluate figures* (and tables with results) *in their captions* to simplify a quick look over a large text (even professors do not read theses completely).
- Get inspiration from previous theses in the same field regarding introductory chapters.

### Technical aspects

- *Do not re-invent the wheel.* Use common styles for citations, references, ... 
- Ask the colleague of choice for a Latex template.
- Use latex commands for frequently used words like Standard Model, such that it is persistent. It is the easiest way to have standard model always with capital.


### Good scientific practice

- *Every result, text, number, plot, sketch, work, ... must be clearly cited, that is taken over from others.*
- Citations for theoretical/statistical introductions: common text books
- Citations for CMS chapters: technical design reports
- Try to put only personal results (plots, numbers) in your main analysis chapters. Re-do plots (adapted to your needs) from group members/colleagues if necessary.

## Analysis Notes

Analysis notes (ANs) can be surveyed and uploaded on the [iCMS server](http://cms.cern.ch/iCMS/jsp/iCMS.jsp?mode=single&block=publications). To survey ANs check the left box `View CMS notes`. To upload a new AN do the following:
- click the link under Submission/New Note.
- fill in the fields to your best knowledge.
- you only can create a new note if you upload something. Adding an empty white page or the pdf set of slides is enough to initiate the process.
- you will get a notification via mail that contains the Id of the note (usually in form AN-YY-NNN).
- from that point on you are the only person allowed to upload new versions of this document.

To request an entry in the CMS svn server for CMS documents write an email to [George Alverson](george.alverson@cern.ch) containing the following information:
- the ID of the AN.
- the information you get from lxplus5 phonebook -A for each person that should have upload rights for the svn.
Usually you get feedback within the next minutes that this repository has been created.

To download ANs from the CMS svn server for CMs documents to the following (for first download):
```bash
## login to lxplus, cd in a directory with enough disc space
svn co -N svn+ssh://svn.cern.ch/reps/tdr2 Notes
cd Notes
svn update utils
svn update -N notes
svn update notes/AN-YY-NNN
```

After the first download do the following:
```bash
## login to lxplus, cd in the directory Notes
eval `./notes/tdr runtime -sh` # for tcsh. use -csh for cshell
cd notes/AN-YY-NNN/trunk
## edit the template, then to build the document
tdr  --style=an b AN-YY-NNN
## use the following flag for to compile into a final document (w/o draft)
tdr --nodraft --style=an b AN-YY-NNN
```
It might be that this also works on your personal PC directly.

Instructions taken from [KITHiggsAnalysisTWiki#AnalysisNotes](https://twiki.cern.ch/twiki/bin/view/CMS/KITHiggsAnalysisTWiki#AnalysisNotes)

In order to upload a draft to iCMS, which is not connected to the SVN server, go to the [iCMS server](http://cms.cern.ch/iCMS/jsp/iCMS.jsp?mode=single&part=publications) and then left to `My Pending` and `Action on Analysis Notes` under `Submission`. Then in the right part select your AN and click on `Edit And Publish file` to upload a PDF file.

## General

How to analyse LHC data - Using a physics analysis as an example: [presentation by Alex Nehrkorn](https://indico.cern.ch/event/712230/contributions/2925289/attachments/1612559/2563874/how_to_analyse_lhc_data.pdf)

## Theses

1. Internal [PhD](http://www.institut3b.physik.rwth-aachen.de/go/id/hbtg?#aaaaaaaaaaagvsf), [master](http://www.institut3b.physik.rwth-aachen.de/go/id/hbtg?#aaaaaaaaaaagrpi) and [bachelor](http://www.institut3b.physik.rwth-aachen.de/go/id/hbtg?#aaaaaaaaaaagrph) theses

1. [Sebastian Wozniewski (KIT, CMS)](https://ekp-invenio.physik.uni-karlsruhe.de/record/48913/files/EKP-2017-00040.pdf)
1. [Stefan Wunsch (KIT, CMS)](https://ekp-invenio.physik.uni-karlsruhe.de/record/48924/files/EKP-2017-00051.pdf)
1. [Martin Brenzke (RWTH, IceCube)](http://www.institut3b.physik.rwth-aachen.de/global/show_document.asp?id=aaaaaaaaaaxbcor)

## Tau trigger, reconstruction and identification

1. [Tau ID Performance at CMS in Run II with the 2016 pp Dataset](http://cms.cern.ch/iCMS/analysisadmin/cadilines?line=TAU-16-003)

## Higgs Combination / Combine Tool
1. [Procedure for the LHC Higgs boson search combination in Summer 2011]
(http://cdsweb.cern.ch/record/1379837/files/NOTE2011_005.pdf)
## SM H->tautau

1. [Reconstruction of the Higgs mass in H→ττ Events by Dynamical Likelihood techniques](http://iopscience.iop.org/article/10.1088/1742-6596/513/2/022035/pdf) (Svfit)
1. [Reconstruction of the Higgs mass in events with Higgs bosons decaying into a pair of τ leptons using matrix element techniques](https://doi.org/10.1016/j.nima.2017.05.001) (Svfit)
1. [Observation of the Higgs boson decay to a pair of ττ leptons](http://cms-results.web.cern.ch/cms-results/public-results/publications/HIG-16-043/)

## Higgs Spin and CP (general)

1. Higgs Spin and Parity: [CMS publications](http://cms-results.web.cern.ch/cms-results/public-results/publications/HIG/SPIN.html), [ATLAS publications](https://twiki.cern.ch/twiki/bin/view/AtlasPublic/HiggsPublicResults#Higgs_Group_Publications)
1. [Measurement of the properties of a Higgs boson in the four-lepton final state](https://arxiv.org/pdf/1312.5353.pdf)
1. [Handbook of LHC Higgs cross sections: 3. Higgs Properties](https://cds.cern.ch/record/1559921/files/CERN-2013-004.pdf)

## Higgs CP (initial state)

1. [Gluon-fusion contributions to Phi+2 jet production](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.84.095025)

1. [Constraining CP-violating Higgs sectors at the LHC using gluon fusion](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.90.073008)

1. [Test of CP Invariance in vector-boson fusion production of the Higgs boson using the Optimal Observable method in the ditau decay channel with the ATLAS detector](https://arxiv.org/pdf/1602.04516.pdf)

## Higgs CP (final state)

1. [Prospects of constraining the Higgs CP nature in the tau decay channel at the LHC](http://arxiv.org/pdf/1510.03850.pdf)
1. [Determination of the Higgs CP-mixing angle in the tau decay channels](http://arxiv.org/pdf/1410.6362.pdf)
1. [Determination of the Higgs CP mixing angle in the tau decay channels at the LHC including the Drell-Yan background](http://arxiv.org/pdf/1408.0798.pdf)
1. [Higgs CP properties using the tau decay modes at the ILC](http://arxiv.org/pdf/1308.2674.pdf)
1. [Determination of the CP parity of Higgs bosons in their tau decay channels at the ILC](http://arxiv.org/pdf/1208.1507.pdf)

## Z->tautau polarisation

1. [Measurement of the τ leptons polarization produced in Z^0 decay at CMS and determination of the effective weak mixing angle sin^2 θ^lep_eff](http://cms.cern.ch/iCMS/user/noteinfo?cmsnoteid=CMS%20AN-2016/121)
1. [Measurement of the tau polarisation in Z decays at the LHC](http://cms.cern.ch/iCMS/user/noteinfo?cmsnoteid=CMS%20AN-2016/142)
1. [Tau-Id performance to separate tau leptons with helicity +1 and -1 using τ → a1 ν → 3π± ν and τ → ρ ν → π± π0 ν decays](https://cds.cern.ch/record/2216986/files/DP2016_060.pdf)

## MadGraph (matrix elements, reweighting)

1. [The Higgs Characterisation model](http://feynrules.irmp.ucl.ac.be/wiki/HiggsCharacterisation)
1. [MadGraph Reweighting](https://cp3.irmp.ucl.ac.be/projects/madgraph/wiki/Reweight) ([FAQ](https://cp3.irmp.ucl.ac.be/projects/madgraph/wiki/FAQ-General-4))

## Lepton Flavour Violation

1. [Search for Lepton Flavor Violation in Z decays in pp collisions at sqrt(s)=8 TeV](http://cds.cern.ch/record/2019863?ln=en)
1. Higgs Lepton Flavour Violating [CMS publications](http://cms-results.web.cern.ch/cms-results/public-results/publications/HIG/LFV.html)

## MSSM H->tautau

1. [Search for additional neutral MSSM Higgs bosons in the di-tau final state in pp collisions at sqrt(s) = 13 TeV](http://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-17-020)
1. [(Analysis Note) Search for MSSM H/A to tautau using the full 2016 dataset](http://cms.cern.ch/iCMS/jsp/openfile.jsp?tp=draft&files=AN2017_071_v7.pdf)

## SM H->WW

1. [First results on Higgs to WW at √s=13 TeV](https://cds.cern.ch/record/2161793/files/HIG-15-003-pas.pdf)
1. [Higgs to WW measurements with 15.2 fb−1 of 13 TeV proton-proton collisions](https://cds.cern.ch/record/2273908/files/HIG-16-021-pas.pdf)
1. [(Analysis Note) Higgs Boson decaying to WW in the leptonic final state at 13 TeV](http://cms.cern.ch/iCMS/jsp/openfile.jsp?tp=draft&files=AN2016_182_v16.pdf)
1. [(Analysis Note) Higgs to WW measurement at 13 TeV using full 2016 dataset](http://cms.cern.ch/iCMS/jsp/openfile.jsp?tp=draft&files=AN2017_260_v3.pdf)

## High mass H->WW

1. [Search for a Higgs boson in the mass range from 145 to 1000 GeV decaying to a pair of W or Z bosons](https://arxiv.org/pdf/1504.00936.pdf)
1. [Search for high mass Higgs to WW with fully leptonic decays using 2015 data](https://cds.cern.ch/record/2205151/files/HIG-16-023-pas.pdf)
1. [(Analysis Note) Search for high mass resonances using WW with fully leptonic decays at 13 TeV](http://cms.cern.ch/iCMS/jsp/openfile.jsp?tp=draft&files=AN2016_171_v6.pdf)
1. [(Analysis Note) Search for high mass resonances using WW with fully leptonic decays with 2016 data](http://cms.cern.ch/iCMS/jsp/openfile.jsp?tp=draft&files=AN2017_243_v2.pdf)

## General MSSM

1. [Summary results of high mass BSM Higgs searches using CMS run-I data](https://cds.cern.ch/record/2142432/files/HIG-16-007-pas.pdf)
1. [MSSM Higgs Boson Searches at the LHC: Benchmark Scenarios after the Discovery of a Higgs-like Particle](https://arxiv.org/pdf/1302.7033.pdf)