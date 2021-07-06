Use PHOTOSHOP to realize the real-time filter rendering effect of film-level video

(1) Raising the question:

        For photographers, the quality of a work depends on shooting + post-production. With the rapid development of computer video technology, 
post-processing becomes more and more important. However, the post-processing of a video is very complicated, professional, and expensive, equipment 
and time-consuming things. This paper proposes a method to extract filter parameters using top image processing software such as PHOTOSHOP and LIGHTROOM
to achieve efficient real-time rendering of video. It is suitable for the realization of video images to improve the definition, brightness, contrast 
and film-level color filters. It is also suitable for Video up-conversion and SDR to HDR processing.

(2) Implementation principle:

        An 8bit image is nothing more than a combination of red, green and blue ternary colors 256x256x256 = 16777216 colors, and various filters are 
just the replacement of these colors. If we can find a corresponding replacement parameter, we can transfer it in the video When encoding, convert YUV to 
RGB, and replace the original RGB data with the value after filter processing. Since this process is only a table look-up replacement, the speed is much 
faster than that of non-linear editing software that requires floating-point number arithmetic Processing, and then using the parallel optimization of 
SSE instructions, can realize the real-time 4K video transcoding image enhancement function. The question now is how to choose these replacement 
parameters.

        However, the color visual effect of a picture is a very subjective thing. It is not a simple linear superposition of a few brightness, contrast, 
and color saturation to achieve satisfactory results, and there are endless attempts with different parameters. So we need to find a better way to 
extract the non-linear filter parameters we need. The answer is to use image processing software such as PHOTOSHOP or LIGHTROOM.

(3) Implementation method:

        Use VLC to intercept a certain frame of image in the video, import the generated PNG image into PHOTOSHOP, use your whole body's solution and the 
various transformation tools and various filters provided by PHOTOSHOP (the mathematical principle of which is completely unnecessary) to make the photo 
effect Adjust to the best effect you want. Then use simple programming to realize the comparison table before and after the processing of extracting the 
256-level data of the three RGB channels, generate a color comparison table of R256 + G256 + B256 = RGB768, and replace the original RGB colors with the 
comparison table during the video transcoding process You're done, the real-time film-level color grading function, simple, right? Standing on the 
shoulders of giants is different, hahaha. . . . . .

(4) Question:

        You might ask, is it really that simple? Can one filter parameter file adapt to all frames and all different types of videos in a video? The 
answer is of course no. You also need to analyze the histograms of multiple video frames and other information, generate multiple filter parameter files, 
and use different filter files according to different histogram information. After all, people and landscape videos are completely different. Moreover, 
it is not enough to use only one (time) filter conversion for a frame of image, here is only to provide a solution to the video processing problem.


        Similarly, 8bitSDR to 10bitHDR real-time conversion is also applicable to this method.


(5) Finally, let's take a look at the demonstration effect.
————————————————
Copyright statement: This article is the original article of the CSDN blogger "Hardmaster hack". It follows the CC 4.0 BY-SA copyright agreement. Please attach the original source link and this statement for reprinting.
Original link: https://blog.csdn.net/hack0001/article/details/118512647