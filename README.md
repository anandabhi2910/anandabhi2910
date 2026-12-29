<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Abhishek Anand. Two rows of bars, one bar per word. Row A stays low and even, row B jumps up and down. One was written by a person. Which one?">
</picture>

<details>
<summary><b>Made your guess? Open for the answer</b></summary>

**B is the person.** Each bar shows how surprising a word is to a language model. People jump between the obvious word and the unexpected one, while models stay smooth.

Most detectors average those bars. We also looked at how much they *jump*. In 8 of 9 tests, at least one of our four new measures beat the best existing baseline: [see the results](https://github.com/anandabhi2910/detectLLM_Variance_Wavelet_based_AI_text_detection). (The bars above are a sketch, not real data.)

</details>

I work on language models from both ends: catching the text and code they write, and building the systems that run them. I'm a final-year M.Tech student in Computer Science at IIT Guwahati, in the OSINT Lab.

### Published

**[Detecting machine-generated code, and which LLM wrote it](https://aclanthology.org/2026.semeval-1.360/)**<br>
SemEval-2026 Task 13, second author. Our best model for naming the LLM was a small one, at 160M parameters.

### Built

**[Parda](https://github.com/anandabhi2910/parda-project)**: hides names, phone numbers, Aadhaar and UPI IDs in Hinglish text before an LLM sees them, then puts them back in the reply. On a small synthetic test set, 3.1% of messages leaked a detail, against 31.2% for Presidio set up for India.

**[LLM inference engine](https://github.com/anandabhi2910/simple_LLM_Inference_Engine)**: rebuilds the ideas inside vLLM one stage at a time with GPT-2, from a slow loop to KV caching and serving.

**[AI-text detectors](https://github.com/anandabhi2910/detectLLM_Variance_Wavelet_based_AI_text_detection)**: four new ways to spot machine-written text with no training needed, reaching up to 99.18% AUROC.

**[Hawk](https://github.com/anandabhi2910/hawk)**: drafts requests to see, fix or erase the data a company holds on you, under India's DPDP Act. [Try the live demo](https://hawk312.streamlit.app/).

**Mostly using** Python, PyTorch, C++, LangGraph and FastAPI
