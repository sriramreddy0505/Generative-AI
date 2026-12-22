1. Project folder structure
Create this structure inside your D drive
 D:\myproject
│
├── venv/
│
├── 01_addition.py
├── 02_textbox.py
├── 03_text_identification.py
├── 04_image_identification.py
├── 05_flan.py
├── 06_godel.py
├── 07_uichat.py
│
├── requirements.txt
├── README.md
└── .gitignore
   File	Purpose
01_addition.py	            Addition calculator
02_textbox.py	              Textbox demonstration
03_text_identification.py 	Positive/negative text classification
04_image_identification.py	Image classification
05_flan.py	                FLAN-T5 text generation
06_godel.py	                GODEL conversational generation
07_uichat.py              	Chatbot interface
    2. Install all libraries
Open VS Code → Terminal → New Terminal.
Run:
D:
cd myproject
.\venv\Scripts\Activate.ps1
python -m pip install streamlit transformers torch pillow sentencepiece
    3. Application 1 – Simple addition
       import streamlit as st
st.title("Simple Addition Calculator")
st.write("Enter two numbers to calculate their sum.")
num1 = st.number_input("Enter first number", value=0.0)
num2 = st.number_input("Enter second number", value=0.0)
if st.button("Calculate"):
result = num1 + num2
st.success(f"Addition Result: {result}")
explanation:

 - st.title() displays the application heading.
- st.number_input() accepts numbers.
- st.button() creates a button.
- num1 + num2 performs addition.
- st.success() displays the result.
  
  4. Application 2 – Textbox
     
import streamlit as st
st.title("Textbox Application")
name = st.text_input("Enter your name")
age = st.number_input(
    "Enter your age",
    min_value=1,
    max_value=100,
    value=20
)

city = st.text_input("Enter your city")
if st.button("Submit"):
      if name.strip() and city.strip():

        st.success("Information submitted!")
        st.write("Name:", name)
        st.write("Age:", age)
        st.write("City:", city)
 else:
        st.warning("Please enter your name and city.")
       
        5. Application 3 – Text identification
        This application uses a pretrained Transformer model to identify positive or negative sentiment.
     code:
     
import streamlit as st
from transformers import pipeline
st.title("AI Text Identification")
st.write("Enter a sentence to identify its sentiment.")

@st.cache_resource
def load_model():

    return pipeline(
        "sentiment-analysis",
        model="distilbert/distilbert-base-uncased-finetuned-sst-2-english"
    )

classifier = load_model()
text = st.text_area("Enter your sentence")
if st.button("Identify Text"):

    if text.strip():

        result = classifier(text)

        st.subheader("Prediction")

        st.write("Sentiment:", result[0]["label"])

        st.write(
            "Confidence:",
            f"{result[0]['score']:.2%}"
        )

    else:
        st.warning("Please enter some text.")
        input:
        I love learning artificial intelligence.
        expected output:
        Sentiment: POSITIVE
       Confidence: 99%
        6. Application 4 – Image identification
        
import streamlit as st
from transformers import pipeline
from PIL import Image
st.title("AI Image Identification")
@st.cache_resource
def load_model():

    return pipeline(
        "image-classification",
        model="google/vit-base-patch16-224"
    )

classifier = load_model()

uploaded_file = st.file_uploader(
    "Upload an image",
    type=["jpg", "jpeg", "png"]
)

if uploaded_file is not None:

    image = Image.open(uploaded_file).convert("RGB")

    st.image(
        image,
        caption="Uploaded Image",
        use_container_width=True
    )

    if st.button("Identify Image"):

        results = classifier(image)

        st.subheader("Image Predictions")

        for result in results[:3]:

            st.write(
                result["label"],
                f"{result['score']:.2%}"
            )


Explanation:
- file_uploader() allows image uploads.
- Image.open() reads the image.
- classifier(image) predicts the image category.
- results[:3] displays the top three predictions.
  

   
