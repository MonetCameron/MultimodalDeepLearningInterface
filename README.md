# MultimodalDeepLearningInterface
This project develops a multimodal deep learning pipeline that leverages both natural language processing (NLP) of radiology 
reports and convolutional neural networks (CNNs) for chest X-ray (CXR) image analysis. First, I utilize a fine-tuned BioBERT 
model to extract condition labels from associated radiology reports, generating multi-label annotations for the MIMIC-CXR dataset. 
These labels are then linked with corresponding chest X-ray images, enabling supervised training of a ResNet-based CNN for automated 
pathology classification. By integrating textual and visual information, this approach aims to improve diagnostic accuracy and 
provide interpretable, scalable solutions for clinical decision support.
