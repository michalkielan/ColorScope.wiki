### Measuring graph error
Create couple of samples of the two reference and capture images. Number of samples must be the same in both images. Each sample is average hsl value (or other pixel format) in the rectangle.
```
$ ./colorscope.py -i reference.jpg -out_fmt=hls -o=ref.json
$ ./colorscope.py -i captured.jpg -out_fmt=hls -o=cap.json
```

Plot the data
```
$ ./colorscope.py -gen ref.json cap.json                      `
ΔH : 93.21 %
ΔL : 97.98 %
ΔS : 109.08 %
```