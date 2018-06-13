1. Create a class with the name of your new font, and derive it from class BigFont

`class MyNewBigFont : BigFont`

2. Each BigFont object has a pointer to its display object, and this pointer is passed in the constructor. So you need a constructor like 


3. Being derived from base class BigFont requires you to implement following 2 memberfunctions  : 
initialize()
print()

4. Most likely you will need to define some custom LCD characters, so I suggest you store the pixel data into a private member customCharData[]

5. Somehow your to-be-displayed ASCII-character will be constructed from multiple (custom or standard) LCD characters. Eg, for a 2x2 BigFont, you will need 4 LCD characters per single BigFont character. I suggest you store this into a private member fontData[]

6. You could support the complete ASCII table, but it is more likely to only support a subset, eg. [0-9] or [A-Z]. In that case, you need to find the offSet into fontData[] for each character to be displayed, and I suggest you do that with a private member function getOffset()
