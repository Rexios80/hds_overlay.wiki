# Basic example
![CSS Example](https://github.com/Rexios80/Health-Data-Server-Overlay/raw/master/readme_assets/cssExample.png)
```
.hrText {
    color: black !important; /* Change text color to black. "!important" is required or it will not work. */
    font-family: Arial, sans-serif; /* Change font to Arial */
    text-shadow: 0 0; /* Remove text shadow */
    font-size: 700%; /* Change font size */
}
.calText {
    color: black; /* "!important" is not necessary for this one */
    font-family: Arial, sans-serif;
    text-shadow: 0 0;
    font-size: 700%;
}
.hrText::after {
    content: "bpm"; /* Add "bpm" after the hrText */
    font-size: 25%; /* Make the font size smaller */
}
.calText::after {
    content: "cal"; /* Add "cal" after the calText */
    font-size: 25%;
}
.cal { left: 400px; } /* Move the calories over to make room */
```

# Heart rate inside the image
![CSS Example 2](https://github.com/Rexios80/Health-Data-Server-Overlay/raw/master/readme_assets/cssExample2.png)
```
.hrText {
    position: absolute; /* Show text over heart image */
    width: 100%; /* Text width matches image width */
    color: white !important; /* Change text color to white. "!important" is required or it will not work. */
    font-size: 180%; /* Change font size */
    text-align: center; /* Center text horizontally in heart image */
    margin-left: 0; /* Remove left margin */
    margin-top: -5px; /* Move text up within heart image */
}
```