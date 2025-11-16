# CLAUDE.md - AI Assistant Guide for Gemma Cookbook

## Repository Overview

The **Gemma Cookbook** is a comprehensive collection of guides, examples, and tutorials for Google's Gemma family of lightweight, generative AI models. This repository serves as the primary resource for developers working with various Gemma model variants including:

- **Gemma** (1, 2, 3): Core models for text generation tasks (2B, 9B, 12B, 27B parameter sizes)
- **CodeGemma**: Fine-tuned for coding tasks
- **PaliGemma** (1, 2): Vision Language Models for image analysis
- **RecurrentGemma**: Based on Griffin architecture for text generation
- **ShieldGemma** (1, 2): Safety evaluation models
- **DataGemma**: Fine-tuned for addressing AI hallucinations using Data Commons
- **TxGemma**: Efficient and agentic LLMs for therapeutics

**Repository URL**: https://github.com/google-gemini/gemma-cookbook
**License**: Apache 2.0 (see LICENSE.txt)

## Directory Structure

```
gemma-cookbook/
├── .github/
│   └── workflows/          # CI/CD workflows (notebooks.yaml, stale.yml, labeler.yml)
├── .allstar/              # Repository security configuration
├── Gemma/                 # Core Gemma model notebooks
├── CodeGemma/             # CodeGemma-specific notebooks
├── PaliGemma/             # Vision Language Model notebooks
├── TxGemma/               # Therapeutics-focused LLM notebooks
├── Workshops/             # Workshop materials and technical talks
├── Demos/                 # Complex end-to-end use case demonstrations
│   ├── business-email-assistant/
│   ├── personal-code-assistant/
│   ├── spoken-language-tasks/
│   ├── Gemma-on-Android/
│   ├── PaliGemma-on-Android/
│   ├── PaliGemma2-on-Web/
│   └── Gemma-on-Cloudrun/
├── CONTRIBUTING.md        # Contribution guidelines
├── README.md              # Main repository documentation
└── LICENSE.txt            # Apache 2.0 license
```

### Directory Categories

Each main directory (Gemma, CodeGemma, PaliGemma, TxGemma) is organized by functional categories:

**Gemma/** contains:
- Inference and serving
- Prompting techniques
- RAG (Retrieval Augmented Generation)
- Finetuning
- Alignment
- Evaluation
- Agentic AI

**CodeGemma/** contains:
- Inference
- Finetuning (e.g., SQL tasks)

**PaliGemma/** contains:
- Inference (image captioning, object detection, segmentation)
- Finetuning (with Keras, JAX)

**TxGemma/** contains:
- Inference and serving
- Fine-tuning
- Agentic workflows

**Demos/** contains:
- Build with AI video series companion notebooks
- Mobile app demos (Android)
- Web app demos
- Cloud deployment examples

## File Naming Conventions

### Jupyter Notebooks

Notebooks follow a strict naming pattern:
```
[Model_Version]Description_with_Underscores.ipynb
```

Examples:
- `[Gemma_1]Basics_with_HF.ipynb`
- `[Gemma_2]RAG_LlamaIndex.ipynb`
- `[Gemma_3]Function_Calling_with_HF.ipynb`
- `[CodeGemma_1]Common_use_cases.ipynb`
- `[PaliGemma_1]Image_captioning.ipynb`
- `[TxGemma]Quickstart_with_Hugging_Face.ipynb`

**Pattern breakdown:**
- `[ModelName_Version]`: Model family and version number (required prefix)
- `Description_with_Underscores`: Descriptive name using underscores as separators
- `.ipynb`: Jupyter notebook extension

### README Files

Each directory contains a `README.md` with:
- Category organization
- Table of notebook names and descriptions
- Links to notebooks using relative paths

## Notebook Structure Requirements

### Standard Notebook Components

Every notebook must include:

1. **Colab Button and Metadata** (top of notebook):
   ```html
   <table class="tfo-notebook-buttons" align="left">
     <td>
       <a target="_blank" href="https://colab.research.google.com/github/google-gemini/gemma-cookbook/blob/main/[Path]/[Notebook].ipynb">
       <img src="https://www.tensorflow.org/images/colab_logo_32px.png" />
       Run in Google Colab</a>
     </td>
   </table>
   ```

2. **Byline**: Author name, social handle, and/or GitHub username

3. **Setup Instructions**:
   - How to select GPU runtime
   - How to set up Kaggle/Hugging Face tokens
   - Environment setup steps
   - Package installation

4. **Clean Output**: Notebooks should be committed with executed cells and clean output

5. **Comments**: Clear explanations throughout the code

### Python Dependencies

Common libraries used across notebooks:
- `tensorflow_docs` (for formatting and linting)
- `huggingface_hub`, `transformers`
- `keras`, `keras-nlp`
- `jax`, `flax`
- `torch`, `pytorch/xla`
- `langchain`, `llamaindex`
- `chromadb`, `qdrant-client`
- Various deployment tools: `vllm`, `ollama`, `sglang`, `xinference`

## Development Workflow

### Before Contributing

1. **Sign the CLA**: All contributions require a [Contributor License Agreement](https://cla.developers.google.com/)

2. **Check the Style Guide**:
   - [Google Technical Writing Style Guide](https://developers.google.com/style)
   - [Google Style Guide](https://google.github.io/styleguide/) for code
   - Read [highlights](https://developers.google.com/style/highlights)

3. **File an Issue First** (for large changes or new notebooks):
   - Discuss the proposal before writing code
   - Check table of contents to avoid duplication
   - Ensure idea alignment with repository goals

### PR Checklist

When submitting a pull request:

1. **Format and Lint Notebooks**:
   ```bash
   # Install tensorflow-docs
   pip install -U git+https://github.com/tensorflow/docs

   # Format notebooks
   python3 -m tensorflow_docs.tools.nbfmt [notebook].ipynb

   # Lint notebooks
   python3 -m tensorflow_docs.tools.nblint \
     --styles=google,tensorflow \
     --arg=repo:google-gemini/gemma-cookbook \
     --arg=branch:main \
     --arg=base_url:https://ai.google.dev/ \
     --exclude_lint=tensorflow::button_download \
     --exclude_lint=tensorflow::button_website \
     --exclude_lint=tensorflow::button_github \
     --exclude_lint=google::second_person \
     [notebook].ipynb
   ```

2. **Update README.md**:
   - Add notebook name and description to appropriate table of contents
   - Use consistent formatting with existing entries

3. **Include Setup Steps**:
   - Colab self-link
   - GPU selection instructions
   - Token setup (Kaggle/HF)

4. **Add Byline**: Include author information at top of notebook

5. **Clean Execution**: Run all cells and commit with output

6. **Submit for Review**: Include social media preference in PR comment

### Small Fixes

Typos, bug fixes, and minor corrections can be submitted directly via PR without prior issue discussion.

## CI/CD and Automation

### GitHub Workflows

The repository uses GitHub Actions for quality control:

**notebooks.yaml** (`.github/workflows/notebooks.yaml`):
- Triggers on: PRs that modify `*.ipynb` files, manual runs
- Jobs:
  - `nbfmt`: Checks notebook formatting
  - `nblint`: Lints notebooks for style compliance
- Only checks notebooks modified in the PR (not entire repo)
- Excludes TxGemma folder from some checks

**stale.yml**: Manages stale issues and PRs

**labeler.yml**: Automatically labels PRs

### Running Tests Locally

```bash
# Check formatting
python3 -m tensorflow_docs.tools.nbfmt --test [notebook].ipynb

# Run linter
python3 -m tensorflow_docs.tools.nblint \
  --styles=google,tensorflow \
  --arg=repo:google-gemini/gemma-cookbook \
  --arg=branch:main \
  [notebook].ipynb
```

## Key Conventions for AI Assistants

### When Adding New Notebooks

1. **Determine Category**: Identify which model family (Gemma, CodeGemma, PaliGemma, TxGemma) and functional category (Inference, Finetuning, RAG, etc.)

2. **Follow Naming Convention**: Use `[Model_Version]Description_with_Underscores.ipynb`

3. **Include All Required Components**:
   - Colab button with correct link
   - Byline with author info
   - Setup instructions (GPU, tokens, packages)
   - Clear comments explaining code
   - Clean execution output

4. **Update Documentation**:
   - Add entry to appropriate README.md table
   - Match formatting of existing entries
   - Include clear, concise description

5. **Format and Lint**: Run `nbfmt` and `nblint` before committing

### When Modifying Existing Notebooks

1. **Read Existing Code**: Understand the notebook's structure and dependencies
2. **Maintain Style**: Keep consistent with existing code style
3. **Test Execution**: Ensure notebook runs end-to-end
4. **Update Comments**: Reflect any changes in explanations
5. **Re-run Linter**: Verify formatting compliance

### Common Patterns

**API Authentication**:
```python
# Kaggle setup
from kaggle_secrets import UserSecretsClient
user_secrets = UserSecretsClient()
secret_value = user_secrets.get_secret("YOUR_SECRET")

# Hugging Face setup
from huggingface_hub import login
login(token="YOUR_HF_TOKEN")
```

**Model Loading (Hugging Face)**:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM

model_name = "google/gemma-2-9b-it"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto",
    torch_dtype=torch.bfloat16
)
```

**Model Loading (Keras)**:
```python
import keras
import keras_nlp

model = keras_nlp.models.GemmaCausalLM.from_preset("gemma2_9b_it")
```

### Quality Criteria

When reviewing or creating notebooks, consider:

1. **Originality**: Does it duplicate existing content?
2. **Pedagogy**: Does it teach something useful? Is it specific to Gemma?
3. **Quality**: Clear prose? Understandable code? No errors?
4. **Practicality**: Is the technique practical in real-world scenarios?

### Git Conventions

- **Main Branch**: `main` is the default branch
- **Commit Messages**: Clear, descriptive messages following Google style
- **PR Size**: Keep changes focused and reviewable
- **Clean History**: Squash commits when appropriate

## Demos Directory Special Cases

Demos contain complete applications, not just notebooks:

- May include Docker files, web apps, mobile apps
- Often have subdirectory structure with `README.md`, requirements files
- May have companion video tutorials (Build with AI series)
- Include installation scripts and setup guides

Examples:
- `business-email-assistant/`: Flask app with model tuning
- `personal-code-assistant/`: VS Code extension + web service
- `Gemma-on-Android/`: Android app with MediaPipe
- `Gemma-on-Cloudrun/`: Dockerfile for Cloud Run deployment

## .gitignore Highlights

The repository ignores:
- Python bytecode (`__pycache__/`, `*.pyc`)
- Virtual environments (`venv/`, `env/`)
- Jupyter checkpoints (`.ipynb_checkpoints`)
- IDE files (`.vscode/`, `.idea/`)
- Environment files (`.env`)
- Model weights (`*.h5`, `*.backup`)
- Temporary and log files

## External Resources

- **Gemma Official Docs**: https://ai.google.dev/gemma/
- **Model Cards**: Available on ai.google.dev for each variant
- **Model Hubs**: Hugging Face, Kaggle, Vertex AI Model Garden, nvidia.com
- **Developer Forum**: https://discuss.ai.google.dev/c/gemma/10
- **Issues**: https://github.com/google-gemini/gemma-cookbook/issues
- **Google Cloud Examples**: https://github.com/GoogleCloudPlatform/generative-ai/tree/main/open-models

## Getting Help

- **Cookbook Questions**: Post on the [developer forum](https://discuss.ai.google.dev/c/gemma/10)
- **Bugs/Issues**: Open an [issue on GitHub](https://github.com/google-gemini/gemma-cookbook/issues)
- **Feature Requests**: Use the ["Feature Request" template](https://github.com/google-gemini/gemma-cookbook/issues/new?template=feature_request.yml)
- **Wishlist**: Check [Wishlist label](https://github.com/google-gemini/gemma-cookbook/labels/wishlist) for desired features

## Translations

Official translations exist:
- Traditional Chinese: https://github.com/doggy8088/gemma-cookbook
- Simplified Chinese: https://github.com/xiaoxiong1006/gemma-cookbook

## AI Assistant Recommendations

### When Analyzing This Repository

1. **Start with README files**: Each directory has a comprehensive README
2. **Check notebook naming**: Version numbers indicate model compatibility
3. **Review CONTRIBUTING.md**: Understand submission requirements
4. **Examine similar notebooks**: Find patterns in existing code
5. **Validate with linters**: Always run nbfmt and nblint

### When Creating New Content

1. **Propose via issue first**: For any new notebook or major change
2. **Follow the template**: Copy structure from similar existing notebooks
3. **Test thoroughly**: Ensure end-to-end execution in Colab
4. **Document clearly**: Add comprehensive comments and explanations
5. **Update indexes**: Modify appropriate README.md tables

### When Debugging Notebooks

1. **Check dependencies**: Verify package versions and installations
2. **Validate tokens**: Ensure API keys and tokens are properly configured
3. **GPU availability**: Many notebooks require GPU runtime
4. **Model availability**: Confirm model access on Kaggle/HF
5. **Resource limits**: Be aware of Colab/runtime memory constraints

### Common Tasks for AI Assistants

**Adding a new Gemma 3 inference notebook**:
1. Create `[Gemma_3]Your_Description.ipynb` in `Gemma/` directory
2. Include Colab button, byline, setup instructions
3. Add inference code with clear comments
4. Run nbfmt and nblint
5. Update `Gemma/README.md` under "Inference and serving" section
6. Submit PR with description

**Fixing a bug in existing notebook**:
1. Identify the notebook and read it completely
2. Make minimal, targeted fix
3. Re-run entire notebook to verify
4. Run nbfmt and nblint
5. Submit PR with clear explanation of fix

**Creating a new demo**:
1. File issue to discuss scope and approach
2. Create subdirectory in `Demos/`
3. Include README.md, requirements.txt, installation scripts
4. Follow demo structure of similar projects
5. Update `Demos/README.md` with new entry
6. Submit PR with demo description and usage instructions

---

**Document Version**: 1.0
**Last Updated**: 2025-11-16
**Maintained by**: Google Gemini Team & Contributors
