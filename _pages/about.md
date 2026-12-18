---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a 2nd-year CS Ph.D. student at National University of Singapore (NUS), supervised by [Prof. Min-Yen Kan](https://www.comp.nus.edu.sg/~kanmy/) and [Prof. Soujanya Poria](https://soujanyaporia.github.io/). Previously, I obtained my Master's degree in Computer Science and Bachelor's degree in Information Engineering from Shanghai Jiao Tong University (SJTU), fortunately advised by [Prof. Weinan Zhang](https://wnzhang.net). I also work closely with [Dr. Wenyue Hua](https://wenyueh.github.io/en/), [Prof. Liangming Pan](http://liangmingpan.bio/), and [Prof. Muning Wen](https://morning9393.github.io/).

Recently, my research mainly focus on LLM reasoning and AI agents, especially:
* LLM mid-training and post-training.
* LLM memory management and augmentation.
* LLM-based multi-agent systems.

Feel free to reach out to me if you are interested in academic discussion / collaboration.

<!-- **I am looking for 2026 summer research internship globally!** Feel free to reach out to me if there is an opportunity that you believe I am a good fit, or you are interested in academic discussion / collaboration. -->

# 🔥 News
- *2026.12*: &nbsp;🎉🎉 Three papers [**ECL**](https://arxiv.org/pdf/2601.21742), [**MemQ**]((https://arxiv.org/abs/2605.08374), and [**X-Tree**](https://arxiv.org/pdf/2609.32993) are accepted by **ICLR 2027**.
- *2026.09*: &nbsp;🎉🎉 One paper [**MemRL**](https://arxiv.org/pdf/2601.03192) is accepted by **NeurIPS 2026**.
- *2026.06*: &nbsp;🎉🎉 I will attent ICML 2026 at Seoul during Jul 5-10, 2026. Let's connect!
- *2026.04*: &nbsp;🎉🎉 I am awarded as a Golden Reviewer for ICML 2026.
- *2026.01*: &nbsp;🎉🎉 One paper [**KAIROS**](https://arxiv.org/pdf/2508.18321) is accepted by **ICLR 2026**.
- *2026.01*: &nbsp;🎉🎉 I will attend AAAI 2026 at Singapore during Jan 22-27, 2026. Let's connect!

# 📝 Selected Publications

<div class='paper-box-text' markdown="1" style="padding-top: 10px;">

**<font color="navy">Terminal-RSI: Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine</font>**

Junyao Yang, Zongxia Li, Yucheng Shi, Zhongzhi Li, Ruhan Wang, **Ruiwen Zhou**, Haitao Mi, Shuicheng Yan, Leowei Liang

***arXiv preprint*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2610.22192) | [Code](https://github.com/jyyang26/Terminal-RSI/) \]
</div>

<br>

<div class='paper-box-text' markdown="1" style="padding-top: 10px;">

**<font color="navy">X-Tree: Tokenizing Reusable Experience for Efficient Agent Generalization</font>**

Sitao Cheng, Xunjian Yin, Zhiyuan Sun, Yuxuan Li, **Ruiwen Zhou**, Xiangru Jian, Victor Zhong

***ICLR 2027*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2609.32993) | [Code](https://github.com/sitaocheng/X-Tree/) \]
</div>

<br>

<div class='paper-box-text' markdown="1" style="padding-top: 10px;">

**<font color="navy">MemQ: Integrating Q-Learning into Self-Evolving Memory Agents over Provenance DAGs</font>**

Junwei Liao, Haoting Shi, **Ruiwen Zhou**, Jiaqian Wang, Shengtao Zhang, Wei Zhang, Weinan Zhang, Ying Wen, Zhiyu Li, Feiyu Xiong, Bo Tang, Muning Wen

***ICLR 2027*** &nbsp; \[ [Paper](https://arxiv.org/abs/2605.08374) | [Code](https://github.com/jwliao-ai/MemQ) \]
</div>

<br>

<div class='paper-box-text' markdown="1" style="padding-top: 10px;">

**<font color="navy">Epistemic Context Learning: Building Trust the Right Way in LLM-Based Multi-Agent Systems</font>**

**Ruiwen Zhou**<superscript>*</superscript>, Maojia Song<superscript>*</superscript>, Xiaobao Wu, Sitao Cheng, Xunjian Yin, Yuxi Xie, Zoey Hao, Wenyue Hua, Liangming Pan, Soujanya Poria, Min-Yen Kan

***ICLR 2027*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2601.21742) | [Code](https://github.com/skyriver-2000/epistemic-context-learning) \]
</div>

<br>

<div class='paper-box-text' markdown="1" style="padding-top: 10px;">

**<font color="navy">From Atomic to Composite: Reinforcement Learning Enables Generalization in Complementary Reasoning</font>**

Sitao Cheng, Xunjian Yin, **Ruiwen Zhou**, Yuxuan Li, Xinyi Wang, Liangming Pan, William Yang Wang, Victor Zhong

***arXiv preprint*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2512.01970) | [Code](https://github.com/sitaocheng/from_atomic_to_composite) \]
</div>

<br>

<div class='paper-box-text' markdown="1" style="padding-top: 10px;">

**<font color="navy">MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory</font>**

Shengtao Zhang<superscript>*</superscript>, Jiaqian Wang<superscript>*</superscript>, **Ruiwen Zhou**, Junwei Liao, Yuchen Feng, Weinan Zhang, Ying Wen, Zhiyu Li, Feiyu Xiong, Yutao Qi, Bo Tang, Muning Wen

***NeurIPS 2026*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2601.03192) | [Code]() \]
</div>

<br>

<div class='paper-box-text' markdown="1">

**<font color="navy">Measuring and Mitigating Rapport Bias of Large Language Models under Multi-Agent Social Interactions</font>**

Maojia Song, Tej Deep Pala, **Ruiwen Zhou**, Weisheng Jin, Amir Zadeh, Chuan Li, Dorien Herremans, Soujanya Poria

***ICLR 2026*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2508.18321) | [Code](https://github.com/declare-lab/KAIROS) \]
</div>

<br>

<div class='paper-box-text' markdown="1">

**<font color="navy">RuleArena: A Benchmark for Rule-Guided Reasoning with LLMs in Real-World Scenarios</font>**

**Ruiwen Zhou**, Wenyue Hua, Liangming Pan, Sitao Cheng, Xiaobao Wu, En Yu, William Yang Wang

***ACL 2025*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2412.08972) | [Code](https://github.com/skyriver-2000/RuleArena) \]
</div>

<br>

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">SIGIR 2024</div><img src='images/rulearena.png' alt="sym" width="100%"></div></div> -->
<div class='paper-box-text' markdown="1">

**<font color="navy">AntiLeak-Bench: Preventing Data Contamination by Automatically Constructing Benchmarks with Updated Real-World Knowledge</font>**

Xiaobao Wu, Liangming Pan, Yuxi Xie, **Ruiwen Zhou**, Shuai Zhao, Yubo Ma, Mingzhe Du, Rui Mao, Shuai Zhao, Anh Tuan Luu, William Yang Wang

***ACL 2025 (Oral) | 🏆 SAC Highlight*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2412.13670) | [Code](https://github.com/bobxwu/antileak-bench) \]
</div>

<br>

<div class='paper-box-text' markdown="1">

**<font color="navy">TRAD: Enhancing LLM Agents with Step-Wise Thought Retrieval and Aligned Decision</font>**

**Ruiwen Zhou**, Yingxuan Yang, Muning Wen, Ying Wen, Wenhao Wang, Chunling Xi, Guoqiang Xu, Yong Yu, Weinan Zhang

***SIGIR 2024*** &nbsp; \[ [Paper](https://arxiv.org/pdf/2403.06221) | [Code](https://github.com/skyriver-2000/TRAD-Official) \]
</div>
<!-- </div> -->

<br>

# 🎖 Honors and Awards
- *2026.04* &nbsp;&nbsp; ICML 2026 Gold Reviewer.
- *2025.08* &nbsp;&nbsp; NUS Research Scholarship.
- *2024.11* &nbsp;&nbsp; Huatai Securities Scholarship (~Top 10% out of 179).
- *2021.04* &nbsp;&nbsp; Outstanding Winner of MCM/ICM 2021 (~Top 0.15% among the world).
- *2020.12* &nbsp;&nbsp; **National Scholarship (Top 1 out of 144)**.

# 📖 Educations
- *2025.08 - Present*, Ph.D. in Computer Science, NUS.
- *2022.09 - 2025.03*, M.Eng. in Computer Science and Technology, SJTU.
- *2018.09 - 2022.06*, B.Eng. in Information Engineering, SJTU.

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

# 💻 Internships
- *2026.04 - Present*, MiniMax AI (Top Talent Intern).
- *2024.07 - 2024.12*, UCSB NLP Group, *Advised by: [Prof. William Yang Wang](https://sites.cs.ucsb.edu/~william)*.
- *2022.02 - 2023.02*, Amazon Web Service, *Mentored by: [Quan Gan](https://linkedin.com/in/quan-gan-231992136)*.
- *2021.08 - 2022.01*, Microsoft Research Asia, *Mentored by: [Kan Ren](https://www.saying.ren/)*.

# ✉️ Academic Services

- **Reviewer:** ICML (2026), NeurIPS (2026), ICLR (2027), ARR (2026), TPAMI.
<!-- - **Volunteer:** SIGIR (2024, Co-Hosting the GenIR Workshop) -->

# 👀 Miscellaneous
In my spare time, I love:
- **Joggling:** I often go for a walk to beautiful sites nearby and recover my energy.
- **Music:** I listen to pop. songs, musicals, symphonies, etc. I also play the piano and sing.
- **Sports:** I watch NBA, F1, etc. games. I am a fan of James Harden and Lewis Hamilton.

<div style="padding-top: 100px; transform: scale(0.5); transform-origin: top center;">
  <script type="text/javascript" id="mapmyvisitors" src="//mapmyvisitors.com/map.js?d=dStJXSA7aa8BR81QoWdSA_Ql7fu--2Ig9QGC2Y4E_k8&cl=ffffff&w=a"></script>
</div>