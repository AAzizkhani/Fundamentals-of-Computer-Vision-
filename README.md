# Fundamentals-of-Computer-Vision-
Low-Light Image Enhancement Using Classical and Lightweight Learning  Methods
Winter 2026

Abstract:
   Low-light image enhancement remains a fundamental challenge in computer vision due to the 
complex interaction between illumination degradation, contrast suppression, and noise amplification. 
In this study, we present a structured and systematic comparison between classical enhancement 
methods—Histogram Equalization, CLAHE, Gamma Correction, and Single-Scale Retinex—and a 
lightweight convolutional autoencoder trained with Mean Squared Error loss. Using a controlled 
subset of the LOL-v2 real dataset, we evaluate performance through both pixel-based (PSNR) and 
perceptual (SSIM) metrics. 
   Our analysis demonstrates that although deep learning approaches offer improved structural 
reconstruction under severe illumination degradation, classical methods remain competitive in 
moderately degraded scenarios. Furthermore, we highlight a critical mismatch between PSNR and 
perceptual quality, showing that higher pixel-level similarity does not necessarily imply better visual 
realism. This work emphasizes interpretability, metric awareness, and enhancement trade-offs rather 
than model complexity. 

Introduction :
   Low-light imaging conditions reduce the signal-to-noise ratio (SNR), compress dynamic range, and 
distort contrast distribution. These degradations impact both human perception and automated 
computer vision systems. The enhancement of such images is not merely a brightness adjustment 
problem; it is fundamentally a signal restoration task under limited illumination constraints. 
   Traditional approaches rely on intensity redistribution or illumination modeling, whereas deep 
learning methods attempt to learn a nonlinear mapping from degraded images to well-exposed 
references. However, lightweight models under constrained data conditions may exhibit limitations in 
generalization and structural preservation. 
 
      This project investigates: 
• Whether handcrafted statistical features can distinguish illumination conditions. 
• How classical enhancement techniques compare to learning-based approaches. 
• Whether quantitative metrics align with perceptual quality. 
• What trade-offs exist between brightness enhancement and noise amplification. 
 
   Rather than focusing on large-scale neural architectures, this work emphasizes controlled 
experimentation and interpretative analysis. 
