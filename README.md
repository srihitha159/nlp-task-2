### About Dataset:

The Spam-Ham email dataset is processed using NLP techniques such as tokenization, stopword removal, and lemmatization, and converted into numerical embeddings to train machine learning models for spam detection.


### 1. Natural Language Processing (NLP)

NLP stands for Natural Language Processing. It is a branch of AI that helps computers understand, interpret, process, and generate human languages such as English, Telugu, and Hindi.

**Real-time Examples:**
- ChatGPT
- Google Translate
- Chatbots
- Spam Detection
- Voice Assistants

### 2. Vectors

A vector is an ordered collection of numerical values used to represent data mathematically.

In NLP, vectors represent words, sentences, and documents in numerical form so machine learning algorithms can process them.

**Example:**
`[0.2, 0.5, 0.8, 0.1]`

### 3. Embeddings

Embeddings are learned numerical representations of words, sentences, or other data in a vector space.

They help machine learning models capture similarities and relationships between words.

**Example:**
Words such as "King" and "Queen" can have related vector representations.

### 4. Tokenization

Tokenization is the process of splitting text into smaller units called tokens. Tokens can be words, sentences, or subwords.

**Example:**

Input: `I love Python`

Output: `["I", "love", "Python"]`

### 5. Stop Words Removal

Stop words are common words that are often removed during text preprocessing because they may provide limited information for a particular task.

**Examples:**
- is
- am
- are
- the
- a
- an
- and

**Example:**

Input: `I am learning Python`

Output: `["learning", "Python"]`

Note: Stop words should not always be removed because some words, such as "not", are important for understanding meaning.

### 6. Lemmatization

Lemmatization is the process of converting words into their meaningful dictionary base form, called a lemma.

**Examples:**

| Original Word | Lemma |
|---|---|
| Playing | Play |
| Studies | Study |
| Running | Run |
| Better | Good |

### 7. Stemming

Stemming is a text preprocessing technique that removes word endings to obtain a root-like form.

**Examples:**

| Original Word | Stem |
|---|---|
| Playing | Play |
| Studies | Studi |
| Connected | Connect |
| Helping | Help |

Unlike lemmatization, stemming may produce words that are not valid dictionary words.

### 8. Bag of Words (BOW)

Bag of Words is a text feature extraction technique that converts text into numerical vectors based on word frequency.

It creates a vocabulary of unique words and counts how many times each word appears in a document.

**Example:**

Documents:
- I love Python
- I love NLP

Vocabulary:
`["I", "love", "NLP", "Python"]`

Numerical Representation:

| Document | I | love | NLP | Python |
|---|---:|---:|---:|---:|
| I love Python | 1 | 1 | 0 | 1 |
| I love NLP | 1 | 1 | 1 | 0 |

### 9. Named Entity Recognition (NER)

NER stands for Named Entity Recognition.

It is an NLP technique used to identify and classify named entities in text.

**Common Entity Types:**
- PERSON
- ORGANIZATION
- LOCATION
- DATE
- MONEY

**Example:**

Sentence: `Ravi works at Google in Hyderabad.`

Output:
- Ravi – PERSON
- Google – ORGANIZATION
- Hyderabad – LOCATION

### 10. Natural Language Understanding (NLU)

NLU stands for Natural Language Understanding.

It is a part of NLP that helps computers understand the meaning, intention, and context of human language.

**Example:**

Input: `I want to book a ticket to Hyderabad.`

NLU identifies:
- Intent: Ticket Booking
- Destination: Hyderabad

### 11. TF-IDF

TF-IDF stands for Term Frequency–Inverse Document Frequency.

It is a text feature extraction technique used to calculate the importance of words in a document compared with a collection of documents.

It considers:
- Term Frequency (TF): How frequently a word appears in a document.
- Inverse Document Frequency (IDF): How rare or common the word is across the document collection.

 

##  Installation

Install the required Python libraries:

```bash
pip install numpy pandas scikit-learn nltk spacy jupyter
```

Download the spaCy English language model:

```bash
python -m spacy download en_core_web_sm
```

Download the required NLTK resources:

```python
import nltk

nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')
nltk.download('averaged_perceptron_tagger_eng')
nltk.download('punkt_tab')
```
 
 
 

 

This beginner-level NLP project helped me understand how computers process human language and convert text into numerical representations. By implementing different NLP preprocessing and feature extraction techniques, I gained practical knowledge of the basic concepts used in real-world NLP applications.
