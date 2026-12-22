# Image Reconstruction Under Acquisition-Chain Mismatch: Locked Evaluations and Exploratory Single-Frame Error Prediction

Bamidele Akinwumi

University of Bradford, Bradford, United Kingdom

Corresponding author: b.m.akinwumi@bradford.ac.uk

## Abstract

Stored observations can contain acquisition stages omitted from an inverse model. We distinguish two repository-locked evaluations from a subsequent exploratory single-frame experiment. On 40 TESTIMAGES sources and seven simulated chains, FBCNN before nominal DPIR reduced primary-chain detail mean squared error by 90.13%, but worsened the uncompressed control by 2.53%. Operator-spread selection improved retained-patch risk by 4.46%, below its locked 5% practical threshold; the preselected detail-error event had no positives among 286,720 independent patch rows. A separate frozen comparison on 150 RAISE sources and two represented chains reduced prediction MAE by 14.58%, but changed both features and predictor family and required paired observations and supplied acquisition settings. Stage 07 therefore reprocessed 844 non-test RAISE sources using a one-observation interface with fixed nominal reconstruction hypotheses. On 50 previously inspected pilot sources, six-feature boosting reduced source-macro detail-error prediction MAE from 0.00522122 to 0.00189960 versus residual-only boosting, a 63.62% raw reduction; the corresponding isotonic-mapped reduction was 62.66%. At 50% retained coverage, mapped ranking reduced detail MSE by 16.23%. These exploratory contrasts hold predictor-family settings fixed but do not replace either locked evaluation. They concern error prediction and selection, not a 63% improvement in image fidelity. The evidence supports acquisition-specific preprocessing and a single-observation feature package on represented simulated chains, without establishing independent CCTV validity, unseen-chain robustness, calibrated abstention or hallucination-free recovery.

**Keywords:** inverse problems; operator mismatch; compound degradation; JPEG; error prediction; selective prediction; reproducibility

## 1. Introduction

Computational image reconstruction estimates an unknown image from measurements produced by a forward process. Modern approaches often combine an explicit observation model with a learned prior or denoiser, as in plug-and-play reconstruction and DPIR [1]. Their flexibility does not remove a fundamental dependency: data-consistency updates are only as appropriate as the model supplied to them. If the deployed chain includes an unmodelled stage, the solver may enforce consistency with the wrong process.

Forward-model mismatch is not an edge case. Optical parameters can be estimated inaccurately, acquisition geometry can drift, and a digital processing stage can intervene between the physical measurement and the stored image. Learned reconstruction can also be unstable under small perturbations or structural changes [4-6]. In this setting, perceptual plausibility is not equivalent to observation-supported recovery, and a low residual under the assumed operator need not establish fidelity to the latent reference [6,7].

JPEG compression is a concrete example of a missing acquisition stage. Its blockwise transform, quantisation, and decoding artifacts do not reduce to the additive Gaussian noise and blur commonly represented by a nominal inverse model. FBCNN was designed for flexible blind JPEG artifact removal and estimates an adjustable quality factor before reconstruction [2]. This suggests a simple serial intervention: explicitly repair the missing digital stage before applying an inverse solver. The intervention is not proposed as a new deblocking architecture. The research question is whether this composition produces an acquisition-chain-specific benefit under an independently locked comparison.

A second deployment question concerns selective release. When only a fraction of patches can be retained, a score should rank high-error regions ahead of lower-error regions. Joint image/operator inference and blind diffusion methods demonstrate that operator uncertainty can be represented [11,12,18], while distribution-free and conformal methods show how predictive uncertainty can be calibrated under stated conditions [13,14,17]. Those precedents do not imply that an operator-sensitive score will deliver a practically important advantage after model selection or under an omitted acquisition process. That advantage requires direct, held-out testing.

This study therefore separates reconstruction, selection, and calibration claims. We report:

1. a one-time, locked independent comparison of JPEG-aware preprocessing followed by nominal DPIR against nominal DPIR alone;
2. a seven-chain analysis that distinguishes compressed conditions from an uncompressed control;
3. a confirmatory comparison of operator-spread and image-transform-spread selection using both statistical and practical gates; 
4. an auditable account of a failed calibration target, where the locked positive event did not occur in the Stage 05 independent sample;
5. a separately frozen, externally sourced Stage 06 evaluation of a chain-aware continuous detail-error predictor against a residual-only comparator, with positive severity-event support and a bounded two-chain claim; and

6. an explicitly exploratory single-observation follow-up with matched predictor-family controls, continuous score mapping and retained-risk analysis on the previously inspected pilot.

The contribution is a controlled empirical evaluation, not a new restoration architecture. FBCNN, DPIR, blind operator inference, error prediction and conformal calibration are established. The frozen Stage 06F contrast changes both feature access and model family. Stage 07 separately holds family settings fixed and removes the second observation and acquisition-truth inputs, but reuses inspected development material and remains exploratory. Neither comparison establishes superiority over all reference-free quality or recoverability methods.

## 2. Related work and novelty boundary

### 2.1 Reconstruction under operator mismatch

Model error has been addressed through robust unrolling, learned correction, joint optimisation, and posterior sampling. Nan and Ji explicitly model kernel uncertainty in deconvolution [4], while Zeng and Lam study learned robustness to model mismatch in lensless imaging [5]. Diffusion-based approaches extend the design space: DDRM and diffusion posterior sampling solve inverse problems with pretrained generative priors [9,10], and parallel operator/image diffusion and GibbsDDRM perform blind joint inference within specified operator families [11,12]. Plug-and-play posterior-sampling analysis has also examined mismatched measurement and prior models [15]. Learned residual models can compensate for discrepancies between an approximate differentiable operator and the true process [16]. These studies establish that mismatch handling and joint image/operator inference are occupied areas. They also motivate a distinction between uncertainty within a specified operator family and an omitted operation outside the solver’s nominal model.

### 2.2 Blind and compound image restoration

Blind and all-in-one restoration systems learn to respond to multiple unknown corruptions without explicitly recovering a physical operator [8]. Such systems can deliver strong perceptual restoration, but their outputs and information budgets differ from a reconstruction pipeline that retains an explicit data-consistency model. JPEG artifact removal is likewise well developed. FBCNN predicts a quality factor and uses it to control the artifact-removal/detail-preservation trade-off [2]. The present work uses that pretrained capability as a component, not as a claimed algorithmic contribution. The novelty question is narrower: whether explicit repair of the missing codec stage changes the outcome of a nominal inverse solver in a controlled acquisition-chain experiment.

### 2.3 Reliability, selective prediction, and calibration

Imaging uncertainty can be represented through posterior samples, intervals, conformal sets, or task-specific risk controls [13,14,17]. Distribution-free guarantees are tied to their target, exchangeability conditions, and calibration design. They do not automatically transfer to a different acquisition distribution, to post-selection risk, or to a rare failure event. Similarly, a ranking score can improve a risk-coverage curve without being a calibrated probability. We therefore evaluate selection and calibration separately: H2 concerns retained-patch risk at a fixed coverage, whereas calibration concerns a predeclared binary bad-detail event.

### 2.4 Closest reliability comparators and contribution boundary

Reference-free quality assessment under mismatch is already an established comparator, not an unoccupied research gap. Li et al. combine measurement residuals, reconstruction statistics and local PSF sensitivity to rank lensless reconstruction risk [20]. Song et al. learn a dense recoverability proxy from offline clean/degraded supervision and restoration-ensemble evidence; their deployed predictor uses the degraded image alone [21]. These target definitions differ from our predictor-specific detail RMSE, but their existence rules out novelty based solely on producing a risk map without a clean reference at inference. Neither study is quantitatively compared here.

The relevant distinction is the experimental question and information budget, not a universal claim of greater reliability. Our JPEG-stage intervention is assessed with an uncompressed control. The frozen Stage 06F predictor requires paired observations and supplied chain settings (Section 3.10); the exploratory Stage 07 predictor processes one observation with fixed nominal settings (Section 3.11). Reference-free or single-image operation is therefore not claimed as novel in itself. Neither predictor is quantitatively compared with [20,21], so no superiority over those methods follows.

## 3. Materials and methods

### 3.1 Study design

The programme used development-only selection followed by two separately frozen, one-time independent evaluations. Stage 05 reconstruction configurations were selected on development sources. The learned image-only PatchErrorNet ensemble and score-to-probability mappings were fitted using development data only. Five Stage 05 independent inference shards were computational partitions, not five experimental units; all 40 independent sources were analysed once, after shard completion and manifest checks. A separate four-source development diagnostic informed protocol construction but used different reconstruction settings, pixel-level endpoints and controls; it was not independent evidence and was not pooled with Stage 05 or Stage 06. The Stage 05 protocol's 5% margins were selected after that diagnostic and before independent outcomes were inspected.

Stage 05 confirmatory analysis contained two hypotheses. H1 tested reconstruction fidelity; H2 tested selective risk. Its endpoints, primary chain, coverage, practical thresholds, bootstrap procedure, randomisation test, and multiplicity correction were fixed before independent performance was inspected. Secondary chains and additional comparators were explicitly descriptive. Stage 06 is a distinct follow-up experiment with its own freeze and primary rule, described in Section 3.9; it does not reopen either Stage 05 hypothesis. These were repository-recorded protocol locks, not a claimed external registry preregistration. Stage 07 is a later exploratory development experiment on non-test roles, not a third independent evaluation. It neither opens the original independent images nor changes their frozen decisions.

### 3.2 Independent images and evaluation region

The independent sample comprised 40 eight-bit RGB natural images from the 2400 x 2400 TESTIMAGES sampling archive [3]. Each decoded source was verified by filename, byte count, file SHA-256, and decoded-RGB SHA-256. A centred 576 x 576 crop was extracted from each source. A 32-pixel context border was retained for reconstruction, leaving a 512 x 512 interior for primary evaluation. The interior was divided into non-overlapping 16 x 16 patches, yielding 1,024 patches per image and chain.

This produced 280 source-chain observations across seven chains, 1,680 source-chain-method quality rows, 33,600 risk rows, and 286,720 patch rows for the calibration analysis. The source, not the patch, was the independent inferential unit.

### 3.3 Acquisition chains

The seven locked chains are listed in Table 1. Chain identifiers encode the digital stage (`q8` for the uncompressed eight-bit control and `jXX` for JPEG quality), Gaussian blur standard deviation (`b12`, `b16`, or `b20` denoting 1.2, 1.6, or 2.0 pixels), and additive-noise standard deviation (`n2` or `n5` denoting 2/255 or 5/255). The primary chain was `j75_b16_n2`. The design varied JPEG quality, blur and noise around that chain while retaining an uncompressed control at the same true blur and noise. All chains used a nominal DPIR blur sigma of 1.0, including the primary chain whose true sigma was 1.6. The study therefore combines parameter mismatch (blur width) and structural mismatch (omitted JPEG); it does not isolate a purely codec-only error.

With intensities scaled to [0,1], the simulated stored image is y = C(clip(B_sigma x + epsilon)), where B_sigma is periodic Gaussian blur and epsilon is a source-specific Gaussian noise field. C is eight-bit rounding for the control or eight-bit JPEG encode/decode with the listed quality, no chroma subsampling, and optimization disabled. The same standard-normal field is reused across chains for a source and rescaled by the specified noise SD. The nominal inverse represents B_1.0 and additive noise, but not C.

**Table 1. Locked independent acquisition chains.**

| Chain | Digital stage | Blur sigma | Noise SD | Role |
| --- | --- | ---: | ---: | --- |
| `q8_b16_n2` | Eight-bit, no JPEG | 1.6 | 2/255 | Uncompressed control |
| `j90_b16_n2` | JPEG quality 90 | 1.6 | 2/255 | Mild compression |
| `j75_b12_n2` | JPEG quality 75 | 1.2 | 2/255 | Blur variation |
| `j75_b16_n2` | JPEG quality 75 | 1.6 | 2/255 | Confirmatory primary chain |
| `j75_b20_n2` | JPEG quality 75 | 2.0 | 2/255 | Blur variation |
| `j75_b16_n5` | JPEG quality 75 | 1.6 | 5/255 | Noise variation |
| `j50_b16_n2` | JPEG quality 50 | 1.6 | 2/255 | Strong compression |

### 3.4 Reconstruction conditions

Nominal DPIR used a deep denoiser prior within a model-based iterative reconstruction framework [1]. Its supplied forward model represented the nominal blur/noise process but not the JPEG codec. The serial condition first applied pretrained FBCNN deblocking [2] and then applied the same nominal DPIR configuration. Thus, H1 isolated the effect of treating the missing compression stage before inversion while holding the downstream solver fixed.

Both Stage 05 conditions used eight DPIR iterations, a denoiser-noise schedule from 49/255 to 2/255, prior trade-off 0.23, nominal observation-noise SD 2/255, and periodic x8 processing. FBCNN used its automatic quality prediction; its output was clipped to [0,1] without further eight-bit rounding before DPIR. These are fixed study configurations, not an exhaustive optimization of either baseline.

The detail operator is D(x) = x - B_1.0 x, applied to each RGB channel on the complete reconstruction before the evaluation border is removed. For each patch, detail MSE is the mean squared difference between the detail-filtered reconstruction and detail-filtered reference, averaging equally over all spatial pixels and all three RGB channels. Detail RMSE is its square root. Stage 05 averages patch detail MSE across the 512 x 512 interior for reconstruction and across retained patches for selective risk; Stage 06 predicts patch detail RMSE. These high-pass error endpoints are not perceptual scores or direct hallucination certificates. Source-level values are formed before inference; patches are not independent replicates.

### 3.5 Reliability scores and selective retention

Selection ranked 16 x 16 patches from lower to higher predicted risk and retained the lowest-risk fraction. The primary operational scores were:

- **operator-spread detail:** variation in reconstructed detail across the predefined plausible operator perturbations;
- **image-transform-spread detail:** variation in reconstructed detail under the predefined image-transform perturbations; and
- **trained image-only PatchErrorNet ensemble:** five development-fitted ResNet-18 models, trained from scratch to predict the > 0.05 detail-RMSE event using six-channel 64 x 64 contexts from the observation and reconstruction. They receive neither operator variants nor true acquisition parameters. Their target is binary severity, not direct retained-MSE optimization.

Expected random retention and the true patch-detail error were evaluation-only lower-information and oracle references, respectively. They were not deployable competitors. The primary H2 endpoint was source-level retained-patch detail MSE on `j75_b16_n2` at 50% coverage, comparing operator spread with image-transform spread. Risk-coverage curves at 50%, 75%, 90% and 100% coverage were descriptive beyond that locked contrast. Operator perturbations used blur sigmas 0.8, 1.0 and 1.2. The image-transform control used whole-pipeline rotations of 0, 90 and 180 degrees, with outputs aligned before scoring. These spreads are deterministic sensitivity heuristics, not posterior variances. Because PatchErrorNet was trained for binary-event prediction, its descriptive retained-MSE comparison is not an equal-objective architecture benchmark.

### 3.6 Calibration target

Development-fitted mappings converted each score to a predicted probability of a locked bad-detail event: centre 16 x 16 patch detail RMSE greater than 0.05. This threshold had development support: a development-only audit found 50,824 positives among 229,376 patch rows (22.16%) and positive events in all 32 development-calibration sources. At thresholds 0.02 and 0.03 the corresponding prevalences were 59.83% and 43.50%. The 0.05 confirmatory threshold remained unchanged after the independent outcome. Independent reliability diagrams, source-macro Brier scores, equal-mass expected calibration error, calibration-in-the-large, and calibration slopes were computed where estimable. No confirmatory pairwise calibration-superiority test was predeclared. Brier and expected-calibration-error rankings were therefore descriptive.

### 3.7 Statistical analysis

For each hypothesis, the source-level paired difference was defined so that a negative value favoured the proposed condition. Two requirements had to pass:

1. a one-sided paired sign-flip test after Holm correction across H1 and H2; and
2. at least 5% relative reduction against the locked comparator.

Paired source-bootstrap intervals used 10,000 replicates. Sign-flip tests used 100,000 randomisations and the continuity correction `(extreme + 1)/(randomisations + 1)`. With zero more-extreme randomisations, the minimum attainable unadjusted value was 9.99990e-06. The combined experimental gate required both H1 and H2 to pass; a significant result alone could not replace the practical threshold.

### 3.8 Integrity and reproducibility

All five independent inference shards, the Stage 05E analysis package, and the Stage 05F synthesis package were verified against embedded byte counts and SHA-256 manifests. The analysis consumed sealed outputs and produced immutable claim decisions. The repository contains clean notebooks, compact result tables, figures, manifests, and validation code; large sealed archives and executed notebooks are linked by canonical hashes rather than committed as mutable research files.

### 3.9 Stage 06: external-source reliability evaluation

The subsequent Stage 06 experiment used audited RAISE camera-native sources [19] allocated before independent inference: 495 development-fit, 150 development-early-stop, 149 development-calibration, 50 external-pilot and 150 independent-test sources. Both frozen chains included JPEG quality 75, blur sigma 1.6 and noise SD 2/255, differing in linear-light versus sRGB acquisition response. Each independent source supplied a centred 256 x 256 RGB crop, with a 32-pixel reconstruction border removed to yield a 192 x 192 evaluation interior and 144 non-overlapping 16 x 16 patches per chain. The sRGB chain applies periodic blur and Gaussian noise before JPEG. The linear-light chain first converts the reference to linear light, applies the same blur and noise there, and converts back to sRGB before JPEG. Noise is paired across the two chains for each source. The executed runner uses the periodic Fourier blur in scripts/run_stage06c_paired_development.py, rather than the reflect-boundary helper in the general chain module. Development solver checks used permitted non-test sources; they were not independent evidence. Development compared DPIR, a classical gradient-inverse candidate, and DiffPIR. DiffPIR performed poorly on the linear-light development chain and was excluded before the reliability freeze; the final Stage 06F endpoint predicts DPIR reconstruction detail RMSE. The gradient-inverse candidate contributed development-time solver diagnostics, but the sealed output does not establish a confirmatory second-solver reconstruction effect.

The three-feature gradient-boosting predictor used forward-consistency residual, cross-chain disagreement and cross-solver disagreement (named solver_uncertainty in code) to predict centre-patch detail RMSE. The frozen residual-only ridge predictor was the primary comparator. Both continuous outputs were mapped to non-negative RMSE estimates by isotonic regression fitted on the development-calibration role; separate isotonic mappings targeted the two binary severity events. Calibration fitting does not itself demonstrate test-time probability calibration. Fitting used development-fit sources only, hyperparameters were selected with early-stop sources, and event-probability mappings used calibration sources. The 50-source external pilot was inspected adaptively and was excluded from fitting and confirmatory inference. Development leave-one-chain-out diagnostics showed adverse transfer, most notably when training on sRGB and evaluating linear-light; consequently, the subsequent confirmatory population was explicitly limited to the two chains represented during training.

The Stage 06E signed freeze fixed the model and source allocation before the single Stage 06F independent run. For each source, absolute prediction errors were averaged across both chains' 288 patches; the primary paired gain was residual-only source MAE minus chain-aware source MAE. The mean of 150 source gains passed only if the lower bound of a two-sided 95% source-bootstrap percentile interval exceeded zero (20,000 source resamples; seed 20260926). There was no frozen percentage reduction gate for this prediction endpoint. Chain-specific effects, patch RMSE, and Brier scores for preselected detail-RMSE events > 0.0075 and > 0.01 were descriptive. The thresholds describe this study's error severity, not a universal failure definition. The signed freeze, execution receipt and CSV hashes are recorded in the Stage 06F independent results record.

### 3.10 Stage 06F information budget and model comparison

For each source the runner generates both acquisition-chain observations from the same reference. Each observation is deblocked with FBCNN. DPIR then uses nominal blur sigma 1.0; a classical gradient-regularized Fourier inverse uses supplied blur sigma 1.6 and regularization strength 0.01. For the linear-light chain, inversion is performed in linear light and reconstructions are converted back to sRGB.

Three feature values are formed for each patch:

1. Forward-consistency residual is the RGB patch RMSE between the deblocked observation and the DPIR reconstruction reblurred with sigma 1.6. Both are transformed to linear light for the linear chain.
2. Cross-solver disagreement is the RGB patch RMSE between the DPIR and gradient-inverse outputs. It is a difference between two reconstructions, not a validated uncertainty distribution.
3. Cross-chain disagreement is the detail RMSE between DPIR outputs for the two observations of the same source.

Only the training/evaluation target reads the clean reference directly. Nevertheless, the feature pipeline needs both observations, correct chain-domain information and the supplied blur setting. This is a paired-observation, acquisition-informed experiment, not blind deployment from a single unknown capture. Reference-free inputs must not be confused with metadata-free or single-measurement inputs.

The development fitting code considers standardized ridge penalties 0.01, 0.1, 1, 10 and 100, and gradient-boosting depths 1, 2 and 3 with 100 or 200 estimators, learning rate 0.03 and Huber loss. Hyperparameters are selected by early-stop source-macro MAE; coefficients are fitted only on development-fit sources. The independent contrast changes both available features and predictor family. It estimates the benefit of the complete frozen predictor package over residual-only ridge, not the causal value of the additional features. The later Stage 07 comparison adds matched-family controls in a different, single-observation task on development material; it cannot retrospectively identify an independent feature-specific effect for Stage 06F.

### 3.11 Stage 07: exploratory single-observation prediction

Stage 07 was designed after the earlier results and a recorded capacity diagnostic on the legacy, acquisition-informed features. It reuses the existing non-test RAISE roles: 495 fit sources, 150 early-stop sources retained for identity auditing only, 149 calibration sources and the 50 previously inspected external-pilot sources. These 844 sources provide 243,072 patch rows; the pilot contributes 14,400 rows. Original independent-test identities are blocked before RAW files are opened. The preliminary legacy diagnostic is archived in the supplement, not pooled with the new task or treated as confirmatory evidence.

The simulator generates both represented quality-75 JPEG chains, with true blur sigma 1.6 and noise SD 2/255, from each reference using the crop geometry in Section 3.9. For feature extraction, however, each stored RGB observation is processed alone and always in the same stored-sRGB domain. The second simulated observation, the chain label and the true blur are not arguments to the feature interface or predictors. This changes the reconstruction and prediction task relative to Stage 06F, whose linear-light inversion used acquisition information. Cross-stage percentages must not be interpreted as improvements on an identical task.

Each observation is deblocked once by FBCNN. DPIR then reconstructs it at the fixed nominal blur hypotheses 0.8, 1.0 and 1.2, with sigma 1.0 defining the primary reconstruction. None is selected from the simulator's true blur. The denoiser schedule, eight iterations and other DPIR settings follow Section 3.4. A classical gradient-regularized inverse uses nominal sigma 1.0 and fixed regularization strength 0.01. Thus each input needs one deblocking call and three DPIR reconstructions. No real-time capture throughput claim is evaluated.

The six nonnegative patch features are: (i) nominal residual, the RGB RMSE between the deblocked input and the nominally reblurred primary reconstruction; (ii) operator-detail spread, the square root of the patch/channel-averaged population variance of high-pass detail across the three nominal reconstructions; (iii) nominal solver disagreement, the RGB RMSE between primary DPIR and the classical inverse; (iv) observation texture, the RMS of the observation's high-pass detail; (v) observation contrast, the RMS departure from that observation's full-image per-channel mean within the patch; and (vi) saturation fraction, the proportion of RGB samples at zero or one. The residual is a proxy against a deblocked image, not exact consistency with the JPEG measurement process. Spread and disagreement are deterministic diagnostics, not posterior uncertainty.

After all predictor fields are formed, a separate function uses the clean reference to calculate primary-reconstruction patch detail RMSE with the detail operator in Section 3.4. Neither callback nor feature function receives the clean reference, acquisition-domain label, true blur or a second observation. Labels and source identities remain available solely for simulation, partition auditing, target calculation and evaluation grouping. This interface boundary is necessary for a single-observation claim but is not evidence of generalization to actual CCTV.

Five arms separate feature access and predictor family: residual-only ridge (A), six-feature ridge (B), residual-only boosting (C), six-feature boosting (D), and boosting on the three observation-image cues alone (E). Ridge uses standardization and alpha 0.01. All boosting arms share depth 3, 200 estimators, learning rate 0.03, Huber loss and seed 20261221. These fixed settings were inherited from earlier work, not independently optimized with equal tuning budgets. No new hyperparameter search or early-stop fitting occurs. Models fit only the 495 fit sources; separate nonnegative isotonic continuous-error mappings fit only the 149 calibration sources. Raw predictions are clipped at zero. Both raw and mapped predictions are reported. A fitted monotone mapping is not a failure-probability or risk-coverage guarantee.

Pilot prediction error is averaged first within a source over both chains and then equally over 50 sources. Paired contrasts use 10,000 source-bootstrap resamples with seed 20261221. Their 95% percentile intervals are descriptive, without a new confirmatory gate or simultaneous-coverage claim. For ranking, each source-chain observation retains the lowest mapped-error patches at nominal coverages of 50%, 75%, 90% and 100%, using the ceiling of coverage times 144 and patch-ID tie breaking. Retained risk is mean squared target detail RMSE, averaged equally over source-chain groups. This endpoint differs from prediction MAE and cannot be substituted for it.

Extraction and the five-arm comparison completed on 21 December 2026. The reported end-to-end wall time was 6,176.59 seconds on the Tesla T4 Colab session, including extraction and CPU fitting/comparison; this was not a controlled latency benchmark. Complete extraction receipts, source-role checks, table hashes and an executed notebook are archived. Software tests establish interface and numerical correctness on engineering fixtures, not scientific reconstruction quality.

## 4. Results

### 4.1 Independent data and audit completion

All 40 sources and seven acquisition chains were present. All five inference shards passed archive, manifest, and file-hash checks before analysis. The one-time analysis therefore included the complete intended independent sample; no source or chain was removed after performance inspection.

### 4.2 H1: JPEG-aware preprocessing passed the reconstruction gate

On the primary `j75_b16_n2` chain, nominal DPIR had mean source-level detail MSE 1.2952713644e-04. FBCNN followed by nominal DPIR reduced the mean to 1.2783605060e-05, a relative reduction of 90.1306%. The paired absolute difference was -1.1674353138e-04, with a 95% source-bootstrap interval from -1.6701316322e-04 to -7.4384088950e-05. The one-sided sign-flip value was 9.99990e-06 and the Holm-adjusted value was 1.99998e-05. H1 passed both its statistical requirement and the locked 5% practical threshold (Table 2).

**Table 2. Stage 05 confirmatory decisions. Source-bootstrap intervals and Holm-adjusted values appear in Sections 4.2 and 4.3.**

| Hypothesis | Comparator mean | Proposed mean | Relative reduction | Locked decision |
| --- | ---: | ---: | ---: | --- |
| H1: reconstruction detail MSE | 1.29527e-04 | 1.27836e-05 | 90.13% | Passed |
| H2: selection detail risk | 5.81473e-06 | 5.55516e-06 | 4.46% | Statistical gate passed; 5% practical gate failed |

The secondary chain pattern supported an acquisition-chain-specific interpretation (Table 3; Figure 1). FBCNN plus DPIR reduced detail MSE on every JPEG chain, with reductions from 17.81% to 98.01%. On the uncompressed control, the serial pipeline increased detail MSE by 2.53%. The largest gains occurred under quality-75 and quality-50 compression; the mild quality-90 chain showed a smaller but positive benefit.

**Table 3. Descriptive reconstruction effect across acquisition chains.**

| Chain | DPIR mean detail MSE | FBCNN + DPIR mean detail MSE | Relative reduction |
| --- | ---: | ---: | ---: |
| `q8_b16_n2` | 1.10712e-05 | 1.13508e-05 | -2.53% |
| `j90_b16_n2` | 1.42294e-05 | 1.16954e-05 | 17.81% |
| `j75_b12_n2` | 1.76194e-04 | 8.33292e-06 | 95.27% |
| `j75_b16_n2` | 1.29527e-04 | 1.27836e-05 | 90.13% |
| `j75_b20_n2` | 1.01176e-04 | 1.82527e-05 | 81.96% |
| `j75_b16_n5` | 6.05437e-04 | 6.02582e-05 | 90.05% |
| `j50_b16_n2` | 7.28797e-04 | 1.44945e-05 | 98.01% |

![Figure 1. Relative detail-MSE reduction for FBCNN plus nominal DPIR versus nominal DPIR across the seven locked acquisition chains. The grey bar is the uncompressed control; blue bars are JPEG chains. These cross-chain comparisons are descriptive.](../results/independent_05f_locked_synthesis/figures/independent_chain_reconstruction_effect.png)

### 4.3 H2: operator-spread selection was statistically detectable but practically subthreshold

At 50% coverage on `j75_b16_n2`, image-transform spread produced mean retained-patch detail MSE 5.8147345352e-06. Operator spread reduced this to 5.5551623283e-06. The 4.4640% reduction corresponded to an absolute difference of -2.5957220687e-07, with a 95% source-bootstrap interval from -5.1360919150e-07 to -8.9845112734e-08 and Holm-adjusted one-sided *p* = 1.99998e-05. The statistical requirement passed, but the effect was 0.53596 percentage points below the predeclared 5% practical threshold. H2 therefore failed, and the combined experimental gate did not pass.

At the same coverage, the oracle risk was 4.91010e-06, the learned image-only PatchErrorNet ensemble risk was 7.52514e-06, and expected random retention risk was 1.27836e-05 (Table 4). Operator spread ranked between the oracle and image-transform spread, whereas the trained image-only comparator underperformed both hand-constructed operational scores. These are descriptive comparisons and do not change the H2 decision.

**Table 4. Detail risk at 50% coverage on the primary chain.**

| Ranking score | Role | Mean retained-patch detail MSE | Interpretation |
| --- | --- | ---: | --- |
| Oracle true detail error | Evaluation only | 4.91010e-06 | Unavailable upper benchmark for ranking |
| Operator-spread detail | Operational | 5.55516e-06 | H2 proposed score |
| Image-transform-spread detail | Operational | 5.81473e-06 | H2 comparator |
| PatchErrorNet ensemble | Operational, development-fitted | 7.52514e-06 | Learned image-only comparator |
| Expected random retention | Evaluation only | 1.27836e-05 | No-information reference |

![Figure 2. Independent primary-chain risk-coverage curves. H2 used only the locked comparison between operator spread and image-transform spread at 50% coverage. Oracle and random curves are evaluation-only references.](../results/independent_05e_locked_analysis/figures/primary_risk_coverage.png)

### 4.4 Positive-event calibration was not estimable

None of the 286,720 independent patch rows exceeded the locked event threshold of centre-patch detail RMSE greater than 0.05. Consequently, sensitivity, discrimination, positive-event calibration, and a meaningful calibration slope for that event could not be established. The score mappings assigned non-zero probabilities, so they overpredicted the event in this sample. Brier scores remained numerically computable but mainly reflected the magnitude of predicted probabilities against an all-zero outcome and cannot establish superiority for detecting positives that were absent.

The development positive-event support reported in Section 3.6 rules out a simple assertion that this threshold had no development positives. The all-zero Stage 05 independent cohort instead shows a development-to-test event-support shift for that locked target; its cause was not identified by the experiment.

![Figure 3. Independent reliability diagrams for the 11 locked score definitions. All observed event rates are zero because the predeclared bad-detail event did not occur. The figure demonstrates a calibration boundary, not perfect reliability.](../results/independent_05e_locked_analysis/figures/independent_calibration_reliability.png)

### 4.5 Stage 06F: chain-aware reliability passed its separate primary rule

The sealed output contained all 150 allocated RAISE sources and 43,200 held-out patch rows without execution failures. Byte hashes and source IDs matched the signed freeze and execution receipts. Source-macro absolute detail-RMSE prediction error was 0.00285082 for residual-only and 0.00243527 for the chain-aware score. The mean paired gain was 0.00041555 (14.58% of residual-only MAE); its prespecified 95% source-bootstrap interval was 0.00027477 to 0.00058044. The lower bound exceeded zero, so the Stage 06F primary criterion passed. Gain was positive for 115 of 150 sources. This result addresses reliability prediction error, not Stage 05 selective retention or its 5% practical gate.

**Table 5. Stage 06F independent reliability results. The pooled contrast is confirmatory; chain contrasts are descriptive. Source-bootstrap intervals appear in Figure 4.**

| Population (150 sources each) | Residual-only MAE | Chain-aware MAE | Paired gain | Sources improved |
| --- | ---: | ---: | ---: | ---: |
| Both represented chains | 0.00285082 | 0.00243527 | **0.00041555** | 115 |
| Linear-light JPEG | 0.00314493 | 0.00248487 | 0.00066006 | 110 |
| sRGB JPEG | 0.00255671 | 0.00238566 | 0.00017105 | 93 |

![Figure 4. Mean paired source-level prediction-MAE gain for the 150 independent RAISE sources. Horizontal intervals resample whole sources 20,000 times. Only the pooled, two-chain interval determines the frozen primary decision; chain-specific intervals are descriptive.](figures/stage06f_recorded_mae_gain.png)

Patch-level prediction RMSE fell from 0.00619969 to 0.00519016, descriptively. At the frozen severity threshold > 0.0075, 17,922 of 43,200 patches were positive, across 126 linear-light and 123 sRGB sources; pooled Brier scores were 0.160231 for residual-only and 0.133006 for chain-aware. At > 0.01, 10,332 patches were positive, across 103 linear-light and 95 sRGB sources; pooled Brier scores were 0.116365 and 0.099173, respectively. Both event classes were present. These descriptive probability scores do not constitute an additional confirmatory calibration-superiority claim.

### 4.6 Stage 07: exploratory matched-family single-observation results

All 844 planned sources were processed, with 228,672 development rows and 14,400 inspected-pilot rows. The identity, role, duplicate-key, patch-geometry and complete-receipt checks passed. None of the 150 original independent-test sources entered Stage 07. Table 6 reports all five arms before and after continuous-error mapping; Figure 5 visualizes the same recorded values.

**Table 6. Stage 07 source-macro prediction MAE on 50 previously inspected pilot sources. All rows are exploratory; lower is better. Intensities are in [0,1]. Image-cue arm E uses texture, contrast and saturation only.**

| Predictor arm | Raw source MAE | Isotonic-mapped source MAE |
| --- | ---: | ---: |
| A: residual-only ridge | 0.00668257 | 0.00538227 |
| B: six-feature ridge | 0.00234114 | 0.00233091 |
| C: residual-only boosting | 0.00522122 | 0.00536712 |
| D: six-feature boosting | 0.00189960 | 0.00200432 |
| E: image-cue boosting | 0.00367944 | 0.00377401 |

With boosting settings held fixed, D reduced raw MAE relative to C from 0.00522122 to 0.00189960, a 63.62% reduction. The paired mean gain was 0.00332162, with descriptive 95% source-bootstrap interval 0.00265362 to 0.00405331; all 50 source means improved. After isotonic mapping, MAE was 0.00536712 for C and 0.00200432 for D, a 62.66% reduction. The mapped paired gain was 0.00336280, with descriptive interval 0.00269420 to 0.00408247, and 49 of 50 source means improved. These values describe an inspected pilot, not a new independent confirmation.

![Figure 5. Exploratory Stage 07 source-macro prediction MAE before and after isotonic mapping. Predictor-family settings are shared within ridge and boosting contrasts. The 50-source pilot was inspected earlier. Lower is better; these are errors of error prediction, not reconstruction-fidelity scores.](figures/stage07_prediction_mae.png)

The six-feature package also helped within ridge: mapped MAE was 56.69% lower for B than A. Nonlinearity alone was not sufficient to reproduce the six-feature result: C improved raw MAE over A by 21.87%, but their mapped difference was only 0.28%. D reduced mapped MAE relative to the simple image-cue arm E by 46.89%, without establishing superiority to strong learned image-only methods. Mapping was not universally beneficial: D's MAE increased from 0.00189960 raw to 0.00200432 mapped, a 5.51% worsening. Both states are retained rather than selecting only favorable postprocessing.

**Table 7. Exploratory Stage 07 retained-detail MSE under mapped-score ranking. Coverage is nominal; all source-chain groups contribute equally. These are descriptive ranking results, not safe-release bounds.**

| Ranking arm | 50% coverage | 75% coverage | 90% coverage | 100% coverage |
| --- | ---: | ---: | ---: | ---: |
| A: residual-only ridge | 0.00059708 | 0.00076274 | 0.00090779 | 0.00105358 |
| B: six-feature ridge | 0.00051109 | 0.00069566 | 0.00086528 | 0.00105358 |
| C: residual-only boosting | 0.00060626 | 0.00076412 | 0.00090997 | 0.00105358 |
| D: six-feature boosting | 0.00050784 | 0.00069436 | 0.00086414 | 0.00105358 |
| E: image-cue boosting | 0.00056084 | 0.00073654 | 0.00089098 | 0.00105358 |

At 50% coverage, D's retained-detail MSE was 0.00050784 versus 0.00060626 for C, a 16.23% reduction, and 0.00056084 for E, a 9.45% reduction. Six-feature ridge B was close to D at 0.00051109; D's improvement over B was only 0.64% on this endpoint despite a 14.01% mapped prediction-MAE reduction. Thus a better predictor need not produce a proportionate ranking advantage. At full coverage all scores retain identical patches, so risks coincide. Figure 6 displays the boosting arms; Table 7 also retains the ridge arms. No Stage 07 percentage is a retrospective pass of Stage 05 H2.

![Figure 6. Exploratory Stage 07 risk-coverage curves for the three boosting arms and expected random retention. Markers denote the four evaluated coverage levels; connecting segments do not establish risk guarantees between them. Ridge-arm results appear in Table 7. All rankings concern the same primary reconstructions.](figures/stage07_risk_coverage.png)

## 5. Discussion

### 5.1 Principal finding: the missing acquisition stage mattered

The clearest result is an interaction between preprocessing and the acquisition chain. The serial pipeline produced large improvements when JPEG compression was present but no improvement on the uncompressed control. This pattern is more informative than an average across all chains: it is consistent with deblocking mitigating an omitted digital stage before the nominal inverse solver is applied. The design does not establish a unique causal mechanism: blur-parameter mismatch remains present, and alternative preprocessing or codec-aware inversion methods were not independently benchmarked. It does not imply that deblocking is universally beneficial, that the serial composition is a new architecture, or that DPIR is generally robust to arbitrary model error.

The magnitude varied substantially, from 17.81% at JPEG quality 90 to more than 90% in several harsher chains. This variation is consistent with a stage whose relevance depends on compression severity and its interaction with blur and noise. The -2.53% relative-reduction value denotes a 2.53% worsening on the control. It cautions against applying FBCNN indiscriminately, although that control contrast was descriptive rather than a separate confirmatory interaction test.

### 5.2 Why H2 remains a negative confirmatory result

Operator spread improved selective ranking relative to image-transform spread, and the paired interval excluded zero. Nevertheless, the protocol required both statistical evidence and a minimum 5% relative reduction. The observed 4.4640% did not meet that requirement. Rounding it to 5%, lowering the threshold after seeing the result, or elevating descriptive comparisons would invalidate the locked design.

The result is still scientifically useful. Operator spread was closer to the oracle than image-transform spread and outperformed the trained image-only ensemble at 50% coverage. This motivates further development of operator-sensitive ranking, but only as a new hypothesis. The image-only ensemble was fitted for a binary severity target and is not an objective-matched continuous-risk competitor. Any future test should be locked prospectively with an application-justified effect size, a new independent sample, and a clear distinction between exploratory tuning and confirmatory evidence.

### 5.3 Calibration must be supported by events

The all-zero calibration outcome exposes a common failure in reliability studies: a threshold can be mathematically well defined but empirically unsupported. With no positives, a low Brier score may simply reward predictions near zero; it cannot show that high-risk patches would be identified when they occur. Similarly, a reliability diagram lying on the horizontal axis is not evidence of perfect calibration when predictions are non-zero and outcomes have no variation.

Stage 06 separately pursued continuous-risk prediction and development-selected lower severity thresholds with event support on its own independent sample. That follow-up cannot rewrite the Stage 05 result. Future work should connect severity thresholds to a defined operational task and test transfer across acquisition regimes.

### 5.4 Stage 06 contribution and chain dependence

The follow-up evaluation supports the complete frozen three-feature boosting pipeline over residual-only ridge on two represented RAISE chains. The paired effect and confidence interval support a bounded pipeline-comparison claim. They do not isolate acquisition-aware information from nonlinear model capacity, and the paired-observation requirement prevents interpreting this result as single-capture error prediction. The development leave-one-chain-out failure remains part of this interpretation: access to the chain family during development mattered, and no generalisation to unseen chains was demonstrated. The improvement is measured in prediction MAE, not reconstructed-image fidelity or selective-retention risk. The 14.58% relative reduction is therefore not evidence that Stage 05's 5% selective-risk threshold was met.

### 5.5 What the exploratory single-observation result adds

Stage 07 removes two explicit obstacles to a single-observation interpretation: its feature interface does not consume another degraded view or acquisition-truth inputs, and feature sets are compared within the same ridge and boosting configurations. The advantage of the six-feature package on both families is evidence of useful predictive information under the tested setting. It is not an independent feature-specific finding for the earlier Stage 06F package, and it does not identify which of the six new fields accounts for the gain.

The budget correction also changes the task. In particular, processing linear-light-generated inputs in stored-sRGB without a chain label can create different errors from the acquisition-informed Stage 06F runner. The 62.66% mapped reduction is therefore not a direct improvement over the old 14.58% result. The narrow simulated-chain distribution, reused pilot and inherited settings limit attribution and external validity. Shared high-pass construction between some diagnostics and the target may favor task-specific correlations; it does not prove that low predicted error identifies measurement-supported physical detail on a new camera.

The retained-risk result is encouraging but smaller than the prediction-MAE effect. Six-feature ridge nearly matches six-feature boosting at 50% coverage, and score ties and mapping can affect the selected set. An application-specific release policy needs an operational error definition, positive failure support, a separately calibrated decision rule and a fresh camera-disjoint test. Strong learned image-only comparators, individual-feature ablations, new degradation families and temporal/camera effects remain necessary for a broader CCTV claim.

### 5.6 Relationship to prior work

Our result complements, rather than supersedes, robust unrolling and blind posterior methods [4,5,11,12]. Those methods address uncertain parameters or learn discrepancy within their own assumptions. Here, the strongest evidence came from explicitly treating a known class of missing digital operation before applying a nominal solver. The work also differs from all-in-one restoration [8]: the central evidence is a controlled acquisition-chain contrast with an uncompressed control and a locked inferential decision, not perceptual performance across a broad restoration suite.

Stage 05 operator-conditioned variability was motivated by blind image/operator inference, but its selective advantage did not cross the practical gate. Stage 06F's independently tested pipeline comparison is bounded to represented chains and its acquisition-informed information budget. Stage 07 adds exploratory one-observation and matched-family evidence, not a general reliability method or a quantitative comparison with [20,21]. Conformal and distribution-free imaging methods [13,14,17] remain the reference point for formal coverage claims; none of our three stages establishes such a guarantee under distribution shift. Ranking, error prediction, calibration and practical utility require distinct tests.

### 5.7 Publication claim

The original broad claim of a calibrated operator-sensitive selective-reconstruction method was not established. The unified contribution is an empirical sequence: a chain-specific reconstruction benefit in Stage 05, a frozen paired-observation pipeline comparison in Stage 06F, and an explicitly exploratory matched-family single-observation follow-up in Stage 07. Learned recoverability prediction and reference-free mismatch-risk assessment already exist [20,21]; the new result does not establish superiority to them. The failed selective-risk gate, absent-event calibration result, adverse unseen-chain development transfer, reused pilot and unresolved upstream training-image overlap remain limits, not problems erased by a larger exploratory percentage.

## 6. Limitations

The study uses simulated acquisition chains: seven on 40 TESTIMAGES sources, two represented JPEG chains on 150 independent RAISE sources, and the same two represented families in Stage 07 development. RAISE is camera-native source material, but the evaluated observations are synthetic degradations of rendered references. No stage validates an actual CCTV camera, transcoder, motion process, time-varying degradation or forensic task.

Stage 06F needs paired cross-chain observations of the same scene, the chain-domain label and a supplied sigma-1.6 blur setting for residual/gradient features. Stage 07 removes those explicit inputs but still uses fixed nominal settings and training on the represented acquisition families. Its feature extraction requires three DPIR reconstructions per observation and was not benchmarked as a real-time system. Lower prediction MAE does not establish that reconstructed details are measurement-supported, and cross-solver disagreement is not posterior uncertainty.

The frozen Stage 06F comparison confounds feature access and model capacity. Stage 07 controls model family/settings only in a separate exploratory task, not an independent reanalysis of that frozen effect. Its inherited settings are not an equal-budget optimization of each arm, its pilot was inspected earlier, and no single-feature ablation isolates the individual diagnostics. The Stage 05 PatchErrorNet comparator has a different target from retained-MSE ranking, while Stage 07's image-cue model is a simple handcrafted baseline. Comparisons with [20,21], codec-aware inversion and strong objective-matched learned image-only predictors remain absent.

Project-level source partitions do not prove separation from upstream pretraining. The DRUNet and FBCNN training families are documented, but photograph-level overlap with RAISE could not be ruled out. This residual risk constrains external-validity claims; checkpoint hashes do not establish training-data disjointness.

Stage 05 selection failed its practical gate and its > 0.05 event had no held-out positives. Stage 06 severity-event Brier scores are descriptive; Stage 07's continuous isotonic mapping is not a failure-probability estimate. Neither supplies confirmatory evidence of calibrated abstention. Development transfer to an unseen chain was adverse and Stage 07 did not resolve that problem. Detail error may not track perceptual quality or downstream utility. No stage establishes arbitrary-chain robustness, hallucination-free reconstruction, safe detail release or an independent second-solver reconstruction gain. Public numeric records support reproducibility, not external validity or upstream pretraining disjointness.

## 7. Conclusion

Two repository-locked evaluations and one later exploratory experiment support distinct conclusions. FBCNN before nominal DPIR sharply reduced detail error on JPEG chains in Stage 05, while the uncompressed control worsened. Operator-spread selection improved risk by 4.46%, below its locked practical gate, and the original calibration event had no independent positives. Stage 06F's paired-observation, acquisition-informed boosting pipeline reduced prediction MAE by 14.58% relative to residual-only ridge on 150 independent sources and two represented chains, without isolating feature access from model family. Stage 07 then formed features from one observation and held predictor-family settings fixed. On the previously inspected 50-source pilot, six-feature boosting reduced MAE versus residual-only boosting by 63.62% raw and 62.66% after mapping; retained-detail MSE fell by 16.23% at 50% coverage. This strengthens a narrow development case for the feature package, not an independent CCTV reliability claim. The stages must remain separate in their populations, information budgets, endpoints and evidential status.

## Reproducibility and data availability

The public repository provides clean analysis notebooks, validation scripts, compact result tables, figures, Stage 05 archive receipts and claim decisions, and the Stage 06F result and hash record. The completed Stage 07 technical archive is pinned to commit eaabbf11f8d94e735299a82c245eec7ac972afc3. Its 07C notebook contains exact result tables, receipts, helper code and a sanitized executed Colab record; the 07D controller and two notebook data parts preserve the development/pilot feature CSVs byte-for-byte and support an opt-in CPU refit. Restricted TESTIMAGES and RAISE originals, pretrained weights and fitted pickles are not redistributed. Some older sealed archives and Stage 06F model/prediction artifacts remain external records linked by hashes; those older accessibility gaps are not closed by the Stage 07 archive.

Stage 07 technical archive: https://github.com/Watchman77/reliable-reconstruction-under-mismatch/tree/eaabbf11f8d94e735299a82c245eec7ac972afc3/notebooks

## Funding

This research received no specific grant from funding agencies in the public, commercial or not-for-profit sectors.

## Declaration of competing interests

The author declares no competing financial interests or personal relationships that could have appeared to influence the work reported in this paper.

## Declaration of generative AI and AI-assisted technologies

OpenAI ChatGPT/Codex assisted literature screening, experiment-code preparation, supervised computation, result checking and manuscript drafting and revision. The original independent reconstruction experiments were not rerun or relabelled. The newly reported Stage 07 computation completed on 21 December 2026, and its quantitative statements were checked against archived predictions, feature tables and receipts. AI tools are not authors. The human author remains responsible for checking source evidence, code, references and the final manuscript before submission.

## References

1. Zhang K, Li Y, Zuo W, Zhang L, Van Gool L, Timofte R. Plug-and-play image restoration with deep denoiser prior. *IEEE Transactions on Pattern Analysis and Machine Intelligence*. 2022;44(10):6360-6376. doi:10.1109/TPAMI.2021.3088914.
2. Jiang J, Zhang K, Timofte R. Towards flexible blind JPEG artifacts removal. In: *Proceedings of the IEEE/CVF International Conference on Computer Vision*. 2021:4997-5006. doi:10.1109/ICCV48922.2021.00495.
3. Asuni N, Giachetti A. TESTIMAGES: a large data archive for display and algorithm testing. *Journal of Graphics Tools*. 2015;17(4):113-125. doi:10.1080/2165347X.2015.1024298.
4. Nan Y, Ji H. Deep learning for handling kernel/model uncertainty in image deconvolution. In: *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*. 2020. doi:10.1109/CVPR42600.2020.00246.
5. Zeng T, Lam EY. Robust reconstruction with deep learning to handle model mismatch in lensless imaging. *IEEE Transactions on Computational Imaging*. 2021;7. doi:10.1109/TCI.2021.3114542.
6. Antun V, Renna F, Poon C, Adcock B, Hansen AC. On instabilities of deep learning in image reconstruction and the potential costs of AI. *Proceedings of the National Academy of Sciences*. 2020;117(48):30088-30095. doi:10.1073/pnas.1907377117.
7. Bhadra S, Kelkar VA, Brooks FJ, Anastasio MA. On hallucinations in tomographic image reconstruction. *IEEE Transactions on Medical Imaging*. 2021;40(11):3249-3260. doi:10.1109/TMI.2021.3077857.
8. Li B, Liu X, Hu P, Wu Z, Lv J, Peng X. All-in-one image restoration for unknown corruption. In: *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*. 2022.
9. Kawar B, Elad M, Ermon S, Song J. Denoising diffusion restoration models. In: *Advances in Neural Information Processing Systems*. 2022;35.
10. Chung H, Kim J, McCann MT, Klasky ML, Ye JC. Diffusion posterior sampling for general noisy inverse problems. In: *International Conference on Learning Representations*. 2023.
11. Chung H, Kim J, Kim S, Ye JC. Parallel diffusion models of operator and image for blind inverse problems. In: *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*. 2023:6059-6069.
12. Murata N, Saito K, Lai CJ, Takida Y, Uesaka T, Mitsufuji Y, Ermon S. GibbsDDRM: a partially collapsed Gibbs sampler for solving blind inverse problems with denoising diffusion restoration. In: *Proceedings of the 40th International Conference on Machine Learning*. 2023.
13. Angelopoulos AN, Kohli AP, Bates S, Jordan MI, Malik J, Alshaabi T, Upadhyayula S, Romano Y. Image-to-image regression with distribution-free uncertainty quantification and applications in imaging. In: *Proceedings of the 39th International Conference on Machine Learning*. 2022.
14. Teneggi J, Tivnan M, Stayman JW, Sulam J. How to trust your diffusion model: a convex optimization approach to conformal risk control. In: *Proceedings of the 40th International Conference on Machine Learning*. 2023.
15. Renaud M, Liu J, de Bortoli V, Almansa A, Kamilov US. Plug-and-play posterior sampling under mismatched measurement and prior models. In: *International Conference on Learning Representations*. 2024.
16. Lee C, Jang M. Mitigating forward model mismatch in inverse problems via learned residuals and diffusion priors. In: *Proceedings of SPIE*. 2026;14016:140160D. doi:10.1117/12.3098133.
17. Everink JM, Tamo Amougou B, Pereyra M. Self-supervised conformal prediction for uncertainty quantification in imaging problems. In: *Scale Space and Variational Methods in Computer Vision*. 2025:108-118. doi:10.1007/978-3-031-92366-1_9.
18. Laroche C, Almansa A, Coupete E. Fast Diffusion EM: a diffusion model for blind inverse problems with application to deconvolution. In: *Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision*. 2024.
19. Dang-Nguyen D-T, Pasquini C, Conotter V, Boato G. RAISE: a raw images dataset for digital image forensics. In: *Proceedings of the 6th ACM Multimedia Systems Conference*. 2015:219-224. doi:10.1145/2713168.2713194.

20. Li C, Cao J, Hao Q, Song C, Yao H, Wei Z. Reference-free per-measurement assessment of lensless reconstruction quality under imperfect PSF models. *Optics Express*. 2026;34(23):44252-44267. doi:10.1364/OE.613012.
21. Jian Song, Yanxin Xu, Park Jiyeon, Ziling Shao. Visual Observability: An information-motivated empirical framework for recoverability in image restoration. *Pattern Recognition*. 2027;185:115352. doi:10.1016/j.patcog.2026.115352. Online publisher record accessed 21 December 2026.

