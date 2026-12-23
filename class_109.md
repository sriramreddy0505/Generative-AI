1.Single-turn and multi-turn chat models
These are two important concepts.
A. Single-turn chat
Single-turn means the user asks one question and the model gives one answer.
Example:
User: What is Python?
LLM: Python is a high-level programming language.
If you ask another question, the model does not automatically remember the previous conversation.
B. Multi-turn chat
Multi-turn means the model handles multiple questions while maintaining conversation context.
 The important difference:
- Single-turn: Each prompt is independent.
- Multi-turn: Previous messages are included in the next prompt, allowing contextual answers.
Remember: A chat model does not necessarily remember conversations automatically. Your application must maintain and pass the conversation history.
 3. What is Hugging Face Transformers?
  Transformers is a Python library that allows us to download, load and run pretrained AI models.
For example, we can use Transformers to:
- Generate text.
- Answer questions.
- Summarize documents.
- Translate languages.
- Classify text.
- Process images using supported models.
The library provides a function called pipeline().
What is pipeline()?
A pipeline is a simple way to perform an AI task without manually writing all the model-processing code.
Code	                      Meaning
pipeline	                  Imports the pipeline function
text-generation           	Specifies the task
gpt2	                     Specifies the pretrained model
generator	                Stores the pipeline
generator()	                Sends a prompt to the model
print()	                   Displays the output
 4. Create a prompt and get an answer
  Why FLAN-T5-small?

It is a relatively small instruction-tuned model suitable for learning and basic question-answering experiments.
Expected output will be similar to:
User Prompt:
Explain machine learning in simple words.
LLM Answer:
Machine learning is a type of artificial
intelligence that allows computers to learn
from data and make predictions.
  5. What is LangChain?
   LangChain is a framework for building applications using language models.

Suppose you want to build:
- AI chatbots.
- Question-answering applications.
- PDF question-answering systems.
- Document summarization applications.
- Multi-turn conversational applications.
LangChain helps connect different components.
  6. What is wrapping a pipeline?
This is an important topic in your practical session.
Now you want to use that same pipeline inside LangChain.
You can use a wrapper called:
HuggingFacePipeline
A wrapper connects an existing Transformers pipeline to LangChain so it can be used with LangChain

  8. Create llm_latest.py
Now create a Python file:

from transformers import pipeline
from langchain_huggingface import HuggingFacePipeline
from langchain_core.prompts import PromptTemplate
# STEP 1: Load Transformers model
model_id = "google/flan-t5-small"
pipe = pipeline(
    "text2text-generation",
    model=model_id
)
# STEP 2: Wrap Transformers pipeline
llm = HuggingFacePipeline(
    pipeline=pipe
    )
# STEP 3: Create prompt template
prompt = PromptTemplate.from_template(
    "Answer the following question clearly: {question}"
)
# STEP 4: Connect prompt and LLM
chain = prompt | llm
# STEP 5: Single-turn chat
def single_chat():

    question = input("Enter your question: ")
    answer = chain.invoke({
        "question": question
    })

    print("\nAI Answer:", answer)
# STEP 6: Multi-turn chat
def multi_chat():

    history = []

    print("\nStart chatting!")
    print("Type 'exit' to stop.")
    while True:

        question = input("\nYou: ")

        if question.lower() == "exit":
            break

        conversation = ""

        for user_msg, ai_msg in history:
            conversation += (
                f"User: {user_msg}\n"
                f"Assistant: {ai_msg}\n"
            )

        full_prompt = (
            conversation +
            f"User: {question}\n"
            "Assistant:"
        )

        answer = llm.invoke(full_prompt)

        print("\nAI:", answer)

        history.append((question, answer))
# STEP 7: Main menu
print("===== LLM CHAT APPLICATION =====")
print("1. Single-turn chat")
print("2. Multi-turn chat")
choice = input("Select your option: ")
if choice == "1":
    single_chat()
elif choice == "2":
    multi_chat()
else:
    print("Invalid choice!")
  
