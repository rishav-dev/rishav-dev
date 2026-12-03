<div align="center">
  <img src="./assets/banner.png" alt="Rishav Chakravarty. Data Analytics, Applied Data Science, Product Analytics." width="100%" />
</div>

<div align="center">

<a href="https://www.rishavchakravarty.com"><img src="https://img.shields.io/badge/Portfolio-rishavchakravarty.com-22D9FF?style=for-the-badge&labelColor=050509&logo=googlechrome&logoColor=22D9FF" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/rishav-dsc"><img src="https://img.shields.io/badge/LinkedIn-rishav--dsc-6258FF?style=for-the-badge&labelColor=050509&logo=linkedin&logoColor=6258FF" alt="LinkedIn" /></a>
<a href="https://kinnovationgroup.com"><img src="https://img.shields.io/badge/Venture_studio-Kinnovation-FFB02E?style=for-the-badge&labelColor=050509&logo=rocket&logoColor=FFB02E" alt="Kinnovation" /></a>
<a href="mailto:rishavchakravarty18@gmail.com"><img src="https://img.shields.io/badge/Email-rishavchakravarty18@gmail.com-B2FF3E?style=for-the-badge&labelColor=050509&logo=gmail&logoColor=B2FF3E" alt="Email" /></a>

</div>

<div align="center">
  <img src="./assets/stats.png" alt="10,360 posts and comments. 519 documents. 24 years of chart data. $5,050 in pitch awards." width="100%" />
</div>

<div align="center">
  <sub><b>You can check every number above against something linked below.</b></sub>
</div>

<br />

## About

I came into data science through psychology, which is why I'm most interested in
questions about behavior, customers, products and the decisions behind the data.

I'm doing an **M.S. in Data Analytics and Computational Social Science** at UMass
Amherst and graduate in December 2027. Before that I did a B.S. in Psychology with
a computer science minor at Virginia Tech, and a postgraduate diploma in Data
Science and Business Analytics at UT Austin, which I started in my last semester
at Virginia Tech.

Everything in the next section is a public repository you can clone and run.

<img src="https://img.shields.io/badge/Open_to-Data_Analytics_·_Business_%26_Product_Analytics_·_Applied_Data_Science-22D9FF?style=flat-square&labelColor=050509" alt="Open to roles" />

<br />

## Work you can open

<table>
<tr>
<td width="50%" valign="top">

### [2026 U.S. Senate Forecast](https://github.com/rishav-dev/senate-forecast-2026)

<img src="https://img.shields.io/badge/33_of_35-races_called_right-22D9FF?style=flat-square&labelColor=050509" alt="33 of 35 races called right" />

With three teammates, I forecast all 35 Senate races on the 2026 ballot for
Dr. Brian Adler's election forecasting group at UMass. It gave Democrats a 79.5%
chance of winning the Senate, and they did. It picked the winner in 33 of 35
races, and our team won the group's challenge.

576 polls from 28 states, weighted and run through 50,000 simulations.
[Write-up](https://www.rishavchakravarty.com/projects/senate-forecast-2026/).

`Python` `pandas` `NumPy` `SciPy` `statsmodels` `Monte Carlo simulation`

</td>
<td width="50%" valign="top">

### [The Living Draft](https://github.com/rishav-dev/HackUMass-Living-draft)

<img src="https://img.shields.io/badge/HackUMass_XIV-November_2026-FFB02E?style=flat-square&labelColor=050509" alt="HackUMass XIV, November 2026" />

A journal for your whole life that you can talk to, built with Kinjal Pandey at
HackUMass XIV. You say a memory from any age, in any order, and it keeps your
words, works out roughly when it happened and files it in the right chapter.

The [live demo](https://www.rishavchakravarty.com/HackUMass-Living-draft/) runs
in your browser.

`TypeScript` `React` `SQLite` `three.js` `llama.cpp` `Kotlin`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Mental Health Signal on Reddit](https://github.com/rishav-dev/reddit-mental-health-analysis)

<img src="https://img.shields.io/badge/10,360-posts_and_comments-22D9FF?style=flat-square&labelColor=050509" alt="10,360 posts and comments" />

670 posts and 8,890 comments from r/Anxiety, r/depression and r/mentalhealth,
plus 800 timestamped posts. Every item scored three ways, then three
classifiers compared on the labels.

Raw CSVs, scored CSVs, model results and the Dash dashboard are all in
the repo.

`Python` `PRAW` `scikit-learn` `NLTK VADER` `Transformers` `Plotly Dash`

</td>
<td width="50%" valign="top">

### [Campus Safety Alerts, Ten Universities](https://github.com/rishav-dev/campus-safety-alerts)

<img src="https://img.shields.io/badge/519-documents,_10_universities-FFB02E?style=flat-square&labelColor=050509" alt="519 documents across 10 universities" />

Each university publishes its crime alerts differently, so I wrote a
scraper for each of ten schools and combined the results into one dataset
you can compare across campuses. 506 documents came from web pages and 13
from PDFs.

Every row records the archive URL, source URL, content hash and scrape
time.

`Python` `BeautifulSoup` `pdfminer.six` `cloudscraper`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [The Evolution of the Billboard Hot 100](https://github.com/rishav-dev/billboard-hot100-scrollytelling)

<img src="https://img.shields.io/badge/24-years_of_charts-6258FF?style=flat-square&labelColor=050509" alt="24 years of charts" />

A guided scroll-through of how the Billboard Hot 100 changed from 2000 to
2023, built from chart data joined to Spotify audio features. It ends with
a 3D view of the audio features.

Missing values are left out, not estimated.

`D3.js` `Three.js` `JavaScript` `Python`

</td>
<td width="50%" valign="top">

### [Misere Nim Agent](https://github.com/rishav-dev/nim-agent)

<img src="https://img.shields.io/badge/0.82s-search_cutoff_per_move-B2FF3E?style=flat-square&labelColor=050509" alt="0.82 second search cutoff per move" />

Iterative-deepening minimax with alpha-beta pruning, a transposition
table keyed on the sorted pile sizes, and move ordering from an
evaluation function written for misere play.

The server allows one second per move. The agent stops searching at 0.82
seconds and works out a safe fallback move before it starts, so it always
returns a legal move.

`Python` `Minimax` `Alpha-beta pruning` `Memoization`

</td>
</tr>
</table>

<details>
<summary><b>Model results from the Reddit study</b></summary>

<br />

Logistic regression and the random forest tied, and the linear SVM was just behind.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.9125 | 0.8327 | 0.9125 | 0.8708 |
| Random Forest | 0.9125 | 0.8327 | 0.9125 | 0.8708 |
| Linear SVM | 0.9063 | 0.8322 | 0.9063 | 0.8676 |

They're close enough that the choice of model matters less than what the labels
actually capture. The labels come from a pretrained sentiment model, so high
accuracy mostly shows the classifiers can reproduce it.

Apart from two big clusters about mental health itself, the largest topics in the
comments were news and politics and social media, and money and housing came up
too.

Figures are in `ml_model_results.csv` in the repo.

</details>

<details>
<summary><b>Two more repositories</b></summary>

<br />

**[nutri-navigator-app](https://github.com/rishav-dev/nutri-navigator-app)** `Dart`
The NutriNavigator client, built in Flutter. One of the seven Kinnovation ventures.

**[rishav-dev.github.io](https://github.com/rishav-dev/rishav-dev.github.io)** `TypeScript`
The code for my portfolio site: a Next.js static export, a WebGL intro written
in raw WebGL2, and an assistant that runs on a Cloudflare Worker, so no API key
is in the browser.

</details>

<br />

## Kinnovation

A venture studio I co-founded with **[Kinjal Pandey](https://kinjalpandey.com/)**.
Seven ventures, all joint work:
[ProDose](https://www.rishavchakravarty.com/work/prodose/),
[Karnah](https://kinnovationgroup.com/karnah),
[CalendAI](https://kinnovationgroup.com/calendai),
[AsmiTrace](https://kinnovationgroup.com/measmi),
[NutriNavigator](https://kinnovationgroup.com/nutri-navigator),
[Witness](https://kinnovationgroup.com/witness-platform) and Trendify AI.

Six pitch prizes, **$5,050** in all, won together.

| Venture | Prize | Competition | Awarded by | When |
|---|---|---|---|---|
| ProDose | **$1,500**, second place | Food Innovation Challenge (Advanced) | Berthiaume Center, UMass Amherst | Nov 2026 |
| ProDose | **$1,500**, second place | Tech Challenge | Berthiaume Center, UMass Amherst | Nov 2026 |
| ProDose | **$500**, third place of 30 | Minute Pitch | Berthiaume Center, UMass Amherst | Oct 2026 |
| Karnah | **$750**, second place | UPitch Spring 2026 | UMass Amherst Entrepreneurship Club | Apr 2026 |
| Trendify AI | **$300**, Future Founder Startup Award | Minute Pitch | Berthiaume Center, UMass Amherst | Oct 2025 |
| CalendAI | **$500**, seed grant | KickStart VT | Apex Center for Entrepreneurs, Virginia Tech | Nov 2024 |

None of the seven has launched. Each is a concept, a prototype or in development,
and none is fundraising. More at
**[kinnovationgroup.com](https://kinnovationgroup.com)**.

<br />

## Stack

**Languages**

<img src="https://img.shields.io/badge/Python-22D9FF?style=flat-square&labelColor=050509&logo=python&logoColor=22D9FF" alt="Python" /> <img src="https://img.shields.io/badge/R-22D9FF?style=flat-square&labelColor=050509&logo=r&logoColor=22D9FF" alt="R" /> <img src="https://img.shields.io/badge/SQL-22D9FF?style=flat-square&labelColor=050509&logo=postgresql&logoColor=22D9FF" alt="SQL" /> <img src="https://img.shields.io/badge/JavaScript-22D9FF?style=flat-square&labelColor=050509&logo=javascript&logoColor=22D9FF" alt="JavaScript" /> <img src="https://img.shields.io/badge/TypeScript-22D9FF?style=flat-square&labelColor=050509&logo=typescript&logoColor=22D9FF" alt="TypeScript" /> <img src="https://img.shields.io/badge/Java-22D9FF?style=flat-square&labelColor=050509&logo=openjdk&logoColor=22D9FF" alt="Java" /> <img src="https://img.shields.io/badge/MATLAB-22D9FF?style=flat-square&labelColor=050509" alt="MATLAB" /> <img src="https://img.shields.io/badge/Bash-22D9FF?style=flat-square&labelColor=050509&logo=gnubash&logoColor=22D9FF" alt="Bash" />

**Machine learning and analysis**

<img src="https://img.shields.io/badge/scikit--learn-6258FF?style=flat-square&labelColor=050509&logo=scikitlearn&logoColor=6258FF" alt="scikit-learn" /> <img src="https://img.shields.io/badge/TensorFlow-6258FF?style=flat-square&labelColor=050509&logo=tensorflow&logoColor=6258FF" alt="TensorFlow" /> <img src="https://img.shields.io/badge/pandas-6258FF?style=flat-square&labelColor=050509&logo=pandas&logoColor=6258FF" alt="pandas" /> <img src="https://img.shields.io/badge/NumPy-6258FF?style=flat-square&labelColor=050509&logo=numpy&logoColor=6258FF" alt="NumPy" /> <img src="https://img.shields.io/badge/Transformers-6258FF?style=flat-square&labelColor=050509&logo=huggingface&logoColor=6258FF" alt="Transformers" /> <img src="https://img.shields.io/badge/NLTK-6258FF?style=flat-square&labelColor=050509" alt="NLTK" /> <img src="https://img.shields.io/badge/statnet_/_ERGM-6258FF?style=flat-square&labelColor=050509" alt="statnet and ERGM" /> <img src="https://img.shields.io/badge/Time_series-6258FF?style=flat-square&labelColor=050509" alt="Time series" />

**Visualization**

<img src="https://img.shields.io/badge/D3.js-FFB02E?style=flat-square&labelColor=050509&logo=d3dotjs&logoColor=FFB02E" alt="D3.js" /> <img src="https://img.shields.io/badge/Three.js-FFB02E?style=flat-square&labelColor=050509&logo=threedotjs&logoColor=FFB02E" alt="Three.js" /> <img src="https://img.shields.io/badge/Plotly_Dash-FFB02E?style=flat-square&labelColor=050509&logo=plotly&logoColor=FFB02E" alt="Plotly Dash" /> <img src="https://img.shields.io/badge/Power_BI-FFB02E?style=flat-square&labelColor=050509&logo=powerbi&logoColor=FFB02E" alt="Power BI" /> <img src="https://img.shields.io/badge/Matplotlib-FFB02E?style=flat-square&labelColor=050509" alt="Matplotlib" />

**Platforms**

<img src="https://img.shields.io/badge/MongoDB-B2FF3E?style=flat-square&labelColor=050509&logo=mongodb&logoColor=B2FF3E" alt="MongoDB" /> <img src="https://img.shields.io/badge/SQL_Server-B2FF3E?style=flat-square&labelColor=050509&logo=microsoftsqlserver&logoColor=B2FF3E" alt="Microsoft SQL Server" /> <img src="https://img.shields.io/badge/Google_Cloud-B2FF3E?style=flat-square&labelColor=050509&logo=googlecloud&logoColor=B2FF3E" alt="Google Cloud" /> <img src="https://img.shields.io/badge/React-B2FF3E?style=flat-square&labelColor=050509&logo=react&logoColor=B2FF3E" alt="React" /> <img src="https://img.shields.io/badge/Node.js-B2FF3E?style=flat-square&labelColor=050509&logo=nodedotjs&logoColor=B2FF3E" alt="Node.js" /> <img src="https://img.shields.io/badge/Flutter-B2FF3E?style=flat-square&labelColor=050509&logo=flutter&logoColor=B2FF3E" alt="Flutter" /> <img src="https://img.shields.io/badge/Docker-B2FF3E?style=flat-square&labelColor=050509&logo=docker&logoColor=B2FF3E" alt="Docker" /> <img src="https://img.shields.io/badge/Cloudflare_Workers-B2FF3E?style=flat-square&labelColor=050509&logo=cloudflare&logoColor=B2FF3E" alt="Cloudflare Workers" />

<br />

## Also

**Winning team, Senate Forecast Challenge**, Dr. Brian Adler's election
forecasting group at UMass Amherst, 2026.

**The Action Taker Award**, LISC Massachusetts and the IXL Center, 2025. Given
during the LISC Digital Growth Accelerator for carrying out the website,
analytics and customer journey changes for Simple Coaching.

Selected for the **Franklin County CDC Entrepreneurs Accelerator**, Spring 2026.

**IBM Z Xplore**, Mainframes and Machine Learning.

<br />

<div align="center">
  <a href="https://www.rishavchakravarty.com"><img src="https://img.shields.io/badge/My_site_has_an_assistant._Press_Ctrl_K_or_⌘K_to_ask_it_anything.-050509?style=for-the-badge&labelColor=050509&color=6258FF" alt="Press Ctrl K or Command K on rishavchakravarty.com to ask the assistant" /></a>
</div>

<div align="center">
  <sub>Amherst, Massachusetts · <a href="mailto:rishavchakravarty18@gmail.com">rishavchakravarty18@gmail.com</a></sub>
</div>
