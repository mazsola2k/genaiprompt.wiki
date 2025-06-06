## Background

**Machine Learning (ML)** is a broad field enabling computers to learn patterns and make predictions from data using various learning methods such as supervised learning (with labeled data), unsupervised learning (without labels, e.g., clustering customers), and reinforcement learning (learning by feedback/reward). Neural networks are one approach in ML, but not all ML models use them (e.g., linear regression and clustering do not).

## AI

**Generative AI (GenAI)** is a subset of ML focused on creating new content—such as text, images, or code—rather than just predictions (e.g., generating images with Stable Diffusion or DALL-E). GenAI primarily relies on neural networks and often uses unsupervised or self-supervised learning for pretraining, sometimes combined with supervised or reinforcement learning for fine-tuning.

**Large Language Models (LLMs)** are a type of GenAI specialized in understanding and generating human-like text (e.g., chatbots like GPT-4 or Llama-3). LLMs are built using deep neural networks—typically transformers—trained first via self-supervised learning on massive text large collections of written texts, then often fine-tuned with supervised or reinforcement learning.

**In summary:** LLM is subset of GenAI, which is subset of Machine Learning, with neural networks and a blend of learning methods (supervised, unsupervised, self-supervised, reinforcement) providing the foundation for GenAI and LLMs.


**Major Cloud / On-prem platforms / implementation, libraries:**

| Feature                | OpenAI GPT (API)       | Google Gemini (ex-Bard) | Amazon Bedrock (AI)     | HuggingFace            | llama.cpp             | Ollama                |
|------------------------|------------------------|-------------------------|-------------------------|------------------------|-----------------------|-----------------------|
| Provider/Infra         | OpenAI (Azure, AWS)    | Google Cloud            | AWS                     | Community/Cloud/Local  | Local (C/C++)         | Local (Go, wraps llama.cpp) |
| Language               | REST, Python, JS, etc. | REST, Python, JS, etc.  | REST, Python, JS, etc.  | Python (PyTorch, TF)   | C/C++                 | Go                    |
| Model Format           | Proprietary            | Proprietary             | Proprietary (Titan, Claude, etc.) | PyTorch, Safetensors, etc. | GGUF/GGML             | GGUF                  |
| Training/Fine-tuning   | No (API only)          | No (API only)           | No (API only)           | Yes                    | No                    | No                    |
| Inference              | Cloud only             | Cloud only              | Cloud only              | GPU/CPU (flexible)     | CPU (main), some GPU  | CPU (main), some GPU  |
| Quantization           | No                     | No                      | No                      | Some support           | Full, custom (2–8 bit)| Full, via llama.cpp   |
| API/Integration        | REST API, SDKs         | REST API, SDKs          | REST API, SDKs          | Python API             | C++ API, CLI          | REST API, CLI         |
| Typical Use            | SaaS, production apps  | SaaS, production apps   | SaaS, production apps   | R&D, prod, cloud/local | Desktop, edge         | Local/private, easy   |
| Model Download/Sharing | Not allowed            | Not allowed             | Not allowed             | HuggingFace Hub        | Manual/3rd party repos| Built-in (like Docker)|
| Multi-modal Support    | Yes (GPT-4o, etc.)     | Yes                     | Some                    | Yes (audio, vision, etc.) | No (text only)        | No (text only)        |


**Onprem-s LLM-s Platforms**

| Implementation           | Windows | macOS   | Linux   | Notes                                                                                                 |
|--------------------------|---------|---------|---------|-------------------------------------------------------------------------------------------------------|
| HuggingFace Transformers |   Yes   |   Yes   |   Yes   | Python-based; requires Python, PyTorch/TensorFlow/JAX; GPU via CUDA (Win/Linux), Metal (macOS)         |
| llama.cpp                |   Yes   |   Yes   |   Yes   | Native builds for all; best CPU support; Metal on macOS, CUDA on Linux, OpenCL/CUDA on Windows         |
| Ollama                   |   Yes   |   Yes   |   Yes   | Official support for all three OSes; built-in model management and GPU acceleration (NVIDIA/Metal)     |

**Available major models by size**

| Model Name           | Parameters (B = Billion)   | VRAM Needed (GB) | RAM Needed (GB) | Summary of Size Differences                                                           | On-Prem (Self-Hosted) | License                                               |
|----------------------|---------------------------|------------------|-----------------|---------------------------------------------------------------------------------------|-----------------------|-------------------------------------------------------|
| Llama 2 7B           | 7B                        | 5–8              | 8–12            | Smallest, fast, needs little RAM/VRAM, less accurate and less "smart" for complex tasks| Yes                   | Meta AI Custom (commercial with restrictions)         |
| Llama 2 13B          | 13B                       | 10–14            | 16–24           | Medium, better language skills and reasoning, higher resource use                      | Yes                   | Meta AI Custom (commercial with restrictions)         |
| Llama 2 70B          | 70B                       | 34–44            | 70–128          | Large, much better at nuanced tasks, requires high-end hardware                        | Yes                   | Meta AI Custom (commercial with restrictions)         |
| Llama 3 8B           | 8B                        | 5–8              | 8–12            | Small, efficient, good for basic tasks and fast responses                              | Yes                   | Meta AI Custom (commercial with restrictions)         |
| Llama 3 70B          | 70B                       | 34–44            | 70–128          | Large, state-of-the-art, more context and accuracy, high resource demands              | Yes                   | Meta AI Custom (commercial with restrictions)         |
| Llama 4 Scout 17B    | 17B                       | 11–16            | 18–28           | Mid-large, strong performance, modern architecture, balances skill and efficiency      | Yes                   | Meta AI Custom (commercial with restrictions)         |
| Mistral 7B           | 7B                        | 5–8              | 8–12            | Small, fast, efficient, good for quick/simple tasks                                    | Yes                   | Apache 2.0                                            |
| Mixtral 8x7B         | 46B total (Mixture)       | 20–28            | 40–64           | Uses multiple 7B experts, high performance, needs more RAM/VRAM                        | Yes                   | Apache 2.0                                            |
| DeepSeek 7B          | 7B                        | 5–8              | 8–12            | Small, efficient, strong at code and reasoning for its size                            | Yes                   | DeepSeek Open Model License (permissive, some limits) |
| DeepSeek 67B         | 67B                       | 32–42            | 64–112          | Large, excels at coding and complex tasks, high-end hardware required                  | Yes                   | DeepSeek Open Model License (permissive, some limits) |
| Phi-3 Mini           | 3.8B                      | 3–4              | 6–8             | Very small, lightweight, good for simple queries                                       | Yes                   | MIT                                                   |
| Gemma 2B             | 2B                        | 2–3              | 4–6             | Ultra-lightweight, for minimal hardware, simple queries only                           | Yes                   | Apache 2.0                                            |
| GPT-3.5              | ~13B*                     | Not applicable   | Not applicable  | Very capable, good for most tasks, only available via API/service                      | No                    | Proprietary (OpenAI, API only)                        |
| GPT-4                | ~70B*                     | Not applicable   | Not applicable  | Highly capable, advanced reasoning, only available via API/service                     | No                    | Proprietary (OpenAI, API only)                        |

*Estimated parameter counts for GPT-3.5 and GPT-4; actual numbers are not disclosed by OpenAI.

**Notes:**  
- Meta AI Custom License: allows commercial use but has restrictions for certain high-scale or competitive uses.
- DeepSeek Open Model License: permissive for most uses but restricts use by large tech companies and for training competing models.
- Apache 2.0 and MIT: permissive open-source licenses.
- Proprietary: only usable via API/service, no model downloading or self-hosting.

*Parameter counts for GPT-3.5 and GPT-4 are not official; they are estimated for comparison purposes.

**Notes:**
- "Yes" under On-Prem means you can run the model on your own hardware with enough resources (usually with GGUF, PyTorch, or similar formats).

## Parameters

“Billion parameters” refers to the number of adjustable values in an AI model’s neural network; more parameters generally mean a larger and more capable (but also more resource-intensive) model. For example, Mistral 7B has 7 billion parameters, while Mixtral 46B has 46 billion. The larger Mixtral 46B model can handle more complex language understanding, generate more detailed responses, and maintain context better than Mistral 7B, but it also needs more memory and computing power.

Real-life example:
If you ask both models for detailed instructions on how to build a complex software system, Mixtral 46B might provide a thorough, step-by-step plan, while Mistral 7B could miss some important details or oversimplify. However, even the bigger Mixtral 46B might not know about a brand-new programming framework released yesterday, since its training data only goes up to a certain date and it can’t access the latest information.

## Bottleneck for On-Prem the Video RAM & RAM

**VRAM bottleneck** happens when your GPU doesn’t have enough memory to load and run large AI models efficiently. This limits the size and speed of models you can use, especially for deep learning and large language models.

### Solution: Model Quantization

- **Quantization** shrinks AI models by reducing numerical precision (e.g., from 16-bit to 4-bit), drastically lowering memory use.
- This allows large models to run on standard laptops, desktops, and even some mobile devices—no need for powerful GPUs.
- **GGUF** is a modern, efficient file format tailored for quantized models and is supported by tools like `llama.cpp`.
   The final GGUF file is much smaller and runs efficiently, with only minor quality trade-offs.
Quantized GGUF models unlock advanced AI capabilities for everyone, enabling fast, local inference on regular hardware and reducing dependency on expensive GPUs.

AI models require both VRAM (GPU memory) and RAM (system memory), and these are separate resources with different limits on most computers. When running a large language model (like Llama 2 13B), the model and its data must fit into VRAM for fast GPU inference, while RAM is used for loading the model and managing system tasks. For example, a quantized Llama 2 13B model in GGUF format might need 10–14GB VRAM and 16–24GB RAM. If either memory type is insufficient, the model may not run or will run much slower, often falling back to CPU-only processing. Quantization and efficient formats like GGUF help reduce these requirements, making powerful models accessible on consumer hardware.

## Bottleneck for Cloud is to train the models

Major cloud AI models like OpenAI GPT, Google Gemini (Bard), and Amazon Bedrock do not allow direct user training or fine-tuning; only their providers can update the core models.

Users can customize behaviors using prompt engineering, API parameters, or—in some cases—limited “customization” tools, but this is not true training.

### Solution: open-source models through local tools

True training and fine-tuning are supported for open-source models (like Llama, Mistral, Mixtral) via platforms such as HuggingFace or local tools (llama.cpp, Ollama).
For advanced, tailored AI solutions, organizations should use open models or cloud platforms that explicitly support bring-your-own-model (BYOM) and user-level training.

Cloud AI APIs are best for production, scale, and up-to-date capabilities, but come with restrictions on customization and data privacy.

## Try Ollama on your favourite OS

Download and Install from https://ollama.com/download - available now also on Windows!







2. llama_cpp 

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/d4eef791-025e-4af7-b359-4e1d1c727d7a" />


<img width="1247" alt="image" src="https://github.com/user-attachments/assets/a63b220d-1547-4372-95d4-ee1d23e0bb1f" />


3. If you have a laptop mainly with CPU power you good to go with the Ollama implementation


Download the model. You have few options.

GGUF/Ollama Model Efficiency Ranking (Light to Heavy)

| Model                     | Size    | GPU RAM | CPU RAM | Speed  | Notes                       |
| phi3:mini (3.8B)          | 1.8 GB  | 4 GB    | 8 GB    | *****  | Very fast, low memory use   |
| gemma:2b                  | 1.5 GB  | 4 GB    | 8 GB    | *****  | Great for small devices     |
| tinyllama:1.1b            | 0.9 GB  | 3 GB    | 6 GB    | *****  | Extremely lightweight       |
| orca-mini:3b              | 1.9 GB  | 4 GB    | 8 GB    | ****   | Efficient, very compact     |
| llama3:8b                 | 4.7 GB  | 8 GB    | 16 GB   | ****   | Good all-around model       |
| phi3:medium (14B)         | 7.0 GB  | 10 GB   | 20 GB   | ****   | High quality, balanced size |
| mistral:7b                | 4.1 GB  | 7 GB    | 16 GB   | ****   | Balanced, multilingual      |
| codellama:7b              | 4.2 GB  | 7 GB    | 16 GB   | ****   | Optimized for code          |
| llama3:70b                | 40 GB   | 48 GB   | 64 GB   | **     | Very powerful, but heavy    |
| llama2:70b                | 39 GB   | 48 GB   | 64 GB   | **     | Older, large-scale model    |
| llama4:scout (17B 6E)     | 67 GB   | 24 GB+  | 41 GB   | ***    | Newest MoE, fast-ish        |
| llama4:maverick (70B+)    | 245 GB  | 64 GB+  | 128 GB  | *      | Massive, high-end only      |



If you have 67G space - go with llama4

```bash
ollama pull llama4
pulling manifest
Error: pull model manifest: open C:\Users\Peter\.ollama\id_ed25519: The system cannot find the file specified.

(myenv) D:\Dev\genaiprompt>ollama pull llama4
pulling manifest
pulling 9d507a36062c:  17% ▕██████████████                                                                    ▏  11 GB/ 67 GB   52 MB/s  17m33s
```

If you have limited space - try the tinyllama

```bash
>ollama pull tinyllama
pulling manifest
pulling 2af3b81862c6:  66% ▕█████████████████████████████████████████████████████                             ▏ 418 MB/637 MB   42 MB/s      5s
```
