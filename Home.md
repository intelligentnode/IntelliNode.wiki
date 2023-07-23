
<img src="https://github.com/Barqawiz/IntelliNode/blob/main/images/intelligent_node_header.png" width="300em">


Intelligent Node is designed to provide unified access to various AI models. It is built on three key pillars to ensure scalability and flexibility:

* **The wrapper layer** provides low-level access to the latest AI models and libraries.
* **The controller layer** offers a unified input to any language, image, or speech model.
* **The function layer** provides abstract application layers with the ability to extend the use cases based on apps’ needs.


***


The wrapper layer objects in Intelligent Node include:

* **CohereAIWrapper**: Provides access to the Cohere AI model.
* **GoogleAIWrapper**: Enables interaction with the Google AI model.
* **HuggingWrapper**: Provides the Hugging Face inference capability with endless open-source models.
* **OpenAIWrapper**: Offers access to the OpenAI GPT models.
* **StabilityAIWrapper**: Enables interaction with the stable diffusion image model.
* **StabilityAIWrapper**: Provides access to Llama v2 chat models.

The controller layer includes:

* **RemoteEmbedModel**: Provides the ability to generate text embeddings using various AI models.
* **RemoteImageModel**: Enables image generation with a unified access layer.
* **RemoteLanguageModel**: Allows generation of text with a unified access layer.
* **RemoteSpeechModel**: Provides speech generation capabilities.

Intelligent Node also provides a set of functions that offer higher-level abstraction:

* **Gen**: The fastest way to interact with AI models for your use cases, one line to generate tuned content.
* **Chatbot**: A function that integrates chatbot capabilities using chatGPT and Llama models.
* **SemanticSearch**: A function that speeds the semantic search integration using powerful embedding providers.
* **TextAnalyzer**: sentiment analysis, text summaries, and more.


***


To install Intelligent Node, you can use the npm package manager:

```
npm i intellinode
```

By leveraging the wrapper layer, the controller layer, and the provided functions, Intelligent Node simplifies the process of accessing and utilizing AI models in your applications. You can easily switch between different AI models and expand the functionality based on your specific use cases.