---
title: "Sbírka úloh a řešení (MA I) — konsolidace"
author: "Konzolidováno z poskytnutých materiálů"
date: "2025-09-17"
lang: cs
geometry: margin=2.5cm
fontsize: 11pt
---

# Úvod

Tento dokument shrnuje a sjednocuje reprezentativní úlohy z poskytnutých materiálů (slidy k množinám/číselným oborům/funkcím a listy s příklady). Pro každou tematickou oblast nejprve najdete krátké vysvětlení, obecný postup řešení a přehled užitečných vzorců a triků. Poté následuje číslovaná sada úloh a na konci dokumentu odpovídající sada řešení. V textu používáme matematický zápis vhodný pro zpracování přes Pandoc (LaTeX v Markdownu).

Krátké fyzikální analogie doplňují některé metody a mají vybudovat intuici — nejsou to důkazy.

---

# A) Algebraické základy

## A.1 Metodika a tipy

- Roznásobování a vzorce
  - $\,(x+y)^2 = x^2 + 2xy + y^2,\quad (x-y)^2 = x^2 - 2xy + y^2.$
  - $\,x^2 - y^2 = (x-y)(x+y)$ (rozdíl čtverců).
- Doplňování na čtverec: $\,ax^2+bx+c = a\bigl[(x-\tfrac{-b}{2a})^2 - (\tfrac{b}{2a})^2\bigr] + c$.
  - Prakticky: $x^2+bx = (x+\tfrac{b}{2})^2 - (\tfrac{b}{2})^2$ a teprve pak dopočítat konstantu.
- Usměrňování zlomků (konjugace): $\,\dfrac{1}{\sqrt a + \sqrt b} = \dfrac{\sqrt a - \sqrt b}{a-b}$ pro $a\ne b$.
- Užitečné rozklady: $\,x^4 + x^2y^2 + y^4 = (x^2+xy+y^2)(x^2-xy+y^2)$.
- Čísla končící 5: $(10k+5)^2 = 100\,k(k+1) + 25$.

Intuice (fyzika): energie $E \propto v^2$ se nemění změnou směru $v\mapsto -v$ — proto se i při umocnění na druhou „ztrácí znamenko“.

Postupové schéma:
- Rozpoznejte typ úlohy (roznásobit / vytknout / doplnit na čtverec / usměrnit / rozložit).
- Zapište vhodný vzorec identity a aplikujte jej systematicky.
- U zlomků nejprve faktorizujte čitatele i jmenovatele; krácení provádějte jen přes společné činitele.
- Po úpravě zkontrolujte ekvivalenci (pozor na podmínky: $\neq0$, $>0$ apod.).

## A.2 Úlohy

- (A1) Rozviňte a upravte: (a) $(x+y)^2$, (b) $(x-y)^2$, (c) $(x-y)(x+y) - (x+y)^2$.
- (A2) Doplňte na čtverec: (a) $x^2+4x+7$, (b) $x^2-2x-2$, (c) $2x^2-4x$, (d) $-x^2+3x+1$.
- (A3) Usměrněte: (a) $\dfrac{1}{\sqrt2+1}$, (b) $\dfrac{1}{\sqrt a + \sqrt b}$ (pro $a\ne b$).
- (A4) Rozložte na součin: (a) $x^4 + x^2y^2 + y^4$, (b) $x^4 + y^4$.
- (A5) Ukažte: $(10k+5)^2 = 100\,k(k+1)+25$ pro libovolné celé $k$.

---

# B) Rovnice a nerovnice (1 proměnná)

## B.1 Metodika a tipy

- Absolutní hodnota: $|x-a|=b \iff x=a\pm b$ pro $b\ge 0$.
- Kvadratická rovnice: $ax^2+bx+c=0 \Rightarrow x=\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$.
- Rovnice s odmocninami: nejprve izolovat odmocniny, až pak umocnit; po umocnění vždy provést kontrolu (vyloučit zdánlivá řešení).
- Goniometrické rovnice: využít identit (např. $\sin 2x = 2\sin x\cos x$) a rozklad součinitele.
- Nerovnosti s absolutní hodnotou: lze přejít na ekvivalentní soustavu případů nebo umocnit (pozor na znaménka a definiční obory).

Analogii si lze představit jako „vzdálenost na přímce“ (absolutní hodnota) nebo skládání harmonických signálů (goniometrie).

Postupové schéma:
- Určete definiční obor (odmocniny, logaritmy, zlomky, absolutní hodnota).
- Zvolte metodu: izolace (odmocniny), kvadratický vzorec, převod na součin/kvadrat.
- U nerovností analyzujte znaménko součinitelů a intervaly kořenů.
- Po umocnění/logaritmování vždy ověřte řešení v původní rovnici.

## B.2 Úlohy

- (B1) Řešte: $|x-5| = 4$.
- (B2) Řešte: $x^2 + 4x - 7 = 0$.
- (B3) Řešte na definičním oboru $x\in[-1,4]$: $\sqrt{1+x} - \sqrt{4-x} = 1$.
- (B4) Řešte: $\sin(2x) - \cos x = 0$.
- (B5) Řešte nerovnost: $|2x-3| \ge |3x-2|$.

---

# C) Funkce a transformace

## C.1 Metodika a tipy

- Linearita (superpozice) platí jen pro lineární funkce: obecně $f(x)+f(y)\ne f(x+y)$.
- Skládání vs. násobení: $f(g(x))$ je „zapojení v sérii“, $f(x)\cdot g(x)$ je „paralelní výstup“ — nejsou totéž.
- Inverzní funkce $f^{-1}$ „ruší účinek“ $f$, zatímco $\dfrac{1}{f}$ je jen reciproká hodnota výstupu (není to inverze zobrazení).
- Posuny a změny měřítka grafu:
  - $f(x)+c$: posun o $c$ nahoru; $f(x-c)$: posun o $c$ doprava.
  - $a\,f(x)$: svislé škálování; $f(ax)$: vodorovné „stlačení“ faktorem $|a|$.
  - Inverze souřadnic (záměna os $x\leftrightarrow y$) je zrcadlení přes přímku $y=x$ (graf inverzní funkce, kde je $f$ prostá).

Fyzikální intuice: amplitudové vs. časové škálování signálu — $2f(x)$ zdvojnásobí amplitudu, $f(2x)$ zrychlí průběh na dvojnásobek.

Postupové schéma:
- U dané transformace určete pořadí operací (posuny, záměny znamenek, škálování).
- Vodorovné úpravy čtěte „zevnitř“: $f(ax+b)$ — nejprve posun, pak škálování.
- Svislé úpravy čtěte „zvenčí“: $af(x)+b$ — nejprve škálování, pak posun.
- Inverzi grafu (pokud existuje) získáte zrcadlením podle $y=x$.

## C.2 Úlohy

- (C1) Uveďte příklad funkce $f$, pro kterou $f(x)+f(y)\ne f(x+y)$ pro obecná $x,y$.
- (C2) Najděte $f,g$ tak, aby $f(g(x))\ne f(x)\,g(x)$.
- (C3) Na příkladu vysvětlete rozdíl mezi $f^{-1}(x)$ a $\dfrac{1}{f(x)}$.
- (C4) Popište (bez rýsování) přeměnu grafu $y=f(x)$ na: $y=f(x)+1$, $y=f(x-1)$, $y=1-f(x)$, $y=2-f(x+1)$.

---

# D) Goniometrické identity

## D.1 Metodika a tipy

- Sčítací vzorec: $\sin(\alpha+\beta)=\sin\alpha\cos\beta+\cos\alpha\sin\beta$ (a analogicky pro $\cos$).
- Z něj plyne: $\sin 2x = 2\sin x\cos x$, $\cos 2x = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x = 2\cos^2 x - 1$.
- Součet a rozdíl sinusů: $\sin(x+y)+\sin(x-y) = 2\sin x\cos y$.

Fyzikální analogie: skládání dvou harmonických vln je vektorový (fazorový) součet na jednotkové kružnici.

Postupové schéma:
- Redukujte výrazy na sčítací/dvojnásobné úhly ($\sin(\alpha\pm\beta)$, $\sin 2x$, $\cos 2x$).
- Pokud jsou různé frekvence, použijte produkty na součty a naopak.
- V případě nejasností přejděte na komplexní tvar $e^{ix}$ a vraťte se k re/imag části.

## D.2 Úlohy

- (D1) Odvoďte $\sin 2x$ ze sčítacího vzorce.
- (D2) Zjednodušte $\sin(x+y)+\sin(x-y)$.
- (D3) Odvoďte tři ekvivalentní tvary pro $\cos 2x$.

---

# E) Posloupnosti a řady

## E.1 Metodika a tipy

- Geometrická řada: pro $q\ne1$ platí $S_n = 1+q+\dots+q^{n-1} = \dfrac{1-q^n}{1-q}$.
- Teleskopické sumy s odmocninami: $\sqrt{k+1}-\sqrt{k} = \dfrac{1}{\sqrt{k+1}+\sqrt{k}}$.
- „Vzorová“ čísla 49, 4489, 444889, \dots: lze vyjádřit přes mocniny deseti a použít geometrické řady.

Postupové schéma:
- Rozpoznejte geometrickou řadu, vynásobte kvocientem a odečtěte.
- U teleskopických sum upravte člen na rozdíl dvou „sousedů“.
- Vzorové dekadické vzory vyjádřete jako lineární kombinace $10^k$ a sečtěte pomocí řad.

## E.2 Úlohy

- (E1) Pro $q\ne 1$ odvoďte vzorec pro $S_n=1+q+\dots+q^{n-1}$.
- (E2) Dokažte, že čísla $49,\,4489,\,444889,\,\dots$ (vznikající vložením číslic 48 doprostřed předchozího) jsou druhé mocniny celých čísel.
- (E3) Ukažte, že $\displaystyle \sum_{k=0}^{n-1}\bigl(\sqrt{k+1}-\sqrt{k}\bigr) = \sqrt{n}$.

---

# F) Supremum a infimum (základy)

## F.1 Metodika a tipy

- Negace osy: $\displaystyle \sup_{x\in A}[-f(x)] = -\inf_{x\in A} f(x)$, $\displaystyle \inf_{x\in A}[-f(x)] = -\sup_{x\in A} f(x)$.
- Sub/aditivita: $\displaystyle \sup_{x\in A}\bigl(f(x)+g(x)\bigr) \le \sup f + \sup g$, $\displaystyle \inf_{x\in A}\bigl(f(x)+g(x)\bigr) \ge \inf f + \inf g$.
- Nerovnosti jsou obecně ostré (existují příklady, kdy rovnost nenastává).

Postupové schéma:
- Přepište tvrzení do definic horní/dolní závory (kvantifikátory).
- Užitečná náhrada: $\sup(-f)=-\inf f$ — převádí „horní“ na „dolní“ problém.
- Pro součty využijte bodové odhady a pak aplikujte $\sup/\inf$ přes množinu.

## F.2 Úlohy

- (F1) Dokažte vztahy $\sup(-f)=-\inf f$ a $\inf(-f)=-\sup f$ (na $A\ne\emptyset$).
- (F2) Dokažte nerovnosti pro $\sup$ a $\inf$ součtu a uveďte protipříklad, kde rovnost selže.

---

# G) Komplexní čísla

## G.1 Metodika a tipy

- Algebraický tvar: $z=a+bi$ ($a,b\in\mathbb R$), komplexně sdružené $z^*=a-bi$, modul $|z|=\sqrt{a^2+b^2}$, argument $\varphi=\operatorname{Arg} z$.
- Násobení/dělení: $|z_1z_2|=|z_1|\,|z_2|$, $\operatorname{Arg}(z_1z_2)=\operatorname{Arg} z_1+\operatorname{Arg} z_2$ (mod $2\pi$). Analogicky pro podíl.
- Goniometrický/exponenciální tvar: $z=r(\cos\varphi+i\sin\varphi)=re^{i\varphi}$, De Moivre: $(re^{i\varphi})^n=r^n e^{in\varphi}$.
- $n$‑tá odmocnina: pokud $w=re^{i\theta}$, pak kořeny $z_k=r^{1/n}e^{i(\theta+2\pi k)/n}$, $k=0,\dots,n-1$.

Postupové schéma:
- Převeďte zadané $z$ do tvaru $re^{i\varphi}$ (modul $r$, argument $\varphi$).
- Použijte De Moivre: $(re^{i\varphi})^n=r^n e^{in\varphi}$, resp. $n$‑té odmocniny.
- Vraťte výsledek do algebraického tvaru $a+bi$ podle potřeby.
- U geometrických úloh interpretujte operaci jako rotaci/škálování/inverzi.

## G.2 Úlohy

- (G1) Dokažte: (a) $(z_1+z_2)^*=z_1^*+z_2^*$, (b) $(z_1z_2)^*=z_1^*z_2^*$, (c) $|z_1z_2|=|z_1|\,|z_2|$, (d) $\displaystyle\left|\frac{z_1}{z_2}\right|=\frac{|z_1|}{|z_2|}$ ($z_2\ne0$), (e) $\Re z=\dfrac{z+z^*}{2}$, $\Im z=\dfrac{z-z^*}{2i}$.
- (G2) Řešte v $\mathbb C$: (a) $z^2=-16$, (b) $z^2=16$, (c) $z^2-3z+18=0$, (d) $z^3=-1+i$, (e) $27z^3+125=0$.
- (G3) Popište množiny: (a) $\Re z>0$, (b) $\Im z=0$, (c) $|z-2+i|=3$, (d) $|z-1|=|z+i|$, (e) $|z-2|+|z+i|=5$.

- (G4) $n$‑té odmocniny: (a) $z^5=1$, (b) $z^4=-16$, (c) $z^6=64\,e^{i\pi/3}$ (uveďte všechna řešení v tvaru $re^{i\varphi}$).
- (G5) Mocniny: (a) $(1+i)^{10}$, (b) $(\sqrt3+i)^6$ (převést do goniometrického tvaru a použít De Moivre).
- (G6) Geometrie zobrazení: Popište obraz kružnice $|z|=2$ při násobení číslem $1+i$.
- (G7) Dělení: Spočtěte $\displaystyle \frac{3-4i}{1+2i}$ v algebraickém tvaru a interpretuje výsledek (změna měřítka a rotace).
- (G8) De Moivre → goniometrie: Odvoďte obecné vztahy pro $\cos(n\theta)$ a $\sin(n\theta)$ z $(\cos\theta+i\sin\theta)^n$ a zvlášť uveďte vzorce pro $n=3$.
- (G9) Apollóniova množina: Určete geometrické místo bodů $z$, pro něž $|z-2|=2|z-1|$.
- (G10) Zobrazení $z\mapsto z^2$: Popište obraz kružnice $|z|=r$ a polopřímky $\arg z=\alpha$.

---

# H) Logaritmy a exponenciály

## H.1 Metodika a tipy

- Definiční obor: $\log_a x$ je definován pro $x>0$, $a>0$, $a\ne1$. Vzorce: $\log_a(xy)=\log_a x+\log_a y$, $\log_a(x^k)=k\log_a x$, $\log_a\!\left(\dfrac{1}{x}\right)=-\log_a x$.
- Změna základu: $\displaystyle \log_a x=\frac{\ln x}{\ln a}$.
- Exponenciály: $a^{f(x)}=a^{g(x)}\ (a>0, a\ne1)\ \Rightarrow\ f(x)=g(x)$. Při řešení nejprve ujasnit definiční obor.
- Nerovnosti: využít monotonicitu $\log_a$ (rostoucí pro $a>1$, klesající pro $0<a<1$) a $e^x$ (vždy rostoucí).

Postupové schéma (log/expo nerovnosti):
- 1) Určete definiční obor (argumenty $>0$, báze $>0\ne1$).
- 2) Sjednoťte báze/logaritmy (převeďte na $\ln$ či společnou bázi), použijte vzorce.
- 3) Odstraňte $\log/\exp$ pomocí monotonicity (nezapomeňte na obrácení nerovnosti pro $0<a<1$).
- 4) Řešte vzniklou algebraickou/racionální nerovnost intervalovou metodou.
- 5) Závěrečné ověření v původním zadání.

## H.2 Úlohy

- (H1) Upravte (pro $x,y>0$, $a>0$, $a\ne1$):
  (a) $\log_a(x^2y) - \tfrac12\log_a x$, (b) $\log_a\!\left(\dfrac{\sqrt{a}\,x}{y^3}\right)$, (c) $\log_a x + \log_a\!\left(\dfrac{1}{x}\right)$.
- (H2) Dokažte vzorec změny základu: $\log_a x = \dfrac{\ln x}{\ln a}$.
- (H3) Řešte: $\log_2(2x-3) = 1 + \log_2(x-3)$.
- (H4) Řešte: $\ln(x^2-5x+6) = 0$.
- (H5) Řešte nerovnost: $\bigl|\log_{10} x - 1\bigr| < 2$.
- (H6) Určete definiční obor: (a) $f(x)=\sqrt{x+2}+\ln(x^2+2x+5)$, (b) $h(x)=\ln(2x-3)-\ln(x-3)$.

- (H7) Řešte nerovnost: $\bigl|\log_{2}(x-1)\bigr| \ge 1$.
- (H8) Řešte nerovnost: $\ln x + \ln(x-1) \ge 0$.
- (H9) Řešte: $3^{2x-1} \le 27^{x+1}$.
- (H10) Řešte: $\log_3 x + \log_3(x-1) \le 1$.
- (H11) Řešte: $\log_{x} 16 = 4$.
- (H12) Řešte: $\ln(1 - e^{-x}) = \ln\!\left(\tfrac{1}{3}\right)$.
- (H13) Řešte nerovnost: $\log_2 x + \log_2(x-2) \ge \log_2 3$.
- (H14) Řešte: $\log_{1/2}(x-1) \le 3$.
- (H15) Řešte: $\ln\!\left(\dfrac{x-1}{x+2}\right) > 0$.
- (H16) Řešte: $\ln x - \ln(x-3) \le \ln 2$.

---

# Řešení úloh

## Řešení A) Algebraické základy

— (A1) —

(a) $\,(x+y)^2 = x^2 + 2xy + y^2.$

(b) $\,(x-y)^2 = x^2 - 2xy + y^2.$

(c) $\,(x-y)(x+y) - (x+y)^2 = (x^2-y^2) - (x^2+2xy+y^2) = -2xy - y^2.$

— (A2) —

(a) $\,x^2+4x+7 = (x+2)^2 + 3.$

(b) $\,x^2-2x-2 = (x-1)^2 - 3.$

(c) $\,2x^2-4x = 2\bigl[(x-1)^2-1\bigr] = 2(x-1)^2 - 2.$

(d) $\,-x^2+3x+1 = -\Bigl[(x-\tfrac{3}{2})^2 - \tfrac{13}{4}\Bigr] = \tfrac{13}{4} - (x-\tfrac{3}{2})^2.$

— (A3) —

(a) $\displaystyle \frac{1}{\sqrt2+1} = \frac{\sqrt2-1}{(\sqrt2+1)(\sqrt2-1)} = \sqrt2 - 1.$

(b) $\displaystyle \frac{1}{\sqrt a + \sqrt b} = \frac{\sqrt a - \sqrt b}{(\sqrt a + \sqrt b)(\sqrt a - \sqrt b)} = \frac{\sqrt a - \sqrt b}{a-b}$ (pro $a\ne b$).

— (A4) —

(a) $\,x^4+x^2y^2+y^4 = (x^2+xy+y^2)(x^2-xy+y^2)$.

(b) $\,x^4+y^4 = (x^2+y^2)^2 - (\sqrt2\,xy)^2 = (x^2+y^2-\sqrt2\,xy)(x^2+y^2+\sqrt2\,xy).$

— (A5) —

$(10k+5)^2 = (10k)^2 + 2\cdot 10k\cdot 5 + 25 = 100k^2 + 100k + 25 = 100\,k(k+1) + 25.$

## Řešení B) Rovnice a nerovnice

— (B1) —

$|x-5|=4 \iff x-5=\pm 4 \iff x\in\{1,9\}.$

— (B2) —

$x^2+4x-7=0 \Rightarrow x=\dfrac{-4\pm\sqrt{16+28}}{2} = -2 \pm \sqrt{11}.$

— (B3) —

Nejprve zkontrolujme definiční obor: $1+x\ge0$ a $4-x\ge0 \Rightarrow x\in[-1,4]$.

Položme $a=\sqrt{1+x},\, b=\sqrt{4-x}$. Zadané je $a-b=1\Rightarrow a=b+1$. Umocníme: $a^2=b^2+2b+1$ a dosadíme zpět:
$$1+x = (4-x) + 2\sqrt{4-x} + 1 \;\Rightarrow\; 2x = 4 + 2\sqrt{4-x} \;\Rightarrow\; x = 2 + \sqrt{4-x}.$$
Opět umocníme a dořešíme (následně ověřit v původní rovnici). Snadno ověříte, že $x=3$ vyhovuje a jde o jediné řešení v $[-1,4]$.

— (B4) —

$\sin(2x) - \cos x = 0 \iff 2\sin x\cos x - \cos x = 0 \iff \cos x\,(2\sin x - 1)=0.$

Tedy buď $\cos x = 0 \Rightarrow x = \tfrac{\pi}{2} + k\pi$, nebo $\sin x = \tfrac{1}{2} \Rightarrow x = \tfrac{\pi}{6} + 2k\pi$ nebo $x = \tfrac{5\pi}{6} + 2k\pi$ ($k\in\mathbb Z$).

— (B5) —

Umocníme (oboje nezáporné): $(2x-3)^2 \ge (3x-2)^2$.
$$4x^2-12x+9 \ge 9x^2-12x+4 \;\Rightarrow\; 0 \ge 5x^2 - 5 \;\Rightarrow\; x^2 \le 1 \;\Rightarrow\; x\in[-1,1].$$

## Řešení C) Funkce a transformace

— (C1) —

Např. $f(x)=x^2$. Pak $f(x)+f(y)=x^2+y^2$, zatímco $f(x+y)=(x+y)^2=x^2+2xy+y^2$ (pro obecná $x,y$ různé).

— (C2) —

Vezměme $f(t)=t+1$, $g(x)=x^2$. Potom $f\circ g(x)=x^2+1$, ale $f(x)\,g(x)=(x+1)x^2=x^3+x^2$.

— (C3) —

Pro $f(x)=2x$ je inverze $f^{-1}(y)=y/2$. Avšak $\dfrac{1}{f(x)}=\dfrac{1}{2x}$ je jiná funkce (není inverzí zobrazení a není definovaná v $x=0$).

— (C4) —

$f(x)+1$: posun grafu o 1 nahoru. $f(x-1)$: posun o 1 doprava. $1-f(x)$: převrácení podle osy $x$ (nejprve $-f$) a posun o $+1$. $2-f(x+1)$: posun o 1 doleva, převrácení svisle a posun o 2 nahoru.

## Řešení D) Goniometrie

— (D1) —

$\sin 2x = \sin(x+x) = \sin x\cos x + \cos x\sin x = 2\sin x\cos x.$

— (D2) —

$$\sin(x+y)+\sin(x-y) = (\sin x\cos y + \cos x\sin y) + (\sin x\cos y - \cos x\sin y) = 2\sin x\cos y.$$

— (D3) —

Ze sčítacího vzorce pro $\cos$ plyne $\cos 2x = \cos^2 x - \sin^2 x = 1-2\sin^2 x = 2\cos^2 x - 1$.

## Řešení E) Posloupnosti a řady

— (E1) —

Pro $q\ne 1$ platí $qS_n = q + q^2 + \dots + q^n$. Rozdílem: $S_n - qS_n = 1 - q^n \Rightarrow S_n = \dfrac{1-q^n}{1-q}$.

— (E2) —

Označme $s_n$ číslo vzniklé zapsáním $n$ šestek a jedné sedmičky na konci: $s_0=7,\ s_1=67,\ s_2=667,\dots$.

Snadno se ověří, že $$s_n = 7 + 6\sum_{k=1}^{n}10^{k} = 7 + 6\cdot \frac{10(10^{n}-1)}{9} = \frac{20\cdot 10^{n}+1}{3}.$$

Potom $$s_n^2 = \frac{(20\cdot 10^{n})^2 + 2\cdot (20\cdot 10^{n}) + 1}{9} = \frac{400\cdot 10^{2n} + 40\cdot 10^{n} + 1}{9}.$$

Číslo $s_n^2$ má (zleva) právě $(n+1)$ číslic 4, poté $n$ číslic 8 a nakonec 9. Skutečně,
$$\underbrace{444\dots 4}_{n+1\,\text{krát}}\underbrace{888\dots 8}_{n\,\text{krát}}9 
= \frac{4(10^{2n+2}-10^{n+1})}{9} + \frac{8(10^{n+1}-10)}{9} + 9 = \frac{400\cdot 10^{2n} + 40\cdot 10^{n} + 1}{9}.$$

Tedy $49=7^2$, $4489=67^2$, $444889=667^2$, atd.

— (E3) —

Použijeme identitu $\sqrt{k+1}-\sqrt{k} = \dfrac{1}{\sqrt{k+1}+\sqrt{k}}$. Součet je teleskopický:
$$\sum_{k=0}^{n-1}\bigl(\sqrt{k+1}-\sqrt{k}\bigr) = (\sqrt1-\sqrt0) + (\sqrt2-\sqrt1)+\dots+(\sqrt n - \sqrt{n-1}) = \sqrt n.$$

## Řešení F) Supremum/Infimum

— (F1) —

Ze samotné definice: $\sup(-f)=c \iff \bigl(\forall x\in A:\ -f(x)\le c\bigr)$ a $c$ je nejmenší horní závora. To je ekvivalentní s $\forall x\in A:\ f(x)\ge -c$ a $-c$ je největší dolní závora $f$, tedy $c = -\inf f$. Analogicky $\inf(-f)=-\sup f$.

— (F2) —

Pro všechna $x\in A$ platí $f(x)\le \sup f$ a $g(x)\le \sup g$, tedy $f(x)+g(x)\le \sup f + \sup g$. Vezmeme-li $\sup$ přes $x$, dostaneme $$\sup_{x\in A}(f+g) \le \sup f + \sup g.$$
Podobně pro $\inf$. Příklad, kde rovnost selže: na $A=[0,\tfrac{\pi}{2}]$ vezměme $f(x)=\sin x$, $g(x)=\cos x$. Pak $$\sup (f+g)=\sqrt2 < 2 = \sup f + \sup g.$$

## Řešení G) Komplexní čísla

— (G1) —

(a) až (b): vlastnosti sdružení plynou z distribuce sdružení přes součet/násobení. (c) až (d): $|z|=\sqrt{z\,z^*}$ a $(z_1z_2)^*=z_1^*z_2^*$ \,$\Rightarrow$\, $|z_1z_2|=\sqrt{z_1z_2z_1^*z_2^*}=|z_1|\,|z_2|$; pro podíl obdobně. (e) Vyjádřením $z=a+bi$ dostaneme $\frac{z+z^*}{2}=a=\Re z$, $\frac{z-z^*}{2i}=b=\Im z$.

— (G2) —

(a) $z^2=-16 \Rightarrow z=\pm 4i$.\quad (b) $z^2=16 \Rightarrow z=\pm 4$.

(c) $z=\dfrac{3\pm\sqrt{9-72}}{2}=\dfrac{3\pm i\sqrt{63}}{2}=\dfrac{3\pm 3i\sqrt7}{2}$.

(d) $-1+i=\sqrt2\,e^{i3\pi/4}$. Kořeny: $z_k=2^{1/6}\,e^{i(3\pi/4+2\pi k)/3}=2^{1/6}\,e^{i(\pi/4+2\pi k/3)}$, $k=0,1,2$.

(e) $27z^3+125=0 \Rightarrow z^3=-125/27=(5/3)^3 e^{i\pi}$. Kořeny: $z_k=\tfrac{5}{3}\,e^{i(\pi+2\pi k)/3}$, $k=0,1,2$ (jeden reálný $z=-5/3$).

— (G3) —

(a) Pravá polorovina $\{x+iy:\ x>0\}$.\quad (b) Reálná osa $\{x+0i\}$.

(c) Kružnice se středem $2- i$ a poloměrem $3$: $|z-(2-i)|=3$.

(d) Os rovnovzdálenosti od bodů $1$ a $-i$: $|z-1|=|z+i| \iff (x-1)^2+y^2=x^2+(y+1)^2 \iff y=-x$.

(e) Elipsa s ohnisky $2$ a $-i$ a hlavní osou délky $5$.

— (G4) —

(a) $z^5=1 \Rightarrow z_k=e^{\,i2\pi k/5}$, $k=0,1,2,3,4$.

(b) $z^4=-16=16\,e^{\,i(\pi+2\pi m)}$. Kořeny: $z_k=2\,e^{\,i(\pi+2\pi m)/4}=2\,e^{\,i(\pi/4 + k\pi/2)}$, $k=0,1,2,3$.

(c) $z^6=64\,e^{\,i\pi/3}=(2^6)\,e^{\,i\pi/3}$. Kořeny: $z_k=2\,e^{\,i(\pi/3+2\pi k)/6}=2\,e^{\,i(\pi/18 + k\pi/3)}$, $k=0,\dots,5$.

— (G5) —

(a) $1+i=\sqrt2\,e^{\,i\pi/4} \Rightarrow (1+i)^{10}=(\sqrt2)^{10} e^{\,i10\pi/4}=2^5 e^{\,i5\pi/2}=32\,e^{\,i\pi/2}=32i$.

(b) $\sqrt3+i=2\,e^{\,i\pi/6} \Rightarrow (\sqrt3+i)^6=2^6 e^{\,i\pi}=64(-1)=-64$.

— (G6) —

Násobení $1+i=\sqrt2\,e^{\,i\pi/4}$ je složeno ze škálování faktorem $\sqrt2$ a rotace o $\pi/4$. Kružnice $|z|=2$ se zobrazí na kružnici $|w|=2\sqrt2$ se středem v 0.

— (G7) —

$$\frac{3-4i}{1+2i}=\frac{(3-4i)(1-2i)}{1+4}=\frac{3-6i-4i+8i^2}{5}=\frac{-5-10i}{5}=-1-2i.$$

Interpretace: $|3-4i|/|1+2i|=5/\sqrt5=\sqrt5$ (změna měřítka), argument se sníží o $\operatorname{Arg}(1+2i)$; výsledek $-1-2i$ má $|\cdot|=\sqrt5$ a argument v třetím kvadrantu, jak odpovídá.

— (G8) —

Z $(\cos\theta+i\sin\theta)^n=\cos(n\theta)+i\sin(n\theta)$ (De Moivre) vyčteme srovnáním re/im části rekurze
$$\cos((n+1)\theta)=\cos n\theta\,\cos\theta-\sin n\theta\,\sin\theta,$$
$$\sin((n+1)\theta)=\sin n\theta\,\cos\theta+\cos n\theta\,\sin\theta.$$
Pro $n=3$ dostáváme $\cos3\theta=4\cos^3\theta-3\cos\theta$ a $\sin3\theta=3\sin\theta-4\sin^3\theta$.

— (G9) —

$|z-2|=2|z-1|$ s $z=x+iy$ dává $(x-2)^2+y^2=4\bigl((x-1)^2+y^2\bigr)$.
Po úpravě $3x^2-4x+3y^2=0 \iff \dfrac{(x-\tfrac23)^2}{(\tfrac23)^2}+\dfrac{y^2}{(\tfrac23)^2}=1$.
Jde o kružnici se středem $(\tfrac23,0)$ a poloměrem $\tfrac23$ (Apollóniova kružnice).

— (G10) —

Pro $w=z^2$ a $z=re^{i\theta}$ je $w=r^2 e^{i2\theta}$. Kružnice $|z|=r$ se zobrazí na kružnici $|w|=r^2$.
Polopřímka $\arg z=\alpha$ se zobrazí na polopřímku $\arg w=2\alpha$ (dvojnásobná fáze).

## Řešení H) Logaritmy a exponenciály

— (H1) —

(a) $\log_a(x^2y)-\tfrac12\log_a x=2\log_a x+\log_a y-\tfrac12\log_a x=\tfrac32\log_a x+\log_a y$.

(b) $\log_a\!\left(\dfrac{\sqrt a\,x}{y^3}\right)=\tfrac12\log_a a+\log_a x-3\log_a y=\tfrac12+\log_a x-3\log_a y$.

(c) $\log_a x+\log_a(1/x)=\log_a x-\log_a x=0$.

— (H2) —

Nechť $y=\log_a x$ (tj. $x=a^y$). Logaritmováním: $\ln x=\ln(a^y)=y\,\ln a$ \,$\Rightarrow$\, $y=\dfrac{\ln x}{\ln a}$.

— (H3) —

Podmínky: $2x-3>0$ a $x-3>0$ \,$\Rightarrow$\, $x>3$. Použijeme $1=\log_2 2$:
$$\log_2(2x-3)=1+\log_2(x-3)=\log_2\bigl(2(x-3)\bigr).$$
Tedy $2x-3=2(x-3)$, což vede na $-3=-6$ — spor. Řešení neexistuje.

— (H4) —

$\ln(x^2-5x+6)=0 \iff x^2-5x+6=1 \iff x^2-5x+5=0 \Rightarrow x=\dfrac{5\pm\sqrt5}{2}$ (obě hodnoty vyhovují podmínce $x^2-5x+6>0$).

— (H5) —

$|\log_{10}x-1|<2 \iff -2<\log_{10}x-1<2 \iff -1<\log_{10}x<3 \iff 10^{-1}<x<10^3$.

— (H6) —

(a) $f(x)=\sqrt{x+2}+\ln(x^2+2x+5)$: vyžaduje $x\ge -2$ a $x^2+2x+5>0$ (platí vždy) \,$\Rightarrow$\, $D_f=[-2,\infty)$.

(b) $h(x)=\ln(2x-3)-\ln(x-3)$: $2x-3>0$ a $x-3>0$ \,$\Rightarrow$\, $x>3$.

---


— (H7) —

Podmínka $x>1$. $|\log_2(x-1)|\ge1 \iff \log_2(x-1)\ge1$ nebo $\log_2(x-1)\le-1$.
$$x-1\ge2 \Rightarrow x\ge3\quad\text{nebo}\quad x-1\le\tfrac12 \Rightarrow 1<x\le\tfrac32.$$
Řešení: $x\in(1,\tfrac32] \cup [3,\infty)$.

— (H8) —

Podmínka $x>1$. $\ln x + \ln(x-1) = \ln(x(x-1)) \ge 0 \iff x(x-1)\ge1 \iff x^2-x-1\ge0$.
Kořeny $\tfrac{1\pm\sqrt5}{2}$, s doménou dostáváme $x\ge\tfrac{1+\sqrt5}{2}$.

— (H9) —

$27=3^3$, báze je $>1$, tedy porovnáváme exponenty: $2x-1 \le 3x+3 \iff x\ge -4$.

— (H10) —

Podmínka $x>1$. $\log_3(x(x-1))\le1 \iff x(x-1)\le3 \iff x^2-x-3\le0$.
Kořeny $\tfrac{1\pm\sqrt{13}}{2}$, řešení s doménou: $1<x\le \tfrac{1+\sqrt{13}}{2}$.

— (H11) —

$\log_x 16 = 4 \iff x^4=16$ s podmínkou báze $x>0,\ x\ne1$. Řešení: $x=2$.

— (H12) —

Podmínka $1-e^{-x}>0 \iff x>0$. Rovnost $\ln(1-e^{-x})=\ln(1/3)$ dává $1-e^{-x}=\tfrac13 \Rightarrow e^{-x}=\tfrac23 \Rightarrow x=\ln\tfrac32$.

— (H13) —

Podmínka $x>2$. $\log_2 x + \log_2(x-2)=\log_2(x(x-2)) \ge \log_2 3 \iff x^2-2x-3\ge0$.
S doménou vyjde $x\in[3,\infty)$.

— (H14) —

Podmínka $x>1$. Protože báze $\tfrac12\in(0,1)$ je klesající, $\log_{1/2}(x-1) \le 3 \iff x-1 \ge (\tfrac12)^3=\tfrac18$.
Řešení: $x\in[\tfrac{9}{8},\infty)$.

— (H15) —

Definiční obor: $\dfrac{x-1}{x+2}>0 \iff x\in(-\infty,-2)\cup(1,\infty)$. Požadavek $\ln(\cdot)>0$ znamená argument $>1$.
$$\frac{x-1}{x+2}>1 \iff \frac{-3}{x+2}>0 \iff x<-2.$$
Řešení: $x\in(-\infty,-2)$.

— (H16) —

Podmínka $x>3$. Nerovnost $\ln x - \ln(x-3) \le \ln 2 \iff \ln\!\left(\tfrac{x}{x-3}\right) \le \ln 2 \iff \tfrac{x}{x-3} \le 2$.
To dává $x \le 2x-6 \iff x \ge 6$ a s doménou $x\in[6,\infty)$.

# Závěrem

Výše uvedené úlohy a postupy pokrývají základní techniky ze sady poskytnutých materiálů. Doporučení k procvičování: po vyřešení každé úlohy zkuste vytvořit drobnou obměnu (změna parametru, znamének, posun grafu) a ověřte, zda metoda stále funguje.
