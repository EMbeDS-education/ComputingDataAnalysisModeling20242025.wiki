Please use the right-sidebar to navigate the pages of interest.

**Instructor**: Paolo Ferragina (paolo.ferragina@santannapisa.it) 
 
**Language**: English

**Duration**: 20h, January-May 2025.

**Room**: TBD

**Description**:  The goal of this course is to introduce with a light technical, yet rigorous, educational approach the main methodologies, algorithms, and AI techniques that underlie the design of modern search engines and, in general, Information Retrieval systems. The lectures will be structured so that we will describe, study, and analyze the main components of a search engine: Crawler, Parser, Indexer, Query resolver, Query and Document annotator, and Results Ranker. We will also deal with the novel Generative AI tools and how they contribute to shaping a new search task. The structure of the lectures will also allow us to talk about text mining and text analytics in general, thus stimulating multi-disciplinary discussions that pertain to other applications, not limited to (web) search.

**Materials**: C.D. Manning, P. Raghavan, H. Schutze. [Introduction to Information Retrieval](http://nlp.stanford.edu/IR-book/information-retrieval-book.html). Cambridge University Press, 2008. 
Slides and other support materials for this course will be made available through this repository.

**Attendance**: We expect lectures and hands-on sessions to be held **in presence**.

**Topics of the lectures**: This is a tentative schedule of the topics, just to give an idea of the content of the course.

- Topic 1 (Introduction): 
  - Modern IR, not just search engines! Web search engine's structure. 
  - The Inverted List (IL): dictionary + postings. 
  - The boolean retrieval model. How to implement AND, OR, and NOT queries, and their time complexities. 
  - The IL with positional information: solving phrase queries and proximity queries. Zone indexes.

- Topic 2 (Storage): 
  - Posting list compression and its codes: gamma, variable bytes (t-nibble), PForDelta, Elias-Fano.
  - Document compression: a sketch on gzip for individual docs and group of docs.
  - Document dedup (exact or approximate): Classic versus Locality-sensitive hashing (LSH)
  - LSH: basics, hamming distance (proof of the probability bounds), shingling & Jaccard similarity (min-hashing), Cosine similarity.
  - LSH use in an off-line and in an on-line setting. 

- Topic 3 (Parsing): 
  - 





