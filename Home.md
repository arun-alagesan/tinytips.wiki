Welcome to the tinytips wiki!

1. Excel Formula to generate JSON String from the column values

="{ ""guid"" : """&LOWER(A2)&""", ""name"" : """&B2&""", ""Age"" : """&C2&""", ""Department"" : """&D2&""" }, "

This looks so wired and complex string interpolation in the formula, but this yielded much simpler and quicker way to form the JSON object in the excel
