{% include locale.html %}

{{ locale.publication_order }}  


**2026:**
- *Malicious Security Comes Free in SPDZ*   
  **Junru Li**, Yifan Song    
  ASIACRYPT 2026.    
  [ePrint](https://eprint.iacr.org/2026/283)

- *Breaking the $\Omega(|C|\kappa)$ Barrier on Garbled Circuit Size in the Random Oracle Model*   
  **Junru Li**, Yifan Song     
  CRYPTO 2026.    
  [ePrint](https://eprint.iacr.org/2026/1297)

- *Achieving Guaranteed Output Delivery MPC with Constant Rounds and Linear Communication in Minicrypt*   
  **Junru Li**, Yifan Song     
  CRYPTO 2026.    
  [ePrint](https://eprint.iacr.org/2026/1296)

- *Faster Gradient Methods for Highly-Smooth Stochastic Bilevel Optimization*   
  Lesi Chen, **Junru Li**, El Mahdi Chayti, Jingzhao Zhang {{ locale.contribution_order }}     
  ICLR 2026.     
  [arXiv](https://arxiv.org/abs/2509.02937)


**2025:**
- *Honest Majority Constant-Round MPC with Linear Communication from One-Way Functions*   
  **Junru Li**, Yifan Song     
  TCC 2025.     
  [ePrint](https://eprint.iacr.org/2025/1676)

- *Towards Building Scalable Constant-Round MPC from Minimal Assumptions via Round Collapsing*   
  Vipul Goyal, **Junru Li**, Rafail Ostrovsky, Yifan Song     
  CRYPTO 2025.   
  [ePrint](https://eprint.iacr.org/2025/508)

- *Constant-Round Asynchronous MPC with Optimal Resilience and Linear Communication*   
  **Junru Li**, Yifan Song    
  CRYPTO 2025.   
  [ePrint](https://eprint.iacr.org/2025/1032)

- *Efficient Information-Theoretic Distributed Point Function with General Output Groups*   
  **Junru Li**, Pengzhen Ke, Liang Feng Zhang {{ locale.contribution_order }}   
  Designs, Codes, and Cryptography.   
  [ePrint](https://eprint.iacr.org/2023/625)


**2024:**

- *Dishonest Majority Constant-Round MPC with Linear Communication from DDH*   
  Vipul Goyal, **Junru Li**, Ankit Kumar Misra, Rafail Ostrovsky, Yifan Song, Chenkai Weng   
  ASIACRYPT 2024.   
  [ePrint](https://eprint.iacr.org/2024/1466)

- *Linear-Communication Asynchronous Complete Secret Sharing with Optimal Resilience*   
  Xiaoyu Ji, **Junru Li**, Yifan Song   
  CRYPTO 2024.   
  [ePrint](https://eprint.iacr.org/2024/245)


**{{ locale.manuscripts }}:**
- *Solving Convex-Concave Problems with $\tilde{\mathcal{O}}(ε^{-4/(3p+1)})$ $p$th-Order Oracle Complexity*   
  Lesi Chen, Xinliang Zhang, Chengchang Liu, **Junru Li**, Luo Luo, Jingzhao Zhang {{ locale.contribution_order }}     
  [arXiv](https://arxiv.org/abs/2604.19462)

{% assign gacha_page = site.pages | where: "layout", "ai-gacha" | where: "lang", active_lang | first %}
<p class="ai-gacha-link">
  <a href="{{ gacha_page.url | relative_url }}">{{ gacha_page.title }} <span aria-hidden="true">→</span></a>
  <span class="ai-gacha-description">{{ locale.ai_gacha_description | escape }}</span>
</p>
