# clip-explore-and-improve

Exploring CLIP and improving its accuracy on CIFAR-10

> **Note:** this is a demo project for a university course, so the notebook mixes Ukrainian and English

Paper: Radford et al., *Learning Transferable Visual Models From Natural Language Supervision*, 2021 ([arXiv:2103.00020](https://arxiv.org/abs/2103.00020)). Code: [openai/CLIP](https://github.com/openai/CLIP)

## About CLIP

CLIP trains an image encoder and a text encoder on 400M image–caption pairs with a contrastive loss: matching pairs in a batch get high cosine similarity, all others low. A new class needs no retraining: write a prompt like `a photo of a dog.` and pick the class whose text is most similar to the image (zero-shot)

## What was done

- Ran the official demo (image–text similarity, zero-shot on CIFAR-100)
- Tried three improvements on CIFAR-10 (train 10k / val 5k from the official train set, official 10k test): prompt choice, logistic regression on frozen CLIP features (linear probe), and a larger model (ViT-L/14)
- Tested the model on my own photo (you can upload your own, rename it to "my_image.jpg" and run last cell)

## Results (CIFAR-10 test)

| Setup | Accuracy |
|---|---|
| ViT-B/32, `a photo of a {}.` (baseline) | 88.29% |
| ViT-B/32, ensemble of 8 prompts | 89.44% |
| ViT-B/32, linear probe | 94.26% |
| ViT-L/14, `a photo of a {}.` | 95.20% |
| ViT-L/14, linear probe | **97.85%** |

## Run (you can also install packages in jupyter notebook, but terminal installation is more recommended)

```bash
pip install -r requirements.txt
jupyter notebook lab6.ipynb
```

ViT-L/14 needs a CUDA GPU. Datasets download automatically, image features are cached in `feats_*.pt`
