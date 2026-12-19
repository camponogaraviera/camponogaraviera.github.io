<div align="center">
  <a href="https://www.linkedin.com/in/camponogaraviera" target="_blank" style="margin-right: 16px;">
    <svg width="28" height="28" viewBox="0 0 24 24" fill="currentColor">
      <path d="M4.98 3.5C4.98 4.88 3.86 6 2.48 6S0 4.88 0 3.5 1.12 1 2.48 1s2.5 1.12 2.5 2.5zM0 8h5v16H0V8zm7.5 0h4.8v2.2h.1c.67-1.27 2.3-2.6 4.74-2.6C22.2 7.6 24 10.1 24 14.3V24h-5v-8.4c0-2-.04-4.6-2.8-4.6-2.8 0-3.2 2.2-3.2 4.5V24h-5V8z"/>
    </svg>
  </a>

  <a href="https://github.com/camponogaraviera" target="_blank">
    <svg width="28" height="28" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 .5C5.37.5 0 5.87 0 12.5c0 5.3 3.44 9.8 8.2 11.38.6.1.82-.26.82-.58 0-.28-.01-1.04-.02-2.04-3.34.72-4.04-1.61-4.04-1.61-.54-1.39-1.33-1.76-1.33-1.76-1.09-.74.08-.72.08-.72 1.2.08 1.84 1.24 1.84 1.24 1.08 1.84 2.82 1.31 3.5 1 .1-.78.42-1.31.76-1.61-2.66-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.39 1.24-3.24-.12-.3-.54-1.52.12-3.16 0 0 1.01-.32 3.3 1.24a11.5 11.5 0 016 0c2.29-1.56 3.3-1.24 3.3-1.24.66 1.64.24 2.86.12 3.16.77.85 1.24 1.93 1.24 3.24 0 4.61-2.81 5.62-5.49 5.92.43.37.82 1.11.82 2.24 0 1.62-.01 2.93-.01 3.33 0 .32.22.69.83.57C20.57 22.29 24 17.8 24 12.5 24 5.87 18.63.5 12 .5z"/>
    </svg>
  </a>
</div>

<p align="center">
  <h1 align="center">
    <a href="https://camponogaraviera.github.io">
       Portfolio 
    </a>
  </h1>
  <h3 align="center"> Reinforcement Learning Systems • AI Inference Optimization • Production AI Systems & Applications </h3>
</p>

# Table of Contents

- [Flagship Products](#flagship-products)
  - [Production AI Systems](#production-ai-systems)
    - Quiver Compiler: Graph Reinforcement Learning-based Quantum Compiler
    - On-Device AI Inference Pipelines for Image-to-3D Mesh Generation and 3D Gaussian Splatting
  - [Production AI-Powered Applications](#production-ai-powered-applications)
    - QuCAI-Lab Web Platform for Quantum Compilation as a Service
    - Chat Horizon: Full-Stack LLM Chat Application with On-Device Inference & Conversational Memory
    - Spotnack 3D Booking Platform & Social Networking

- [Technical Background](#technical-background)
  - [Software Engineering Courses](#software-engineering-courses)
    - Modern JavaScript (ES6+): Fundamentals to Advanced Concepts
    - Data Structures & Algorithms in Python and Modern JavaScript (ES6+): Foundations for Problem Solving and Technical Interviews - LeetCode & DSA Patterns
    - Data Structures & Algorithms in C++, no-frills
    - Fundamentals & Industry Best Practices of Modern React Native with Hooks
    - Full-Stack AI Software Engineer Roadmap
    - AWS Roadmap + Technical Interview
  
  - [Machine Learning Courses](#machine-learning-courses)
    - TensorFlow & PyTorch API Tutorial
    - Deep Learning Roadmap + Technical Interview
    - Reinforcement Learning Roadmap: Theory and Implementations of Deep Reinforcement Learning Algorithms in TensorFlow and PyTorch
    - Large Language Model Roadmap: End-to-end Large Language Models in PyTorch + Technical Interview
    - Advanced ML Compiler Engineering with Triton
  
  - [Course Projects](#course-projects)
    - Reinforcement Learning Systems
      - DDPG Agent with Custom Gym-compliant Environment
    - Applied computer vision
      - Fine-Tuning Detectron2
    - Neural Networks
      - Vanilla NumPy MLP with SGD and Backpropagation
    
---

# Flagship Products

## Production AI Systems

### Startup Founder [@QuCAI-Lab](https://github.com/qucai-lab)

#### [Quiver Compiler: Graph Reinforcement Learning-based Quantum Compiler](https://www.qucailab.company)

<p align="center">
  <a href="https://www.qucailab.company/technology" target="_blank" rel="noopener noreferrer">
    <img src="./assets/qucailab/quiver.gif" width="55%" />
  </a>
</p>

- **Overview:** A graph-based quantum compiler that optimizes and converts virtual quantum circuits into real quantum hardware instructions.
- **Tech Stack**: C++.

### Startup Founder [@Spotnack](https://github.com/spotnack)

#### [On-Device AI Inference Pipelines for Image-to-3D Mesh Generation and 3D Gaussian Splatting](https://github.com/spotnack/on-device-ai-pipelines)

<p align="center">
  <a href="https://github.com/spotnack/on-device-ai-pipelines" target="_blank" rel="noopener noreferrer">
    <img src="./assets/spotnack/ai_inference.gif" width="55%" />
  </a>
</p>

- [Download the Mobile App](https://spotnack.com)
- [Compiled Rectified-Flow Model on Hugging Face](https://huggingface.co/spotnack/spotnackgen-sm8750-qnn)

- **Overview:** Two on-device AI inference pipelines for image-to-3D mesh generation (SpotnackGen) and 3D Gaussian Splatting (SpotnackSplat). Each pipeline processes an AI model comprising approximately 2 billion parameters and is optimized for Qualcomm NPUs. Compilation time on a low-end laptop involved block-wise ONNX model export and adapting unsupported neural network operators for hardware compatibility.
- **Tech Stack:** C++, ONNX Runtime, and Qualcomm QNN.

## Production AI-Powered Applications

### Startup Founder [@QuCAI-Lab](https://github.com/qucai-lab)

#### [QuCAI-Lab Web Platform for Quantum Compilation as a Service](https://www.qucailab.company/)

<p align="center">
  <a href="https://www.qucailab.company" target="_blank" rel="noopener noreferrer">
    <img src="./assets/qucailab/frontend1.png" width="45%" />
  </a>
  <a href="https://www.qucailab.company" target="_blank" rel="noopener noreferrer">
    <img src="./assets/qucailab/frontend2.png" width="45%" />
  </a>
</p>

<p align="center">
  <a href="https://www.qucailab.company" target="_blank" rel="noopener noreferrer">
    <img src="./assets/qucailab/frontend3.png" width="45%" />
  </a>
  <a href="https://www.qucailab.company" target="_blank" rel="noopener noreferrer">
    <img src="./assets/qucailab/frontend4.png" width="45%" />
  </a>
</p>

#### [Chat Horizon: Full-Stack LLM Chat Application with On-Device Inference & Conversational Memory](https://chathorizon.app)

<p align="center">
  <a href="https://chathorizon.app" target="_blank" rel="noopener noreferrer">
    <img src="assets/chat_horizon/demo.gif" width="60%" />
  </a>
</p>

- [Try the Web App](https://chathorizon.app/)

- **Overview:** A production chat application that runs medium-to-large language models completely offline on the user's device.
- **Features:**
  - **Open Weights Model Selection:** Each quantized to INT4, downloaded once, then cached in the browser.
  - **Offline Execution:** AI inference works without internet after the first download.
  - **Multi-Backend AI Inference Runtime:** Hardware-aware execution using four runtime engines (LiteRT-LM, Wllama, WebLLM, and ONNX Runtime), automatically selected based on the user's device capabilities and AI model compatibility. Supports CPU inference through WebAssembly and GPU acceleration through WebGPU.
  - **In-browser Inference:** AI Inference executes in a Web Worker, keeping the interface responsive.
  - **Memory Management:** Device memory guard to prevent model inference from exhausting available memory, with GPU availability detection and fallback handling.
  - **Conversational Memory:** Full conversation history with a recent-history window option and a context usage meter.
  - **PDF Scanner:** Attach PDFs to a chat (the paperclip, or drop them on the page) to ask questions, get summaries, find dates and amounts, tables, and contract clauses. They're read, kept, and searched in the browser only, never uploaded.
  - **Accounts and Subscriptions:** Amazon Cognito authentication with email/password and federated sign-in. Browser-based chat storage with IndexedDB for Basic users and DynamoDB persistence for Pro users.
  - **Production Infrastructure and Security:** AWS deployment using Amplify, Elastic Beanstalk, and CloudFront. Internationalization, HttpOnly session cookies, and Content Security Policy.
- **Tech Stack**: Python, Modern JavaScript (ES6+), TypeScript, React.js, PyTorch, LiteRT-LM, WebLLM, wllama, ONNX Runtime, Transformers.js, Node.js, Express.js, DynamoDB, and AWS.

### Startup Founder [@Spotnack](https://github.com/spotnack)

#### [Spotnack 3D Booking Platform & Social Networking](https://www.spotnack.com/)

<p align="center">
  <a href="https://www.spotnack.com" target="_blank" rel="noopener noreferrer">
    <img src="./assets/spotnack/spotnack.gif" width="55%" />
  </a>
</p>

---

# Technical Background

## Software Engineering Courses

- [Modern JavaScript (ES6+): Fundamentals to Advanced Concepts](https://github.com/camponogaraviera/javascript)

- [Production-grade Data Structures & Algorithms in Python and Modern JavaScript (ES6+): LeetCode & DSA Patterns](https://github.com/camponogaraviera/ds-and-algo)

- [Data Structures & Algorithms in C++, no-frills](https://github.com/camponogaraviera/ds-and-algo-cpp)

- [Fundamentals & Industry Best Practices of Modern React Native with Hooks](https://github.com/camponogaraviera/react-native)

- [Full-Stack AI Software Engineer Roadmap](https://github.com/camponogaraviera/full-stack-ai-sw-roadmap)

- [AWS Roadmap + Technical Interview](https://github.com/camponogaraviera/aws)

---

## Machine Learning Courses

- [TensorFlow & PyTorch: Sequential, Functional, and Subclassing APIs](https://github.com/camponogaraviera/tf-torch)

- [Reinforcement Learning Roadmap: Theory and Implementations of Deep Reinforcement Learning Algorithms](https://github.com/camponogaraviera/rl-roadmap)
  - **Requirements**: Python, Linear Algebra, Calculus, Statistics, Algorithms, and TensorFlow/PyTorch.

Private:

- [Deep Learning Roadmap + Technical Interview](https://github.com/camponogaraviera/deep-learning-intro)
  - **Requirements**: Python, Linear Algebra, Calculus, and NumPy.

- [Large Language Model Roadmap: End-to-end Large Language Models in PyTorch + Technical Interview](https://github.com/camponogaraviera/llm-roadmap)
  - **Requirements**: Python, Linear Algebra, and PyTorch.

- [Advanced ML Compiler Engineering with Triton](https://github.com/camponogaraviera/ml-compilers)
  - **Requirements**: C++, Data Structures, Algorithms, Compiler Fundamentals, and PyTorch.
  - **Capstone project**: Profile an existing ML compiler, identify a performance bottleneck, and implement an optimization using Triton.

---

## Course Projects

### Reinforcement Learning Systems

#### [DDPG Agent with Custom Gym-compliant Environment](https://github.com/camponogaraviera/rl-ddpg)
- **Overview:** Reinforcement learning implementation of a DDPG Agent with a Custom Gym-compliant Environment.
- **Tech Stack**: NumPy, TensorFlow, Gymnasium, and scQubits.

### Applied computer vision

#### [Fine-Tuning Detectron2](https://github.com/camponogaraviera/fine-tuning-detectron2)
- **Overview:** Fine-tuning Faster R-CNN and Mask R-CNN for object detection and instance segmentation.
- **Tech Stack**: PyTorch and Detectron2.

### Neural Networks

#### [Vanilla NumPy MLP with SGD and Backpropagation](https://github.com/camponogaraviera/vanilla-numpy-mlp-backprop)
- **Overview:** Vanilla NumPy Implementation of MLP with SGD and Backpropagation.
- **Tech Stack**: NumPy.
