## General Info

The /controldraw command utilizes controlnet to take an image as a starting point, pick out details, and then guide those details towards whatever prompt you specify. There is quite a learning curve, so be sure to experiment with different methods in order to get the best results. A general note to keep in mind is that first Stable Diffusion will take your image, pick prominent lines (using different methods outlined below), and then begin generating your image using those lines as a starting point. Most methods will completely disregard colors and details, opting only to focus on shapes and lines.

### hed

This will preserve many details from input images, making it suitable for recoloring and stylizing

### canny

Canny takes into account the various edges present in the starting image

### scribble

First takes your starter image, turns it into a scribble, and then turns that scribble into an image

### raw_scribble

Takes a rough scribble and turns it into an image

### depth

This method is aware of various depths in the image, great for images with prominent foreground and background

### mlsd

Great for architectural control, this converts your image to a monochrome image using ONLY straight lines

### normal

First converts your input image to a normal map, then runs stable diffusion using that map as a starting point

### openpose

This is only for human subjects. It will create a stick figure based on your subject's pose and use that stick figure as a starting point.

### seg

This detects objects and segments the scene. This is good for images with multiple objects and details instead of scenes with a single subject