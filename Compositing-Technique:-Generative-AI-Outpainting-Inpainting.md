# Overview
The recent advancements in generative AI has opened many creative opportunities in all facets of multimedia production. One particular area in generative AI that has seen immense improvement in recent months is AI image generation. Consumer-grade tools such as Dalle-2, Dalle-3, Stable Diffusion, Midjourney, and Photoshop's generative fill/expand make compositing techniques that were previously only possible for high budget productions accessible to small production teams and solo creators. Two especially noteworthy compositing techniques that stemmed from AI image generation are outpainting and inpainting. Out of these image generators, only Dalle-2, Stable Diffusion, and Photoshop's generative fill/expand support inpainting and outpainting.


# Outpainting

Outpainting involves AI extending the boundaries of an image or video beyond its original frame, creating a seamless expansion of the scene that appears naturally consistent with the existing content.

| Before | After |
|--------|-------|
| ![mona-lisa_custom-31a0453b88a2ebcb12c652bce5a1e9c35730a132-s1100-c50](https://github.com/lbare/CSC461_Project/assets/47171417/d452357d-9cba-4859-9f07-733a35dfc035) | ![monalisa](https://github.com/lbare/CSC461_Project/assets/47171417/bf43494c-0113-4528-84b1-c90bc354faac) |

### Example Uses
* Modify an image or stationary video's aspect ratio without cropping 
* Generate part of a frame to center or reposition the subject without the need for reshooting
* Simulate higher resolution than what the photo/video was shot at natively
* Generating a "fake" video set that would be costly to set up otherwise
* Background extension to a video when applying post-shooting motion effects like camera shake. Previously this would require cropping into the video.
* Consistent expanded backgrounds for video with _moving _frame [2]
* Many, many more...

# Inpainting
Inpainting involves AI filling in missing or damaged parts of an image or video, such as removing objects, repairing scratches, or restoring corrupted areas to make them look as if they were never altered.

| Before | After |
|--------|-------|
| ![mona-lisa_custom-31a0453b88a2ebcb12c652bce5a1e9c35730a132-s1100-c50](https://github.com/lbare/CSC461_Project/assets/47171417/d452357d-9cba-4859-9f07-733a35dfc035) | ![monalisahat](https://github.com/lbare/CSC461_Project/assets/47171417/053219fd-f2ca-4352-a778-b5ce5b9b26c0) |

### Example Uses
* Blending different elements from multiple images seamlessly, especially when combining elements that didn't originally have the same background
* Restoring old photos and videos by removing scratches, faded areas, or other visual artifacting
* Restoring corrupted data or heavy artfacting in streamed visual media
* Replacing objects within frame of a video set (e.g. replace a garbage can with a nice closet)
* Removing unwanted objects in frame such as other tourists in a photo
* Many, many more...

# Real Example of Inpainting and Outpainting Together
Recently I ([@markmotet](https://www.github.com/markmotet)) worked on a video edit where I wanted to make Black Widow in scene from The Winter Soldier look like she disappeared after getting shot. 

Before outpainting/inpainting, this process looked like this:

1. Screenshot a frame of the video
2. Manually photoshop out Black Widow from the screenshot using Photoshop's stamp and healing brush tool (result would rarely look good)
3. Motion track the frame back over the original video
4. Apply a huge crop in to the new composite to stay within the bounds of the photoshopped frame

After outpainting/inpainting, this process looks like this:
1. Screenshot a frame of the video
2. Seamlessly photoshop out Black Widow from the screenshot using Photoshop's generative fill inpainting
3. Use Photoshop's generative expand outpainting to make the frame much larger than before
4. Motion track the new large frame back over the original video (no cropping required)

| Before | After | Final Result |
|--------|-------|--------------|
| ![BlackWidow1](https://github.com/lbare/CSC461_Project/assets/47171417/6def6563-51ef-45e9-b647-5c7ebc00f6be) | ![BlackWidow2](https://github.com/lbare/CSC461_Project/assets/47171417/0a7a48ba-a934-45ce-ac8b-ef1c1165e374) | ![ezgif-3-2f505d9aed](https://github.com/lbare/CSC461_Project/assets/47171417/dabf495b-a965-413f-bb5e-749d6c2a0a99) |

# Sources
[1] M. Haapoja, "Make FAKE Sets With This AI Tool For VIDEO," YouTube, Jul. 10, 2023. [Video]. Available: https://youtu.be/-DMU_pJ0YNY?si=SwQWHiViQkbsNwln. [Accessed: Nov. 6, 2023].

[2] L. Dehan, W. Van Ranst, P. Vandewalle, and T. Goedemé, "Complete and Temporally Consistent Video Outpainting," in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops, 2022, pp. 687-695.
