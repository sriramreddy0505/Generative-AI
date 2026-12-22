1. What are we building?
We are building an AI chatbot where a user can ask questions and the chatbot generates answers using a language model.
2.understanding the four python files?
 A. What is FLAN-T5?
FLAN-T5 is an instruction-tuned language model developed by Google.

It can perform tasks such as:
- Answering questions.
- Summarizing text.
- Translating languages.
- Following text instructions.
  input:
  What is machine learning?
  output we expected:
  Machine learning is a branch of artificial
intelligence that enables computers to learn
from data and make predictions.
 B. What is GODEL?
GODEL is a conversational language model from Microsoft.
It is designed for dialogue and can use conversational context and grounded information.
input:User: Hello!
User: How are you?
output:
Hello! I'm doing well. How can I help you today?
    3. Create your project folder
  D:
cd myproject
  and u can create this structure
  D:\myproject
│
├── flan.py
├── godel.py
├── uichat.py
├── di.py
│
└── requirements.txt
     4. Install the required libraries
Activate your virtual environment:
venv\Scripts\activate
  pip install transformers torch sentencepiece streamlit

  These libraries provide:
- transformers – loads pretrained language models.
- torch – executes the models.
- sentencepiece – supports model tokenization.
- streamlit – creates the chatbot interface.
    5. Create flan.py
This file loads the FLAN-T5 model and generates responses.

from transformers import AutoTokenizer, AutoModelForSeq2SeqLM
MODEL_NAME = "google/flan-t5-small"
tokenizer = AutoTokenizer.from_pretrained(MODEL_NAME)
model = AutoModelForSeq2SeqLM.from_pretrained(MODEL_NAME)
def flan_response(question):

    inputs = tokenizer(
        question,
        return_tensors="pt",
        truncation=True
    )

    outputs = model.generate(
        **inputs,
        max_new_tokens=100
    )

    answer = tokenizer.decode(
        outputs[0],
        skip_special_tokens=True
    )

    return answer

    we can understand the lines:
    1. AutoTokenizer converts text into tokens.
2. AutoModelForSeq2SeqLM loads the FLAN-T5 model.
3. tokenizer() converts your question into model input.
4. model.generate() generates an answer.
5. tokenizer.decode() converts generated tokens into readable text.
        6. Create godel.py
This file loads the Microsoft GODEL model.
  code:
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM
MODEL_NAME = "microsoft/GODEL-v1_1-base-seq2seq"
tokenizer = AutoTokenizer.from_pretrained(MODEL_NAME)
model = AutoModelForSeq2SeqLM.from_pretrained(MODEL_NAME)

def godel_response(question):

    input_text = (
        "Instruction: given a question, "
        "generate a response. "
        "Question: " + question
    )

    inputs = tokenizer(
        input_text,
        return_tensors="pt",
        truncation=True
    )

    outputs = model.generate(
        **inputs,
        max_new_tokens=100
    )

    answer = tokenizer.decode(
        outputs[0],
        skip_special_tokens=True
    )

    return answer
    Here, GODEL receives an instruction and a question, then generates a conversational response.
         7. Create uichat.py
This is the main chatbot application.
It allows users to enter questions and choose which model generates the answer.
  code: 
  
import streamlit as st
from flan import flan_response
from godel import godel_response

st.set_page_config(
    page_title="My AI Chatbot",
    page_icon="🤖"
)

st.title("🤖 My AI Chatbot")
st.write("Ask me anything!")
model_choice = st.selectbox(
    "Choose your AI model",
    ["FLAN-T5", "GODEL"]
)

question = st.text_input(
    "Enter your question:"
)

if st.button("Generate Response"):

    if question.strip():

        with st.spinner("AI is thinking..."):

            if model_choice == "FLAN-T5":
                answer = flan_response(question)

            else:
                answer = godel_response(question)

        st.subheader("Chatbot Response")
        st.success(answer)

    else:
        st.warning("Please enter a question.")

        


