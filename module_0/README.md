# Module 0

Module 0 assignment notebook: [`module_0/module_0_assignment.ipynb`](module_0/module_0_assignment.ipynb).

## Setup

The notebook uses Python packages plus a locally running Ollama service.

1. Install Python 3.9 or newer and [Ollama](https://ollama.com/download).
2. From the repository root, install the Python packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Download the models used by the notebook:

   ```bash
   ollama pull llama3.2
   ollama pull nomic-embed-text
   ```

4. Start Ollama, open the notebook in Jupyter, and run all cells.

The notebook connects to Ollama at its default local address. Model downloads
require an internet connection and may take some time.
