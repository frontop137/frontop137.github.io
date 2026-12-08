---
layout: single
classes: wide
permalink: /
author_profile: true
toc: false
---

## About :smile:
Hello and welcome! I am currently a 3rd-year Ph.D. student at [CNSR Lab](https://www.cnsr.ictas.vt.edu/), [the Bradley Department of Electrical and Computer Engineering](https://ece.vt.edu) in **Virginia Tech**, Blacksburg, VA, USA, majoring in Computer Engineering, advised by [Prof. Tom Hou](https://www.cnsr.ictas.vt.edu/THou.html). 
Previous to that, I obtained my master’s degree in Information Engineering at **ShanghaiTech University**, Shanghai, China, under the supervision of [Prof. Yong Zhou](https://faculty.sist.shanghaitech.edu.cn/faculty/zhouyong/) and [Prof. Yang Yang](https://facultyprofiles.hkust-gz.edu.cn/faculty-personal-page/YANG-Yang/yyiot), and my bachelor's degree in Information Engineering at **South China University of Technology**, Guangzhou, Guangdong, China.
My research focuses on wireless federated learning and agentic AI.

---

## Education :mortar_board: {#education}
- **Ph.D.** in Computer Engineering, *Virginia Tech*, 2024. Fall--present  
- **M.S.** in Information Engineering, *ShanghaiTech University*, 2021--2024  
- **B.E.** in Information Engineerin, *South China University of Technology*, 2017--2021

---

## News :newspaper: {#news}
- 2026-12 - One paper was accepted by IEEE INFOCOM 2026 (acceptance rate: 16.7%). :tada:
- 2026-10 - One paper was accepted by IEEE Journal on Selected Areas in Communications. :tada:
- 2026-08 - One paper was accepted by IEEE MILCOM 2026. :tada:
- 2026-04 - I was awarded the IEEE/IFIP WiOpt 2026 Student Travel Grant. :tada:
- 2026-03 - One paper was accepted by IEEE/IFIP WiOpt 2026. :tada:
- 2026-03 - I was awarded the 2026 CCI SWVA Cyber Innovation Scholarship. :tada:
- 2026-02 - One poster was accepted by the CCI Symposium 2026.  :tada:
- 2025-11 - I successfully passed my **Qualifying Exam**! Many thanks to Prof. Tom Hou, Prof. Walid Saad, and Dr. Yi Shi for serving as my committee. :tada:
- 2025-08 - One paper was accepted by IEEE MILCOM 2025. :tada:
- 2024-11 - One paper was accepted by IEEE Transactions on Vehicular Technology. :tada:
- 2024-08 - I started my Ph.D. journey in the ECE department at Virginia Tech, Go Hokies!

---

## Publications :file_folder: {#publications}
<ul>
{% assign pubs = site.publications | sort: "date" | reverse %}
{% for p in pubs %}
  <li>
    {{ p.authors | markdownify | strip_newlines | remove: '<p>' | remove: '</p>' }}, “{{ p.title }},”
    {% if p.journal %}
      <em>{{ p.journal }}</em>{% if p.volume %}, vol. {{ p.volume }}{% endif %}{% if p.number %}, no. {{ p.number }}{% endif %}{% if p.pages %}, pp. {{ p.pages }}{% endif %}{% if p.month %}, {{ p.month }}{% endif %} {% if p.year %}{{ p.year }}{% endif %}
    {% else %}
      <em>{{ p.venue }}</em>{% if p.address %}, {{ p.address }}{% endif %}{% if p.month %}, {{ p.month }}{% endif %}{% if p.year %}, {{ p.year }}{% endif %}
    {% endif %}.
    {% if p.paperurl %} <a href="{{ p.paperurl }}" target="_blank">paper</a>{% endif %}
    {% if p.code %} <a href="{{ p.code }}" target="_blank">code</a>{% endif %}
    {% if p.slides %} <a href="{{ p.slides }}" target="_blank">slides</a>{% endif %}
  </li>
{% endfor %}
</ul>

---

## Awards :trophy: {#awards}
- COMAP’s Interdisciplinary Contest in Modeling (ICM), Honorable Mention (H Award), 2020
- CCI SWVA Cyber Innovation Scholarship, Commonwealth Cyber Initiative (CCI), Virginia Tech, 2026
- Student Travel Grant, IEEE/IFIP WiOpt, 2026

---

## Review and Service {#service}
- **Conference Reviewer:** IEEE ICC, IEEE GlobeCom, IEEE VTC
- **Journal Reviewer:** IEEE TWC, IEEE TVT, IEEE TGCN, IEEE OJCOMS, IEEE TMC

---

## Teaching :triangular_ruler: {#teaching}
- **Graduate Teaching Assistant:**  *ECE 2714 Signals and Systems*, Virginia Tech, Fall 2024 & Spring 2025
- **Graduate Teaching Assistant:**  *CS 287 Network Intelligence*, ShanghaiTech University, Fall 2022 

