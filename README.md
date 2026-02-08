# Qwen-Rapid-AIO Zoom Bug Fix Workflow

## Overview
This ComfyUI workflow fixes the infamous "zoom-in" or "unzooming" bug in the Qwen-ImageEdit models where the output image appears zoomed in compared to the input, losing edge content.

## The Problem
When using Qwen-Rapid-AIO (and other Qwen-ImageEdit models), you may notice that your edited images come out zoomed in, cutting off parts of the original image. This is a known issue with the model's processing.

## The Solution
This workflow implements a simple but effective fix:
1. **Upscale** the input image by 1.5x before processing
2. Process the image normally through the Qwen model
3. **Downscale** the output back to the original size

By processing at a higher resolution, we compensate for the model's zooming tendency and get back properly framed results.

## Workflow Features
- ✅ Maintains original aspect ratio
- ✅ Single image editing support
- ✅ Clean and organized node layout
- ✅ Original input preview for comparison
- ✅ Adjustable upscale factor (default 1.5x)

## Installation Requirements
- ComfyUI
- Qwen-Rapid-AIO-v1 model (place in `models/checkpoints/Qwen/`)
- TextEncodeQwenImageEditPlus node (from Qwen custom nodes)
- Standard ComfyUI nodes (all built-in)

## How to Use
1. Load the workflow JSON into ComfyUI
2. Load your input image in **Node 7** (Input Image to Edit)
3. Enter your editing prompt in **Node 3** (TextEncodeQwenImageEditPlus)
4. Adjust settings if needed:
   - **Node 10**: Change upscale multiplier (try 2.0 for more aggressive fix)
   - **Node 12**: Adjust downscale accordingly (0.5 if you use 2.0 upscale)
   - **Node 9**: May need to match latent size to upscaled dimensions
5. Queue prompt and enjoy properly framed results!

## Node Breakdown

### Input Processing
- **Node 7**: Load your image
- **Node 13**: Preview of original (for comparison)
- **Node 10**: Upscale by 1.5x using Lanczos interpolation

### Model Processing
- **Node 1**: Checkpoint loader (Qwen-Rapid-AIO)
- **Node 3**: Positive prompt with upscaled image input
- **Node 4**: Negative prompt (leave blank)
- **Node 9**: Empty latent at upscaled dimensions
- **Node 2**: KSampler with sa_solver/beta scheduler

### Output Processing
- **Node 5**: VAE Decode
- **Node 12**: Downscale back to original size (0.6667x)
- **Node 6**: Final preview

## Adjusting the Fix Strength

If 1.5x isn't enough (still seeing zoom):
- Change **Node 10** scale to `2.0`
- Change **Node 12** scale to `0.5`
- Update **Node 9** dimensions accordingly

If 1.5x is too much (image looks too zoomed out):
- Try `1.25x` upscale
- Use `0.8` downscale

## Tips & Tricks
- The fix works best with images that have some padding/space around the subject
- Higher upscale factors (2x) may increase processing time but give better results
- You can bypass the downscale node to keep the higher resolution output
- Works with multiple input images - just add more LoadImage + ImageScaleBy nodes

## Technical Details
- Uses `ImageScaleBy` instead of `ImageScale` to maintain aspect ratio
- Lanczos resampling for high-quality scaling
- Compatible with all Qwen-ImageEdit model variants
- No additional custom nodes required beyond Qwen's nodes

## Credits
- Fix inspired by community discoveries on r/StableDiffusion
- Qwen-Rapid-AIO model by Qwen team
- Workflow optimization and documentation

## Support
If you encounter issues:
- Ensure your latent dimensions match your upscaled image size
- Check that you have the latest Qwen custom nodes installed
- Verify your model path is correct

## License
Free to use, modify, and share. If you post modifications, please credit the original fix method.

---

**Enjoy properly framed Qwen image edits! 🎨**

If this helped you, consider sharing your results or improvements back to the community!
