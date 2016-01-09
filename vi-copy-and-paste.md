
* yy - copy line into buffer
* P - Put = paste before the cursor
* p - put = paste after the cursor

* yw - copy a word (if you are in the beginning of a word) or copy from the cursor to the char before the next word
* yiw - if you are on the word but not in the beginning of the word and would like to copy the whole word.
* yb - copy from the cursor back to the beginning of a word. it does NOT include the current cursor location.
* y$ - copy from where the cursor is located until the end of the line 
* y0 - copy backward from where the cursor is located to the beginning of the line, the current cursor location is not included. 
* yf\<char\> - copy from where the cursor is located until the next <char>, including the character.

* v - start highlight the char will be copied, and y to copy the text including where the cursor is located.
* yG - send the text from the line where the cursor is located until the end of the file


