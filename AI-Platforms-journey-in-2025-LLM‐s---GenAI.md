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

| Model Name           | Parameters (B) | VRAM (GB) | RAM (GB) | Summary of Size Differences                                                           | On-Prem | License      |
|----------------------|----------------|-----------|----------|---------------------------------------------------------------------------------------|---------|-------------|
| Llama 2 7B           | 7B             | 5–8       | 8–12     | Smallest, fast, needs little RAM/VRAM, less accurate and less "smart" for complex tasks| Yes     | Meta (restr.)|
| Llama 2 13B          | 13B            | 10–14     | 16–24    | Medium, better language skills and reasoning, higher resource use                      | Yes     | Meta (restr.)|
| Llama 2 70B          | 70B            | 34–44     | 70–128   | Large, much better at nuanced tasks, requires high-end hardware                        | Yes     | Meta (restr.)|
| Llama 3 8B           | 8B             | 5–8       | 8–12     | Small, efficient, good for basic tasks and fast responses                              | Yes     | Meta (restr.)|
| Llama 3 70B          | 70B            | 34–44     | 70–128   | Large, state-of-the-art, more context and accuracy, high resource demands              | Yes     | Meta (restr.)|
| Llama 3.1 405B       | 405B           | 180–220   | 400–700  | Extremely large, SOTA reasoning, needs cluster-scale hardware                          | Yes     | Meta (restr.)|
| Llama 4 Scout 17B    | 17B            | 11–16     | 18–28    | Mid-large, strong performance, modern architecture, balances skill and efficiency      | Yes     | Meta (restr.)|
| Mistral 7B           | 7B             | 5–8       | 8–12     | Small, fast, efficient, good for quick/simple tasks                                    | Yes     | Apache-2.0   |
| Mixtral 8x7B         | 46B (Mixture)  | 20–28     | 40–64    | Uses multiple 7B experts, high performance, needs more RAM/VRAM                        | Yes     | Apache-2.0   |
| DeepSeek 7B          | 7B             | 5–8       | 8–12     | Small, efficient, strong at code and reasoning for its size                            | Yes     | DeepSeek     |
| DeepSeek 67B         | 67B            | 32–42     | 64–112   | Large, excels at coding and complex tasks, high-end hardware required                  | Yes     | DeepSeek     |
| Phi-3 Mini           | 3.8B           | 3–4       | 6–8      | Very small, lightweight, good for simple queries                                       | Yes     | MIT          |
| Gemma 2B             | 2B             | 2–3       | 4–6      | Ultra-lightweight, for minimal hardware, simple queries only                           | Yes     | Apache-2.0   |
| GPT-3.5              | ~13B*          | N/A       | N/A      | Very capable, good for most tasks, only available via API/service                      | No      | Proprietary  |
| GPT-4                | ~70B*          | N/A       | N/A      | Highly capable, advanced reasoning, only available via API/service                     | No      | Proprietary  |
| GPT-4.1              | ~70B*          | N/A       | N/A      | Most advanced GPT (as of 2024), improved reasoning, only via API/service               | No      | Proprietary  |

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

## More Restrictions - Licensing

- **Meta (restr.):** Commercial use allowed with limits (e.g., not for >700M monthly users or training competing LLMs); some sector and user restrictions.
- **DeepSeek:** Permissive, but blocks use by certain big companies and for training competitors.
- **Apache-2.0:** Very permissive; requires attribution and license inclusion.
- **MIT:** Highly permissive; requires attribution.
- **Proprietary:** API/service only; no download, modification, or self-host.

## Try Ollama platform on your favourite OS

### Download
Download and Install from https://ollama.com/download - available now also on Windows!
<img width="379" alt="image" src="https://github.com/user-attachments/assets/7129e27a-864c-4cec-b5e3-00297bc3cb1f" />

### Python Chatbot prompt script to interface with Ollama
[View Ollama Python client SDK on GitHub](https://github.com/mazsola2k/genaiprompt/blob/main/ollama-mistral.py)

## Key sections:

```python
OLLAMA_MODEL = "llama4" #alternative you can try also "mistral"
OLLAMA_URL = "http://localhost:11434"
def ensure_model(model):
```

```python
def generate_response(prompt):
```

```python
if __name__ == "__main__":
    print("Ollama Mistral CLI. Type your prompt and press Enter. Type 'exit' to quit.\n")
    if ensure_model(OLLAMA_MODEL):
        while True:
            prompt = input("Prompt: ")
            if prompt.strip().lower() == "exit":
                break
            generate_response(prompt)
```

## Sample prompt:

```yaml
Model 'llama4' pulled successfully.
Enter your prompt: please generate an ansible snippet to automate to install an nginx podman container and expose port 443 to the service
Generating response...

Generated Output:
**Installing Nginx with Podman using Ansible**
====================================================

Below is an example Ansible playbook snippet that installs an Nginx container using Podman and exposes port 443.

```yml
---
- name: Install and run Nginx container with Podman
  hosts: [localhost]
  become: yes

  tasks:
  - name: Install Podman
    dnf:
      name: podman
      state: present

  - name: Pull Nginx image
    podman_image:
      name: nginx
      state: present

  - name: Run Nginx container
    podman_container:
      name: nginx-container
      image: nginx
      published_ports:
        - "443:443"
      restart_policy: always
      state: started

**Example Usage**
-----------------

Save the playbook to a file (e.g., `nginx-podman.yml`) and run it using the command:

ansible-playbook nginx-podman.yml
```

## Try llama_cpp platform on your favourite OS

- **llama.cpp:** Fast, open-source C/C++ library for running Llama and similar LLMs locally on CPUs or lightweight hardware, supporting quantized models and cross-platform use.
- **lama-cpp-python:** Python bindings for llama.cpp, making it easy to use llama.cpp’s efficient local inference from Python code and integrate with Python ML workflows.

###  for llama_cpp you have to download the models your own
```bash
To get the Quantized GGUF models / example-s:
https://huggingface.co/QuantFactory/Meta-Llama-3-8B-Instruct-GGUF/resolve/main/Meta-Llama-3-8B-Instruct.Q4_K_M.ggu
https://huggingface.co/mradermacher/Llama-4-Scout-17B-6E-Instruct-i1-GGUF/resolve/main/Llama-4-Scout-17B-6E-Instruct.i1-Q4_K_S.gguf
```

## If you are using llama3 or earlier models - pip install
```python
pip install llama-cpp-python
```
### If you use llama4 you need to patch and recompile

additionally if You are on Windows 11:

```powershell
Ensure Visual Studio Build Tools installed with the below options:
MSVC v143 - VS 2022 C++ x64/x86 build tools
C++ CMake tools for Windows
Windows 10 SDK (not 11, be careful)
```
<img width="1246" alt="image" src="https://github.com/user-attachments/assets/d4eef791-025e-4af7-b359-4e1d1c727d7a" />

<img width="1247" alt="image" src="https://github.com/user-attachments/assets/a63b220d-1547-4372-95d4-ee1d23e0bb1f" />

Start the patched version pip package compilation and install:

```python
pip install --no-cache-dir --force-reinstall llama-cpp-python --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cu121/
```

You should see after the latest version compiled and installed:
```shell
pip show llama-cpp-python
Name: llama_cpp_python
Version: 0.3.9
Summary: Python bindings for the llama.cpp library
Home-page: https://github.com/abetlen/llama-cpp-python
```
You good to go and test:

```yaml
python llama_cpp-llama4-17b-gguf.py

Enter your prompt (or type 'exit' to quit):
> please generate an ansible snippet to automate to install an nginx podman container and expose port 443 to the service
Response ready in 59.9 seconds.

.
## To answer your question, here's an Ansible snippet to automate the installation of an Nginx Podman container and expose port 443 to the service:

---
- name: Install and configure Nginx Podman container
```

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
