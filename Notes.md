`Low_memory` controls how pandas reads the file, and it mostly affects column data types.

`low_memory=True` (the default): pandas reads the file in chunks to save memory. It guesses each column's dtype per chunk, then combines the chunks.

`low_memory=False` : pandas reads the whole file at once, then decides each column's dtype using all the values.
