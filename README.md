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
  <h3 align="center"> Production AI Systems • Production AI Applications • SE/AI Courses • Course Projects </h3>
</p>

# Table of Contents

- [Flagship AI Products](#flagship-ai-products)
  - [Production AI Systems](#production-ai-systems)
    - Quiver Compiler: Graph Reinforcement Learning-based Quantum Compiler
  - [Production AI-Powered Applications](#production-ai-powered-applications)
    - QuCAI-Lab Web Platform: Quantum Compilation as a Service
    - Spotnack: 3D Booking Platform & Social Networking
      - On-Device AI Inference Pipelines for Image-to-3D Rectified-Flow Transformers and Gaussian Splatting Models 

- [Authored Software Engineering Courses](#authored-software-engineering-courses)
  - Modern JavaScript (ES6+): Fundamentals to Advanced Concepts
  - Data Structures & Algorithms in Python and Modern JavaScript (ES6+): Foundations for Problem Solving and Technical Interviews - LeetCode & DSA Patterns
  - Data Structures & Algorithms in C++, no-frills
  - Fundamentals & Industry Best Practices of Modern React Native with Hooks
  - Full-Stack AI Software Engineer Roadmap
  - AWS Roadmap + Technical Interview

- [Authored AI Courses](#authored-ai-courses)
  - TensorFlow & PyTorch API Tutorial
  - Deep Learning Roadmap + Technical Interview
  - Reinforcement Learning Roadmap: Theory and Implementations of Deep Reinforcement Learning Algorithms in TensorFlow and PyTorch
  - Large Language Model Roadmap: End-to-end Large Language Models in PyTorch + Technical Interview
  - Advanced ML Compiler Engineering with Triton

- [Authored Course Projects](#authored-course-projects)
  - Neural Networks
    - Vanilla NumPy MLP with SGD and Backpropagation
  - RL Algorithms
    - RL DDPG Agent with Custom Gym-compliant Environment and Industry Best Practices
  - AI-Powered Applications
    - Chat Horizon: Full-Stack LLM Chat Application with In-Browser Inference & Conversational Memory
    - Designer: AI Web Platform for 3D World Creation via Natural Language Prompts

---

# Flagship AI Products

## Production AI Systems

### Startup Founder [@QuCAI-Lab](https://github.com/qucai-lab)

- [Quiver Compiler: Graph Reinforcement Learning-based Quantum Compiler](https://www.qucailab.company/technology)

## Production AI-Powered Applications

### Startup Founder [@QuCAI-Lab](https://github.com/qucai-lab)

- [QuCAI-Lab Web Platform: Quantum Compilation as a Service](https://www.qucailab.company/)

<p align="center">
  <img src="./assets/qucailab/frontend1.png" width="45%" />
  <img src="./assets/qucailab/frontend2.png" width="45%" />
</p>

<p align="center">
  <img src="./assets/qucailab/frontend3.png" width="45%" />
  <img src="./assets/qucailab/frontend4.png" width="45%" />
</p>

### Startup Founder [@Spotnack](https://github.com/spotnack)

- [Spotnack: 3D Booking Platform & Social Networking](https://www.spotnack.com/)

<p align="center">
  <img src="./assets/spotnack/spotnack.gif" width="55%" />
</p>

- [On-Device AI Inference Pipelines for Image-to-3D Rectified-Flow Transformers and Gaussian Splatting Models](https://www.youtube.com/shorts/laTVx9NDBKc)
  - **Overview:** Engineered and deployed two generative AI inference pipelines comprising approximately 3 billion parameters on mobile hardware, leveraging Qualcomm's NPU. Exported models to ONNX, implemented unsupported neural network operators for hardware compatibility, and developed custom texture-processing algorithms.
  - **Architectural Patterns**: MVVM and Hexagonal Architecture (Ports and Adapters).
  - **Tech Stack**: C++, TypeScript, React Native, ONNX, Qualcomm QNN, Node.js, Express.js, AWS.

### Benchmark

<table>
  <tr>
    <th>Metric</th>
    <th>Rectified-Flow</th>
    <th>Gaussian Splat</th>
  </tr>
  <tr>
    <td>Mesh quality (Chamfer/diagonal)</td>
    <td>≤ 5.5e-3</td>
    <td>≤ 5.5e-3</td>
  </tr>
  <tr>
    <td>F-score</td>
    <td>≥ 0.917</td>
    <td>≥ 0.917</td>
  </tr>
  <tr>
    <td>IoU</td>
    <td>≥ 0.958</td>
    <td>≥ 0.958</td>
  </tr>
  <tr>
    <td>Inference time</td>
    <td>176 seconds</td>
    <td>< 120 seconds</td>
  </tr>
  <tr>
    <td>Sampling steps</td>
    <td>50</td>
    <td>25</td>
  </tr>
  <tr>
    <td>Guidance scale</td>
    <td>7.0</td>
    <td>7.0</td>
  </tr>
  <tr>
    <td>NPU memory requirement</td>
    <td>6.8 GB</td>
    <td>5.8 GB</td>
  </tr>
  <tr>
    <td>Free device storage required</td>
    <td>5.2 GB</td>
    <td>5.1 GB</td>
  </tr>
  <tr>
    <td>Offline execution</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <th colspan="3"><strong>Setup:</strong> Snapdragon 8 Elite SM8750</th>
  </tr>
</table>
  
  - [Compiled Rectified-Flow model on Hugging Face](https://huggingface.co/spotnack/triposg-sm8750-qnn)
  - [Demo Video](https://www.youtube.com/shorts/laTVx9NDBKc)

<p align="center">
  <img src="./assets/spotnack/ai_inference.gif" width="65%" />
</p>

---

# Authored Software Engineering Courses

(Open-source)

- [Modern JavaScript (ES6+): Fundamentals to Advanced Concepts](https://github.com/camponogaraviera/javascript)

- [Data Structures & Algorithms in Python and Modern JavaScript (ES6+): Foundations for Problem Solving and Technical Interviews - LeetCode & DSA Patterns](https://github.com/camponogaraviera/ds-and-algo)

- [Data Structures & Algorithms in C++, no-frills](https://github.com/camponogaraviera/ds-and-algo-cpp)

- [Fundamentals & Industry Best Practices of Modern React Native with Hooks](https://github.com/camponogaraviera/react-native)

- [Full-Stack AI Software Engineer Roadmap](https://github.com/camponogaraviera/full-stack-ai-sw-roadmap)

- [AWS Roadmap + Technical Interview](https://github.com/camponogaraviera/aws)

---

# Authored AI Courses

(Open-source)

- [TensorFlow & PyTorch: API Tutorial](https://github.com/camponogaraviera/tf-torch)

(Private)

- [Deep Learning Roadmap + Technical Interview](https://github.com/camponogaraviera/deep-learning-intro)
  - **Requirements**: Python, Linear Algebra, Calculus, and NumPy.

- [Reinforcement Learning Roadmap: Theory and Implementations of Deep Reinforcement Learning Algorithms in TensorFlow and PyTorch](https://github.com/camponogaraviera/rl-roadmap)
  - **Requirements**: Python, Linear Algebra, Calculus, Statistics, Algorithms, and TensorFlow/PyTorch.

- [Large Language Model Roadmap: End-to-end Large Language Models in PyTorch + Technical Interview](https://github.com/camponogaraviera/llm-roadmap)
  - **Requirements**: Python, Linear Algebra, and PyTorch.

- [Advanced ML Compiler Engineering with Triton](https://github.com/camponogaraviera/ml-compilers)
  - **Requirements**: C++, Data Structures, Algorithms, Compiler Fundamentals, and PyTorch.
  - **Capstone project**: Profile an existing ML compiler, identify a performance bottleneck, and implement an optimization using Triton.

---

# Authored Course Projects

## Neural Networks

(Open-source)

- [Vanilla NumPy MLP with SGD and Backpropagation](https://github.com/camponogaraviera/vanilla-numpy-mlp-backprop)
  - **Tech Stack**: NumPy.

## RL Algorithms

(Open-source)

- [RL DDPG Agent with Custom Gym-compliant Environment and Industry Best Practices](https://github.com/camponogaraviera/rl-ddpg)
  - **Tech Stack**: NumPy, TensorFlow, Gymnasium, and scQubits.

## AI-Powered Applications

(UNLICENSED)

- [Chat Horizon: Full-Stack LLM Chat Application with In-Browser Inference & Conversational Memory](https://chathorizon.app)
  - **Overview:** A production chat application that runs small language models inside the browser: on the CPU through WebAssembly, or on the GPU through WebGPU.
  - **Features:**
    - **In-browser inference:** Inference runs in a Web Worker, so the UI stays responsive. Five chat and code-completion models (164M-0.5B parameters), quantized to 8 bits for CPU and 4 bits for GPU, cached after the first download.
    - **Conversational memory:** A recent-history window, with a meter showing how full the context is.
    - **Accounts and payments:** Amazon Cognito with email/password and federated sign-in. Basic and Pro plans on Stripe subscriptions. Chats are stored in the browser (basic) and in DynamoDB (pro).
    - **Production:** Deployed on AWS (Amplify, Elastic Beanstalk, CloudFront), in 5 interface languages, with HttpOnly session cookies and a Content Security Policy.
  - **Tech Stack**: Python, Modern JavaScript (ES6+), TypeScript, PyTorch, ONNX Runtime, Transformers.js, React.js, Node.js, Express.js, DynamoDB, AWS, Stripe.

### Benchmark

- Native CPU (machine code that uses the processor's fastest instructions directly):

<table>
  <thead>
    <tr>
      <th>Model</th>
      <th>Context length</th>
      <th>Prefill (tokens/sec)</th>
      <th>Decode (tokens/sec)</th>
      <th>Time-to-first-token (sec)</th>
      <th>Model size (MB)</th>
      <th>Peak RSS Memory (MB)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Qwen2.5-Coder-0.5B-Instruct</td>
      <td>4,096</td>
      <td>136</td>
      <td>29.9</td>
      <td>0.303</td>
      <td>639</td>
      <td>1,534</td>
    </tr>
    <tr>
      <td>Qwen1.5-0.5B-Chat</td>
      <td>4,096</td>
      <td>118</td>
      <td>8.8</td>
      <td>0.450</td>
      <td>482</td>
      <td>2,140</td>
    </tr>
    <tr>
      <td>CodeGen-350M-mono</td>
      <td>2,048</td>
      <td>173</td>
      <td>36.2</td>
      <td>0.081</td>
      <td>373</td>
      <td>1,255</td>
    </tr>
    <tr>
      <td>CodeGen-350M-multi</td>
      <td>2,048</td>
      <td>161</td>
      <td>36.6</td>
      <td>0.087</td>
      <td>373</td>
      <td>1,259</td>
    </tr>
    <tr>
      <td>TinyStarCoderPy</td>
      <td>4,096</td>
      <td>157</td>
      <td>28.8</td>
      <td>0.089</td>
      <td>300</td>
      <td>1,089</td>
    </tr>
    <tr>
      <td colspan="7">
        <strong>Setup:</strong> ONNX Runtime CPU backend, dynamic int8 quantization, median of 5 runs on an Intel Core i7-7500U (2 cores, 4 threads, 2.7 GHz) with 16 GB of RAM.
      </td>
    </tr>
  </tbody>
</table>

- Browser GPU (an old, low-end GPU, reached through the browser's WebGPU layer):

<table>
  <thead>
    <tr>
      <th>Model</th>
      <th>Device</th>
      <th>Quantization</th>
      <th>Prefill (tokens/sec)</th>
      <th>Decode (tokens/sec)</th>
      <th>Time-to-first-token (sec)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Qwen2.5-Coder-0.5B-Instruct</td>
      <td>GPU (AMD Radeon R7 M445, WebGPU)</td>
      <td>4-bit (q4)</td>
      <td>25</td>
      <td>13.7</td>
      <td>1.648</td>
    </tr>
    <tr>
      <td>Qwen2.5-Coder-0.5B-Instruct</td>
      <td>CPU, 2 threads</td>
      <td>Dynamic int8 (q8)</td>
      <td>55</td>
      <td>10.1</td>
      <td>0.752</td>
    </tr>
    <tr>
      <td>Qwen2.5-Coder-0.5B-Instruct</td>
      <td>CPU, 1 thread</td>
      <td>Dynamic int8 (q8)</td>
      <td>33</td>
      <td>6.7</td>
      <td>1.231</td>
    </tr>
    <tr>
      <td>Qwen1.5-0.5B-Chat</td>
      <td>CPU, 2 threads</td>
      <td>Dynamic int8 (q8)</td>
      <td>44</td>
      <td>5.5</td>
      <td>1.215</td>
    </tr>
    <tr>
      <td>Qwen1.5-0.5B-Chat</td>
      <td>CPU, 1 thread</td>
      <td>Dynamic int8 (q8)</td>
      <td>28</td>
      <td>4.8</td>
      <td>1.881</td>
    </tr>
    <tr>
      <td>CodeGen-350M-mono</td>
      <td>GPU (AMD Radeon R7 M445, WebGPU)</td>
      <td>4-bit (q4)</td>
      <td>40</td>
      <td>18.7</td>
      <td>0.351</td>
    </tr>
    <tr>
      <td>CodeGen-350M-mono</td>
      <td>CPU, 2 threads</td>
      <td>Dynamic int8 (q8)</td>
      <td>62</td>
      <td>11.9</td>
      <td>0.226</td>
    </tr>
    <tr>
      <td>CodeGen-350M-mono</td>
      <td>CPU, 1 thread</td>
      <td>Dynamic int8 (q8)</td>
      <td>40</td>
      <td>8.6</td>
      <td>0.350</td>
    </tr>
    <tr>
      <td>CodeGen-350M-multi</td>
      <td>CPU, 2 threads</td>
      <td>Dynamic int8 (q8)</td>
      <td>64</td>
      <td>11.7</td>
      <td>0.219</td>
    </tr>
    <tr>
      <td>CodeGen-350M-multi</td>
      <td>CPU, 1 thread</td>
      <td>Dynamic int8 (q8)</td>
      <td>42</td>
      <td>8.7</td>
      <td>0.330</td>
    </tr>
    <tr>
      <td>TinyStarCoderPy</td>
      <td>CPU, 2 threads</td>
      <td>Dynamic int8 (q8)</td>
      <td>98</td>
      <td>21.7</td>
      <td>0.142</td>
    </tr>
    <tr>
      <td>TinyStarCoderPy</td>
      <td>CPU, 1 thread</td>
      <td>Dynamic int8 (q8)</td>
      <td>65</td>
      <td>17.4</td>
      <td>0.217</td>
    </tr>
    <tr>
      <td colspan="6">
        <strong>Setup:</strong> in the browser (Chrome 143), Transformers.js 3.8.1 with onnxruntime-web 1.22: GPU through WebGPU on an AMD Radeon R7 M445, CPU through WebAssembly. Greedy decoding, 128 new tokens, median of 15 runs on an Intel Core i7-7500U (2 cores, 4 threads, 2.7 GHz) with 16 GB of RAM.
      </td>
    </tr>
  </tbody>
</table>

  - [Live Demo](https://chathorizon.app)
  - [Demo Video](https://www.youtube.com/watch?v=yC6pfYdnKPI)

<p align="center">
  <img src="assets/chat_horizon/demo.gif" width="95%" />
</p>

---

(UNLICENSED)

- [Designer: AI Web Platform for Interactive 3D World Creation via Natural Language Prompts](https://github.com/camponogaraviera/designer)
  - **Tech Stack**: Python, Modern JavaScript (ES6+), TypeScript, PyTorch, ONNX, Transformers.js, React.js, React Three Fiber, and React Three Drei.

<p align="center">
  <img src="./assets/designer/frontend1.png" width="45%" />
  <img src="./assets/designer/frontend2.png" width="45%" />
</p>

<p align="center">
  <img src="./assets/designer/frontend3.png" width="45%" />
  <img src="./assets/designer/frontend4.png" width="45%" />
</p>

<p align="center">
  <img src="./assets/designer/frontend5.png" width="45%" />
  <img src="./assets/designer/frontend6.png" width="45%" />
</p>
