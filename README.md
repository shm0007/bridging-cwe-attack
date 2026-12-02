# Bridging Cybersecurity Taxonomies: CAPEC-Mediated Representation Learning for CWE–ATT&CK Retrieval

Research artifacts accompanying the paper, including datasets, evaluation benchmarks, and fine-tuned retrieval models.

**Authors:** Shamim Ehsan, Aaron Zambran, Elizabeth Martin, Alejandra De La Pena, Thinley Jurmi, Angel Coronel, Consuelo Ramirez, Salamah Salamah, M. Shahriar Hossain, and Monika Akbar  
**Affiliation:** The University of Texas at El Paso

[Paper (PDF)](https://github.com/shm0007/bridging-cwe-attack/blob/main/Bridging%20Cybersecurity%20Taxonomies%20CAPEC-Mediated%20Representation%20Learning%20for%20CWE%E2%80%93ATT%26CK%20Retrieval.pdf) | [Hugging Face Dataset](https://huggingface.co/datasets/ehsan0007/cwe-attack-retrieval-benchmark) | [Released Models](#released-models) | [Hugging Face Dataset](https://huggingface.co/datasets/ehsan0007/cwe-attack-retrieval-benchmark) | [Released Models](#released-models)

## Overview

The Common Weakness Enumeration (CWE) describes software and hardware weaknesses, while MITRE ATT&CK characterizes adversarial tactics and techniques. Although these taxonomies provide complementary perspectives on cybersecurity, they lack a comprehensive direct mapping. The Common Attack Pattern Enumeration and Classification (CAPEC) provides an intermediary through its curated relationships with both taxonomies.

Our work investigates whether CAPEC-mediated supervision can align CWE weaknesses and ATT&CK techniques in a shared embedding space without direct CWE–ATT&CK training pairs. We jointly fine-tune text encoders on CAPEC–CWE and CAPEC–ATT&CK relationships and evaluate their ability to retrieve relevant concepts across taxonomies without CAPEC at inference time.

We also evaluate the learned representations on vulnerability descriptions from CISA Industrial Control Systems (ICS) advisories, including symptom-oriented queries and vulnerabilities whose reference CWE was not observed as a positive training target.

## Datasets and benchmarks

The datasets are available in the [`data/`](data/) directory and through the [Hugging Face dataset repository](https://huggingface.co/datasets/ehsan0007/cwe-attack-retrieval-benchmark).

| Dataset | Size | Description |
|---|---:|---|
| CAPEC corpus | 615 patterns | Attack pattern descriptions and retrieval text |
| CAPEC–CWE | 1,212 pairs | Explicit attack pattern and weakness relationships |
| CAPEC–ATT&CK | 271 pairs | Explicit attack pattern and technique relationships |
| CWE–ATT&CK benchmark | 96 relationships | Held-out cross-taxonomy retrieval benchmark |
| CISA ICS source dataset | 13,029 records | CWE-labelled vulnerability descriptions and corresponding generated symptom queries |
| CISA ICS evaluation benchmark | 10,592 queries | Screened external CWE retrieval benchmark |
| Unseen-CWE subset | 3,081 queries | Evaluation on CWE targets absent from positive training labels |

### CAPEC supervision

The CAPEC datasets contain pattern descriptions, explicit relationships, positive training pairs, and fixed train, validation, and test partitions. The study uses CAPEC 3.9 and CWE 4.17 as reported in the paper.

| Partition | CAPEC IDs | CAPEC–CWE pairs | CAPEC–ATT&CK pairs |
|---|---:|---:|---:|
| Training | 428 | 843 | 188 |
| Validation | 92 | 188 | 37 |
| Test | 95 | 181 | 46 |
| Total | 615 | 1,212 | 271 |

Both relation types share the same CAPEC-ID partition. Use [`capec_split_seed42.csv`](data/capec/capec_split_seed42.csv) to retain the published split.

### Cross-taxonomy retrieval benchmark

The strict CWE–ATT&CK benchmark contains 96 CAPEC-supported relationships that are absent from the training and validation induced endpoint relations. It supports retrieval in both directions:

| Retrieval task | Queries | Candidates |
|---|---:|---:|
| CWE → ATT&CK | 49 | 1,062 |
| ATT&CK → CWE | 34 | 939 |

Each query may have multiple relevant targets. The benchmark evaluates generalization to unseen relationships, rather than necessarily unseen concepts. The released candidate corpora and relevance labels are available in [`data/cwe_attack/`](data/cwe_attack/).

### CISA ICS vulnerability benchmark

The external benchmark contains CWE-labelled vulnerability descriptions from the CISA CSAF OT advisory collection. Each evaluation instance has two query representations: the original vulnerability description and a frozen symptom-oriented rewrite generated using Meta Llama 3.1 8B Instruct.

| Evaluation subset | Queries |
|---|---:|
| Seen CWE targets | 7,511 |
| Unseen CWE targets | 3,081 |
| Total | 10,592 |

A CWE target is considered unseen if it does not occur as a positive target in CAPEC–CWE training. Both query representations use the same evaluation instances and are ranked against all 939 CWE candidates. CISA data are used exclusively for evaluation.

The release includes the full source dataset, generated queries, and frozen benchmark views in [`data/cisa_ics/`](data/cisa_ics/). The primary evaluation uses the screened subset of `cisa_ics_cwe_eval_unique_text_v1.csv`, not the entire file. Follow the [benchmark protocol](docs/benchmark_protocol.md) to select the published evaluation subset.

## Released models

Four fine-tuned sentence encoders are available on Hugging Face. Joint models use both CAPEC relation types, while CWE-FT models use CAPEC–CWE supervision only.

| Model | Base encoder | Supervision | Checkpoint |
|---|---|---|---|
| Joint E5 | E5-base-v2 | CAPEC–CWE + CAPEC–ATT&CK | [Hugging Face](https://huggingface.co/ehsan0007/cwe-attack-retrieval-e5) |
| Joint MPNet | All-MPNet-base-v2 | CAPEC–CWE + CAPEC–ATT&CK | [Hugging Face](https://huggingface.co/ehsan0007/cwe-attack-retrieval-mpnet) |
| CWE-FT E5 | E5-base-v2 | CAPEC–CWE | [Hugging Face](https://huggingface.co/ehsan0007/cwe-retrieval-e5) |
| CWE-FT MPNet | All-MPNet-base-v2 | CAPEC–CWE | [Hugging Face](https://huggingface.co/ehsan0007/cwe-retrieval-mpnet) |

All four models produce 768-dimensional sentence embeddings. The joint models are trained using symmetric multi-positive contrastive objectives, with equal weights for the two relation types. CWE-FT models use a directional CAPEC-to-CWE multi-positive objective. Neither direct CWE–ATT&CK pairs nor CISA queries are used for optimization.

## Experimental results

### Cross-taxonomy retrieval

On the strict CWE → ATT&CK benchmark, joint fine-tuning improves MPNet Recall@10 from 0.1197 to 0.1912, a relative improvement of 59.7% over the off-the-shelf encoder.

### CWE retrieval on ICS vulnerabilities

The following results are reported on the 3,081 unseen-CWE evaluation instances. OTS denotes the off-the-shelf encoder, CWE-FT denotes CWE-only fine-tuning, and Joint denotes fine-tuning on both CAPEC relation types.

| Encoder | Training | Raw MRR | Raw Hit@10 | Symptom MRR | Symptom Hit@10 |
|---|---|---:|---:|---:|---:|
| E5 | OTS | 0.233 | 0.361 | 0.166 | 0.295 |
| E5 | CWE-FT | 0.255 | 0.409 | 0.140 | 0.272 |
| E5 | Joint | **0.315** | **0.455** | **0.179** | **0.327** |
| MPNet | OTS | 0.099 | 0.195 | 0.113 | 0.227 |
| MPNet | CWE-FT | 0.241 | 0.435 | 0.158 | 0.309 |
| MPNet | Joint | **0.275** | **0.464** | **0.178** | **0.326** |

Joint MPNet retrieves the correct unseen CWE within the top 10 candidates for 46.4% of raw vulnerability queries, compared with 19.5% for the off-the-shelf encoder and 43.5% for CWE-only fine-tuning. Joint supervision also improves symptom-oriented retrieval over both comparison settings for the two encoder families.

See [experimental results](docs/experimental_results.md) for additional retrieval tasks, metrics, statistical analyses, and case studies.

## Quick start

### Download the datasets

```bash
pip install huggingface_hub
```

```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="ehsan0007/cwe-attack-retrieval-benchmark",
    repo_type="dataset",
    local_dir="benchmark",
)
```

### Retrieve relevant weaknesses using a released model

```bash
pip install sentence-transformers
```

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("ehsan0007/cwe-attack-retrieval-e5")

query = "A device halts after receiving crafted network traffic."
candidates = [
    "Stack-based Buffer Overflow",
    "Improper Authentication",
    "Uncontrolled Resource Consumption",
]

query_embedding = model.encode(
    [f"query: {query}"], normalize_embeddings=True
)
candidate_embeddings = model.encode(
    [f"passage: {text}" for text in candidates],
    normalize_embeddings=True,
)

scores = (query_embedding @ candidate_embeddings.T)[0]
for i in scores.argsort()[::-1]:
    print(f"{scores[i]:.4f}  {candidates[i]}")
```

Use the `query: ` and `passage: ` prefixes with both E5 checkpoints. MPNet checkpoints use unprefixed text. This example illustrates inference on a small candidate set; for benchmark evaluation, use the complete released candidate corpus and the text formatting specified in the [benchmark protocol](docs/benchmark_protocol.md).

## Repository structure

```text
data/
├── capec/          CAPEC descriptions, relationships, and fixed partitions
├── cwe_attack/     Candidate corpora and cross-taxonomy relevance labels
├── cisa_ics/       Vulnerability descriptions, symptom queries, and benchmark views
└── manifests/      Dataset manifests and checksums
docs/               Dataset and evaluation documentation
notices/            Third-party attribution and terms
huggingface/        Dataset and model repository references
CITATION.cff
THIRD_PARTY_NOTICES.md
README.md
```

## Documentation and scope

| Documentation | Description |
|---|---|
| [Dataset construction](docs/dataset_construction.md) | Data sources, extraction, and benchmark preparation |
| [Data dictionary](docs/data_dictionary.md) | File schemas and field definitions |
| [Benchmark protocol](docs/benchmark_protocol.md) | Evaluation subsets, candidate formatting, and metrics |
| [Experimental results](docs/experimental_results.md) | Detailed results and statistical analyses |
| [Artifact usage](docs/reproducibility.md) | Downloads and evaluation input preparation |
| [Known limitations](docs/known_limitations.md) | Benchmark scope and implementation considerations |

This repository provides the research datasets, fixed evaluation inputs, and trained checkpoints. The full original training and evaluation source code is not included. Cross-taxonomy relevance labels are derived from CAPEC relationships, and symptom-oriented queries are generated rewrites rather than independent analyst observations. Retrieval scores indicate candidate relevance and should not be interpreted as definitive vulnerability classifications.

## Citation

If you use the datasets, benchmarks, or models in your research, please cite the accompanying paper.

```bibtex
@misc{ehsan2026bridging,
  title  = {Bridging Cybersecurity Taxonomies: CAPEC-Mediated Representation Learning for CWE--ATT\&CK Retrieval},
  author = {Ehsan, Shamim and Zambran, Aaron and Martin, Elizabeth and De La Pena, Alejandra and Jurmi, Thinley and Coronel, Angel and Salamah, Salamah and Hossain, M. Shahriar and Akbar, Monika},
  year   = {2026},
  note   = {ICSS 2026}
}
```

## Acknowledgments

This work was supported in part by the National Science Foundation under the Scholarship for Service program (NSF SFS #2043250). Any opinions, findings, conclusions, or recommendations expressed in this work are those of the authors and do not necessarily reflect the views of the National Science Foundation.

## Licensing and attribution

The research artifacts incorporate material from MITRE CAPEC, CWE, ATT&CK, and CISA CSAF OT. Symptom-oriented queries were generated using Meta Llama 3.1 8B Instruct. The released encoders are based on `intfloat/e5-base-v2` and `sentence-transformers/all-mpnet-base-v2`.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the individual Hugging Face model cards for applicable source attribution and license terms. No additional license for the authors' contributions is specified at this time.
