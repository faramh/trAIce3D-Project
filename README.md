# trAIce3D-Project
This repository builds upon the original trAIce3D  project by MohammadAmin Alamalhoda and Arsalan Firoozi, as presented in the paper:  "trAIce 3D: A Prompt-Driven Transformer Based U-Net for Semantic Segmentation of Microglial Cells from Large-Scale 3D Microscopy Images."


Our goal is to enhance and extend the capabilities of trAIce3D, improving model performance, scalability, and usability for 3D biomedical image segmentation tasks. These enhancements may include architectural refinements, improved training strategies, better data handling, and broader applicability to other complex cell types.


trAIce3D introduces a deep-learning framework that accurately segments both somas and branches of microglial cells. The model uses a two-stage Transformer-based U-Net architecture:

Soma Segmentation: A 3D U-Net with Vision Transformer (ViT) encoders detects somas across large volumes using a sliding-window approach.
Prompt-Based Branch Segmentation: The network, enhanced with cross-attention blocks in skip connections, refines soma regions and their branches using soma coordinates as prompts.

Training occurs in two phases — self-supervised soma detection followed by prompt-based branch refinement — leveraging pre-trained weights between stages.

Evaluated on a dataset of 41,230 microglial cells, trAIce3D achieves state-of-the-art segmentation performance and strong generalization across datasets. Its design also supports adaptation to other complex cell types such as neurons and astrocytes, extending its relevance to a broad range of neurobiological and clinical research applications.
