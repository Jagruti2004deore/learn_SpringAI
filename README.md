# Spring AI Workshop – AI for Java Developers

This repository contains the code and exercises I built while following Dan Vega's **"AI for Java Developers: Full Course / Workshop on Getting Started with Spring AI"**.

The project demonstrates how to build AI-powered Java applications using **Spring AI**, integrate Large Language Models (LLMs), and explore modern AI development practices.

## 🚀 What I Learned

### AI Fundamentals

* Machine Learning (ML)
* Deep Learning
* Transformer Architecture
* Large Language Models (LLMs)
* Prompt Engineering Basics

### Spring AI Features

* ChatClient API
* Prompt Engineering
* Streaming Responses
* Structured Output
* Multimodal AI Concepts
* AI Chat Endpoints with Spring Boot

### Advanced AI Concepts

* Retrieval Augmented Generation (RAG)
* Tool Calling / Function Calling
* Model Context Protocol (MCP)
* AI Application Architecture

### Local AI Development

* Running Local LLMs using Ollama
* Integrating Ollama with Spring AI
* Working with OpenAI-compatible APIs
* Building AI applications without cloud costs

### Production Readiness

* AI Observability
* Monitoring and Evaluation
* Testing AI Applications
* Best Practices for Production AI Systems

## 🛠️ Tech Stack

* Java 25
* Spring Boot 4
* Spring AI
* Maven
* Ollama
* Qwen 2.5 (Local LLM)
* REST APIs

## 📂 Features Implemented

* AI Chat Endpoint
* Prompt-based Responses
* Streaming Responses
* Local LLM Integration using Ollama
* Spring AI ChatClient Configuration
* REST API-based AI Interactions

## Example Endpoint

```http
GET /chat
```

Example Prompt:

```text
Tell me an interesting fact about Java
```

## Running the Project

### Clone Repository

```bash
git clone <your-repository-url>
cd spring-ai-workshop
```

### Start Ollama

```bash
ollama run qwen2.5:0.5b
```

### Run Spring Boot Application

```bash
./mvnw spring-boot:run
```

### Access Application

```text
http://localhost:8081/chat
```

## Learning Resource

Course: **AI for Java Developers – Full Course / Workshop on Getting Started with Spring AI**

Instructor: **Dan Vega**

This project was created as a hands-on learning exercise while following the workshop and implementing concepts in code.

## Author

**Jagruti Vijay Deore**

* Final Year B.Tech CSE Student
* Java & Spring Boot Developer
* Exploring AI-powered Application Development
