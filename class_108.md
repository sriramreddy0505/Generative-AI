1. What is an LLM?
LLM stands for Large Language Model.
An LLM is an AI model trained on large amounts of text to understand and generate human language.
For example, you ask:
"What is Python?"
An LLM can understand your question and generate an answer:
"Python is a programming language used for AI, machine learning, web development and automation."
   The basic process:
1. You enter a question.
2. The text is divided into tokens.
3. The model processes those tokens.
4. It predicts the next token.
5. It continues generating tokens.
6. You receive the final answer.
    For example:
Input: India is a
Possible next token: country
This process continues until the model completes its response.
    What are tokens?
Tokens are small pieces of text that an LLM processes.
  2. What are Chat Models?
A chat model is an LLM designed to communicate through conversational messages.
For example:
User: Hi.
AI: Hello! How can I help you?
User: What is machine learning?
AI: Machine learning is a branch of AI that allows computers to learn patterns from data.
Chat models generally work with different message roles:
    3. What is LangChain?
   Suppose you want to develop an AI chatbot.
Without LangChain, you may need to write separate code for:
- Connecting to an AI model.
- Sending prompts.
- Managing conversation history.
- Reading PDF documents.
- Searching documents.
- Retrieving relevant information.
- Connecting external tools.
LangChain provides reusable components to help organise these tasks.
Think about it like this:
LLM = Brain
another examples:
Imagine you are building a college chatbot.
A student asks:
"What is the attendance requirement?"
Your chatbot needs to:
1. Receive the question.
2. Search college documents.
3. Find the attendance information.
4. Send the relevant information to an LLM.
5. Generate the answer.
6. Display it to the student.
LangChain helps connect these components into a workflow.
   4. What is Multi-turn Conversation?
This is one of the most important concepts in chatbot development.
  How does multi-turn work internally?
The application stores conversation messages and sends relevant history along with the next question.
Important: An LLM does not automatically remember every previous conversation. Your application must provide or retrieve the relevant history.
LangChain supports conversation state and message-history integrations.
   5.What are the main components of LangChain?
      Component 1: Models
Models are the AI engines that process input and generate output.
Examples:
- OpenAI GPT models.
- Anthropic Claude models.
- Google Gemini models.
- Hugging Face models.
Component 2: Prompt Templates
A prompt is the instruction you provide to the AI.
ex:
prompt = """
You are a Python teacher.
Explain this topic in simple English:
{topic}
"""
 If you provide:
topic = "Machine Learning"
The prompt becomes:
"Explain Machine Learning in simple English."
Prompt templates help reuse the same instructions with different inputs.
   Component 3: Chains and Runnables
A chain connects multiple processing steps.
In modern LangChain, the Runnable interface allows components to be connected and executed using methods such as invoke(), stream() and batch()
  Component 4: Document Loaders
Document loaders read information from different sources.
Examples:
- PDF files.
- Text files.
- Websites.
- Google Drive.
- Databases.
Imagine you have a PDF containing 100 pages of college information.
A document loader reads the content so that your AI application can process it.
    Component 5: Text Splitters
Suppose you have a 100-page PDF.
Sending the entire document every time can be inefficient.
A text splitter divides it into smaller sections called chunks.
   7. What are Embedding Models?
An embedding model converts text into a list of numbers called a vector.
Why do we need this?
Computers cannot directly understand the meaning of sentences in the same way humans do. Embeddings provide numerical representations that allow semantic comparison.
 How do embeddings work?
1. Input text.
2. Embedding model processes the text.
3. It produces a vector.
4. Store that vector in a vector database.
5. Convert a user's question into another vector.
6. Compare vectors to find relevant information.
   8. What is RAG?
RAG stands for Retrieval-Augmented Generation.
This is one of the most popular applications of LangChain.
Suppose you have a company with 500 PDF documents.
You want to build a chatbot that answers questions using those documents.
A normal LLM may not know your private company information.
RAG solves this problem by retrieving relevant information and giving it to the LLM.
     RAG workflow
1. Upload PDF documents.
2. Document loader reads them.
3. Text splitter creates chunks.
4. Embedding model converts chunks into vectors.
5. Vector database stores vectors.
6. User asks a question.
7. Retriever finds relevant chunks.
8. LLM generates an answer using those chunks.
   Example:
User: What is the company leave policy?
Retriever: Finds the leave policy from your company PDF.
LLM: Explains the leave policy in simple English.
RAG is useful because it grounds answers in your own information. However, it does not guarantee that every answer is correct.
How does OpenAI API work?
  What is an API key?
An API key is a secret credential that identifies and authenticates your application when it makes API requests.
Think of it like a password for your application.
It looks something like this:
 ex:sk-proj-xxxxxxxxxxxxxxxxxxxx
   B. Claude AI API
Anthropic Claude API
Allows developers to connect Claude models to their own applications.
Claude can be used for:
- Chatbot development.
- Code generation.
- Document analysis.
- Summarisation.
- Question answering.
- AI agent development.
   10. How to use OpenAI API in VS Code
Let's write your first real Python program.
 Step 1: Create a project
In your Windows CMD or PowerShell:
 D:
mkdir openai_project
cd openai_project

python -m venv venv
venv\Scripts\activate
Step 2: Install libraries
pip install openai python-dotenv
Step 3: Create a .env file
Inside your project, create a file named .env.
OPENAI_API_KEY=your_actual_api_key
step 4: create app.py

from openai import OpenAI
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Connect to OpenAI
client = OpenAI()

# Ask a question
response = client.responses.create(
    model="YOUR_AVAILABLE_OPENAI_MODEL",
    input="Explain artificial intelligence in simple English."
)

# Display the answer
print(response.output_text)
Replace YOUR_AVAILABLE_OPENAI_MODEL with a model ID available in your API account.
Step 5: Execute
python app.py
