<a href="https://github.com/vijaysabarik">
  <img alt="Vijay Sabari K Header" width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Vijay%20Sabari%20K&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Cloud%20Security%20Engineer%20%7C%20Cybersecurity%20Enthusiast%20%7C%20Gamer&descAlignY=62&descSize=16" />
</a>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=vijaysabarik&label=Profile%20Views&color=70a5fd&style=flat-square" alt="Profile Views" />
  <img src="https://img.shields.io/badge/Location-Tirupur%2C%20TN%2C%20IN-38bdae?style=flat-square&logo=googlemaps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Experience-7%2B%20Years-bf91f3?style=flat-square&logo=buffer&logoColor=white" alt="Experience" />
</div>

<br/>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=3000&pause=1000&color=70A5FD&center=true&vCenter=true&width=750&lines=Cloud+Security+Engineer+%7C+Defend+%26+Protect;Cybersecurity+%26+Zero+Trust+Advocate;Azure+%26+GCP+Security+Specialist;Strategic+Gamer+%7C+CTF+Enthusiast" alt="Typing SVG" />
</div>

---

## 👨‍💻 About Me

<img align="right" width="380" alt="Profile Picture" src="https://github.com/Viiified/Viii/blob/main/3404321300459184985.jpg"/>

```python
from dataclasses import dataclass, field

@dataclass
class CloudSecurityEngineer:
    name: str = "Vijay Sabari K"
    role: str = "Cloud Security Engineer @ O&M Halyard India"
    focus_areas: list[str] = field(default_factory=lambda: [
        "Cloud Security Posture Management (CSPM)",
        "Zero Trust Architecture & IAM",
        "DevSecOps & Secure IaC (Terraform)",
        "Threat Hunting & Incident Response"
    ])
    
    hobbies: list[str] = field(default_factory=lambda: [
        "PC & Console Gaming 🎮",
        "Playing Chess (Endgame tactician ♟️)",
        "Tackling Cybersecurity CTFs 🚩"
    ])

    certifications: list[str] = field(default_factory=lambda: [
        "AZ-900 – Azure Fundamentals",
        "Google Cloud Digital Leader",
        "Targeting: CompTIA Security+ / Azure Security Engineer"
    ])

    fun_fact: str = "I approach cloud security like a competitive game—always thinking three moves ahead to protect the king (data)! 🛡️"
    
    def get_motto(self) -> str:
        return "Secure by design. Defend with strategy. Play to win."

vijay = CloudSecurityEngineer()
print(vijay.get_motto())