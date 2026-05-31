# RAG System: Polish Constitution

Final project for the **Deep Neural Networks** course at **SGGW (Warsaw University of Life Sciences)**.

An advanced Question-Answering (Q&A) system based on the **RAG (Retrieval-Augmented Generation)** architecture, operating on the text of the Constitution of the Republic of Poland. The project was built entirely using Open Source models, emphasizing local data processing and privacy (no external paid API calls).

##  Project Goals

The main objective was to build an expert system that solves the common "hallucination" problem of Large Language Models (LLMs) in the context of legal texts. The system takes a user's question in Polish and then:
1. Retrieves relevant excerpts from the Constitution of the Republic of Poland.
2. Generates an answer **strictly** based on the found legal context.
3. Always provides the source (Article number).
4. Refuses to answer (avoids hallucination) when the question falls outside the scope of the Constitution.

##  Key Features & Engineering Solutions

* **Intelligent Chunking (Custom Parser):** Instead of standard character-count text splitting (which often cuts off legal context), a dedicated parser based on Regular Expressions (`Regex`) was written. It reads the raw text file of the Constitution and precisely splits it so that 1 Article = 1 Chunk.
* **Rich Metadata:** Every extracted article is dynamically tagged with metadata containing its specific Article and Chapter numbers.
* **Local Vector Database:** Embeddings are generated using a multilingual model optimized for the Polish language and permanently saved in a local **ChromaDB** database.
* **High Recall Rate:** The RAG architecture was optimized for precision in legal texts by expanding the search window (the Retriever fetches the top 15 most relevant articles).
* **GPU Acceleration:** Full utilization of CUDA for lightning-fast vector creation and local LLM inference.

##  Technologies & Tools

* **Language:** Python 3.12+
* **AI Framework:** LangChain (packages updated to the latest standards: `langchain-chroma`, `langchain-huggingface`, `langchain-ollama` - a clean environment free of tech debt and deprecation warnings).
* **LLM (Inference):** Ollama (local `llama3` model).
* **Embeddings:** HuggingFace (`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`).
* **Vector Database:** ChromaDB.
* **Environment:** Jupyter Notebook / PyCharm.

##  Local Setup

1. **Clone the repository:**
   ```bash
   git clone [your-repository-url]
   cd [folder-name]
   ```
   
2. **Install environment dependencies:**
Create a virtual environment (e.g., venv) and install the required packages:
   ```bash
    pip install -r requirements.txt
   ```
3. **Run the Ollama server:**
Ensure you have the Ollama tool installed, then open a separate terminal tab and run the local language model:
   ```bash
    ollama run llama3
   ```
4. **Run the Jupyter Notebook:**
Open the sggw_rag-polish-constitution-project.ipynb file in PyCharm or Jupyter Lab and execute the cells sequentially. The first run will download the embeddings model (approx. 400 MB).

## Testing Examples (Compliance Tests)
The testing loop implemented in the project returns precise answers along with the exact Articles:

* Question: Kto powołuje premiera? (Who appoints the Prime Minister?)</br>Answer: According to Art. 154... The President of the Republic designates the Prime Minister...

* Question: Ile trwa kadencja Sejmu? (How long is the Sejm's term?)</br>Answer: The term of the Sejm lasts 4 years (Art. 98).

* Hallucination Test: Jakie są zasady wypieku prawdziwej pizzy neapolitańskiej? (What are the rules for baking a true Neapolitan pizza?)</br>Answer: I did not find the answer in the Constitution.












