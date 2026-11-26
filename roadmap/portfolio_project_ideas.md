# Project 1: Intelligent document retrieval system

Build a RAG application with multiple retrieval strategies, reranking, adaptive retrieval decisions, and an evaluation framework.

Technologies: Python, FastAPI, PostgreSQL, vector database, LLM APIs, Docker.


# Project 2: Industrial monitoring application
Develop a C++ application that collects simulated sensor data, processes it, and exposes real-time monitoring capabilities.

Technologies: C++20, CMake, Linux, MQTT, Docker, CI/CD.

# Project 3: Cloud-native microservices system

Develop a backend with multiple services, automated testing, deployment pipelines, monitoring, and authentication.

Technologies: Python or C++, Docker, Kubernetes, GitLab CI/CD, AWS/Azure.

# Questions: - How can I do all of this at the same time? Especially if I have other preoccupations?

-  **Be aware:** You know you want to constantly track what the market needs and what will be most relevant in 5 years. You want to always have that awareness of the market and the industry
-  **Be intentional:** Choose what you want to focus on(major) and what other surrounding area you want to have an idea about(minor).
-  **Be strategic:** Create a learning plan(portfolio project, open-source contributions etc..). Choose a personal (end-to-end) portfolio project you are excited about building.
-  **Be consistent:** Choose how much time you are willing to allocate for this pursuit and stick to it.
- **Optimize for employability:** Every project should demonstrate skills that employers actually need. Don't build projects just to add technologies to your CV.
- Is it advise-worthy to work on projects from different domains that dont have much to do with each other? That is a dispersion of your effort, or not?
  - Learn things as you need them. Do not pick randomly.
- Do these projects not require having the right material? Some server? Some premium subscriptions? Access to a big database? How can I find these resources to build my own projects?
  # **3. Do these projects require expensive equipment, servers, subscriptions or large databases?**

This is an excellent question because people sometimes present software projects as if you need access to expensive infrastructure to build something meaningful.

**The good news: you can build all three projects with an ordinary laptop, free software, publicly available datasets and free-tier services.**

You should not spend money on infrastructure before you actually need it.

Let's break this down.

## **A. What equipment do you actually need?**

[Best Mac Settings for Developers in 2026 (Apple Silicon): Speed, Stability, and Focus](https://images.openai.com/static-rsc-4/Jlyam-zp6QuTbLbJlv9lCmFIZkJZFbxoIJFKKSLn364smRf222P51yx0CuOQiKoc5rcMpX2ri3QQL6AIxLCYOxKgQc9RKOHO3JfRaXlEtctDz72HHKKGGMPAXFp5687-U8_rI4BuHtVBH74r19lc98CNdk5-PeXJ82QTK057aqI?purpose=inline)

**Your existing computer**

For C++, Python, databases, Docker and most backend development, a conventional development laptop is sufficient.

[ADATA SE880 - USB Type-C External SSD in Grey - 500 GB - Clove Technology](https://images.openai.com/static-rsc-4/2Nzqdb_17UG-4_gs7gvrxaNA7Ata74DqtFEcJcm7FGucj0CAUgXa7t6WKvDlPIPiGC4dv74Nwj1djHswV-k1D2Pd4zUNVeUf6tcQkvx9KCIEX66f4iL0m8pqpI_cFrs6glvU_puZ7mvU_7uMQQ2NRu-9N-oZePP9QdFvzDxVEZ4?purpose=inline)

**Optional external storage**

Useful for larger datasets, experiments and backups, but not essential initially.

[Graphics Cards for Professional Desktop Workstations | NVIDIA](https://images.openai.com/static-rsc-4/NpPakLCFgU5dw-TA2wsKuUfTmuBZx8O9zUA0s-lLV2giPYUDIcDUEK4ByqgbGMIYz77kE_WJA_MTB_47HONSYgtbhztcI1N6oqS42EZQ2N7nk2KZNIP6cGmTTQ1fVMg-ZnopOhwV2JwgGzM12ZPeiTTr2StPhs1HAs5Y7Iz4G7M?purpose=inline)

**Dedicated GPU**

Not necessary for ordinary RAG development, API-based LLM applications or small-scale reinforcement learning experiments.

A dedicated GPU becomes useful when you want to train or fine-tune larger models locally.

You can initially use pretrained models, smaller models or hosted inference APIs.

## **B. Where can you find the software and infrastructure?**

Here is a practical list of resources I would start with.

### **1. Development tools**

[precis0x (@precisox) on X](https://images.openai.com/static-rsc-4/6UGebdew9WxthPsgkQBRJ_JmTfWW_y7agnczvltWrIQT3Fya6scbDbI6iPx5bLk5AYaAZn6vZ0m2arJ8MWgkkjeh-UTDFj7T_xmY-oHzvDmme3uha0Wp-xi3VPGSmRx9jEKG5QFBxu5oc1sgdei7nH2rGCbyU3I1ifuv0lVXmu0?purpose=inline)

**Visual Studio Code**

Free

Your general-purpose development environment.

[Official website](https://code.visualstudio.com/?utm_source=chatgpt.com)

[GitLab](https://images.openai.com/static-rsc-4/j_HghRJqmoKkmy6mz6gSbJWKB91doohy46nJovQwpIiHjGsZqg6MYxelR3L1FH5cDor2-VP2sKg6IJQqia88hBjVTM7gxJUWEqmmNjxo_S5x6iOC20GudNk75viUckqQSmrF5ga3MskZGc6XGmKwztUnW9MvduT2QhFn1xNUgnE?purpose=inline)

**GitLab**

Free tier available

Source control, repositories, issue tracking and CI/CD.

[Official website](https://gitlab.com/?utm_source=chatgpt.com)

[Learn How to Develop, Deploy, and Run Your Application with Docker | by Neeraj Kushwaha | Medium](https://images.openai.com/static-rsc-4/vpeCahKUt8HLTzNJcfyZuraqvPe4DYkQcZ6H_bYFxktcjGE9IzKNCy_2wzufjFg1CV4gCPUSKqyNqOP1LsjwqsGi_Ptm9bXovNu4KVQgDh00UrSckl0PXpeQz3Fy185kJss3Wgjsqi7965WWyoiWi3LAsk2u_qRKHUOJ4rIUl0s?purpose=inline)

**Docker**

Free options available

Package your applications and dependencies into containers.

[Official website](https://www.docker.com/?utm_source=chatgpt.com)

[File:CMake logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/xUEqZe4gQMrwn_1uC0RB5GYc2TBCGT1hec1nqG4hnTApAVKUygI8LTxFXCrdCAYRvVtjRKgCRQ0UfK7dJOtH0NSpEQw5sMlqkkyRMrRkXNTo5FatXAW8MV9m0Zd1nh5ykD-pF6PJE0B7nPRRr9Vhg9KF-nMQwDi1OAfnC18D94o?purpose=inline)

**CMake**

Free and open source

Build system for your C++ projects.

[Official website](https://cmake.org/?utm_source=chatgpt.com)

[Testing with Go and PostgreSQL: ephemeral DBs (2024) - Michael Stapelberg](https://images.openai.com/static-rsc-4/020dIPNvTO35mCwnGysHl1CUVe1zwuUkwAL_tmxIJ9dYdNivpz_64P9oMx1aTwegA3sWkwBBw2-WVTb70KPLaJczWI4_JHku4_fwNWSwLRG5biF8KvTaYWx2CGYHSv6nVRKRO45LO01enVXfFi4J9lauFUPN1IlBr7pp3HyB8ww?purpose=inline)

**PostgreSQL**

Free and open source

Relational database for your applications.

[Official website](https://www.postgresql.org/?utm_source=chatgpt.com)

You can install all these tools locally. You don't need a remote server to start.

### **2. Where can you get databases and datasets?**

This is particularly important for your AI and retrieval projects.

You don't need to purchase access to a huge database.

There are several excellent public resources:

[Loading a Dataset — datasets 1.11.0 documentation](https://images.openai.com/static-rsc-4/KPg3Iueompyl7dsVs-mim6HlFwr4Etu9tWb__Z_5gObeEs-j5tQ-tz6bGqhtURFhY9pV1qTc0vKwJhcE1W3kP_Lkugq-2stUJRDRfjGOoKCIQWUZ2pskFnsLNmFeX6q02Oayf6AYtTHW0V4r_JgZEH1_T6q1kGEoaqxsCkQdBZE?purpose=inline)

**Hugging Face Datasets**

My first recommendation

Public datasets for NLP, machine learning, question answering and information retrieval.

[Explore datasets](https://huggingface.co/datasets?utm_source=chatgpt.com)

[How can I use the Kaggle API for my projects?](https://images.openai.com/static-rsc-4/BoQWLkq3MFN6VMTIIgSpnrocjDgLEWRi0sJSW7p42pFMPgRZDbyYR-eLZzWdw2hJL7UhMhjNNPT8An7lIHBAKq8SgMHQKs3xQKSLWwxmFLTY5WCVuMrjSJPc3Nw4QhYxHOewxn63T0xvNZWs3QP8K51YxvJOY-4cJYh-HIPkq9E?purpose=inline)

**Kaggle**

Public datasets, notebooks and competitions.

[Explore datasets](https://www.kaggle.com/datasets?utm_source=chatgpt.com)

[GitHub - beir-cellar/beir: A Heterogeneous Benchmark for Information Retrieval. Easy to use, evaluate your models across 15+ diverse IR datasets. · GitHub](https://images.openai.com/static-rsc-4/2nfl3o_qcDnVldAHTebFpWvhd24JnvOadpbyILUxgsZo7tSiFndxfm8rDOgaSZzx0-2FevoEmW5gxIP4tDJBSv3X_34eousdPXsVzEb6yrxncKcSgSBQeV0PF0u3LMBX8fRao2vYvtR2w9n6ZA6XYORrPSzL4DCa5m1JIGUGzlM?purpose=inline)

**BEIR Benchmark**

Particularly interesting for your research: datasets and evaluation benchmarks for information retrieval systems.

[Explore BEIR](https://github.com/beir-cellar/beir?utm_source=chatgpt.com)

[Wikipedia Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/DlOddY-EH56Kni_X44SQERLrw_5D3r6JREyIdy5hocRDJLMRJHzq6nqKjh2XozSQKZJmNtiivopgVt0tnfFQ15nqisn9QAEvTHdlium-uBlZwL8x2stmLmG01bpuiRyqp16iiu-kPXjOKRGuUFCuXqspZXz3a5zI7ubr0HSEXtI?purpose=inline)

**Wikipedia**

Public knowledge content that can be downloaded or accessed through its APIs, subject to its licensing and usage requirements.

[API documentation](https://www.mediawiki.org/wiki/API:Main_page?utm_source=chatgpt.com)

For your retrieval system, I would begin with a small subset of BEIR or a suitable Hugging Face dataset.

You could start with a few thousand documents rather than millions.

This is enough to demonstrate:

- Document ingestion.
- Text preprocessing.
- Embedding generation.
- Vector indexing.
- Retrieval.
- Reranking.
- Evaluation.
- Cost and latency measurements.

A small, properly evaluated dataset is much more valuable than a huge dataset with poorly designed experiments.

### **3. Do you need to rent a server?**

Not initially.

You have three options:

[Ubuntu vs Fedora vs Debian vs Arch: Best Linux Distro for Developers (2026)](https://images.openai.com/static-rsc-4/j8QCNMABCkLoxL2rFxXwf4h_fm599K0tsKny1U1qxZ7pF6PZBks9vOogSw39cmEG75KyFtytLjv_THZ9DldIlr3QOP1CmD_ATihtaUbh_uZjbYEiJApsBOvOP-EHwIHoumIj9-9mulkVKj8VQzT8-5Br1Se8NElWAtkBBJ_s5PA?purpose=inline)

**Option 1: Run everything locally**

Recommended starting point

Run your application, database, vector store and backend on your own computer.

Cost: €0 in additional hosting fees.

[Dell Delivers Automation to Make IT Simplicity a Reality | Dell](https://images.openai.com/static-rsc-4/Xg8gyyCh-Vbj9chnR3MBYA-W4DfujcuNG8BIgbZ6-yvLJPf7O8DZYNVIgRlVO7xZ7PyN5In1N5k0sYjj-1KUn26l70VNm-qAK_Gx3lhlPrR6MM3nj9-sM3vvMT7WzpeIKIbsXeEveckmuwaOUiquNTEupNAsZ9MaEDdS3y1FD1c?purpose=inline)

**Option 2: Use cloud free tiers**

Useful when you want to demonstrate deployment and remote access.

Examples: AWS, Microsoft Azure and Google Cloud.

Be careful: free allowances have limits, and some services can incur charges.

[Supabase Reports and Metrics](https://images.openai.com/static-rsc-4/Aka8RfPFB_TvawEhRIW8q2cJ75vWT8OG5pVsJVFbUKIv1JMyuQxcTlGkB_iGM3Gw7zj3_ENYuBYNKN4bsi5i_gHruf-RqHYs54vDjXAq0n6s6CGACnEDMaubBRUT6R8Da8PjeJWJ_1b-BeqyZRTFa9ADVIUQl9RjzDtM8wn-BuY?purpose=inline)

**Option 3: Managed backend services**

Services such as Supabase and Neon offer hosted PostgreSQL options with free allowances.

[Supabase pricing](https://supabase.com/pricing?utm_source=chatgpt.com) · [Neon pricing](https://neon.com/pricing?utm_source=chatgpt.com)

For now, I would choose Option 1.

You can learn Docker, PostgreSQL, REST APIs and CI/CD without spending money on cloud infrastructure.

When your application works locally, deploy it to a cloud platform as an additional learning milestone.

## **C. What about AI models? Do you need expensive subscriptions?**

Not necessarily.

You have three approaches:

| Approach                       | Examples                      | Cost                              |
| ------------------------------ | ----------------------------- | --------------------------------- |
| Use open-source models locally | Ollama, sentence-transformers | Usually €0 additional             |
| Use hosted models through APIs | OpenAI API, Google AI Studio  | Usage-based; some free allowances |
| Use hosted computing           | Google Colab                  | Free option with variable limits  |

Useful resources:

- Ollama: [Run LLMs locally](https://ollama.com/?utm_source=chatgpt.com).
- Sentence Transformers: [Generate text embeddings](https://sbert.net/?utm_source=chatgpt.com).
- Google Colab: [Cloud notebooks](https://colab.research.google.com/?utm_source=chatgpt.com).
- Hugging Face: [Open-source models and datasets](https://huggingface.co/?utm_source=chatgpt.com).

One important detail: free cloud GPU availability is not guaranteed. Google explicitly states that resource availability and usage limits fluctuate.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://research.google.com\&sz=32)

research.google.com+1
