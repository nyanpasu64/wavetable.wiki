# Design Docs
Merge:
- fft='zoh' applies muffling on input, sharpening on output.
	- This is good, since not muffling input would break round-tripping.

# TODO (Wave Reader)
```
if file empty or invalid, display help message.

wave_at: keeps original volume envelope but subsamples waves.
add slicing, which moves through waves slower (useful with low FPS).

x,y inclusive
x:y exclusive

0,8/ = [4]*9
0,8/3 = 111444777
```

- Use merge.py for stereo instruments

- invert correlation is broken (negative values are always worse than non-inverted positive values)
- Evaluation folder

Feature: Phasor alignment (maximize correlation, makes looping easy)
- Generate all waves with quantization disabled
- Maximize correlation (align_wave) with heap-order parents, to bring all waves "together"
- Take FFT of each wave
- Compute mean phasor of each harmonic, normalize for angle
- Align each wave's phasors
- Take IFFT of each wave, rescale/quantize using normal strategy

Rejected: Amplitude scaling to minimize difference from previous wave
+ i believe unnecessary
+ reduces SNR
+ makes looping less seamless (though still better than now)
+ Fucks with volume, in a context-dependent way
    + Though rescaling IS fucking with volume, makes quiet parts loud and uncomfortable.
