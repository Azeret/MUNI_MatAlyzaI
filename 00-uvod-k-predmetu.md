---
title: "PřF: M1100F Matematická analýza I (podzim 2025) — Skupina I"
author: "Cvičící: Tereza Jeřábková"
date: ""
lang: cs
geometry: margin=2.5cm
fontsize: 11pt
---

# Základní informace

- Předmět: PřF: M1100F Matematická analýza I (podzim 2025)
- Skupina: I
- Cvičící: Tereza Jeřábková (email: tereza.jerabkova@sci.muni.cz)
- Konzultační hodiny: kdykoli, když mám otevřené dveře (budova 8, úplně nahoře a vpravo), případně po domluvě e‑mailem.
- Naše cvičení: čtvrtky 8:00 v posluchárně F1.
- Všechny materiály: https://www.math.muni.cz/~hasil/Data/CZ/TeachMU.htm
 - GitHub (zdrojové kódy a notebooky): [github.com/Azeret/MUNI_MatAlyzaI](https://github.com/Azeret/MUNI_MatAlyzaI.git)
 - V IS jsou nahrána i PDF; zdrojové `.ipynb` a `.md` jsou dostupné na GitHubu.

Pozn.: V průběhu semestru budu sdílet soubory také ve formátu PDF. Pokud ale budete chtít, dostanete i zdrojové `.md` (Markdown) a `.ipynb` (Jupyter/Notebook) verze — můžete si je upravit/rozšířit dle sebe. Tyto „extra“ možnosti jsou zcela dobrovolné.

---

# DŮLEŽITÉ: průběžná (anonymní) zpětná vazba

Prosím, pište připomínky/nápady/chválu i stížnosti průběžně — pomůže mi to upravit tempo, typy úloh i formu výkladu.

- Odkaz na krátký anonymní formulář: [forms.office.com/e/yWnyx6PQb0](https://forms.office.com/e/yWnyx6PQb0)

- QR kód k formuláři: [![QR kód k formuláři](https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=https%3A%2F%2Fforms.office.com%2Fe%2FyWnyx6PQb0)](https://forms.office.com/e/yWnyx6PQb0)

Formulář průběžně sleduji (min. 1× týdně) a změny budu zapracovávat do materiálů i organizace hodin.

---

# Jak pracovat s `.ipynb` (Jupyter Notebooks)

Jupyter Notebooky umožňují kombinovat text, matematiku, kód a výstupy v jednom souboru.

Co budete potřebovat (doporučení):
- Visual Studio Code (VS Code) s rozšířeními „Python“ a „Jupyter“.
- Python 3.10+ (včetně `pip`).

Základní postup ve VS Code:
- Otevřete složku s materiály (`Soubor > Otevřít složku…`).
- Otevřete vybraný `.ipynb` soubor. VS Code nabídne volbu Python „Kernelu“ (prostředí); zvolte existující, nebo vytvořte nové virtuální prostředí.
- Spouštění buněk: `Shift+Enter` (nebo ikona „Spustit“ u buňky).
- Ukládání/export: přes Command Palette („Export“), případně uložení do HTML/PDF dle dostupných nástrojů.

Instalace (pokud budete chtít lokálně spouštět kód):
- Python balíčky lze doinstalovat: `pip install numpy sympy matplotlib jupyter` (dle potřeby).
- Pro oddělení knihoven použijte virtuální prostředí: `python -m venv .venv` a ve VS Code ho aktivujte jako Kernel.

Tipy:
- U notebooků s matematikou se hodí knihovna `sympy` (symbolické výpočty) a `matplotlib` (grafy).
- Pokud notebook jen čtete a nespouštíte, stačí VS Code bez Pythonu.

---

# Jak pracovat s `.md` (Markdown)

Markdown (`.md`) je textový formát vhodný pro poznámky i materiály s matematikou (LaTeX lze psát uvnitř `$…$` nebo `$$…$$`).

Možnosti práce:
- Úpravy v libovolném editoru (doporučen VS Code pro náhled i zvýraznění syntaxe).
- Převod do PDF pomocí `pandoc` (volitelné):
  - Základní příklad: `pandoc muj_soubor.md -o muj_soubor.pdf`.
  - Matematika/čeština: `pandoc muj_soubor.md -o muj_soubor.pdf --pdf-engine=xelatex`.
- Výhodou `.md` je, že si můžete materiály přizpůsobit (dopsat vlastní poznámky, řešení, odkazy). Sdílená PDF budou k dispozici pro pohodlné čtení, ale `.md` vám dají plnou editovatelnost.

Tipy k matematice v Markdownu:
- Řádkový vzorec: `Pythagorova\ věta:\ $a^2+b^2=c^2$`.
- Displejový vzorec: `$$\int_a^b f(x)\,dx$$`.

---

# Jak budeme pracovat v hodinách

- Základní teorie a postupy si vždy krátce shrneme.
- Následuje sada očíslovaných úloh (nejprve bez řešení) a poté odpovídající sada řešení.
- Materiály jsou připraveny tak, aby šly snadno převést do PDF (přes pandoc) i otevřít jako zdrojové `.md`/`.ipynb`.
- Všechny „technologické“ doplňky (.md, .ipynb, VS Code, pandoc) jsou dobrovolné — volte jen to, co vám pomůže.

---
