<H3>ENTER YOUR NAME: T.GOSHANRAJAN </H3>
<H3>ENTER YOUR REGISTER NO.: 212225040098 </H3>
<H3>EX. NO.6</H3>
<H3>DATE: 02/12/2026</H3>
<H1 ALIGN =CENTER>Implementation of Semantic ANalysis</H1>
<H3>Aim: to perform Parts of speech identification and Synonym using Natural Language Processing (NLP) techniques. </H3> 
 <BR>
<h3>Algorithm:</h3>
Step 1: Import the nltk library.<br>
Step 2: Download the 'punkt', 'wordnet', and 'averaged_perceptron_tagger' resources.<br>
Step 3:Accept user input for the text.<br>
Step 4:Tokenize the input text into words using the word_tokenize function.<br>
Step 5:Iterate through each word in the tokenized text.<br>
•	Perform part-of-speech tagging on the tokenized words using nltk.pos_tag.<br>
•	Print each word along with its corresponding part-of-speech tag.<br>
•	For each verb , iterate through its synsets (sets of synonyms) using wordnet.synsets(word).<br>
•	Extract synonyms and antonyms using lemma.name() and lemma.antonyms()[0].name() respectively.<br>
•	Print the unique sets of synonyms and antonyms.
<H3>Program:</H3>

```PY
import nltk
from nltk.tokenize import word_tokenize
from nltk.corpus import wordnet

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('wordnet')
nltk.download('averaged_perceptron_tagger')
nltk.download('averaged_perceptron_tagger_eng')

text = input("Enter a sentence: ")

words = word_tokenize(text)

pos_tags = nltk.pos_tag(words)

for word, tag in pos_tags:
    print("\nWord:", word)
    print("POS Tag:", tag)

    if tag.startswith('VB'):

        synonyms = set()
        antonyms = set()

        for syn in wordnet.synsets(word):

            for lemma in syn.lemmas():

                synonyms.add(lemma.name())

                if lemma.antonyms():
                    antonyms.add(lemma.antonyms()[0].name())

        print("Synonyms:", synonyms)
        print("Antonyms:", antonyms)
```


<H3>Output</H3>
<img width="1597" height="700" alt="image" src="https://github.com/user-attachments/assets/8041b0e5-7029-4e30-8416-72bdc8851b19" />

<H3>Result:</H3>
Thus ,the program to perform the Parts of Speech identification and Synonymis executed sucessfully.
