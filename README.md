import pypandoc

readme = r'''<div align="center">

# Hi, I'm Asim Shaw 👋
### A passionate Software Developer

<p>
  <a href="https://www.linkedin.com/in/asim-shaw-aa0901268/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:asimshaw10@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://leetcode.com/asimshaw10/">
    <img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Software+Developer;Building+and+learning+every+day;Java+%7C+Spring+Boot+%7C+SQL;Turning+ideas+into+working+software" alt="Typing SVG" />

</div>

---

## 👨‍💻 About Me

- 💻 Software developer interested in building useful, reliable applications.
- ☕ Working with **Java** and **Spring Boot**.
- 🧩 Enjoy solving problems and strengthening my software engineering fundamentals.
- 🛠️ Exploring backend development, databases, Linux, and web technologies.
- 🌱 Always learning, experimenting, and improving through hands-on projects.

---

## 🧰 Tech Stack

### Languages
<p>
  <img src="https://skillicons.dev/icons?i=java,cpp,c,js" alt="Java, C++, C and JavaScript"/>
</p>

### Backend & Database
<p>
  <img src="https://skillicons.dev/icons?i=spring,maven,mysql" alt="Spring, Maven and MySQL"/>
</p>

### Web Technologies
<p>
  <img src="https://skillicons.dev/icons?i=html,css" alt="HTML and CSS"/>
</p>

### Tools & Platforms
<p>
  <img src="https://skillicons.dev/icons?i=git,github,linux,vscode,idea,eclipse" alt="Git, GitHub, Linux, VS Code, IntelliJ IDEA and Eclipse"/>
</p>

---

## 📊 GitHub Statistics

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=lemniscate1by0&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="Asim's GitHub statistics"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lemniscate1by0&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages"/>
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=lemniscate1by0&theme=tokyonight&hide_border=true" alt="GitHub contribution streak"/>
</div>

---

## 🤝 Let's Connect

I'm always interested in connecting with fellow developers, exchanging ideas, and learning from the community.

<p align="center">
  <a href="https://www.linkedin.com/in/asim-shaw-aa0901268/">
    <img src="https://img.shields.io/badge/LinkedIn-Asim%20Shaw-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:asimshaw10@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-asimshaw10%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://leetcode.com/asimshaw10/">
    <img src="https://img.shields.io/badge/LeetCode-asimshaw10-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
</p>

<div align="center">
  <sub>Thanks for stopping by! ⭐ Feel free to explore my repositories.</sub>
</div>
'''

output_path = "/mnt/data/README.md"
pypandoc.convert_text(readme, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
