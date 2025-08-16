# 1

### **⏰ Hour 1-2: Chroma Basics & Setup**
**Goal**: Install Chroma, load data, run first query.  
1. **Install**:  
   ```bash
   pip install chromadb sentence-transformers
   ```
2. **Create your first DB**:  
   ```python
   import chromadb
   client = chromadb.Client()  # In-memory DB
   collection = client.create_collection("hackathon_data")
   ```
3. **Add data & query**:  
   ```python
   # Add documents
   collection.add(
       ids=["1", "2"],
       documents=["Chroma is a vector database", "Hackathons are 48-hour coding sprints"],
   )
   # Search
   results = collection.query(query_texts=["What is Chroma?"], n_results=1)
   print(results["documents"][0])  # Output: ["Chroma is a vector database"]
   ```

---

### **⏰ Hour 3-4: Embeddings & Real Data**
**Goal**: Use embeddings for semantic search.  
1. **Load a real dataset** (e.g., Wikipedia snippets, PDFs, or mock JSON):  
   ```python
   documents = [
       "Python is a programming language",
       "Mars is the fourth planet from the Sun",
       "Tesla manufactures electric vehicles"
   ]
   ```
2. **Generate embeddings**:  
   ```python
   from sentence_transformers import SentenceTransformer
   model = SentenceTransformer("all-MiniLM-L6-v2")  # Free embedding model
   embeddings = model.encode(documents).tolist()
   ```
3. **Add embeddings to Chroma**:  
   ```python
   collection.add(ids=[str(i) for i in range(len(documents))], 
                  embeddings=embeddings, 
                  documents=documents)
   ```

---

### **⏰ Hour 5-6: LangChain RAG (AI-Powered Search)**
**Goal**: Build a question-answering bot.  
1. **Install LangChain**:  
   ```bash
   pip install langchain
   ```
2. **Create a RAG pipeline**:  
   ```python
   from langchain.vectorstores import Chroma
   from langchain.embeddings import SentenceTransformerEmbeddings

   # Initialize Chroma with LangChain
   vectorstore = Chroma.from_texts(
       documents, 
       embedding=SentenceTransformerEmbeddings(model_name="all-MiniLM-L6-v2")
   )
   # Search
   results = vectorstore.similarity_search("What is Python?", k=1)
   print(results[0].page_content)  # Output: "Python is a programming language"
   ```

---

### **⏰ Hour 7-8: Deploy a Live Demo**
**Goal**: Build a FastAPI/Gradio UI.  
1. **FastAPI (REST API)**:  
   ```python
   from fastapi import FastAPI
   app = FastAPI()

   @app.get("/search")
   def search(query: str):
       results = collection.query(query_texts=[query], n_results=2)
       return {"results": results["documents"]}
   ```
   Run: `uvicorn app:app --reload` → Visit `http://localhost:8000/search?query=Python`  

2. **Gradio (UI for normies)**:  
   ```python
   import gradio as gr
   def chroma_search(query):
       results = collection.query(query_texts=[query], n_results=2)
       return results["documents"][0]
   gr.Interface(fn=chroma_search, inputs="text", outputs="text").launch()
   ```

---

### **🚨 Emergency Hackathon Kit**  
- **Stuck?** Use these shortcuts:  
  - **No data?** Mock data:  
    ```python
    documents = [f"Sample text {i}" for i in range(10)]
    ```
  - **Slow?** Pre-compute embeddings.  
  - **Demo crashing?** Use Gradio (easiest).  

---

### **🎯 Final Deliverable Checklist**  
1. Chroma DB with loaded data.  
2. Semantic search working.  
3. LangChain RAG pipeline.  
4. Live demo (API or UI).  

---
# 2


### **⏰ Hour 1-2: Advanced Chroma Operations**  
**Goal**: Master metadata, filtering, and hybrid search.  
1. **Add Metadata for Filtering**  
   ```python
   collection.add(
       ids=["1", "2"],
       documents=["Python is versatile", "Mars has two moons"],
       metadatas=[{"category": "programming"}, {"category": "astronomy"}]
   )
   ```
2. **Query with Metadata Filters**  
   ```python
   results = collection.query(
       query_texts=["Tell me about Python"],
       where={"category": "programming"}  # Filters results
   )
   ```
3. **Hybrid Search (Keyword + Vector)**  
   ```python
   # Requires manual keyword scoring (Chroma doesn’t support this natively yet)
   keyword_match = [doc for doc in documents if "Python" in doc]
   vector_results = collection.query(query_texts=["Python"], n_results=2)
   combined_results = keyword_match + vector_results["documents"]
   ```

---

### **⏰ Hour 3-4: Performance Optimization**  
**Goal**: Speed up queries and reduce memory usage.  
1. **Pre-Compute Embeddings** (Save CPU during hackathons)  
   ```python
   embeddings = model.encode(documents).tolist()  # Do this ONCE
   collection.add(ids=ids, embeddings=embeddings, documents=documents)
   ```
2. **Batch Processing for Large Data**  
   ```python
   batch_size = 100
   for i in range(0, len(documents), batch_size):
       collection.add(
           ids=ids[i:i+batch_size],
           documents=documents[i:i+batch_size],
           embeddings=embeddings[i:i+batch_size]
       )
   ```
3. **Use `PersistentClient` for Disk Storage**  
   ```python
   client = chromadb.PersistentClient(path="/path/to/db")  # Saves memory
   ```

---

### **⏰ Hour 5-6: Integrate with Advanced RAG**  
**Goal**: Build a **citation-worthy** RAG system.  
1. **Add Document Chunking** (For PDFs/Articles)  
   ```python
   from langchain.text_splitter import RecursiveCharacterTextSplitter
   splitter = RecursiveCharacterTextSplitter(chunk_size=500)
   chunks = splitter.split_text(long_document)
   ```
2. **Add Source Citations**  
   ```python
   collection.add(
       documents=chunks,
       metadatas=[{"source": "NASA_article.pdf"}] * len(chunks)
   )
   ```
3. **Query with Source References**  
   ```python
   results = collection.query(query_texts=["Mars moons"], n_results=2)
   print(results["documents"][0], results["metadatas"][0]["source"])
   ```

---

### **⏰ Hour 7-8: Deployment & Scaling**  
**Goal**: Deploy Chroma for production-like environments.  
1. **FastAPI with Caching** (For speed)  
   ```python
   from fastapi import FastAPI
   from fastapi_cache import FastAPICache
   app = FastAPI()
   FastAPICache.init()  # Cache repeated queries
   ```
2. **Dockerize Chroma** (For portability)  
   ```dockerfile
   FROM python:3.9
   RUN pip install chromadb sentence-transformers fastapi uvicorn
   COPY app.py /app.py
   CMD ["uvicorn", "app:app", "--host", "0.0.0.0"]
   ```
3. **Load Test with Locust** (Simulate users)  
   ```python
   from locust import HttpUser, task
   class ChromaUser(HttpUser):
       @task
       def query(self):
           self.client.get("/search?query=Python")
   ```

---

### **🚀 Post-Grind Project Ideas**  
1. **Research Paper Q&A** – Chroma + arXiv PDFs.  
2. **Legal Document Search** – Metadata filtering by case law.  
3. **AI-Powered Customer Support** – Chroma + LLM for instant replies.  

---
# 3

### **🚀 Hour 1-2: Chroma + Advanced RAG (Retrieval-Augmented Generation)**  
**Goal**: Build a **citation-aware** Q&A system with sources.  

1. **Chunk & Embed PDFs**  
   ```python
   from langchain.document_loaders import PyPDFLoader
   from langchain.text_splitter import RecursiveCharacterTextSplitter

   loader = PyPDFLoader("research.pdf")
   pages = loader.load()
   splitter = RecursiveCharacterTextSplitter(chunk_size=500)
   chunks = splitter.split_documents(pages)
   ```

2. **Store with Metadata**  
   ```python
   collection.add(
       ids=[f"doc_{i}" for i in range(len(chunks))],
       documents=[chunk.page_content for chunk in chunks],
       metadatas=[{"source": chunk.metadata["page"]} for chunk in chunks]
   )
   ```

3. **Query with Source Attribution**  
   ```python
   results = collection.query(
       query_texts=["What is the conclusion?"],
       n_results=3,
       include=["documents", "metadatas"]
   )
   for doc, meta in zip(results["documents"], results["metadatas"]):
       print(f"Source (Page {meta['source']}): {doc}")
   ```

---

### **🔥 Hour 3-4: Hybrid Search (Keyword + Vector)**  
**Goal**: Combine BM25 (keyword) + vector search for better recall.  

1. **Add BM25 with `rank_bm25`**  
   ```python
   !pip install rank_bm25
   from rank_bm25 import BM25Okapi

   corpus = [doc["documents"] for doc in collection.get()["documents"]]
   bm25 = BM25Okapi(corpus)
   ```

2. **Fusion Search**  
   ```python
   def hybrid_search(query, alpha=0.5):
       # Vector search
       vector_results = collection.query(query_texts=[query], n_results=10)
       vector_docs = vector_results["documents"]
       
       # Keyword search
       keyword_scores = bm25.get_scores(query.split())
       keyword_docs = [corpus[i] for i in np.argsort(keyword_scores)[-10:]]
       
       # Fuse results
       combined = list(set(vector_docs + keyword_docs))
       return combined[:5]
   ```

---

### **⚡ Hour 5-6: Optimize for Scale**  
**Goal**: Handle 100K+ vectors efficiently.  

1. **Quantize Embeddings (Reduce Size)**  
   ```python
   embeddings = np.array(embeddings).astype(np.float16)  # 50% smaller
   ```

2. **Use HNSW Index (Faster Search)**  
   ```python
   collection = client.create_collection(
       "scalable_db",
       metadata={"hnsw:space": "cosine"}  # Optimizes for speed
   )
   ```

3. **Benchmark Queries**  
   ```python
   import time
   start = time.time()
   collection.query(query_texts=["performance test"], n_results=5)
   print(f"Query took {time.time() - start:.2f}s")
   ```

---

### **💻 Hour 7-8: Deploy as a Microservice**  
**Goal**: Ship a scalable Chroma API with Docker.  

1. **FastAPI + Caching**  
   ```python
   from fastapi import FastAPI
   from fastapi_cache import FastAPICache
   from fastapi_cache.backends.redis import RedisBackend

   app = FastAPI()
   FastAPICache.init(RedisBackend("redis://localhost"))
   ```

2. **Dockerfile**  
   ```dockerfile
   FROM python:3.9
   RUN pip install chromadb fastapi uvicorn redis
   COPY app.py /app.py
   CMD ["uvicorn", "app:app", "--host", "0.0.0.0"]
   ```

3. **Load Test**  
   ```bash
   locust -f load_test.py  # Simulate 1000 users
   ```

---

### **🎯 Final Challenge (Test Your Skills)**  
**Task**: Build a **legal document analyzer** where:  
- Users ask questions like _"What’s the penalty for X?"_  
- Chroma retrieves **exact law clauses + section numbers**.  
- Deploy as a Gradio app with caching.  

---
# 4

Here's your **final 6-8 hour mastery sprint**—focused on **cutting-edge Chroma techniques, troubleshooting, and real-world deployment**. You'll graduate from "intermediate" to "I can build production-ready AI search systems."  

---

### **🚀 Hour 1-2: Chroma + Multimodal Search (Images + Text)**  
**Goal**: Search images using text queries (CLIP embeddings).  

1. **Install CLIP**  
   ```bash
   pip install git+https://github.com/openai/CLIP.git torchvision
   ```

2. **Embed Images**  
   ```python
   import clip
   import torch
   from PIL import Image

   device = "cuda" if torch.cuda.is_available() else "cpu"
   model, preprocess = clip.load("ViT-B/32", device=device)

   image = preprocess(Image.open("cat.jpg")).unsqueeze(0).to(device)
   image_embedding = model.encode_image(image).tolist()[0]  # Vector for Chroma
   ```

3. **Store in Chroma**  
   ```python
   collection.add(
       ids=["img_1"],
       embeddings=[image_embedding],
       metadatas=[{"type": "photo", "description": "A cute cat"}]
   )
   ```

4. **Text-to-Image Search**  
   ```python
   text_query = "happy animal"
   text_embedding = model.encode_text(clip.tokenize(text_query).to(device)).tolist()[0]
   results = collection.query(query_embeddings=[text_embedding], n_results=1)
   print(results["metadatas"])  # Returns matching image metadata
   ```

---

### **🔥 Hour 3-4: Chroma Clustering (Unsupervised Learning)**  
**Goal**: Group similar documents without labels using K-Means.  

1. **Get All Embeddings**  
   ```python
   all_embeddings = np.array(collection.get()["embeddings"])
   ```

2. **Cluster with Scikit-Learn**  
   ```python
   from sklearn.cluster import KMeans
   kmeans = KMeans(n_clusters=3).fit(all_embeddings)
   cluster_labels = kmeans.labels_  # Add these to Chroma metadata
   ```

3. **Visualize with UMAP**  
   ```python
   !pip install umap-learn matplotlib
   import umap
   reducer = umap.UMAP()
   umap_embeddings = reducer.fit_transform(all_embeddings)
   plt.scatter(umap_embeddings[:,0], umap_embeddings[:,1], c=cluster_labels)
   plt.savefig("clusters.png")  # Show this in your hackathon demo!
   ```

---

### **⚡ Hour 5-6: Chroma + GraphQL (Advanced API)**  
**Goal**: Expose Chroma via GraphQL for flexible queries.  

1. **Setup Strawberry (GraphQL lib)**  
   ```bash
   pip install strawberry-graphql uvicorn
   ```

2. **Define Schema**  
   ```python
   import strawberry
   @strawberry.type
   class Document:
       id: str
       text: str
       score: float

   @strawberry.type
   class Query:
       @strawberry.field
       def search(self, query: str, limit: int = 5) -> List[Document]:
           results = collection.query(query_texts=[query], n_results=limit)
           return [Document(id=id, text=doc, score=score) 
                   for id, doc, score in zip(results["ids"][0], results["documents"][0], results["distances"][0])]
   ```

3. **Run Server**  
   ```python
   schema = strawberry.Schema(Query)
   app = strawberry.fastapi.GraphQL(schema)
   # Run: uvicorn app:app --reload
   ```
   Query via:  
   ```graphql
   { search(query: "AI", limit: 3) { id text score } }
   ```

---

### **💻 Hour 7-8: Fault Tolerance & Monitoring**  
**Goal**: Make Chroma production-robust.  

1. **Add Error Handling**  
   ```python
   from tenacity import retry, stop_after_attempt
   @retry(stop=stop_after_attempt(3))
   def safe_query(query):
       try:
           return collection.query(query_texts=[query])
       except Exception as e:
           print(f"Failed: {e}")
           raise
   ```

2. **Logging with Prometheus**  
   ```python
   from prometheus_client import start_http_server, Counter
   REQUEST_COUNT = Counter("chroma_queries", "Total search requests")
   @app.get("/search")
   def search(query: str):
       REQUEST_COUNT.inc()
       return safe_query(query)
   # Run: start_http_server(8000)  # Metrics at http://localhost:8000
   ```

3. **Backup Chroma DB**  
   ```python
   import shutil
   shutil.copytree("/path/to/chroma_db", "/backup/chroma_db")
   ```

---

### **🎯 Final Boss Challenge**  
**Task**: Build a **Twitter Thread Search Engine** where:  
- Users search tweets by *semantic meaning* (not just keywords).  
- Show *cluster visualization* of trending topics.  
- Deploy with GraphQL + Prometheus monitoring.  

---
# Final 

Here are **two elite-tier ChromaDB projects** that will push you to **true expert-level mastery**—combining advanced techniques with real-world deployment:

---

### 🏆 **Project 1: "Supreme Court RAG Clerk"**  
**Concept**: A chatbot that answers legal questions using **SCOTUS case transcripts** (like a next-gen Westlaw).  

#### **Tech Stack**  
- ChromaDB (with **metadata filtering** by case/year/judge)  
- LangChain (**multi-retriever** for clauses + summaries)  
- FastAPI + Next.js (web UI)  
- **Hybrid search** (BM25 + vector fusion)  

#### **Advanced Features**  
1. **Auto-citation**  
   ```python
   results = collection.query(
       query_texts=["What did Justice Sotomayor say about free speech?"],
       where={"judge": "Sotomayor"},
       include=["metadatas", "documents"]
   )
   print(f"{results['documents'][0]} -- {results['metadatas'][0]['case_id']}")
   ```
   Output:  
   `"Speech protections must balance..." -- 22-1234_Dobbs_v_Jackson`

2. **Clause Chaining**  
   - Use Chroma to retrieve **related clauses** from cited precedents.  

#### **Dataset**  
- Scrape [SCOTUS opinions](https://www.supremecourt.gov/opinions/) or use the [Cornell LII corpus](https://www.law.cornell.edu/).  

---

### 🏆 **Project 2: "TikTok for Research Papers"**  
**Concept**: A **TikTok-style swipe interface** where:  
- Users swipe through **arXiv paper summaries**.  
- Chroma powers **"More like this"** recommendations.  

#### **Tech Stack**  
- ChromaDB (**multi-modal** embeddings: text + LaTeX formulas)  
- CLIP model for **equation-to-text search**  
- Gradio (UI) + Hugging Face Spaces (deployment)  

#### **Advanced Features**  
1. **Formula Search**  
   ```python
   # Embed LaTeX equations using CLIP
   latex_embedding = model.encode_image(preprocess(latex_to_png("E=mc^2")))
   collection.add(ids=["eq_1"], embeddings=[latex_embedding])
   ```

2. **Personalized Feed**  
   ```python
   user_history_embedding = average_embeddings([paper1_vec, paper2_vec])
   recommended = collection.query(query_embeddings=[user_history_embedding])
   ```

#### **Dataset**  
- arXiv CS papers (use `arxiv-py` to fetch).  

---

### **Why These Projects?**  
1. **Forces you to master**:  
   - Chroma’s **metadata filtering** at scale.  
   - **Multi-retrieval** patterns (hybrid, multi-modal).  
   - **Productionizing** with caching/monitoring.  

2. **Proves you’re expert-level**:  
   - Recruiters *notice* projects with **legal/STEM complexity**.  
   - Demonstrates **full-stack AI** skills (not just Jupyter notebooks).  

---