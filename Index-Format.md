<p>I'm planning on using the following format for the search index, with the file itself being named SearchIndex.txt:</p>

<p>Line 1: number of files indexed</p>
<p>Line 2+: file index number + [space] + file path</p>
<p>Separator Line: three colons, to mark the start of the word list</p>
<p>All Other Lines: one word followed by comma separated file-position index pairs</p>

<p>In the program itself I've been reading everything into String ArrayLists, each element being a single line, in order to make editing the array and finding a word's position in its original file easier.</p>
