# JPDB Data Model and Data Retrieval Library Design

## Overview
The goal of this project is to create a flexible database of Japanese kanji and vocabulary which can be used to support learning applications for various language learners. While a long term goal is to maintain rich information like audio files for pronunciations, relevant images, or kanji stroke order, in the first phase we will focus on storing only high priority and technically simple data, primarily definitions, kana, and JLPT level. We also plan to store state for users so that they can curate lists of kanji or vocab that are relevant to their interests or concerns.

On top of this database, we also aim to provide a data retrieval library which will make it simple to either perform lookups of individual kanji or vocab, or by retrieving lists curated either by the user, or by the database admins

## Requirements
1. When retrieving a Kanji, the following information should be present in Phase 1:
	* Encoded character
	* Comma separated encoded On'yomi pronunciations in order of decreasing frequency of usage
	* Comma separated encoded Kun'yomi pronunciations in order of decreasing frequency of usage
	* Primary definition of the kanji
	* Comma separated list of alternate definitions
	* Comma separated list of encoded Example words that use the Kanji
	* JLPT level of the Kanji
	* Example sentence using the kanji in a literal sense
	* Example sentence using the kanji in a figurative sense
2. When retrieving a Vocab word or phrase, the following information should be present in Phase 1:
	* Encoded term
	* Encoded pronunciation of the term
	* Primary definition of the term
	* Comma separated list of alternate definitions
	* Comma separated list of encoded Kanji that are included in the term
	* Field indicating which part of speech the term is
	* Field indicating whether a verb is transitive or intransitive
	* Example sentence using the term in a literal sense
	* Example sentence using the term in a figurative sense
3. An admin should be able to freely edit the Kanji and Vocab data
	* An admin should be able to add a Kanji or Vocab by providing the data to be placed in each field
	* An admin should be able to edit any Kanji or Vocab by providing the encoded kanji/term alongside the fields to be updated and the new data.
	* An admin should be able to delete any Kanji or Vocab by providing the encoded kanji/term
	* All of the above should also be possible in batches. (For example it should be possible to copy a spreadsheet to CSV and upload all terms without using one by one writes)
4. An admin should be able to add or remove a global tag from a Kanji or Vocab term which will be visible to all users who view that term.
5. A user should be able to add or remove a personal tag from a Kanji or Vocab term which will be visible only to them
6. It should be possible to retrieve a Kanji or Vocab term from the database by searching for the exact Kanji or Vocab term (e.g. to retrieve all information in the DB about the Kanji "間", you could search "間")
7. It should be possible to retrieve a list of Kanji or Vocab from the database by providing a global or personal tag, and getting back all terms marked with that tag.
8. It should be possible to retrieve a list of Kanji by searching a particular JLPT level
9. It should be possible to retrieve all tags for a single user

## Library API Design

#### Kanji Edit API
<pre><code> 
class Kanji:
	enc_character, // UTF-8 encoded Kanji
	onyomi_pros = None, // Comma separated UTF-8 on'yomi kana pronunciations in descending order of prevalence
	kunyomi_pros = None,  // Comma separated UTF-8 kun'yomi kana pronunciations in descending order of prevalence
	primary_eng_def = None,  // Most prevalent english definition of the kanji
	alt_eng_defs = None,  // Comma separated english definitions of the kanji
	examp_words = None, // Comma separated list of words/terms using this kanji (UTF-8 encoded)
	jlpt_lvl = None, // Integer JLPT level, -1 to indicate unknown/undefined
	ex_lit_sentence = None, // Example sentence using the kanji for its literal meaning (UTF-8 encoded)
	ex_fig_sentence = None // Example sentence using the kanji figuratively (UTF-8 encoded)
	
add_kanji(kanji) 
batch_add_kanji(kanji_list)
edit_kanji(kanji) 
batch_edit_kanji(kanji_list)
delete_kanji(kanji)
batch_delete_kanji(kanji_list)
add_tag(kanji, user_id, tag_id)
remove_tag(kanji, user_id, tag_id)
</code></pre>

#### Vocab Edit API
<pre><code> 
class Vocab:
	enc_vocab, // UTF-8 encoded vocab term
	pronuns = None, // Comma separated list of pronunciations in decreasing order of prevalence (UTF-8 encoded)
	primary_eng_def = None,  // Most prevalent english definition for the term
	alt_eng_defs = None, // Comma separated list of alternate english definitions of the term
	comp_kanji = None, // Comma separated list of kanji used in the term (UTF-8 encoded)
	part_of_speech = None, // Enum indicating which part of speech the term is classified as
	transitivity = None, // An enum indicating whether a verb is transitive or not. Unused for non-verbs
	ex_lit_sentence = None, // Example sentence using the term for its literal meaning (UTF-8 encoded)
	ex_fig_sentence = None // Example sentence using the term figuratively (UTF-8 encoded)
	
add_vocab(vocab) 
batch_add_vocab(vocab_list)
edit_vocab(vocab) 
batch_edit_vocab(vocab_list)
delete_vocab(vocab)
batch_delete_vocab(vocab_list)
add_tag(vocab, tag_id, user_id = "admin")
remove_tag(vocab, tag_id, user_id = "admin")
</code></pre>

### Search API
<pre><code> 
get_tags_for_user(user_id)
get_kanji_with_tag(tag_id, user_id = "admin")
get_vocab_with_tag(tag_id, user_id = "admin")
get_kanji(kanji)
get_vocab(vocab)
</code></pre>

### Nuances of API
1. When adding kanji or vocab, there will be validations to ensure that at least the character, one or more pronunciations, and one or more definitions is provided. All other fields can be left empty and will be filled in with default values
2. When deleting or retrieving kanji or vocab, the argument provided need only be a kanji or vocab with only the encoded character/term filled in. The response will be the fully detailed kanji or vocab object.
3. Global tags will structurally be the same as local tags, but will be identified by the user_id field "admin". So to look up a personal tag, search for tag+personal user id, and to look up a global tag, search for tag+"admin"
4. When a non-None JLPT level is added to a kanji, the library will behind the scenes create a global tag called JLPT_X where X is the level. If a kanji's JLPT field is edited or the kanji is deleted, this tag will be modified accordingly

## Data Model

![enter image description here](https://i.imgur.com/Rm60H04.png)
Some changes were made to the datamodel, but the original image file were lost. Changes are detailed here
1. The username field in the User table should not be duplicated, it should only be the primary key of that table.
2. Foreign keys are incorrectly labeled. We will not use foreign keys in this data model.
3. The Tag table should have a "term_type" text field to indicate whether a term is kanji or vocab.
4. SQLite doesn't use varchar. All uses should be replaced with the Text type

## SQL Query Design
### Kanji Edit
#### Add Kanji
<pre><code>
INSERT INTO kanji (enc_char, onyomi_pros, kunyomi_pros, prim_eng_def, alt_eng_defs, ex_words, jlpt_lvl, ex_lit_sent, ex_fig_sent)
VALUES 
	(...),
	(...),
	...
</code></pre>
In the above, the kani_id field will be generated automatically using the AUTOINCREMENT defined in table creation. The each "(...)" will represent the values of a single kanji and will be filled in by the library at runtime. The number of "(...)" is determined by the batch size, or the number of kanji requested to be added, if that amount is smaller (this will frequently be the case with single inserts we expect to be common)
#### Edit  Kanji
<pre><code>
UPDATE kanji 
SET
	onyomi_pros = ..., 
	kunnyomi_pros = ..., 
	...
WHERE
	enc_char = ...
</code></pre>
The "SET" section should be filled with the fields and values to be updated. These will both be determined by the library at runtime. SQL doesn't support efficient batch updates that fit our use case, the only way to hack it is to play around with the WHERE condition to match multiple kanji, or some other field, and vary the fields/values to be updated using case statements. However this becomes very complex and inefficient to the point it's likely more effective to use  multiple update queries rather than a single batch query.
#### Delete Single Kanji
<pre><code>
DELETE FROM kanji 
WHERE enc_char = ...
</code></pre>

#### Delete Batch Kanji
<pre><code>
DELETE FROM kanji 
WHERE enc_char IN (..., ..., ...) 
</code></pre>
### Vocab Edit
#### Add Vocab
<pre><code>
INSERT INTO vocab (enc_term, pros, kunyomi_pros, prim_eng_def, alt_eng_defs, comp_kanji, part_of_speech, transitivity, ex_lit_sent, ex_fig_sent)
VALUES 
	(...),
	(...),
	...
</code></pre>
#### Edit  Vocab
<pre><code>
UPDATE vocab 
SET
	pros = ..., 
	prim_eng_def = ..., 
	...
WHERE
	enc_term = ...
</code></pre>

#### Delete Single Vocab
<pre><code>
DELETE FROM vocab
WHERE enc_term = ...
</code></pre>

#### Delete Batch Vocab
<pre><code>
DELETE FROM vocab
WHERE enc_term IN (..., ..., ...) 
</code></pre>

### User Edit
#### Add User
<pre><code>
INSERT INTO user (username)
VALUES 
	(...)
</code></pre>
#### Delete Single User
<pre><code>
DELETE FROM user
WHERE username = ...
</pre></code>

### Tag Edit
#### Add Tag
<pre><code>
INSERT INTO tag (username, tag_id, term_id, term_type)
</code></pre>

#### Remove Tag
<pre><code>
DELETE FROM tag 
WHERE
	username = ...,
	tag_id = ...,
	term_id = ..., 
	term_type = ...
</code></pre>

### Search
#### Get Tags for User
<pre><code>
SELECT DISTINCT tag_id
FROM tag
WHERE
	tag.username = ...
</code></pre>

#### Get Kanji with Tag
<pre><code>
SELECT *
FROM tag
LEFT JOIN kanji ON
	tag.term_id = kanji.kanji_id
WHERE
	tag.term_type = "kanji"
	tag.username = ...
	tag.tag_id = ...
</code></pre>

#### Get Vocab with Tag
<pre><code>
SELECT *
FROM tag
LEFT JOIN vocab ON
	tag.term_id = vocab.term_id
WHERE
	tag.term_type = "vocab"
	tag.username = ...
	tag.tag_id = ...
</code></pre>
#### Get Kanji
<pre><code>
SELECT *
FROM kanji
WHERE
	enc_char = ...
</code></pre>
#### Get Vocab
<pre><code>
SELECT *
FROM vocab
WHERE
	enc_term = ...
</code></pre>

## Technical Decisions
### Library Language Choice
#### Option 1: Python - RECOMMENDED
* Pros:
	* The applications planned to be built on this library are expected to use Python as well. Making the library in python avoids any porting concerns
	* The simplicity/readability of Python is ideal for use in a hobbyist team without experience in enterprise software
* Cons:
	* Python's dynamic typing will have impact on performance and debugability
	* Will require personal ramp up time to learn some python details like testing frameworks, creating and using modules, and language specific OOP conventions'
#### Option 2: Java
* Pros:
	* Likely more performant
	* Greater personal experience with end to end development
* Cons:
	* Verbosity an obstacle to developers without Java experience
	* Portability issues unless all components developed in Java
### SQL Server Implementation
#### Option 1: SQLite - RECOMMENDED
* Pros:
	* File based structure makes SQLite ideal for use embedded within a single device, which fits well with the plan to start off running on a single machine
	* Comparisons note that SQLite is ideal for small, low to medium traffic applications like ours
	* Python by default has library to interact with SQLite
	* Simple process to transport database as needed
	* Simple configuration ideal for lightweight project
* Cons:
	* Embedded SQL database is not scalable to very large amounts of data
	* Significant growth will definitely require move away from single host database solution
#### Option 2: MySQL
* Pros:
	* Heavy duty database scales easily with project scope
* Cons:
	* No default integration with Python
	* Not easily transportable
	* Difficult to configure
#### Option 3: PostgreSQL
* Pros:
	* Heavy duty implementation scalable for large project scope
* Cons:
	* Not as performant as lightweight SQLite for simple use cases
	* Better suited to data analysis than standard database functionality when compared to MySQL
### Encoding Scheme
#### Option 1: UTF-8
* Pros:
	* Simplest implementation
	* Treated as current industry standard
	* Wide support 
* Cons:
	* Some risk of incompatibility with legacy systems. Older technologies potentially including online dictionaries still use JIS X 0208
#### Option 2: JIS X 0208
* Pros:
	* Currently the most widely adopted Japanese language encoding
* Cons:
	* On the decline in popularity
	* English language support materials more rare than UTF-8


## Future Improvements
### Feature Additions
1. Further enrich the Kanji or Vocab data with new fields including
	* Link to an image showing the stroke order for Kanji
	* Link to admin or individually curated images
	* The radicals making up the data
	* Mnemonic devices for remembering terms (a. la. Wanikani)
	* The formality level of vocab when relevant
	* Links to audio files demonstrating term pronunciation 
	* Alternate kana/pronunciation of terms across various regions/dialects
2. Add Radicals as a third data type stored in the database
3. Add linking between related Kanji and Vocab (e.g. when a user looks at the example words using a Kanji, we may want to provide additional information like definition and kana)
4. Build more robust searching capabilities. Currently the only planned search functionality is through tags or providing the exact Kanji or vocab term. It would be ideal to be able to provide partial or nearly correct information on any of the Kanji, kana, or definition, and pull up all relevant results
5. Add user proficiency tracking in such a way that automated strategies like SRS can be implemented to maximize retention
### Tech Backlog
1. Implement caching (consider [Guava](https://github.com/google/guava))  for SQL queries to manage latency