1. What is a prompt?
A prompt is an instruction or question that we give to an AI model to get an answer.
For example:
You give ChatGPT this prompt:
Explain Artificial Intelligence in simple English.
The AI reads your instruction and generates an answer.
  How a prompt works
User
 step 1:"What is Machine Learning?"

  step 2:LLM (AI Model)
Understands the prompt and generates text.

 3: AI Response
"Machine Learning is a branch of AI..."
ex:- Input: Explain Python.
- Output: Python is a programming language.
Remember: Prompt = Input instruction given to AI.
 2. What is Prompt Engineering?
Prompt Engineering means designing and improving prompts to get better answers from AI.
   Bad prompt:
Tell me about Python.
     Good prompt:
Act as a Python teacher.
Explain Python to a beginner.
Use simple English.
Give 3 real-world examples.
Explain step by step.
    3. Types of prompts
Let's understand the important prompt types.
A. Static prompt
A static prompt is a fixed instruction. It does not change dynamically.
Every time you use this prompt, the same instruction is sent.
Use case: Fixed chatbot instructions and simple AI applications.
 B. Zero-shot prompting
Zero-shot means asking an AI to perform a task without providing examples.

Example:
Classify the following sentence
as positive or negative.
Sentence: I love learning AI.
Expected answer:
Positive
You didn't give any example to the model. You directly asked it to perform the task.
Remember: Zero-shot = No examples.

C. One-shot prompting
One-shot means providing exactly one example before asking the model to perform a task.
Example:
Input: I love this movie.
Output: Positive
Now classify:
Input: This food is terrible.
Output:
Expected answer:
Negative
Remember: One-shot = One example.

D. Few-shot prompting
Few-shot means providing multiple examples to help the AI understand the required output pattern.
Example:
Example 1:
Input: I am happy.
Output: Positive

Example 2:
Input: I am sad.
Output: Negative

Example 3:
Input: This is wonderful.
Output: Positive
Now classify:
Input: This is boring.
Output:
Expected answer:
Negative

E. Instruction-based prompting
Here we clearly tell the AI what task it should perform.

F. Contextual prompting
Contextual prompting means providing background information so the AI can generate an answer based on that information.
ex:
Context:
I am a beginner in Python.
I know variables and loops.
Question:
Explain Python functions based
on my current knowledge.

  G. ReAct prompting
ReAct means Reasoning + Acting.
It is a technique in which an AI agent uses reasoning to decide what action or tool to use, observes the result, and continues until it can answer.
A ReAct-style agent might:
1. Reason: I need current weather information.
2. Act: Call a weather tool.
3. Observe: Receive weather information.
4. Respond: Explain the weather to the user.
   H. Chain-of-thought prompting
Chain of thought is a prompting approach that encourages a model to work through a problem in logical steps.

Example:
Question:
A shop has 10 apples.
It sells 4 apples.
How many apples remain?
Solve the problem carefully.
Give the calculation and final answer.
answer:
10 - 4 = 6
Final answer: 6 apples.
      4. What is a Prompt Template?
A Prompt Template is a reusable format where we keep a fixed instruction and insert changing values whenever needed.
For example, suppose you want to explain different programming languages.
Instead of writing a new prompt every time, you create one template.
Normal prompt:
Explain Python in simple English.
Prompt template:
Explain AI in simple English.
Give 3 examples.
 5. What are OpenAI Embeddings?
This is a very important concept in Generative AI.
OpenAI Embeddings convert text into numerical representations called vectors.
Computers understand numbers better than human language. Embeddings help computers understand the meaning and relationships between pieces of text.
 6.What is LangChain?
LangChain is a framework that helps developers connect LLMs with prompts, documents, embeddings, databases, and tools.
Imagine you want to create a chatbot.
You need:
- An LLM to generate answers.
- A prompt to instruct the model.
- Embeddings to represent document meaning.
- A retriever to find relevant documents.
- A chain to connect the components.
  7. What are embed_query() and embed_documents()?
These are two important methods in LangChain's OpenAI embedding integration.
A. embed_documents()
Used to convert multiple documents into numerical vectors.
- We have 3 documents.
- Each document gets its own embedding vector.
- We can store these vectors for later searching.
  B. embed_query()
Used to convert a user's search question into an embedding vector.
   8.What is Blog Generation?
Blog Generation means using an AI model to automatically create a blog post from a topic or prompt.
For example, you give this input:
Generate a blog about Artificial Intelligence.
The AI creates:
- Blog title
- Introduction
- Main headings
- Explanation
- Examples
- Conclusion
   Blog generation using LangChain
Install:
pip install -U langchain langchain-openai python-dotenv
Create blog.py:
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
load_dotenv()

# Create LLM
llm = ChatOpenAI(
    model="gpt-4.1-mini",
    temperature=0.7
)

# Create prompt template
prompt = ChatPromptTemplate.from_template("""
You are a professional blog writer.

Write a blog about {topic}.

Instructions:
1. Give an attractive title.
2. Write an introduction.
3. Explain the topic using headings.
4. Give real-world examples.
5. Write a conclusion.
6. Use simple English.
""")

# Create chain
chain = prompt | llm

# Generate blog
response = chain.invoke({
    "topic": "Generative AI"
})

# Display blog
print(response.content)

Run:
python blog.py
Understand this line
chain = prompt | llm
This is one of the most important LangChain concepts.
- prompt prepares the instructions.
- llm receives those instructions.
- | connects the components.
- chain represents the complete workflow.
  then finally:
  response = chain.invoke({
    "topic": "Generative AI"
})
