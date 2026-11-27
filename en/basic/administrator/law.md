---
layout: default
title: Legal topics
nav_order: 30
permalink: /en/basic/administrator/law.html
parent: Administrator Documentation
---

## License

The Learn2RAG software is published under the [MIT license](https://github.com/Learn2RAG/configurator?tab=MIT-1-ov-file).

### What is allowed?

The MIT license gives the user nearly total freedom. One can:
* Use it commercially: You can use the code in a product you sell for money.
* Modify it: You can change the code however you like.
* Distribute it: You can share the original or your modified version.
* Sublicense it: You can incorporate the code into a project with a more restrictive license.

### What is required?

The license foresees only one primary condition: You must include the original copyright notice (see below) and the text of the MIT license in all copies or substantial portions of the software. This ensures the original creator gets credit and is protected by the disclaimer.

`Copyright (c) 2025, 2026 Universität Paderborn, Institut für Digitale Technologien gGmbH, and USU GmbH`

### What is guaranteed?

The software is provided "As-Is", i.e., without any warranty. If the code breaks something, causes a data leak, or doesn't work as expected, the original author cannot be held legally responsible.

## EU AI-Act

From the perspective of the EU AI Act, a company deploying a RAG system for its employees must first determine the system's risk classification. Most internal knowledge bases fall under "minimal" or "limited" risk. However, a system may be classified as "High-Risk" if it is used for critical areas such as HR (e.g., recruitment, performance evaluation, or task allocation). In such cases, the company must implement strict risk management, high-quality data governance to prevent bias, and robust human oversight. 

For limited-risk applications, the company must adhere to transparency obligations, ensuring employees are 
1. aware they are interacting with an AI, and (transparency)
2. trained to work with AI (AI competency).

More information about the EU AI-Act for German companies can be found [here](https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/KI/start_ki.html).

## GDPR

If a RAG system processes personal data, the company has to ensure that the system complies with GDPR. For example, such a RAG system has to respect access controls and the data has to be processed lawfully and transparently. A detailed discussion of the implications that RAG has with respect to the GDPR can be found [here](https://www.datenschutzkonferenz-online.de/media/oh/DSK_OH_RAG.pdf) (in German).
