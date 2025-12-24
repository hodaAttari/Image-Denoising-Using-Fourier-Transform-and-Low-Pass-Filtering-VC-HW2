# Image Denoising Using Fourier Transform and Low-Pass Filtering

This project demonstrates how frequency-domain techniques can be used for image denoising. By applying the Fourier Transform and a low-pass filter, high-frequency noise is reduced while preserving the main structure of the image.

## Project Overview

In this project:
- A grayscale image is analyzed in the frequency domain using the 2D Fourier Transform.
- Poisson noise is added to simulate real-world noise conditions.
- A low-pass filter is applied to suppress high-frequency noise components.
- The denoised image is reconstructed using the inverse Fourier Transform.
- Results are visually and qualitatively compared.

## Files in This Repository

- **FourierTransform.ipynb**  
  Explains and implements:
  - 2D Fourier Transform
  - Frequency spectrum visualization
  - Inverse Fourier Transform
  - Effects of frequency-domain processing

- **LowFilterDeNoising.ipynb**  
  Focuses on:
  - Adding Poisson noise to a grayscale image
  - Designing and applying a low-pass filter
  - Image reconstruction and comparison

- **CameraMan.jpg**  
  Original grayscale reference image.

- **Grayscale-Cameraman-image-corrupted-with-Poisson-noise-M30-SNR-58dB-SSIM-031.png**  
  Noisy version of the image used for denoising experiments.

## Key Concepts Covered

- Spatial domain vs Frequency domain
- 2D Fourier Transform
- Frequency spectrum interpretation
- Low-pass filtering
- Image denoising techniques
- Effects of noise on image quality

##  Requirements

- Python 3.x
- NumPy
- OpenCV or PIL
- Matplotlib
- Jupyter Notebook

Install dependencies using:
```bash
pip install numpy matplotlib opencv-python
```
## How to Run
Clone the repository:
```bash
git clone https://github.com/your-username/your-repo-name.git
```
Open Jupyter Notebook:

Run the notebooks in order:
```
FourierTransform.ipynb
LowFilterDeNoising.ipynb
```
### Results
The results show that low-pass filtering in the frequency domain effectively reduces high-frequency noise such as Poisson noise, but may also introduce slight blurring depending on the cutoff frequency.

 ### Conclusion
This project provides a clear and practical demonstration of how frequency-domain filtering works for image denoising and highlights the trade-off between noise reduction and detail preservation.

### Future Improvements
- Implement Gaussian and Butterworth filters
- Compare with spatial-domain filters (Median, Gaussian)
- Quantitative analysis using PSNR and SSIM
- Extend to color images
