## Week 2: Prompt Engineering & AI Workflows

### What I built

In Week 2, I worked with the Groq API and the Llama 3.3 70B model to explore practical LLM application development. I implemented different prompting techniques, temperature experiments, structured JSON extraction, conversation memory, streaming responses, and error handling.

### The most surprising result

The most surprising result was the temperature experiment. The same prompt produced consistent outputs at temperature 0, while higher temperatures produced more varied and creative responses. This helped me understand that LLM outputs are probabilistic rather than fixed.

### One thing I would build differently in a real product

In a real product, I would not keep sending the complete conversation history forever because the number of prompt tokens would continue to increase. I would use conversation summarization, a limited context window, or a retrieval-based memory system to manage long conversations efficiently.

### Question I still have

How can a production AI application manage long-term conversation memory efficiently while keeping token usage and cost low?
