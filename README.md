# Smash Agentic AI
This is a personal project to attempt to build an accurate agentic AI that can handle all matters related to the popular fighting game **Super Smash Bros. Ultimate**.

As a manager of a dev team who used to be an engineer, and in the age of AI, I've gotten the chance to learn much about AI conceptually, including how the Agentic loop works, how RAG-based vectorization can turn corpus into special grounding for AI, and how to ensure faithfulness.

However, I wanted to get my hands on more than just RAG. I wanted to code an agentic AI myself (using open source LLMs). I also wanted to be able to validate its authenticity. While not competitive anymore, I know much about the game (I have 3000 hours in it). I feel it's an opportunity to act as the SME and validate not only the AI's accuracy, but the accuracy of the testing against the AI.

## Goals
### 1. Truly Agentic AI
My main goal of this project is to build a truly agentic AI. This would include the visual that explains the thinking process of an LLM. I want to have this work in a looped fashion instead of a one-shot RAG.

### 2. RAG-Based Retrieval
The plan is to extract two corpora sources:
* **Smash Ultimate Wiki**: Plan is to leverage Beautiful Soup to extract.**
* **SME Videos**: There are two approaches to take on this. The first is the easiest, which involves turning the video's audio into text that is vectorized. The second is to use a CLIP embedding model to ingest the video in its entirety.

These knowledge sources will contain conflicting information. That is by design. The hope is to take both of these knowledge sources and come up with a testing strategy that ensures the AI is leveraging the right answer.

### 3. Validation of AI Accuracy
I plan to leverage DeepEval, a well-known AI testing suite that leverages LLM-As-a-Judge technology.

To facilitate this, I will need to create a golden dataset that is accurate. This is why I chose Smash as a personal project—I consider myself to be a SME in the subject area.

### 4. Observability
As part of any project, observability is normally an after-thought until it is required. I plan to showcase leveraging observability best practices such as writing logs recording the conversation, recording latency, and handling exceptions. I'm not paying for these to be ingested anywhere, but normally these logs would go to a SRE datalake like Splunk or Dynatrace.

### 5. User Experience
For the user experience, I plan to build the standard agentic UI. I will likely leverage Streamlit just to get it off the ground, but I'd like to have a simple screen that takes a prompt, shows the thinking process, and comes up with a response.

Another part of the user experience will be preventing questions that are not related to Smash. Since this will be a smash-related AI, I will need to keep it from answering non-smash related questions.

### 6. (Nice to Have) Automatic Remote Calls for Performance
As a nice to have goal, I'd like to handle orchestration of which PC to leverage depending on the ask. For example, if a conversation gets very long, or there is an ask to handle complex processes, it would be faster to leverage a more powerful GPU rather than a local instance.