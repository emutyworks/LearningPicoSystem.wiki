## Resources
* [Getting started with PicoSystem and C++](https://learn.pimoroni.com/article/getting-started-with-picosystem-and-c++)
* [PicoSystem API Cheatsheet](https://learn.pimoroni.com/article/picosystem-api-cheatsheet)
* [PicoSystem libraries and examples](https://github.com/pimoroni/picosystem)

## Tools
* [Converter to PNG](http://emutyworks.com/picosystem/conv_png.php)  
Converter to create 12-bit color data from PNG images.

## Programming
* Download this file.  
https://github.com/emutyworks/LearningPicoSystem/tree/main/ViewPngImage  

1. Convert PNG image to 12-bit color data with [conversion tool](http://emutyworks.com/picosystem/conv_png.php).
2. Write the data created in "1." to "image_data.cpp".
3. Get [pimoroni/picosystem](https://github.com/pimoroni/picosystem).
4. Copy "CMakeLists.txt" "colour.cpp" and "image_data.cpp" to "picosystem/examples/colour".
5. cmake/make
6. Copy the created "colour.uf2" to PicoSystem.

* Result  

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/LearningPicoSystem/view_png_image.jpg" width="320">  

* Image drawing sample  

<a href="https://twitter.com/emutyworks/status/1473698697318141955"><img src="https://pbs.twimg.com/media/FHOhDRIaMAA-fgy?format=jpg&name=900x900" width="320"></a> 