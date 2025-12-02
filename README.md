# Enhancing Structured Output Accuracy in Large Language Models

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This repository contains the research code and experimental notebooks for enhancing structured output accuracy in Large Language Models (LLMs). The research focuses on improving the ability of language models to generate precise, schema-compliant JSON outputs from natural language text, particularly for complex hierarchical document structures.

## 📚 Research Focus

The primary objective of this research is to investigate and improve the accuracy of structured JSON generation from unstructured text using state-of-the-art language models. The study explores:

- **Schema-Compliant Output Generation**: Methods to ensure LLM outputs strictly conform to predefined JSON schemas
- **Complex Hierarchical Structures**: Handling nested document hierarchies with multiple component types (paragraphs, tables, calculations, checkboxes)
- **Advanced Prompting Techniques**: Development of sophisticated prompt engineering strategies to enhance structured output accuracy
- **Model Comparison**: Evaluation of different LLM architectures (OpenAI GPT models, Mistral) for structured output tasks

## 🗂️ Repository Structure

```
.
├── data/
│   ├── dataset.json              # Structured dataset with text-schema-output pairs
│   └── financial_data.csv        # Large financial documents dataset
├── notebooks/
│   ├── Mistral_+_Advanced_Prompt.ipynb      # Mistral model experiments with advanced prompting
│   └── OpenAI_Preprocessing,_Finetuning.ipynb  # OpenAI model preprocessing and fine-tuning
├── Report.pdf                    # Research report with findings and analysis
├── LICENSE                       # MIT License
└── README.md                     # This file
```

## 📊 Dataset

### Dataset and Model Links

- **Dataset**: [JSONUnstructured-Structured on HuggingFace](https://huggingface.co/datasets/MasterControlAIML/JSONUnstructured-Structured)
- **Mistral 7B Fine-tuned Model**: [mistral-7bfinetuned-json on HuggingFace](https://huggingface.co/saheersubair/mistral-7bfinetuned-json)

> [!NOTE]
> The `financial_data.csv` file (119 MB) is not included in this repository due to GitHub's file size limitations. Please download it from the [HuggingFace dataset](https://huggingface.co/datasets/MasterControlAIML/JSONUnstructured-Structured) and place it in the `data/` directory to run the experiments.

### Dataset Characteristics

The research utilizes two primary datasets:

1. **Structured Dataset** (`dataset.json`)
   - **Size**: 929 examples
   - **Format**: JSON with `elements`, `text`, and `output` fields
   - **Content**: Diverse examples covering personal information, products, events, financial data, and more

2. **Financial Documents Dataset** (`financial_data.csv`)
   - **Size**: 10,000 records
   - **Format**: CSV with `text`, `schema`, and `object` columns
   - **Content**: Complex hierarchical documents including:
     - Financial statements and compliance reports
     - Quality assurance manuals
     - Risk assessment documents
     - Manufacturing guidelines
     - Lean manufacturing workflows

### Schema Complexity

The JSON schemas in this research support:
- **Hierarchical Structures**: ROOT → SECTION → SUBSECTION → DETAIL_N
- **Component Types**: PARAGRAPH, TABLE, CALCULATION, CHECKBOX
- **Metadata**: Titles, notes, overviews with token-based tagging
- **Variables**: Indexed attributes with values, units, metrics, and formulas
- **Recursive Definitions**: Self-referencing schemas for nested structures

## 🔬 Methodology

### 1. Data Preprocessing
- Removal of non-essential columns (`random_layout`, `random_table_style`)
- Data validation and duplicate checking
- Train-test split for model evaluation

### 2. Model Approaches

#### OpenAI Approach
- Fine-tuning GPT models for structured output generation
- Leveraging native JSON mode capabilities
- Systematic evaluation with custom metrics

#### Mistral Approach
- Advanced prompt engineering techniques
- Instruction-based formatting using `[INST]...[/INST]` tags
- Few-shot learning with detailed examples
- Temperature-controlled generation for deterministic outputs

### 3. Evaluation Metrics

The research employs a custom evaluation function `compare_json_objects_exact()` that:
- Performs deep comparison of generated vs. ground truth JSON
- Calculates key-value matching scores
- Handles nested structures and arrays
- Returns accuracy scores on a 0.0 to 1.0 scale

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn
pip install transformers torch jsonschema
pip install openai huggingface_hub
```

### Running the Experiments

#### 1. Mistral Experiments

```python
# Open the Mistral notebook
jupyter notebook notebooks/Mistral_+_Advanced_Prompt.ipynb
```

Key features:
- Advanced prompt template with structured instructions
- HuggingFace Inference API integration
- Low temperature (0.1) for consistent outputs

#### 2. OpenAI Experiments

```python
# Open the OpenAI notebook
jupyter notebook notebooks/OpenAI_Preprocessing,_Finetuning.ipynb
```

Key features:
- Comprehensive data preprocessing
- Fine-tuning pipeline setup
- Evaluation on test sets

## 📈 Key Findings

The research demonstrates several important findings documented in `Report.pdf`:

1. **Prompt Engineering Impact**: Well-structured prompts significantly improve schema compliance
2. **Model Selection**: Different models show varying capabilities for hierarchical structure generation
3. **Temperature Settings**: Lower temperature values (0.1) yield more consistent structured outputs
4. **Schema Complexity**: Model performance varies with schema depth and component variety

## 🤖 Advanced Prompting Strategy

The research develops a sophisticated prompting approach that includes:

```
[INST]
You are an AI assistant specialized in generating structured JSON data from text.
CRITICAL INSTRUCTION: Your entire response MUST be solely the raw, valid JSON object.
Do NOT include any additional text, explanations, or markdown formatting.

EXAMPLE:
[Detailed few-shot example with text → schema → object mapping]

TASK:
text: [Input text]
schema: [JSON schema]
Generate the JSON object according to the schema from the text above.
[/INST]
```

This approach:
- Clearly defines the task and constraints
- Provides concrete examples
- Eliminates extraneous output
- Ensures raw JSON generation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Saheer Subair**

## 📝 Citation

If you use this research or code in your work, please cite:

```bibtex
@misc{subair2025enhancing,
  author = {Subair, Saheer},
  title = {Enhancing Structured Output Accuracy in Large Language Models},
  year = {2025},
  howpublished = {\url{https://github.com/saheersubair/enhancing-structured-output-accuracy-in-large-language-models-research}}
}
```

## 🔗 Related Work

This research builds upon advances in:
- JSON schema validation
- Instruction-tuned language models
- Few-shot learning for structured tasks
- Document understanding and information extraction

## 📧 Contact

For questions, suggestions, or collaboration opportunities, please open an issue in this repository.

---

**Note**: This research is part of ongoing efforts to improve the reliability and accuracy of LLM-generated structured outputs for real-world applications.
