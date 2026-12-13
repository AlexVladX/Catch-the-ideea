# Atelier de idei

Aplicație web pentru telefon și laptop care prinde ideile pe loc, le analizează și le transformă în pași cu termene.

Nu are cont și nici server: ideile stau doar în browserul dispozitivului pe care le scrii. Nu are pas de build: fișierele din acest depozit se publică exact așa cum sunt.

## Publicare

În GitHub, la **Settings > Pages**, alege **Deploy from a branch**, ramura `main` și folderul `/ (root)`.

## Analiza AI cu Groq

1. Creează o cheie API pe [console.groq.com](https://console.groq.com). Nu o pune în acest depozit.
2. În aplicație, la **Revizuire > Setări**, lipește cheia la **Cheia Groq pentru analiza AI** și apasă **Salvează cheia**.

Cheia rămâne doar pe dispozitivul respectiv. Pe fiecare dispozitiv o pui o singură dată. Pentru confidențialitate, verifică la Groq, în **Data Controls**, setările de păstrare a datelor.

Fără cheie poți folosi în continuare **Copiază cererea pentru Claude**.

## Cum instalezi aplicația pe telefon

Deschide adresa aplicației și alege **Adaugă pe ecranul principal** din meniul browserului.

## Copie de siguranță și mutare între dispozitive

În **Revizuire > Setări** găsești **Exportă ideile** și **Importă idei**. Exportă din când în când: dacă ștergi datele browserului, ideile se pierd. Tot așa muți ideile de pe telefon pe laptop. Nu pune fișierele exportate în acest depozit, pentru că pot conține idei private.
