WizardSolver uses a function called **PossibleWords**[] to seek possible words.   
The following tutorial will show how it works.   
   
`PossibleWords[format_,testlist_]`   
The first argument **format** is a regular expression. It indicates some of the basic properties of the letters in the word.       
The second argument **testlist** is a list of tests separated by semicolons(;). They are the further restrictions of the word.     
## Regular Expression
We use @, # and * to represent a letter.      
@ means a vowel, # means a consonant, and * means an unknown letter.