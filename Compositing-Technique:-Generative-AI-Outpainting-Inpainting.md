# Overview
The recent advancements in generative AI has opened many creative opportunities in all facets of multimedia production. One particular area in generative AI that has seen immense improvement in recent months is AI image generation. Consumer-grade tools such as Dalle-2, Dalle-3, Stable Diffusion, Midjourney, and Photoshop's generative fill/expand make compositing techniques that were previously only possible for high budget productions accessible to small production teams and solo creators. Out of these image generators, only Dalle-2, Stable Diffusion, and Photoshop's generative fill/expand support inpainting and outpainting.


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

# Sources
[1] M. Haapoja, "Make FAKE Sets With This AI Tool For VIDEO," YouTube, Jul. 10, 2023. [Video]. Available: https://youtu.be/-DMU_pJ0YNY?si=SwQWHiViQkbsNwln. [Accessed: Nov. 6, 2023].

[2] L. Dehan, W. Van Ranst, P. Vandewalle, and T. Goedemé, "Complete and Temporally Consistent Video Outpainting," in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops, 2022, pp. 687-695.
