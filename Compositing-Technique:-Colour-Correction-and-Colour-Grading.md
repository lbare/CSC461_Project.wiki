# Colour Science

The science of colour comes from how computers deal with representing the spectrum of visible light. Digital colours can be stored and represented as 3 integer values that represent red, green, and blue. A 16-bit image can represent 281 trillion colours using 16-bits for each R, G and B channel, which will seemingly cover every color visible to the naked eye, but not truly every single possible colour as the eye can only distinguish an estimated 10 million colors. When manipulating digital images, vector and matrix operations are a primary technique that compositing programs will make use of for computationally changing the color of an image. 


## Colour Correction

Colour correction as a concept and technique has been around since before the widespread use of digital cameras. Though, within this section we will focus the context of digital video editing when it comes to these techniques. Color correction at it's basic is the process of making mathematical changes and adjustments to an image to allow accurate representation of how the scene looked at the time of filming. When doing so, editors and colourists often adjust parameters such as exposure, white balance, shadows, and highlights (among others) to achieve a generally neutral image before being passed on to the grading process. This correction is applied in order to allow images from various cameras, lenses and shooting conditions to match for better continuity. Colour correction is often one of the first steps in video editing as it allows for more flexibility when it comes to things like visual effects and CGI.

![image](https://github.com/lbare/CSC461_Project/assets/47727379/b930427a-d818-4453-8b34-77c8feced959)

## Colour Grading

While "under the hood" colour grading is a somewhat identical process to colour correction, it allows the editor more flexibility and creativity when it comes to video manipulation. Colour grading is an important step when a video will be given a certain look with the purpose of creating a more immersive visual story. To help speed up the editing process, look-up tables (LUTs) can be applied to videos in most editing applications as a one click "preset". These look-up tables are a pre-calculated string of numbers ranging from 1 to 3 dimensional that allows for a computer to quickly process thousands of image values to produce a resulting graded image. While LUTs are not necessary to use, they are just a tool to help with editing efficiency. When colour grading manually, typical composition software applications offer a wide range of tools, often including the basics as mentioned with colour correction, as well as curves for precise adjustment of luminance, hue and saturation, colour wheels for highlights, shadows and midtones, to name a few.

![Lut-Free-Luts-Free-LUT-Downloads-Color-Grade-StudioBinder](https://github.com/lbare/CSC461_Project/assets/47727379/d5c37d85-6125-4f73-8c65-e6fd3443aaad)

## AI Assisted Tools

Many video compositing applications are starting to implement AI-assisted features with further promises of time-saving and creative improvements on a typical editor's workflow. One mainstream video editor by Adobe, called Premiere Pro, has implemented the following AI color tools in their recent update:
* Color match - simple color correction that can be applied from different images to ensure continuity of colors
* Face detection - allowing faces to be masked and have separate adjustments applied
* Auto color - making full image adjustments with a click

Similarly, a wide range of other standalone tools are offered and will surely continue to be developed in the years to come.

# Sources

[1] Video color correction, https://www.adobe.com/products/premiere/color-correction.html (accessed Nov. 7, 2023). 

[2] Color Grading 101 - Everything You Need to Know. YouTube, 2022. Available: https://youtu.be/pAh83khT1no?si=MmNOSUpeUdU0q4EB


