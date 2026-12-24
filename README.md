# Hi, I’m Abhilash Pramanik 👋

I’m a Computer Science and Engineering student at **KIIT University** in Bhubaneswar, India. I build AI applications in Python, with a focus on natural language processing and search.

One question drives my work on educational tools: **How can a student check an AI-generated answer against the original lecture?**

[LinkedIn](https://www.linkedin.com/in/abhilash-pramanik-4b6642364) · [All repositories](https://github.com/abhilashpramanik8-stack?tab=repositories)

## Featured projects

### [EduRAG](https://github.com/abhilashpramanik8-stack/EduRAG) · A local AI teaching assistant

Ask a question about a course and get an answer alongside timestamped lecture excerpts. Each source card shows the video title and similarity score so students can find the relevant explanation and check it themselves.

- **Retrieval:** I use BGE-M3 to embed each question and NumPy to find the five closest transcript excerpts by cosine similarity. Reusing stored embeddings means the app only needs to embed the new question.
- **Generation:** A FastAPI backend sends those excerpts to DeepSeek-R1 (8B), running locally through Ollama.
- **Interface:** I built the chat and expandable source cards with HTML, CSS, and JavaScript.

### [SwachLens](https://github.com/abhilashpramanik8-stack/SwachLens) · Campus cleanup reporting

When several students report the same pile of waste, campus staff need a way to coordinate the cleanup. SwachLens classifies waste and groups duplicate reports. I worked on the mobile app, backend API, and dashboard where administrators assign crews and track issues through resolution.

**Built with** React Native, Expo, Node.js, Express, and NVIDIA Vision.

## What I’m exploring

- **Multimodal sentiment analysis** — combining text features from RoBERTa with image features from CLIP using cross-attention.
- **Deep learning fundamentals** — comparing how activation functions and weight initialization affect training in Keras.

## Tools I use

| Area | Technologies |
| --- | --- |
| Languages | Python, Java, C, SQL, JavaScript |
| Data and machine learning | NumPy, pandas, scikit-learn, Keras |
| APIs and local models | FastAPI, Flask, Ollama |
| Development | Git, GitHub, VS Code, JupyterLab |

If you’re working on educational AI, semantic search, or multimodal learning, I’d love to [connect on LinkedIn](https://www.linkedin.com/in/abhilash-pramanik-4b6642364).
