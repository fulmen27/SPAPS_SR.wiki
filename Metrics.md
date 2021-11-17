## Metrics

### Root Mean Square Error (RMSE)
**Range :** 0 - infinity  
**Score :** The lower, the better  

The root-mean-square error (RMSE) is a frequently used measure of the differences between values (sample or population values) predicted by a model or an estimator and the values observed. The RMSE represents the square root of the second sample moment of the differences between predicted values and observed values or the quadratic mean of these differences. These deviations are called residuals when the calculations are performed over the data sample that was used for estimation and are called errors (or prediction errors) when computed out-of-sample. The RMSE serves to aggregate the magnitudes of the errors in predictions for various data points into a single measure of predictive power. RMSE is a measure of accuracy, to compare forecasting errors of different models for a particular dataset and not between datasets, as it is scale-dependent

### Peak Signal-to-Noise Ratio (PSNR) 
**Range :** 0dB - infinity  
**Score :** The higher, the better  

Peak Signal-to-Noise Ratio (PSNR) is commonly used objective metric to measure the reconstruction quality of a lossy transformation. PSNR is inversely proportional to the logarithm of the Mean Squared Error (MSE) between the ground truth image and the generated image. Unsurprisingly, since PSNR only cares about the difference between the pixel values, it does not represent perceptual quality that well.

### Structural Similarity (SSIM)
**Range :** 0 - 1  
**Score :** The closer to one, the more structural similarity

Structural Similarity (SSIM) is a subjective metric used for measuring the structural similarity between images, based on three relatively independent comparisons, namely luminance, contrast, and structure. Abstractly, the SSIM formula can be shown as a weighted product of the comparison of luminance, contrast and structure computed independently.Due to the possible unevenly distribution of image statistical features or distortions, assessing image quality locally is more reliable than applying it globally. Mean SSIM (MSSIM), which splits the image into multiple windows and averages the SSIM obtained at each window, is one such method of assessing quality locally. In any case, since SSIM evaluates the reconstruction quality from the perspective of the Human Visual System, it better meets the requirements of the perceptual assessment.

### Mean Opinion Score (MOS)
**Range :** 1 - 5  
**Score :** The closer to five, the better the perceived quality

Mean opinion score (MOS) is a measure used in the domain of Quality of Experience and telecommunications engineering, representing overall quality of a stimulus or system. It is the arithmetic mean over all individual "values on a predefined scale that a subject assigns to his opinion of the performance of a system quality". Such ratings are usually gathered in a subjective quality evaluation test, but they can also be algorithmically estimated.
MOS is a commonly used measure for video, audio, and audiovisual quality evaluation, but not restricted to those modalities. ITU-T has defined several ways of referring to a MOS in Recommendation P.800.1, depending on whether the score was obtained from audiovisual, conversational, listening, talking, or video quality tests.

### Information Fidelity Criterion (IFC)
**Range :** 0 - infinity  
**Score :** The higher, the better

The Information Fidelity Criterion. Given a statistical model for the source and the distortion (channel), the obvious information fidelity criterion is the mutual information between the source and the distorted images. We first derive the mutual information for one subband and later generalize for multiple subbands. The IFC is not a distortion metric, but a fidelity criterion. Perfect fidelity within a multiplicative constant is something that is in contrast with the approach in SSIM, in which contrast distortion (multiplicative constant) was one of the three attributes of distortion that was regarded as a visual degradation, albeit one that has a different (and ‘orthogonal’) contribution towards perceptual fidelity than noise and local-luminance distortions. 

### Visual Information Fidelity (VIF)
**Range :** 0 - 1  
**Score :** The closer to one, the more information fidelity

Visual information fidelity (VIF) is a full reference image quality assessment index based on natural scene statistics and the notion of image information extracted by the human visual system.[1] It was developed by Hamid R Sheikh and Alan Bovik at the Laboratory for Image and Video Engineering (LIVE) at the University of Texas at Austin in 2006. It is deployed in the core of the Netflix VMAF video quality monitoring system, which controls the picture quality of all encoded videos streamed by Netflix.

### Fréchet Inception Distance (FID)
**Range :**  
**Score :** 

The Fréchet inception distance (FID) is a metric used to assess the quality of images created by a generative model, like a generative adversarial network (GAN). Unlike the earlier inception score (IS), which evaluates only the distribution of generated images, the FID compares the distribution of generated images with the distribution of real images that were used to train the generator. Rather than directly comparing images pixel by pixel (for example, as done by the L2 norm), the FID compares the mean and standard deviation of one of the deeper layers in a convolutional neural network named Inception v3. These layers are closer to output nodes that correspond to real-world objects such as a specific breed of dog or an airplane, and further from the shallow layers near the input image. As a result, they tend to mimic human perception of similarity in images

## Python Package to use metrics 

https://pypi.org/project/image-similarity-measures/

The package contains the eight following evaluation metrics to access the similarity between two images :
- Root mean square error (RMSE)
- Peak signal-to-noise ratio (PSNR)
- Structural Similarity Index (SSIM)
- Feature-based similarity index (FSIM)
- Information theoretic-based Statistic Similarity Measure (ISSM)
- Signal to reconstruction error ratio (SRE)
- Spectral angle mapper (SAM)
- Universal image quality index (UIQ)