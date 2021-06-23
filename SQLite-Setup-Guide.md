# JPDB SQLite Setup Guide



## SQLite Installation

1. Download the appropriate pre-compiled binary from the [SQLite Download Page](https://www.sqlite.org/download.html) (If using Windows be sure to select the "sqlite-tools..." download, not the "sqlite-dll").
2. Place the sqlite3 executable in a safe location where it won't be deleted or moved in the future (I placed it directly on my C:// drive, which isn't ideal, but should be fine for now)
3. Add the sqlite3 folder to your PATH variable. How to do this depends on your operating system. Just google "how to set PATH variable on [Windows/Mac/Linux/etc.]


## Create Databases

1. Start up sqlite3 from the command line with the command <code>sqlite3 jp.db</code>
2. Create the users table 
	<pre><code>
	CREATE TABLE users (
		username TEXT PRIMARY KEY
	);
	</code></pre>
3. Create the kanji table 
	<pre><code>
	CREATE TABLE kanji (
		kanji_id INTEGER PRIMARY KEY AUTOINCREMENT,
		enc_char TEXT NOT NULL,
		onyomi_pros TEXT,
		kunyomi_pros TEXT,
		prim_eng_def TEXT,
		alt_eng_defs TEXT,
		ex_words TEXT,
		jlpt_lvl TEXT,
		ex_lit_sent TEXT,
		ex_fig_sent TEXT,
		is_irreg INTEGER,
		irreg_descrip TEXT
	);
	</code></pre>
4. Create the vocab table 
	<pre><code>
	CREATE TABLE vocab (
		vocab_id INTEGER PRIMARY KEY AUTOINCREMENT,
		enc_term TEXT NOT NULL,
		pros TEXT,
		prim_eng_def TEXT,
		alt_eng_defs TEXT,
		comp_kanji TEXT,
		part_of_speech TEXT,
		transitivity TEXT,
		ex_lit_sent TEXT,
		ex_fig_sent TEXT,
		is_irreg INTEGER,
		irreg_descrip TEXT
	);
	</code></pre>
5. Create the tags table
	<pre><code>
	CREATE TABLE tags (
		username TEXT,
		tag_id TEXT,
		term_id INTEGER,
		term_type TEXT,
		PRIMARY KEY (username, tag_id, term_id, term_type)
	);
	</code></pre>
