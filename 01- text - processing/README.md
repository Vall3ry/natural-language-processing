# 01. Text Processing & Normalization

## Overview
Text processing transforms raw, noisy human text into clean, standardized text before converting it into numbers for NLP models.

## Techniques Covered
1. **Lowercasing & Whitespace Normalization:** Standardizing case (`str.lower()`, `tf.strings.lower`) and collapsing extra spaces. *
2. **Noise & Punctuation Removal:** Stripping HTML tags, URLs, numbers, and symbols using Regular Expressions (`re` and `tf.strings.regex_replace`).
3. **Word Tokenization (Helper Step):** Splitting sentences into individual word tokens (`nltk.word_tokenize`) so word-level filters can be applied. *(Deep learning & subword tokenization are covered in Module 02.)*
4. **Stopword Removal:** Filtering high-frequency structural words (*"the", "is", "are"*) using NLTK—while keeping negation words when sentiment/meaning depends on them.
5. **Stemming vs. Lemmatization:**

| Technique | Tool | Example (`"studies"` / `"better"`) | Trade-off |
| :--- | :--- | :--- | :--- |
| **Stemming** | `PorterStemmer` | `"studi"` / `"better"` | Very fast rule-based chopping, but can create non-dictionary words. |
| **Lemmatization** | `WordNetLemmatizer` | `"study"` / `"good"` | Slower dictionary + grammar lookup, but returns valid root words. |
