# Overview
Datamoshing is an  artistic video editing effect that produces glitch like results. The technique involves manipulating the I-frames and P-frames of a compressed video to achieve the desired effect. There are two major sub-types of datamoshing: one where you delete certain I-frames to apply the predicted motion data of the video to the "wrong" frame (I-frame deletion), and one where you duplicate P-frames to create a swirling or sliding glitch effect (P-frame duplication). Most datamoshing video edits are achieved using an old, buggy version of Avidemux. Avidemux is an already outdated video editing software that had an issue in older versions that let the user manipulate these frames. A caveat is that in the versions that allow for datamoshing, crashing is prevalent which makes the process tedious and prone to progress loss. Glitch aesthetic was popularized in the 2000s, with a noteworthy mainstream example being in Kanye West's Welcome To Heartbreak music video [1].

# Examples

### I-Frame Deletion
https://github.com/lbare/CSC461_Project/assets/47171417/2ca73e60-dccc-4562-9eff-495a1d040b6f

### P-Frame Duplication
https://github.com/lbare/CSC461_Project/assets/47171417/fa7f09f5-0f98-4675-8851-7e6a8db72ae4

# Explanation

**I-Frames (Intra-Coded Frames)**: Keyframes that contain complete image data. They serve as reference points for the frames that follow.

**P-Frames (Predictive Frames)**: Keyframes that store only the changes from the previous frame. P-frames rely on the data from I-frames to make sense.

### I-Frame Deletion
Process: This involves removing certain I-frames from the video. When an I-frame is deleted, the video decoder tries to construct the image using only P-frames. Since P-frames are designed to work with specific I-frames, their misinterpretation leads to the application of incorrect motion or transformation data.

Effect: The result is a visual distortion where elements from previous scenes bleed into the current scene, creating a dreamlike, surreal quality. This technique can make stationary objects appear to move or transform in weird ways.

### P-Frame Duplication
Process: This involves duplicating P-frames within the video. By repeating these frames, the small motion changes are exaggerated.

Effect: This can create a swirling or sliding visual effect, as if the image is melting or shifting continuously. It emphasizes motion and transformation, often creating a hypnotic, fluid motion. If the frames of the audio are also duplicated, the result sounds and looks severely corrupted.

# Demo
[datamosh_iframe.py](https://github.com/lbare/CSC461_Project/blob/main/datamosh_iframe.py)

# Sources
[1] Kanye West, "Welcome To Heartbreak," YouTube, [Online Video]. Available: https://youtu.be/wMH0e8kIZtE?si=N6IMtGPMEpiw3Kfg. [Accessed: Nov. 20, 2023].


[2] u/Limp-Conflict-187, "Glitching reality🖐🏼," Reddit, r/datamoshing, [Online]. Available: https://www.reddit.com/r/datamoshing/comments/u6ppv1/glitching_reality/. [Accessed: Nov. 20, 2023].

[3] Lazerdisck footage dump, "P-frame Sherlock," YouTube, [Online Video]. Available: https://www.youtube.com/watch?v=Cf4lczRun58. [Accessed: Nov. 20, 2023].


