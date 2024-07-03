Here I will show you step by step how to get Nerfstudio running, collect data, and use it to train a Gaussian Splat
# Nerfstudio
## Prerequisites
- Docker
- Cuda >= 11.8 (Tested with Cuda 12.3)
	- Run `nvidia-smi` to check version
## Installation
1. Get the container from [Docker-hub](https://hub.docker.com/r/nerfstudio/nerfstudio/tags): 
   
   `docker pull nerfstudio/nerfstudio:latest`
   
2. Start container with: ([Explanation of parameters here](https://docs.nerf.studio/quickstart/installation.html))

   `docker run --gpus all -v ./:/workspace/ -p 7007:7007 --rm -it --shm-size=12gb nerfstudio/nerfstudio:latest` 

3. (Optional) For command completion run:

   `ns-install-cli`

## Data acquisition
- Nerfstudio supports [many different formats](https://docs.nerf.studio/quickstart/custom_dataset.html). The most common are Photos and Videos.
- Some general tips for data gathering:
	- Camera settings have to be stable (lock exposure, iso, shutterspeed, white balance)
	- Photos should not appear blurred, for videos, try to walk slow. Slowmotion function might also help.
	- Think of the transition between images, there should be enough info between two images to match them as a sequence 
- Some tips for object scanning: 
	- [This video](https://www.youtube.com/watch?v=IXMCAvocxXc)
	- Do not move the object that you are scanning
	- Try to get as many different angles as possible
	- If you want more detail in some areas, you can go closer to them
	- If the object has not much detail (one solid color with not much changing shape), having a background with details might help the matcher
- Some tips for room scanning:
	- [This blog](https://radiancefields.com/gaussian-splatting-brings-art-exhibitions-online-with-yulei) shows a the training data for a [very well made gaussian splat](https://current-exhibition.com/laboratorio31/).
	- It's good to maintain a constant height when capturing. 
	- Think what the viewer will see, what path it might take, and capture it one way and then the other way.
	- Capture the same scenes in 3 different angles. Normal, high and low. If you expect the viewer to view from a higher or lower position, you might want to capture [like this](https://www.youtube.com/watch?v=2ZX_5bOdKjo) if the viewer is going to maintain a fixed height, you can capture like in the blog [like this](https://www.youtube.com/watch?v=na7nlcHD5AU).
	- When capturing white walls, try to have something with detail in the capture, like part of the ceiling or the floor.
	- At the end, try capturing random angles, and the floor and ceiling.

## Gaussian generation
1. First, you have to process your video or images. [Documentation is here](https://docs.nerf.studio/quickstart/custom_dataset.html)
	1. For images:
	   `ns-process-data images --data {image_dir_path} --output-dir {output_dir_path}`
	   **Tips:** Try the above command first. If the result finds poses for less than 80% of images and you think your images are good, you can try adding the parameters:
	   - `--matching-method exhaustive` this will take longer but usually works good
	   - `--num-downscales {2 or 1}` good if your images don't have a lot of details
	   - For more options run `ns-process-data images --help`
	1. For video:
	   `ns-process-data video --data {image_dir_path} --output-dir {output_dir_path}`
	   **Tips:** The tips from images can also help here. But you can also:
	   - `--num-frames-target {num_of_frames_to_extract}` Many frames doesn't always mean better output. The number of frames depends on how fast you moved on the video, but usually you can calculate for 1 to 2 frames per second. Try to keep it under 500. Experiment with this setting together with the two from images.
	   - For more options run `ns-process-data video --help`
2. Once you processed your data and you got at least an "ok" from the process step, you can train the gaussian splat. [Documentation here](https://docs.nerf.studio/nerfology/methods/splat.html):
	1. Just run:
	   `ns-train splatfacto --data {output_dir_path}`
	   **Tips:** 
	   - If you captured and processed good data, this step normally works fine.
	   - `ns-train splatfacto-big --data {output_dir_path}` should give better results, but I couldn't notice the difference
	   - If you want to access the visualizer, but cannot access the localhost, use this parameter:
	   `--viewer.make-share-url True`
	   - In the visualizer, you can move with `awsd` and up and down with `e` and `q`
	   - Before it finishes with training, go to `Export` and click `Generate command`. 
3. After training, you will have to export it as a Gaussian Splat (This step is fast)
		- If you copied the export command, just run it
		- If not, run 
		  `ns-export gaussian-splat --load-config output/{output_dir_path}/splatfacto/{current_date}/config.yml --output-dir exports/splat/`
	3. Now, under the directory `exports/splat` you will find the Gaussian Splat under the name: `splat.ply`
4. To view this splat, download it and I recommend using [this viewer](https://projects.markkellogg.org/threejs/demo_gaussian_splats_3d.php) 
		- Camera up should be 0,0,1
		- you can also show Gaussian Splats with [Gradio!](https://www.gradio.app/docs/gradio/model3d)
		- For easier download between server and PC I recommend using magic-wormhole
 5. If you want to compress it, you can use [this website](https://projects.markkellogg.org/threejs/demo_gaussian_splats_3d.php) that converts it into a `.ksplat`, or [this website](https://splat-converter.glitch.me/) (you can upload after selecting a compression value) that gives you back a `.splat`, which is more widely accepted. 