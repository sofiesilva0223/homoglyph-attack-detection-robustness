# Evaluating the Robustness of AI-Generated Text Detectors Against Homoglyph-Based Attacks

**CMPE 253 — AI Threat Intelligence | Fall 2026**  
San José State University  
Department of Computer Engineering

**Authors:** Sofia Silva and Anoushka Sawant  
**Instructor:** Professor Charan Bhaskar

## Project Overview

This project investigates the vulnerability of AI-generated text detectors to homoglyph-based adversarial attacks and evaluates the effectiveness of homoglyph-aware Unicode normalization as a defensive measure.

Homoglyph-based attacks involve replacing characters with visually similar Unicode alternatives that can alter how text is tokenized and processed by AI-generated text detectors while maintaining its general visual appearance.

Our study evaluates ArguGPT across two writing domains and incorporates experimental analysis, threat modeling, a governance documentation audit, and quantitative risk assessment to examine the security and reliability implications of these attacks.

## Research Questions

- **RQ1:** How vulnerable are AI-generated text detectors specifically to homoglyph-based adversarial attacks?
- **RQ2:** To what extent can Unicode normalization mitigate their impact?

## Team Contributions

### Sofia Silva — Research Question 1 (RQ1)

Led the implementation and experimental evaluation of homoglyph-based adversarial attacks against ArguGPT, including:

- Dataset selection and preparation
- Baseline detector evaluation
- Homoglyph-based attack generation
- Classification performance evaluation
- Attack success rate analysis
- Character and word modification analysis
- Tokenization impact analysis
- Language identification and quantitative impact analysis
- RQ1 experimental results and visualizations

### Anoushka Sawant — Research Question 2 (RQ2)

Led the implementation and experimental evaluation of homoglyph-aware Unicode normalization as a defensive measure, including:

- Homoglyph-aware Unicode normalization
- Post-normalization detector evaluation
- Classification performance recovery analysis
- Attack success rate reduction analysis
- Character and word recovery analysis
- Human-text preservation analysis
- Post-normalization tokenization analysis
- RQ2 experimental results and visualizations

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Detection Model | RoBERTa-large-ArguGPT |
| Datasets | SilverSpeak Essay and Reuters |
| Total Sample Size | 200 original text samples |
| Samples per Dataset | 100 |
| Human-Written Samples per Dataset | 50 |
| AI-Generated Samples per Dataset | 50 |
| Maximum Text Length | 60 words |
| Maximum Model Input | 512 tokens |
| Dataset Sampling Seed | 42 |
| Attack Generation Seed | 2242 |
| Homoglyph Substitution Rates | 5%, 10%, 15%, and 20% |
| Defense Mechanism | Homoglyph-aware Unicode normalization |
| Programming Language | Python |
| Experimental Environment | Google Colaboratory |

## Methodology

### RQ1 — Attack Vulnerability

1. Prepare balanced subsets of the Essay and Reuters datasets.
2. Establish baseline detector performance using unmodified text.
3. Generate homoglyph-based adversarial text at four substitution rates.
4. Verify that all samples remain within the detector's maximum input length.
5. Evaluate classification performance and attack success rates.
6. Analyze character modifications, word modifications, and token inflation.
7. Evaluate language identification and word-level corruption.

### RQ2 — Defense Effectiveness

1. Apply homoglyph-aware Unicode normalization.
2. Reevaluate classification performance following normalization.
3. Measure reductions in attack success rates.
4. Evaluate character and word recovery rates.
5. Examine human-text preservation.
6. Analyze token counts following normalization.

### Threat Modeling and Governance Audit

- Identify adversarial attack surfaces and detector vulnerabilities.
- Map adversarial techniques to the MITRE ATLAS framework.
- Audit publicly available governance and security documentation.
- Identify documentation gaps and potential security concerns.

### Quantitative Risk Assessment

- Evaluate attack likelihood and quantitative impact.
- Calculate inherent risk before normalization.
- Calculate residual risk following normalization.
- Compare risk reduction across both datasets.
- Recommend additional technical and governance controls.

## Evaluation Metrics

### Classification Performance

- Accuracy
- Precision
- Recall
- F1-score
- Matthews Correlation Coefficient (MCC)
- False Positive Rate (FPR)

### Attack Effectiveness

- Attack Success Rate (ASR)
- Character Modification Rate (CMR)
- Word Modification Rate (WMR)
- Token Count Increase

### Linguistic and Quantitative Impact

- English Identification Rate (EIR)
- Valid Word Count
- Incorrect Word Count
- Quantitative Impact Score
- Impact Increase

### Defense Effectiveness

- Character Recovery Rate (CRR)
- Word Recovery Rate (WRR)
- Attack Success Rate Reduction
- Classification Performance Changes
- Human-Text Preservation

## Key Findings

### Baseline Detector Performance

Before introducing homoglyph-based adversarial attacks, ArguGPT demonstrated limitations in distinguishing between human-written and AI-generated text.

| Metric | Essay | Reuters |
|---|---:|---:|
| Accuracy | 55% | 50% |
| Precision | 52.6% | 50% |
| Recall | 100% | 100% |
| F1-score | 0.690 | 0.667 |
| MCC | 0.229 | 0.000 |
| False Positive Rate | 90% | 100% |

Although the detector successfully identified AI-generated samples, it frequently misclassified human-written text as AI-generated.

### RQ1 — Attack Vulnerability

ArguGPT demonstrated substantial vulnerability to homoglyph-based adversarial attacks across both datasets.

| Homoglyph Substitution Rate | Essay ASR | Reuters ASR |
|---|---:|---:|
| 5% | 82% | 96% |
| 10% | 100% | 100% |
| 15% | 100% | 100% |
| 20% | 100% | 100% |

Additional findings include:

- High attack success rates were observed at substitution rates as low as 5%.
- Both datasets reached an attack success rate of 100% at substitution rates of 10% and above.
- Token inflation and word-level corruption increased with attack intensity.
- English identification remained unchanged despite increasing word-level corruption.
- Classification accuracy alone masked detector failure.

### RQ2 — Defense Effectiveness

Homoglyph-aware Unicode normalization substantially reduced attack success rates and recovered detection performance under the evaluated experimental conditions.

| Homoglyph Substitution Rate | Essay ASR After Normalization | Reuters ASR After Normalization |
|---|---:|---:|
| 5% | 0% | 0% |
| 10% | 2% | 4% |
| 15% | 6% | 8% |
| 20% | 14% | 22% |

Additional findings include:

- Normalization recovered a substantial portion of lost detection performance.
- Character and word recovery rates exceeded 65% across all evaluated substitution rates.
- Token inflation was substantially reduced following normalization.
- Normalization did not completely restore the original text.
- Successful attacks and false positives remained following normalization.

These findings demonstrate that normalization is an effective defensive measure under the evaluated experimental conditions, but additional controls are necessary.

### Governance Documentation Audit

A governance documentation audit was conducted using 12 evaluation criteria informed by the NIST Artificial Intelligence Risk Management Framework (AI RMF).

| Documentation Status | Criteria | Percentage |
|---|---:|---:|
| Documented | 6 | 50% |
| Partially Documented | 3 | 25% |
| Not Identified | 3 | 25% |
| Total | 12 | 100% |

The audit identified documentation gaps related to:

- Adversarial robustness testing
- Unicode security guidance
- Deployment-specific validation
- Human oversight and accountability
- Post-deployment monitoring

The absence of publicly available documentation does not necessarily indicate that these controls are absent from internal development or operational practices.

### Quantitative Risk Assessment

Risk was calculated using a project-defined methodology:

- Likelihood (L) = Accessibility × Feasibility × Attack Success Rate
- Impact (I) = Incorrect Words / Total Words
- Risk (R) = Likelihood × Impact

At the highest evaluated substitution rate of 20%, normalization substantially reduced the calculated risk across both datasets.

| Dataset | Inherent Risk | Residual Risk | Relative Risk Reduction |
|---|---:|---:|---:|
| Essay | 0.6433 | 0.0168 | 97.39% |
| Reuters | 0.6345 | 0.0308 | 95.15% |

These values are based on a project-defined quantitative risk scoring methodology and do not represent measured real-world attack probabilities.

## Recommended Controls

### Technical Controls

- Homoglyph-aware Unicode normalization
- Language-aware word validation
- Unicode anomaly detection
- Adversarial robustness testing
- Clean-text preservation testing

### Governance Controls

- Human oversight and accountability
- Documentation of model capabilities and limitations
- Deployment-specific validation
- Continuous performance monitoring
- Incident response procedures

## Repository Contents

| Implementation | Contributor | Description |
|---|---|---|
| RQ1 Implementation | Sofia Silva | Dataset preparation, baseline evaluation, homoglyph attack generation, detector vulnerability evaluation, tokenization analysis, and linguistic impact analysis |
| RQ2 Implementation | Anoushka Sawant | Homoglyph-aware Unicode normalization, defense effectiveness evaluation, classification performance recovery, and text recovery analysis |

The implementation notebooks also contain experimental results, tables, figures, and supporting analysis.

## Getting Started

### Prerequisites

- Python
- Google Colaboratory or a compatible Jupyter Notebook environment
- Internet access to retrieve the datasets and pretrained detection model

### Running the Experiments

1. Clone or download this repository.

   ```bash
   git clone https://github.com/sofiesilva0223/homoglyph-attack-detection-robustness.git
   ```

2. Open the Jupyter notebooks using [Google Colaboratory](https://colab.research.google.com/).

3. Install the required dependencies using the installation cells provided in the notebooks.

4. Execute the RQ1 notebook to evaluate baseline detector performance and homoglyph attack vulnerability.

5. Execute the RQ2 notebook to evaluate the effectiveness of homoglyph-aware Unicode normalization.

6. Review the generated classification metrics, experimental tables, figures, and risk assessment results.

## Tools and Technologies

| Tool or Library | Purpose |
|---|---|
| Python | Experimental implementation |
| Google Colaboratory | Experimental environment |
| Hugging Face Transformers | Model loading and inference |
| Hugging Face Datasets | Dataset retrieval |
| SilverSpeak | Homoglyph attack generation and normalization |
| PyTorch | Model execution |
| Pandas | Data preparation and analysis |
| NumPy | Numerical calculations |
| Scikit-learn | Classification performance evaluation |
| Matplotlib | Results visualization |
| Seaborn | Statistical visualization |
| Langdetect | Language identification |
| PySpellChecker | Dictionary-based word validation |

## Code and Data Availability

The implementation notebooks and publicly available resources used throughout this study are provided below.

| Resource | Availability |
|---|---|
| Project Repository | [GitHub](https://github.com/sofiesilva0223/homoglyph-attack-detection-robustness) |
| SilverSpeak Essay Dataset | [Hugging Face](https://huggingface.co/datasets/silverspeak/essay) |
| SilverSpeak Reuters Dataset | [Hugging Face](https://huggingface.co/datasets/silverspeak/reuter) |
| RoBERTa-large-ArguGPT | [Hugging Face](https://huggingface.co/SJTU-CL/RoBERTa-large-ArguGPT) |
| SilverSpeak Library | [PyPI](https://pypi.org/project/silverspeak/) |
| MITRE ATLAS | [MITRE ATLAS Framework](https://atlas.mitre.org/) |
| NIST AI RMF | [NIST AI Risk Management Framework](https://doi.org/10.6028/NIST.AI.100-1) |

## Limitations

- Evaluation was limited to a single AI-generated text detector.
- Limited sample size of 200 original text samples across two datasets.
- Evaluation was limited to English-language text.
- Text samples were limited to a maximum of 60 words.
- Only four homoglyph substitution rates were evaluated.
- Dictionary-based word validation may incorrectly identify legitimate words.
- The quantitative risk scoring methodology was project-defined.
- The governance documentation audit was limited to publicly available information.

## Future Work

- Evaluate additional AI-generated text detectors.
- Expand sample sizes and incorporate multilingual datasets.
- Investigate adaptive adversarial attacks.
- Improve context-aware normalization and word validation.
- Develop continuous adversarial robustness monitoring.

## Conclusion

Our findings demonstrate that AI-generated text detectors can be highly vulnerable to homoglyph-based adversarial attacks, even at relatively low substitution rates. Homoglyph-aware Unicode normalization substantially recovered detection performance, reduced attack success rates, and lowered the calculated risk across both datasets.

However, normalization did not completely eliminate the vulnerability. The remaining technical limitations and governance documentation gaps emphasize the importance of combining technical defenses with governance controls when evaluating and deploying AI-generated text detection systems.

## References and Research Resources

- [A Survey on LLM-Generated Text Detection: Necessity, Methods, and Future Directions](https://doi.org/10.1162/coli_a_00549)
- [SilverSpeak: Evading AI-Generated Text Detectors Using Homoglyphs](https://aclanthology.org/2025.genaidetect-1.1/)
- [MAGE: Machine-Generated Text Detection in the Wild](https://aclanthology.org/2024.acl-long.3/)
- [Stress-Testing Machine Generated Text Detection](https://aclanthology.org/2025.findings-acl.156/)
- [Authorship Obfuscation in Multilingual Machine-Generated Text Detection](https://aclanthology.org/2024.findings-emnlp.369/)
- [RAID: A Shared Benchmark for Robust Evaluation of Machine-Generated Text Detectors](https://aclanthology.org/2024.acl-long.674/)
- [Humanizing Machine-Generated Content](https://aclanthology.org/2024.lrec-main.739/)
- [ArguGPT](https://arxiv.org/abs/2304.07666)
- [RoBERTa: A Robustly Optimized BERT Pretraining Approach](https://arxiv.org/abs/1907.11692)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST Artificial Intelligence Risk Management Framework](https://doi.org/10.6028/NIST.AI.100-1)

## Academic and Ethical Use

This project was developed for academic research and educational purposes as part of CMPE 253 at San José State University.

All adversarial experiments were conducted within a controlled research environment to evaluate detector vulnerabilities, assess defensive measures, and better understand the security implications of AI-generated text detection.

## Acknowledgments

We would like to thank Professor Charan Bhaskar for his guidance throughout this project. We also acknowledge the researchers and developers behind SilverSpeak, ArguGPT, and the publicly available datasets and tools that supported our experimental evaluation.
