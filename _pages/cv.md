---
layout: archive
title: "Resume"
permalink: /cv/
author_profile: true
hide_title: true
redirect_from:
  - /resume
---

{% include base_path %}

<div class="cv-page">
  <h2 class="section-title">Education</h2>
  <div class="cv-card">
    <div class="cv-card__header">
      <span class="cv-card__org"><a href="https://cse.umn.edu/cs" class="cv-org--umn"><img src="{{ base_path }}/images/logos/umn.svg" alt="" class="cv-card__logo">University of Minnesota - Twin Cities</a> <span class="cv-card__location">· Minneapolis, USA</span></span>
    </div>
    <ul class="cv-edu-list">
      <li>
        <span>Ph.D. in Computer Science &amp; Engineering</span>
        <span class="cv-card__date">Expected 2027</span>
      </li>
      <li>
        <span>M.S. in Computer Science &amp; Engineering</span>
        <span class="cv-card__date">2022</span>
      </li>
    </ul>
  </div>

  <h2 class="section-title">Experience</h2>

  <div class="cv-card cv-card--upcoming">
    <div class="cv-card__header">
      <span class="cv-card__org"><a href="https://www.microsoft.com/" class="cv-org--microsoft"><img src="{{ base_path }}/images/logos/microsoft.svg" alt="" class="cv-card__logo">Microsoft</a> <span class="cv-card__location">· Redmond, WA, USA</span></span>
      <span class="cv-card__date">Incoming · 2027</span>
    </div>
    <div class="cv-card__role">Applied Scientist Intern</div>
    <ul class="cv-list">
      <li>Joining Microsoft AI Content, Commerce, &amp; Monetization (CCM) to develop multi-agent systems for Agentic Commerce, automating product discovery and reasoning workflows.</li>
    </ul>
  </div>

  <div class="cv-card">
    <div class="cv-card__header">
      <span class="cv-card__org"><a href="https://www.amazon.science/" class="cv-org--amazon"><img src="{{ base_path }}/images/logos/amazon.svg" alt="" class="cv-card__logo">Amazon Science</a> <span class="cv-card__location">· Seattle, WA, USA</span></span>
      <span class="cv-card__date">May 2026 – Aug. 2026</span>
    </div>
    <div class="cv-card__role">Applied Scientist II Intern</div>
    <ul class="cv-list">
      <li>Architected an autonomous multi-agent framework using LangGraph, AWS Bedrock, and frontier LLMs to automate complex human audit workflows.</li>
      <li>Deployed the agent in shadow mode, reducing multiple weeks' worth of manual audits (300 customers per week) to just 40 minutes while achieving an ~82% high-confidence alignment with human auditors.</li>
      <li>Engineered a prompt self-refinement mechanism within a secure sandboxed environment that adaptively adjusts system instructions to optimize Standard Operating Procedure (SOP) interpretations.</li>
      <li>Developed a reconciliation agent that analyzed edge-cases from shadow mode, generating bi-directional recommendations to iteratively close the gap between rigid SOP rules and human judgments.</li>
    </ul>
  </div>

  <div class="cv-card">
    <div class="cv-card__header">
      <span class="cv-card__org"><a href="https://www.amazon.science/" class="cv-org--amazon"><img src="{{ base_path }}/images/logos/amazon.svg" alt="" class="cv-card__logo">Amazon Science</a> <span class="cv-card__location">· Bellevue, WA, USA</span></span>
      <span class="cv-card__date">June 2025 – Sep. 2025</span>
    </div>
    <div class="cv-card__role">Applied Scientist II Intern</div>
    <ul class="cv-list">
      <li>Improved map anomaly detection F1 score by 6% over the existing production baseline by designing and implementing a novel Graph Masked Autoencoder framework.</li>
      <li>Delivered a scalable map validation framework and a prototype Anomaly Detection AI Agent by implementing an end-to-end Multimodal AI system that fused satellite image tokens (Vector Quantization) with road network data (Graph Attention Networks) into a unified embedding.</li>
    </ul>
  </div>

  <div class="cv-card">
    <div class="cv-card__header">
      <span class="cv-card__org"><a href="https://www.ornl.gov/" class="cv-org--ornl"><img src="{{ base_path }}/images/logos/ornl.svg" alt="" class="cv-card__logo">Oak Ridge National Laboratory</a> <span class="cv-card__location">· Oak Ridge, TN, USA</span></span>
      <span class="cv-card__date">Mar. 2025 – May 2025</span>
    </div>
    <div class="cv-card__role">Research Scientist Intern</div>
    <ul class="cv-list">
      <li>Achieved a 4.7% average improvement in geospatial forecasting super-resolution over the baseline ViT model by designing a novel Diffusion Model.</li>
      <li>Enhanced the ORBIT 3.0 Foundation model's ability to capture fine-scale details by implementing an end-to-end Generative AI system and integrating it with other downstream tasks.</li>
    </ul>
  </div>

  <div class="cv-card">
    <div class="cv-card__header">
      <span class="cv-card__org"><a href="https://www.oracle.com/" class="cv-org--oracle"><img src="{{ base_path }}/images/logos/oracle.svg" alt="" class="cv-card__logo">Oracle</a> <span class="cv-card__location">· Bangalore, India</span></span>
      <span class="cv-card__date">Aug. 2015 – May 2017</span>
    </div>
    <div class="cv-card__role">Software Engineer</div>
    <ul class="cv-list">
      <li>Automated 150+ functional and business process flows for core CRM modules using Java and JSP, reducing manual testing time by 30% and improving release reliability for Oracle J.D. Edwards Enterprise One.</li>
    </ul>
  </div>

  <h2 class="section-title">Technical Skills</h2>
  <div class="cv-card">
    <ul class="cv-skills-list">
      <li><strong>Languages:</strong> Python, Java, C/C++, SQL, Bash</li>
      <li><strong>ML Frameworks &amp; Libraries:</strong> PyTorch (FSDP, DeepSpeed), Hugging Face, PyG, LangGraph, LangChain, LlamaIndex, AutoGen, CLIP</li>
      <li><strong>Generative &amp; Agentic AI:</strong> Transformers, VLMs, Diffusion Models, Flow Matching, MoE, Multi-Agent Systems, Test-Time Scaling, Guardrails, RAG, RLHF/DPO, MCTS, LLM-as-a-Judge, Knowledge Graphs</li>
      <li><strong>Core ML &amp; Architectures:</strong> Self-Supervised Learning, Model Optimization (Quantization, Pruning), GNNs, Recommender Systems (Two-Tower, Multimodal), Uncertainty Quantification</li>
      <li><strong>MLOps, Data &amp; Cloud:</strong> Docker, Kubernetes, Kubeflow/Airflow, Triton, ONNX, OpenTelemetry/OpenInference, Weights &amp; Biases, Vector Databases (Qdrant), Spark, AWS (Bedrock), GCP</li>
    </ul>
  </div>
</div>
