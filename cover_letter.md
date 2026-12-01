Madrid, 1 December 2026

Dear Editors,

I am submitting the manuscript "Betting against the simulator: Monte Carlo e-processes under adaptive actions" for consideration in the Theory and Methods section of the *Journal of the American Statistical Association*.

Simulators are increasingly used in adaptive designs to reduce sample sizes and costs: multi-arm trials use physiological simulators, bandit policies use simulators of user behaviour, and audits of AI systems use reference models. While the design runs, the allocation depends on the data, and the simulator offers samples but no likelihood. The manuscript develops anytime-valid tests for this setting: they detect when the real system departs from its simulator, need only draws from the simulator, can be checked after every observation, and control false alarms at any stopping time under any allocation rule.

The tests are Monte Carlo e-processes. A score learned by classifying real against simulated outcomes becomes an exact bet once it is normalised over fresh simulations run under the action actually taken and from the current state of the system, whatever the score. I show that this conditioning cannot be dropped, since a simulator that ignores the action raises false alarms with probability one; that the power of any score is governed by how well it forecasts the real outcomes; and that the score can be learned by exact Bayesian updating, with a guarantee that holds on every sample path. The methods are illustrated on an audit of a language-model API, where choosing the prompts adaptively reduces the number of queries needed by up to 61%, and on a multi-arm multi-stage trial of insulin-dosing strategies checked against the UVA/Padova simulator, where the test identifies the arm on which the simulator fails.

Two related preprints appeared while the manuscript was in preparation (Forré and Brenner, arXiv:2610.08210; Cortinovis, Battaglia and Caron, arXiv:2610.13855). Both use the normalised bet for independent data; the manuscript cites them, attributes to them the results they share with it, and compares with both methods empirically.

The manuscript is 35 pages in the required format, with proofs and further results in the anonymised supplement; code and data reproducing every table and figure will be provided with the Author Contributions Checklist if the paper is invited for revision. The manuscript is not under consideration elsewhere, and a preprint is available on arXiv ([arXiv identifier]). I have no competing interests to declare.

Yours sincerely,

Elena Bortolato
CUNEF Universidad, Madrid
