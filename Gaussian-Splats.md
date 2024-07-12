Here you will see step by step how to get `Nerfstudio` running, collect data, use it to train a Gaussian Splat, and export it as a 3D Mesh.
# Gaussian generation with NerfStudio
## Prerequisites
- Docker
- Cuda >= 11.8 (Tested with Cuda 12.3)
	- Run `nvidia-smi` to check version
## Installation
1. Get the container from [Docker-hub](https://hub.docker.com/r/nerfstudio/nerfstudio/tags): 

	```bash
	docker pull nerfstudio/nerfstudio:latest	   
	```

   
2. Start container with: ([Explanation of parameters here](https://docs.nerf.studio/quickstart/installation.html))

   ```bash
	docker run --gpus all -v ./:/workspace/ -p 7007:7007 --rm -it --shm-size=12gb nerfstudio/nerfstudio:latest	   
	``` 

3. (Optional) For command completion run:

   ```bash
	ns-install-cli	   
	```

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

	   ```bash
	   ns-process-data images --data {image_dir_path} --output-dir {output_dir_path}
	   ```

	   **Tips:** Try the above command first. If the result finds poses for less than 80% of images and you think your images are good, you can try adding the parameters:
	   - `--matching-method exhaustive` this will take longer but usually works good
	   - `--num-downscales {2 or 1}` good if your images don't have a lot of details
	   - For more options run `ns-process-data images --help`
	2. For video:

		```bash
		ns-process-data video --data {image_dir_path} --output-dir {output_dir_path}
		```

	   **Tips:** The tips from images can also help here. But you can also:
	   - `--num-frames-target {num_of_frames_to_extract}` Many frames doesn't always mean better output. The number of frames depends on how fast you moved on the video, but usually you can calculate for 1 to 2 frames per second. Try to keep it under 500. Experiment with this setting together with the two from images.
	   - For more options run `ns-process-data video --help`
2. Once you processed your data and you got at least an "ok" from the process step, you can train the gaussian splat. [Documentation here](https://docs.nerf.studio/nerfology/methods/splat.html):
	1. Just run:

		```shell
		ns-train splatfacto --data {output_dir_path}
		```

	   **Tips:** 
	   - If you captured and processed good data, this step normally works fine.
	   - `ns-train splatfacto-big --data {output_dir_path}` should give better results, but I couldn't notice the difference
	   - If you want to access the visualizer, but cannot access the localhost, use this parameter:
	   `--viewer.make-share-url True`
	   - In the visualizer, you can move with `awsd` and up and down with `e` and `q`
	   - Before it finishes with training, go to `Export` and click `Generate command`. 
3. After training, you will have to export it as a Gaussian Splat (This step is fast)
	- If you copied the export command, just run it
	- If not, run:

	```bash
	ns-export gaussian-splat --load-config output/{output_dir_path}/splatfacto/{current_date}/config.yml --output-dir exports/splat/
	```

	Now, under the directory `exports/splat` you will find the Gaussian Splat under the name: `splat.ply`
4. To view this splat, download it and I recommend using [this viewer](https://projects.markkellogg.org/threejs/demo_gaussian_splats_3d.php) 
	- Camera up should be at 0,0,1
	- you can also show Gaussian Splats with [Gradio!](https://www.gradio.app/docs/gradio/model3d)
	- For easier download between server and PC I recommend using magic-wormhole
 5. If you want to compress it, you can use [this website](https://projects.markkellogg.org/threejs/demo_gaussian_splats_3d.php) that converts it into a `.ksplat`, or [this website](https://splat-converter.glitch.me/) (you can upload the splat after selecting a compression value) that gives you back a `.splat`, which is more widely accepted. 
<img src="./media/images/gaussian-output.png" alt="SuGaR Output" width="500">

# Gaussian to 3D
For now, we recommend to create 3D Meshes using nerf instead of gaussian, as it can be directly done from NerfStudio, which makes the process much easier, and the results are also good.
But, if you want to generate a mesh from a gaussian, you can try one of this two tools:
- [**DN-Splatter**](https://github.com/maturk/dn-splatter): For us it didn't worked well with big Gaussian models, but we also didn't try many different configurations. Here the steps we took:
	- **Get Colmap data from images**
	```bash
	python /dn_splatter/scripts/convert_colmap.py --image-path {image_dir_path} --use-gpu	   
	```
	- **Add depth info to colmap**
	```bash
	python /dn_splatter/scripts/align_depth.py --data colmap/ --no-skip-colmap-to-depths --no-skip-mono-depth-creation	   
	```
	- **Train Gaussian splat**
	```bash
	ns-train dn-splatter coolermap --depth-mode mono --data ./	   
	```
	- **Export Gaussian as mesh**
	```bash
	gs-mesh dn --load-config outputs/unnamed/dn-splatter/{current_date}/config.yml 
	```
	- **Generated Mesh**:
	<img src="./media/images/dn-splatter-output.png" alt="DN-Splatter Output" width="500">
	
- [**SuGaR**](https://github.com/Anttwo/SuGaR): This one worked much better with our big Gaussian models. The process is slow:
	-  **Get Colmap data from images**
	```bash
	python3.9 gaussian_splatting/convert.py -s {output_dir_path}/input/{images_here}	   
	```
	- **Train Gaussian splat**
	```bash
	python3.9 gaussian_splatting/train.py -s {output_dir_path} --iterations 7000 -m .{output_dir_path}/out/	   
	```
	- **Get Gaussian as mesh**
	```bash
	python3.9 train.py -s {output_dir_path} -c {output_dir_path}/out/ -r sdf	   
	```
	- **Generated Mesh**:
	<img src="./media/images/SuGaR-output.png" alt="SuGaR Output" width="500">

# Interesting projects
- [In this gallery](https://lumalabs.ai/featured) you can find some nice examples of Gaussians, to see what is possible.
- [Video splat](https://github.com/antimatter15/splaTV) showcases an animated splat that can be viewed in a browser.
- [This project](https://github.com/antimatter15/splat) implements a web viewer for Gaussian Splats.
- [This list](https://github.com/MrNeRF/awesome-3D-gaussian-splatting) has many ressources about Gaussian Splatting.