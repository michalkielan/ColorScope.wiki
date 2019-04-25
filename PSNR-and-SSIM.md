### PSNR and SSIM
https://en.wikipedia.org/wiki/Structural_similarity
https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio

For non raw images video size and pixel format can be ommited
```
$ ./colorscope.py -scp 0 ssim reference.jpg capture.jpg
$ ./colorscope.py -scp 0 psnr reference.jpg capture.jpg
```

Multichannel examples:
```
$ ./colorscope.py -cp ssim reference.yuv nv12 1920x1080 capture.yuv nv12 1920x1080
$ ./colorscope.py -cp ssim reference.jpg capture.jpg
$ ./colorscope.py -cp psnr reference.jpg capture.jpg
```

Compare of two images quality using PSNR and SSIM metric for single channel
```
$ ./colorscope.py -scp metrics channel_number \
 reference_image_dir ref__pxl_format ref_video_size \
 capture_image_dir cap_pxl_format cap_video_size
```