Madrid, 1 December 2026

Dear Editors,

Please find enclosed the manuscript "Betting against the simulator: Monte Carlo e-processes under adaptive actions", which I submit for consideration in the Theory and Methods section of the *Journal of the American Statistical Association*.

The paper addresses a question that arises whenever an adaptive design relies on a simulator: is the real system still behaving like the simulator it was designed on? Multi-arm trials of dosing strategies are planned on physiological simulators, bandit policies on simulators of user behaviour, and the outputs of a language model can only be compared with samples from a reference model. In all these cases the data are collected adaptively, the simulator has no tractable likelihood, and one would like to check the agreement after every observation without losing control of false alarms.

The manuscript gives a test with these properties. A score learned by classifying real against simulated outcomes becomes an exact bet once it is normalised over fresh simulations run under the action actually taken and from the current state of the system, and the resulting e-process is valid for every allocation rule and every score. I show that this conditioning cannot be dropped, since a simulator that ignores the action raises false alarms with probability one; that the power of any score is governed by how well it forecasts the real outcomes; and that the score can be learned by exact Bayesian updating, with a guarantee that holds on every sample path. The methods are illustrated on an audit of a language-model API, where choosing the prompts adaptively reduces the number of queries needed by up to 61%, and on a multi-arm multi-stage trial of insulin-dosing strategies checked against the UVA/Padova simulator, where the test identifies the arm on which the simulator fails.

Two related preprints appeared while the manuscript was in preparation (Forré and Brenner, arXiv:2610.08210; Cortinovis, Battaglia and Caron, arXiv:2610.13855). Both study the normalised bet for independent data; the manuscript cites them, attributes to them the results they share with it, and compares with both methods empirically.

The manuscript is 35 pages in the required format; proofs and further results are in the anonymised supplement, and the code and data that reproduce every table and figure will be provided with the Author Contributions Checklist if the paper is invited for revision. The manuscript is not under consideration elsewhere. A preprint is available on arXiv ([arXiv identifier]). I have no competing interests to declare.

Thank you for considering this submission.

Yours sincerely,

Elena Bortolato
CUNEF Universidad, Madrid
