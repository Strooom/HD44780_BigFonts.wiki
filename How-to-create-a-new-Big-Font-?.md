**1.** Create a class with the name of your new font, and derive it from class BigFont  
`class MyNewBigFont : BigFont`

**2.** Each BigFont object has a pointer to its display object, and this pointer needs to be passed in the constructor of your new font. So you need a constructor declared as  
`MyNewBigFont(HD44780* theDisplay);`

implemented as  
`MyNewBigFont::MyNewBigFont(HD44780* theDisplay) : BigFont(theDisplay)`
    `{`
    `}`

**3.** Most likely you will need to define some custom LCD characters, so I suggest you store the pixel data into a  
`private :`  
`    const static unsigned char customCharData[];`
        
implemented as (for example)  
`const unsigned char  MyNewBigFont::customCharData[] =`  
    `{`  
    `0x1B, 0x1B, 0x00, 0x18, 0x18, 0x00, 0x18, 0x18,`  
    `0x1B, 0x1B, 0x00, 0x03, 0x03, 0x00, 0x03, 0x03,`  
    `0x18, 0x18, 0x00, 0x18, 0x18, 0x00, 0x1B, 0x1B,`  
    `0x03, 0x03, 0x00, 0x03, 0x03, 0x00, 0x1B, 0x1B,`  
    `0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1B, 0x1B,`  
    `0x1B, 0x1B, 0x00, 0x03, 0x03, 0x00, 0x1B, 0x1B,`  
    `0x1B, 0x1B, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,`  
    `0x1B, 0x1B, 0x00, 0x18, 0x18, 0x00, 0x1B, 0x1B`  
    `};`  

**4.** Being derived from base class BigFont requires you to implement  
`virtual void initialize();`

which will program the customCharData[] into the LCD  
`void MyNewBigFont::initialize()`  
    `{`  
    `// Set CGRam to specific values for this font`  
    `theDisplay->setCGRam(customCharData, 0);`  
    `theDisplay->setCGRam(customCharData + 8, 1);`  
    `theDisplay->setCGRam(customCharData + 16, 2);`  
    `theDisplay->setCGRam(customCharData + 24, 3);`  
    `theDisplay->setCGRam(customCharData + 32, 4);`  
    `theDisplay->setCGRam(customCharData + 40, 5);`  
    `theDisplay->setCGRam(customCharData + 48, 6);`  
    `theDisplay->setCGRam(customCharData + 56, 7);`  
    `}`  

**5.** Somehow your to-be-displayed ASCII-character will be constructed from multiple (custom or standard) LCD characters. Eg, for a 2x2 BigFont, you will need 4 LCD characters per single BigFont character. I suggest you store this into  
`const static unsigned char fontData[];`

implemented as (for example)  
`const unsigned char MyNewBigFont::fontData[] =`  
    `{`  
    `0,1,2,3,	// '0'`  
    `1,32,3,4,	// '1'`  
    `6,5,7,4,	// '2'`  
    `6,5,4,3,	// '3'`  
    `2,3,32,1,	// '4'`  
    `7,6,4,5,	// '5'`  
    `0,1,2,3,	// '6'`  
    `0,1,2,3,	// '7'`  
    `0,1,2,3,	// '8'`  
    `0,1,2,3	// '9'`  
    `};`  

**6.** You could support the complete ASCII table, but it is more likely to only support a subset, eg. [0-9] or [A-Z]. In that case, you need to find the offSet into fontData[] for each ASCII character to be displayed, and I suggest you do that with  
`private:`  
`    unsigned char* getOffset(unsigned char);`

**7.** Finally, being derived from base class BigFont requires you to implement  
`virtual uint8_t print(unsigned char* string, uint8_t row, uint8_t col);`

For every character in the string, you lookup the fontData[] and write it to the correct postion onto the display. No need to worry about exceeding rows and/or columns on the display, as the HD44780::write function takes care of that by ignoring everything which is outside of the displayable area.