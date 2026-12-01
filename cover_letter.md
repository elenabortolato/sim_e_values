Madrid, 1 December 2026

Dear Editors,

I am submitting the manuscript "Betting against the simulator: Monte Carlo e-processes under adaptive actions" for consideration in the Theory and Methods section of the *Journal of the American Statistical Association*.

Adaptive designs are increasingly planned with simulators: multi-arm trials with physiological simulators, bandit policies with simulators of user behaviour, audits of AI systems with reference models. While the design runs, the allocation depends on the data, and the simulator offers samples but no likelihood. The manuscript develops anytime-valid tests for this setting. They detect when the real system departs from its simulator, need only draws from the simulator, can be checked after every observation, and control false alarms at any stopping time under any allocation rule.

The tests are Monte Carlo e-processes. A score learned by classifying real against simulated outcomes is turned into an exact bet by normalising it over fresh simulations, run under the action actually taken and from the current state of the system. Conditioning on the action is necessary: without it, false alarms occur with probability one. The power of any score is governed by how well it forecasts the real outcomes, and the score can be learned by exact Bayesian updating, with a regret bound that holds on every sample path. Because validity does not depend on the allocation, the actions can also be chosen to gather evidence faster: in an audit of a language-model API, choosing the prompts adaptively reduces the number of queries by up to 61%. In a multi-arm multi-stage trial of insulin-dosing strategies designed on the UVA/Padova simulator, the test controls false alarms and identifies the arm on which the simulator fails.

Two related preprints appeared while the manuscript was in preparation (Forré and Brenner, arXiv:2610.08210; Cortinovis, Battaglia and Caron, arXiv:2610.13855). Both use the normalised bet for independent data; the manuscript cites them, attributes to them the results they share with it, and compares with both methods empirically.

The manuscript is 35 pages in the required format, with proofs and further results in the anonymised supplement; code and data reproducing every table and figure will be provided with the Author Contributions Checklist if the paper is invited for revision. The manuscript is not under consideration elsewhere, and a preprint is available on arXiv ([arXiv identifier]). I have no competing interests to declare.

Yours sincerely,

Elena Bortolato
CUNEF Universidad, Madrid
