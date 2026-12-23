![Ayham Jelassi · Computer vision and self-supervised learning · Istanbul, Türkiye](./wave.gif)

## How much can a model learn before we give it labels?

I’m **Mohamed Ayham Jelassi**, a computer engineering graduate in Istanbul. I want to study how self-supervised learning can help vision models learn from medical scans when only a small fraction have expert annotations.

Right now I’m working through [**Deep Learning Foundations**](https://github.com/AyhamJelassi/phase-01-deep-learning-foundations). I’m implementing neural networks from scratch with NumPy and PyTorch to understand how the math translates into code.

## Can a tumor classifier generalize to a new hospital?

[**camelyon-ssl**](https://github.com/ShamsNsun/camelyon-ssl)`Python` 
**Medical Informatics · Istanbul Technical University**  
`Camelyon17-WILDS` `ResNet-50` `SimCLR`

Our team compared four ways to initialize a tumor classifier on lymph node tissue patches from five hospitals. We trained from scratch, used ImageNet weights, or pretrained with SimCLR with and without unlabeled patches from the target hospital.

The models scored almost identically on images from the training hospitals. At the target hospital, mean AUROC ranged from **0.674 to 0.946**.

| Mean AUROC drop at the target hospital ↓ | Full labeled subset | 10% of labels |
| :--- | ---: | ---: |
| From scratch | 0.227 | 0.194 |
| SimCLR on source hospitals | 0.168 | 0.241 |
| ImageNet | **0.084** | **0.051** |

ImageNet had the smallest average drop across three seeds. SimCLR on source images helped with the full labeled subset, but its advantage disappeared with fewer labels.

## From search trees to moving pieces

[**Smart Chess**](https://github.com/AyhamJelassi/Smart-Chess) · `C++` `Arduino`

For my graduation project, I built a chess engine that plays on a physical board. It uses bitboards to generate moves and alpha-beta pruning to cut down the search. Once the engine picks a move, an Arduino-controlled CNC mechanism slides the piece across the board.

| More projects | What I explored |
| :--- | :--- |
| [**Trading Strategy Optimizer**](https://github.com/AyhamJelassi/Trades-Otpimizer) | How NSGA-II and SPEA2 balance return, risk and win rate when evolving strategies on historical Ethereum data. |
| [**GreenGrocer**](https://github.com/AyhamJelassi/GreenGrocer) | How to keep a JavaFX storefront and an admin inventory panel in sync as customers check out. |
| [**LeetCode Warzone**](https://github.com/AyhamJelassi/LeetCode-Warzone) | My collection of algorithm and data structure problems solved in C++. |

## Research

[**Optimized Motion Planners for Virtual-Joint Soft Growing Manipulators in Static Environments**](https://doi.org/10.1109/ACCESS.2026.3684202)  
*IEEE Access · 2026*

As a co-author, I worked on improving classical path-planning algorithms for soft growing robots.

## Tech stack

[![Python, PyTorch, C++, Java, MATLAB, Arduino, Django, PostgreSQL, Git and Linux](./stack.svg)](https://skillicons.dev)

## GitHub activity

[![23 Dec 2026 · 37 contributions in the past year · 6 public repositories · C++ and MATLAB lead by bytes](./activity.gif)](https://github.com/AyhamJelassi?tab=repositories)

If you’re working on medical imaging or reproducing a vision paper, I’d love to compare notes. [**Connect on LinkedIn ↗**](https://www.linkedin.com/in/ayhamjelassi/)
