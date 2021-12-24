
***
# (2016) Accurate Image Super-Resolution Using Very Deep Convolutional Networks 

**Title :** Accurate Image Super-Resolution Using Very Deep Convolutional Networks  
**Authors :** Jiwon Kim, Jung Kwon Lee and Kyoung Mu Lee  
**Year :** 2016  
**Organization :** Seoul National University, South-Korea  
**Link :** [https://cv.snu.ac.kr/research/VDSR/VDSR_CVPR2016.pdf](https://cv.snu.ac.kr/research/VDSR/VDSR_CVPR2016.pdf)

**Abstract**

_We present a highly accurate single-image super-resolution (SR) method. Our method uses a very deep convolutional network inspired by VGG-net used for ImageNet classification. We find increasing our network depth shows a significant improvement in accuracy. Our final model uses 20 weight layers. By cascading small filters many times in a deep network structure, contextual information over large image regions is exploited in an efficient way. With very deep networks, however, convergence speed becomes a critical issue during training. We propose a simple yet effective training procedure. We learn residuals only and use extremely high learning rates (104 times higher than SRCNN) enabled by adjustable gradient clipping. Our proposed method performs better than existing methods in accuracy and visual improvements in our results are easily noticeable._

**Details**

![](https://artoriuz.github.io/blog/images/spvdsr/vdsr_results.png)


***
# (2018) Image Super-Resolution Using Very Deep Residual Channel Attention Networks

**Title :** Image Super-Resolution Using Very Deep Residual Channel Attention Networks  
**Authors :** Yulun Zhang, Kunpeng Li, Kai Li, Lichen Wang, Bineng Zhong, and Yun Fu  
**Year :** 2018  
**Organization :** Northeastern University, USA  
**Link :** [https://arxiv.org/pdf/1807.02758.pdf](https://arxiv.org/pdf/1807.02758.pdf)  

**Abstract**

_Convolutional neural network (CNN) depth is of crucial importance for image super-resolution (SR). However, we observe that deeper networks for image SR are more difficult to train. The low resolution inputs and features contain abundant low-frequency information, which is treated equally across channels, hence hindering the representational ability of CNNs. To solve these problems, we propose the very deep residual channel attention networks (RCAN). Specifically, we propose a residual in residual (RIR) structure to form very deep network, which consists of several residual groups with long skip connections. Each residual group contains some residual blocks with short skip connections. Meanwhile, RIR allows abundant low-frequency information to be bypassed through multiple skip connections, making the main network focus on learning high-frequency information. Furthermore, we propose a channel attention mechanism to adaptively rescale channel-wise features by considering interdependencies among channels. Extensive experiments show that our RCAN achieves better accuracy and visual improvements against state-of-the-art methods._

**Details**

![](https://raw.githubusercontent.com/yulunzhang/RCAN/master/Figs/fig1_visual_bi_x4.PNG)

**Github :** [https://github.com/yulunzhang/RCAN](https://github.com/yulunzhang/RCAN)


***
# (2021) Image Super-Resolution via Iterative Refinement
**Title :** Image Super-Resolution via Iterative Refinement  
**Authors :** Chitwan Saharia, Jonathan Ho, William Chan, Tim Salimans, David J. Fleet, Mohammad Norouzi  
**Year :** 2021  
**Organization :** Google Research, Brain Team  
**Link :** [https://arxiv.org/pdf/2104.07636](https://arxiv.org/pdf/2104.07636.pdf)  

**Abstract**

_We present SR3, an approach to image Super-Resolution via Repeated Refinement. SR3 adapts denoising diffusion probabilistic models to conditional image generation and performs super-resolution through a stochastic denoising process. Inference starts with pure Gaussian noise and iteratively refines the noisy output using a U-Net model trained on denoising at various noise levels. SR3 exhibits strong performance on super-resolution tasks at different magnification factors, on faces and natural images. We conduct human evaluation on a standard 8X face super-resolution task on CelebA-HQ, comparing with SOTA GAN methods. SR3 achieves a fool rate close to 50%, suggesting photo-realistic outputs, while GANs do not exceed a fool rate of 34%. We further show the effectiveness of SR3 in cascaded image generation, where generative models are chained with super-resolution models, yielding a competitive FID score of 11.3 on ImageNet._

**Details**

![](https://iterative-refinement.github.io/images/super_res_examples.png)

**Github :** [https://github.com/Janspiry/Image-Super-Resolution-via-Iterative-Refinement](https://github.com/Janspiry/Image-Super-Resolution-via-Iterative-Refinement)

**Github.io :** [https://iterative-refinement.github.io](https://iterative-refinement.github.io)

[https://github.com/xinntao/Real-ESRGAN/blob/master/Training.md](https://github.com/xinntao/Real-ESRGAN/blob/master/Training.md)
