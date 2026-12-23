# Four ways to read a handwritten digit

I built four networks in the style of well-known designs and trained them on the same handwritten digits. The best one misreads 41 of 10,000. The simplest one misreads 67 and trains almost five times faster.

By Saif Eddin Nairi, final-year cybersecurity engineering student at EPI Sousse. A lab from my deep learning course, 2025/2026.

![Ten digits that the best network got wrong. Several are hard to read for a person too.](images/hardest_digits.png)

These are ten of the 41 digits that the best network got wrong. The red text gives the true digit (Vrai) and the answer (Prédit). Would you have done better?

## What the results say

| Network | Wrong out of 10,000 | Parameters | Training time |
|---|---|---|---|
| ResNet style | **41** | 699,978 | 188 s |
| Inception style | 59 | 281,202 | 248 s |
| VGG style | 63 | 965,034 | 104 s |
| Basic CNN | 67 | 422,026 | **39 s** |

- **Bigger is not better.** The VGG style network has the most parameters and comes third.
- **The winner uses shortcuts.** The ResNet style network lets information skip over layers, and it made the fewest mistakes.
- **Good enough can be cheaper.** The basic network gets 99.33% right in a fifth of the training time. On a real project I would ask first whether the last 0.26 points are worth it.

## Good to know

Each network was trained once, for ten epochs on a Google Colab graphics card. Differences of a few digits can be luck, so the order of the last three could change with another start.

## Run it

```powershell
git clone https://github.com/Saifeddin0Nairi/mnist-cnn-architectures.git
cd mnist-cnn-architectures
pip install -r requirements.txt
jupyter notebook four_cnns_on_mnist.ipynb
```

The digits download by themselves the first time. The notebook keeps its original results, and its text is in French.

## Data and credit

MNIST by Yann LeCun, Corinna Cortes and Christopher Burges, loaded through Keras.

My main project is [SOC Copilot](https://github.com/Saifeddin0Nairi/soc-copilot-nids): two neural networks that filter network traffic and name the attack.
