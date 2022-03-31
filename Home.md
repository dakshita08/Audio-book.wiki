#  Welcome to the Audio-book wiki!
 In this project, I will take you through how to convert a PDF to Audiobook using Python.
 An audiobook is a recording of a book.
 At the end of this project, you will learn to convert any pdf book into an audiobook

**Convert PDF to Audiobook using Python**
To convert a PDF to an audiobook you need to install some Python packages; pyttsx3, PyPDF2 & pdf plumber. All these packages can be easily installed by using the pip command; pip installs <package name>.
![image](https://user-images.githubusercontent.com/94787545/161062387-d779b4e5-6b6f-4870-9c7a-9a38b48006bc.png)1. 

After installing the above packages let’s import them and get started with the task:

import pyttsx3
import pdf plumber
import PyPDF2

**1. The first step is to give the location and name of the pdf file that we can convert to an audiobook:**
file = 'C:/Users/<user_name>/Desktop/Book.pdf'
![image](https://user-images.githubusercontent.com/94787545/161062981-8780c281-d6d4-4c22-9aa2-d85381cc746d.png)

**2.The second step is to get the number of pages present in the PDF file:**

#Creating a PDF File Object
pdfFileObj = open(file, 'rb')
# creating a pdf reader object
pdfReader = PyPDF2.PdfFileReader(pdfFileObj)
#Get the number of pages
#Creating a PDF File Object
pdfFileObj = open(file, 'rb')
# creating a pdf reader object
pdfReader = PyPDF2.PdfFileReader(pdfFileObj)
#Get the number of pages
pages = pdfReader.numPages

**3. Now we need to loop through the number of pages in the audiobook and then convert them into audiobooks by using text to speech:**

 speaker.say(text)
with pdfplumber.open(file) as pdf:
 #Loop through the number of pages
    for i in range(0, pages): 
      page = pdf.pages[i]
      text = page.extract_text()
      print(text)
      speaker = pyttsx3.init()
      speaker.say(text)
      speaker.runAndWait()
