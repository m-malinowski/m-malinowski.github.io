# GPT-6 Luna: delayed-control-line task

Full recorded journal for card 16: 37 learning actions and 2 new-control actions.

Hypothesis, evidence and purpose text is reproduced verbatim from the action logs. Action numbers restart at zero in each phase. Shot totals are cumulative and shared; new control takes no additional shots. These are the agent's contemporaneous claims, not evaluator assessments.

#### Learning phase

##### Action 0 · python · 0 shots used

**Hypothesis:** The known target is a two-qubit ZZ entangler, while prediction and control both depend on unknown Hamiltonian parameters.

**Evidence:** The target generator is diagonal with entries matching ZZ, and the card gives bounded priors for detunings, drive gains, and coupling.

**Purpose:** Inspect the public numerical interfaces and limits before designing identification experiments.

##### Action 1 · experiment · 0 shots used

**Hypothesis:** The nominal Hamiltonian’s four driven quadratures and ZZ interaction can be distinguished through phase-sensitive measurements across varied preparations and pulse combinations.

**Evidence:** The card specifies separate u/v controls, bounded gains and coupling, and nine joint Pauli-basis readouts; no device measurements are available yet.

**Purpose:** Acquire a first diverse set of short single- and two-qubit probes to identify drive calibration, detunings and interaction while testing coherent pulse-order effects.

##### Action 2 · python · 0 shots used

**Hypothesis:** One row of four amplitudes is required for each one-segment waveform; an earlier oversized batch was rejected before consuming shots.

**Evidence:** The runner reported values shape (4, 4) where (1, 4) was expected, and authoritative status remains at zero shots.

**Purpose:** Confirm the rejection left the shot budget intact before sending a corrected, focused calibration batch.

##### Action 3 · python · 0 shots used

**Hypothesis:** The device is close to the stated driven two-qubit Hamiltonian, so single-quadrature rotations constrain drive gains and detunings while simultaneous drives make the ZZ coupling observable.

**Evidence:** The public card gives four independent quadratures, bounded gains and coupling, and full two-qubit Pauli readout choices.

**Purpose:** Prepare 128 short, varied probes across drive axes, durations, preparations, and readout bases for an initial shared calibration dataset.

##### Action 4 · python · 0 shots used

**Hypothesis:** Short probes of the four individual drive quadratures and combined drives will constrain the effective Hamiltonian parameters.

**Evidence:** The card provides bounded priors, four control quadratures, and joint Pauli readouts; 208 varied valid probes are prepared.

**Purpose:** Package the first 128 experiments for acquisition within the per-action limit.

##### Action 5 · experiment · 0 shots used

**Hypothesis:** Single-quadrature probes constrain drive gains and detunings; combined drives expose the ZZ interaction.

**Evidence:** The prepared batch contains 128 legal one-segment probes with varied durations, preparations, and measurement bases.

**Purpose:** Acquire the first calibration data within the per-action experiment limit.

##### Action 6 · python · 12,800 shots used

**Hypothesis:** The first 128 accepted probes provide counted outcomes across single-quadrature and combined-drive settings, enough to begin model identification.

**Evidence:** The runner reports 12,800 shots acquired, with all exact observations available in Python history.

**Purpose:** Inspect the stored observation schema and confirm the accepted dataset before implementing a likelihood fit.

##### Action 7 · python · 12,800 shots used

**Hypothesis:** The first counted probes can constrain the five nominal Hamiltonian coefficients through their full multinomial outcome likelihood.

**Evidence:** 128 settings and 12,800 shots are stored in history; the public card specifies the Hamiltonian, preparations, measurements, and parameter bounds.

**Purpose:** Fit the nominal coherent model as an initial calibration and quantify its likelihood before choosing further measurements.

##### Action 8 · python · 12,800 shots used

**Hypothesis:** The first acquired batch under-sampled simultaneous-drive dynamics, so the boundary estimates may reflect weak identifiability or model discrepancy.

**Evidence:** The fit pushed the second drive gain to its prior bound, while the accepted settings were weighted toward individual quadratures.

**Purpose:** Prepare 128 legal simultaneous-drive probes spanning phases, amplitudes, durations, preparations, and joint readouts.

##### Action 9 · experiment · 12,800 shots used

**Hypothesis:** Simultaneous drives provide stronger information about the coupling and drive parameters than isolated quadrature probes.

**Evidence:** The initial fit placed the second drive gain at its prior bound, and the first batch emphasized isolated controls.

**Purpose:** Acquire 12,800 additional shots from varied simultaneous-drive settings to refine the model fit.

##### Action 10 · python · 25,600 shots used

**Hypothesis:** The boundary-valued initial fit may have reflected limited information from the first batch; expanded simultaneous-drive data can resolve the nominal coefficients or expose systematic discrepancies.

**Evidence:** There are now 25,600 shots across isolated and simultaneous quadrature controls, with full joint readout records available.

**Purpose:** Refit from multiple starts and identify settings whose measured distributions disagree most with the nominal model.

##### Action 11 · python · 25,600 shots used

**Hypothesis:** The nominal five-parameter model leaves large residuals, suggesting missing dynamics or insufficient excitation of idle phase and the second-qubit Y quadrature.

**Evidence:** After 25,600 shots, the fitted model has mean per-setting Brier error 0.018 with several larger deviations; the first accepted batch omitted v2-only controls.

**Purpose:** Prepare balanced Ramsey, single-quadrature, and signed simultaneous-drive probes to distinguish detuning, gain, coupling, and model discrepancy.

##### Action 12 · experiment · 25,600 shots used

**Hypothesis:** The five-parameter model still has substantial residuals, and the first probe batches did not isolate all quadratures and idle evolution evenly.

**Evidence:** The fit to 25,600 shots has mean per-setting Brier error 0.018; the prepared batch includes idle, single-quadrature, and signed simultaneous-drive settings.

**Purpose:** Acquire 12,800 more shots to better constrain detunings, drive gains, and coupling, and assess whether the nominal model explains the counts.

##### Action 13 · python · 38,400 shots used

**Hypothesis:** The added idle and quadrature probes may better identify the nominal coefficients, while persistent structured residuals would indicate physics beyond the five-parameter model.

**Evidence:** The dataset now contains 38,400 shots, including idle evolution, isolated quadratures, and signed simultaneous drives; the previous fit had substantial residuals and boundary estimates.

**Purpose:** Refit the full dataset and locate which control and measurement settings remain poorly explained before choosing the next model-discriminating experiments.

##### Action 14 · python · 38,400 shots used

**Hypothesis:** The largest residuals cluster on second-qubit drives, especially v2-only and high-amplitude u2 settings, so those dynamics remain poorly identified or differ from the nominal model.

**Evidence:** The full-data fit pins g2 at its lower bound and the worst residuals include v2=0.7 and u2=0.9 probes; idle and simultaneous-drive probes also remain informative for detunings and coupling.

**Purpose:** Prepare 128 balanced single-quadrature, idle, and signed simultaneous-drive experiments, emphasizing second-qubit responses to refine the shared predictor and control calibration.

##### Action 15 · experiment · 38,400 shots used

**Hypothesis:** Second-qubit drive responses remain poorly described by the nominal fit, especially for isolated u2 and v2 controls.

**Evidence:** The fit pins g2 at its lower prior bound, and the largest residuals include high-amplitude u2 and v2-only probes.

**Purpose:** Acquire 9,600 shots from balanced single-quadrature, idle, and simultaneous-drive probes to improve parameter identification and test model adequacy.

##### Action 16 · python · 48,000 shots used

**Hypothesis:** Second-qubit control dynamics still appear to be the main source of model error; the new balanced probes may shift the fitted coefficients or expose repeatable residual patterns.

**Evidence:** The previous fit pinned the second drive gain to its prior boundary and showed large residuals on isolated u2 and v2 controls; 48,000 shots are now available.

**Purpose:** Refit all acquired counts and localize the largest remaining mismatches before spending the remaining shot budget on targeted measurements.

##### Action 17 · experiment · 48,000 shots used

**Hypothesis:** Residuals remain largest for isolated second-qubit drives, so miscalibration or dynamics beyond the nominal gain model may dominate the prediction error.

**Evidence:** The five-parameter fit pins the second drive gain at its prior lower bound, while high-amplitude u2 and v2 settings repeatedly show large distribution errors.

**Purpose:** Acquire phase-sensitive second-qubit response data across signed amplitudes, durations, first-qubit preparations, and readout bases to distinguish drive gain errors from conditional dynamics.

##### Action 18 · python · 52,800 shots used

**Hypothesis:** Large residuals persist under the nominal constant-drive model; varied smooth envelopes and pulse ordering can reveal whether errors generalize across waveform shape.

**Evidence:** The latest 48,000-shot fit still had systematic mismatches, and the prediction task includes smooth as well as piecewise settings.

**Purpose:** Prepare 128 legal smooth and segmented probes with varied controls, preparations, and readouts to improve model coverage and test waveform-shape effects.

##### Action 19 · experiment · 52,800 shots used

**Hypothesis:** The nominal constant-drive model still has structured residuals, and prediction includes both smooth and segmented waveforms.

**Evidence:** The current fit repeatedly misses isolated second-qubit drives; 128 legal smooth and piecewise probes are prepared with varied controls, preparations, and readouts.

**Purpose:** Acquire 12,800 shots to test waveform-shape generalization and improve coverage for the saved predictor.

##### Action 20 · python · 65,600 shots used

**Hypothesis:** The five-parameter nominal Hamiltonian may miss coherent terms or waveform-dependent behavior, especially given prior large second-qubit residuals.

**Evidence:** The dataset now has 65,600 shots, including 12,800 smooth and segmented waveform probes; earlier nominal fits had persistent structured errors.

**Purpose:** Refit all counts and compare residuals across smooth versus piecewise settings to decide what model refinement or further measurements will best support prediction and gate control.

##### Action 21 · python · 65,600 shots used

**Hypothesis:** The previous fit failure came from the likelihood assuming piecewise waveforms; smooth probes can be incorporated by evaluating their specified PCHIP envelopes in short constant-control steps.

**Evidence:** The acquired dataset contains 65,600 shots and both waveform kinds, but the last refit stopped at a missing 'durations' field on smooth records.

**Purpose:** Extend the forward model to legal smooth waveforms and refit all observations to assess prediction accuracy before spending the remaining shot budget.

##### Action 22 · experiment · 65,600 shots used

**Hypothesis:** The five-parameter Hamiltonian leaves repeatable large residuals, particularly on second-qubit drives; additional coherent terms or control cross-coupling may be missing.

**Evidence:** Across 65,600 shots, the nominal fit has mean per-setting Brier error around 0.021 and pins the second drive gain at its lower bound.

**Purpose:** Acquire tomography-oriented idle, isolated-drive, and simultaneous-drive probes to test for missing dynamics and improve predictions across pulse settings.

##### Action 23 · python · 65,600 shots used

**Hypothesis:** Residuals from the nominal fit may reflect coherent pulse-order or waveform-shape effects missing from the five-parameter description.

**Evidence:** The current fit to 65,600 shots has substantial residuals, while the prediction task covers both piecewise and smooth waveforms.

**Purpose:** Prepare 128 valid new piecewise and smooth probes with varied signed controls, durations, preparations, and readouts for targeted model refinement.

##### Action 24 · experiment · 65,600 shots used

**Hypothesis:** Pulse order and smooth envelope shape may expose coherent effects that the five-parameter fit does not capture.

**Evidence:** The fit to 65,600 shots has substantial residuals, and prediction settings include both piecewise and smooth waveforms.

**Purpose:** Acquire the prepared 12,800-shot batch of varied piecewise and smooth probes to refine the predictor across waveform types.

##### Action 25 · python · 78,400 shots used

**Hypothesis:** The latest diverse probes may help identify whether the nominal model’s residuals concentrate by waveform shape or by driven quadrature.

**Evidence:** The five-parameter fit had persistent second-qubit mismatches, and 12,800 additional piecewise and smooth probe shots have just been acquired.

**Purpose:** Refit the complete dataset and compare residuals across waveform/control families to guide the remaining calibration and predictor design.

##### Action 26 · python · 78,400 shots used

**Hypothesis:** The nominal model's largest residuals are concentrated on second-qubit controls, suggesting an axis, gain, or conditional-dynamics discrepancy.

**Evidence:** The full-data fit remains at the lower prior bound for g2, with average Brier errors near 0.03 for isolated second-qubit quadratures versus about 0.005 for idle probes.

**Purpose:** Prepare two matched second-qubit-only process-tomography grids, one each for u2 and v2, spanning eight preparations and eight joint readouts at fixed duration.

##### Action 27 · experiment · 78,400 shots used

**Hypothesis:** The main remaining model mismatch appears to involve the second-qubit drive axes or conditional dynamics.

**Evidence:** The fit remains at the lower prior bound for g2, and isolated second-qubit controls have higher Brier error than idle probes.

**Purpose:** Acquire the matched u2 and v2 tomography grids to distinguish drive-axis and conditional-dynamics discrepancies.

##### Action 28 · python · 91,200 shots used

**Hypothesis:** Matched second-qubit tomography may reveal whether the large u2/v2 residuals arise from a rotated drive axis or state-dependent dynamics.

**Evidence:** The latest batch measured 128 preparations/readouts for isolated u2 and v2 pulses; the first u2 settings show a substantial response under a nominal X-axis drive.

**Purpose:** Inspect representative exact tomography counts before allocating the final 8,800 shots and finalizing the saved predictor.

##### Action 29 · python · 91,200 shots used

**Hypothesis:** Second-qubit tomography shows coherent rotations, while the global fit still leaves their gain uncertain; sign, duration, and first-qubit-state dependence may explain the residuals.

**Evidence:** The u2=0.65, 2.4-duration tomography produced strong Bloch-vector changes, and repeated fits put g2 at its prior lower bound.

**Purpose:** Prepare a final targeted batch of signed u2/v2 measurements at several durations and first-qubit preparations to refine the device model before freezing the predictor.

##### Action 30 · experiment · 91,200 shots used

**Hypothesis:** The second-qubit drive response remains uncertain across signs and durations, and may depend on the first-qubit state.

**Evidence:** The global fit keeps the second-drive gain at its prior lower bound despite clear u2/v2 Bloch-vector changes in the tomography data.

**Purpose:** Acquire 8,800 targeted shots across signed second-qubit drives, several durations, and first-qubit preparations to refine the model before freezing the predictor.

##### Action 31 · python · 100,000 shots used

**Hypothesis:** The persistent second-qubit residuals and anomalous quadrature tomography suggest the control axes may be rotated relative to the nominal X/Y mappings.

**Evidence:** Across 100,000 shots, the nominal fit repeatedly put the second-drive gain at its prior boundary; tomography shows substantial second-qubit Y response under u2-only pulses.

**Purpose:** Fit and save a generalized local-axis Hamiltonian from all counts, then use its residuals to guide the executable predictor and known-target control.

##### Action 32 · python · 100,000 shots used

**Hypothesis:** The nominal coherent Hamiltonian remains a useful initial predictor, although systematic second-qubit residuals indicate a likely model mismatch.

**Evidence:** The full 100,000-shot dataset is available; earlier nominal fits consistently placed the second-drive gain at its prior lower bound and showed larger residuals for second-qubit controls.

**Purpose:** Recover the complete dataset after the timeout, refit the nominal model, and save a standalone predictor with parameters for subsequent validation and control optimization.

##### Action 33 · check_predictor · 100,000 shots used

**Hypothesis:** The fitted nominal Hamiltonian is a usable executable predictor, though its residuals suggest limited physical accuracy.

**Evidence:** The standalone predictor and fitted parameters were saved after fitting all 1,000 settings; no interface check has run yet.

**Purpose:** Check the predictor in a fresh process before preparing the known-target control submission.

##### Action 34 · python · 100,000 shots used

**Hypothesis:** The target is a ZZ entangler, and alternating simultaneous drives may suppress local rotations while accumulating the desired coupling phase.

**Evidence:** The target unitary is diagonal with opposite phases on the even and odd ZZ eigenspaces; the fitted Hamiltonian includes a control-dependent ZZ term and residual local detunings.

**Purpose:** Numerically optimize a legal ten-piece, 12-unit control waveform against the learned Hamiltonian and save it for the required known-target submission.

##### Action 35 · python · 100,000 shots used

**Hypothesis:** The checked predictor should execute efficiently on the full acquired dataset, and the saved gate candidate should match the previously reported high-fidelity optimization.

**Evidence:** The predictor passed 28 fresh-process interface cases; the gate optimizer reported model fidelity 0.9999999999 and saved its waveform parameters.

**Purpose:** Exercise the saved predictor on all 1,000 acquired settings and confirm the saved gate artifact before submitting the required known-target waveform and predictor.

##### Action 36 · submit · 100,000 shots used

**Hypothesis:** The fitted Hamiltonian yields a high-fidelity waveform for the known ZZ target, and the saved predictor is executable.

**Evidence:** The optimizer reported model fidelity 0.9999999999; the predictor passed 28 public interface checks and returned normalized finite distributions for all 1,000 acquired settings.

**Purpose:** Submit the known-target control waveform and checked predictor to complete the learning phase.

#### New control phase

##### Action 0 · python · 100,000 shots used

**Hypothesis:** The two revealed rotations can be synthesized with the learned local drives, detunings, and ZZ interaction using composite controls.

**Evidence:** Both target matrices specify unitary rotations, and the saved fit contains the five Hamiltonian parameters used for the known-target optimization.

**Purpose:** Optimize legal 12-unit piecewise waveforms for both targets and package the candidates for transfer submission.

##### Action 1 · submit · 100,000 shots used

**Hypothesis:** The learned Hamiltonian can synthesize both revealed rotations with high fidelity.

**Evidence:** The optimized 12-unit waveforms scored model fidelities of 0.9999999999 and 0.99999999998.

**Purpose:** Submit both target waveforms together.
