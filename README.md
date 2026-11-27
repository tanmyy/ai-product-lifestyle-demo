# AI Product Lifestyle Photos - Interactive Demo

Turn a plain product photo into a lifestyle photo with Stable Diffusion 1.5
inpainting and LoRA. The product stays pixel-identical, only the background
changes.

AASD 4014 Deep Learning II final project, George Brown Polytechnic.

## Try it

Open `index.html` in a browser, or visit the GitHub Pages site once it is
enabled. Pick a scene, pick a product, generate, then drag the slider to
compare v1 (plain Stable Diffusion) against v2 (with LoRA).

No sign-up, no server, no model running in the browser. The results on this
page are pre-computed from the real Nov 25 run: 30 pairs, LoRA r8, 800 steps,
balanced sample (10 shoes, 10 bags, 10 watches).

## What the numbers say

Paired comparison on the same 30 products, same scene and seed, LoRA on vs off.

- Style similarity +2.28, p = 0.002, v2 wins 22 of 30. The headline result.
- Scene recognised 50% to 73%, flat-lay failures down from 14 to 6.
- CLIP +0.89, p = 0.15, not significant. Do not quote CLIP as a win.
- Product pixel difference 0.0 in both versions (original product pasted back).
- SSIM 1.000 / LPIPS 0.000, vs a general generator at 0.951 / 0.018.
- Blind human rating, rater 1: v2 won 18 of 30, same 7, v1 5. Extra objects
  added: v1 26 of 30, v2 16 of 30.
- Known failure: the flat clutch gains handles in v1, and handles plus a white
  top in v2. Watches still go flat-lay sometimes; a smaller-product fix
  (240px, 7% of frame) reaches 10/10 scene recognition with LoRA on, but it
  is reference-only and not yet in the main pipeline.

## How it works

1. Upload any product photo, or use a sample shoe, bag, or watch.
2. Remove the background automatically with rembg (U2-Net).
3. Pad to a 512x512 canvas and build an eroded inpainting mask.
4. Generate a realistic lifestyle background with Stable Diffusion 1.5
   inpainting, with optional LoRA weights trained on lifestyle photos.
5. Add a soft contact shadow and paste the original product back, so product
   pixel difference is 0.
6. Measure CLIP score, pixel diff, and SSIM for every pair.

## Run the live model

The full end-to-end notebook (training loop, Gradio demo app, and evaluation)
runs in Google Colab:

https://colab.research.google.com/drive/1jHA1bz_ilUIvtxpUdXxS9Nmc9lHl0KFq?usp=sharing

## Team

Tanmay Kataria, Jessica Bowmaster, Wei-Tse Tang, Joshua Okhuoya,
Kris Harrison, Lance Rillorta.
