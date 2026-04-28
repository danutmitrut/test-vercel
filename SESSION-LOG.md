## 2026-04-28 - Test Vercel creat și deployed

LUCRAT:
- Creat proiect local `Test-Vercel/` cu `index.html` (Poppins 900, gradient verde→bleu ciel diagonal, font color #0f3a4d)
- Pornit server local pe http://localhost:3000 (Python http.server, în background)
- Init git, commit, creat repo public pe GitHub: https://github.com/danutmitrut/test-vercel
- Deploy pe Vercel sub team scope `mitrut-danuts-projects`
- URL live: https://test-vercel-amber-nine-87.vercel.app
- Adăugat .gitignore pentru .vercel și .DS_Store

DECIZII:
- Repo public (default sensibil pentru pagină test "suntem online")
- Font color #0f3a4d (teal-navy închis) ca să se "asorteze" cu gradientul, nu match identic
- Proiect Vercel sub team scope, nu sub contul personal (singura opțiune oferită de CLI)

CORECȚII USER:
- (niciuna majoră, doar întrebare de clarificare despre vizibilitatea proiectului în dashboard)

DE FĂCUT:
- [ ] Decis dacă proiectul rămâne sub team scope sau se mută la `danmitrut-7723`
- [ ] Conectat repo GitHub la proiect Vercel pentru auto-deploy la push
- [ ] (opțional) Domeniu custom în loc de *.vercel.app
- [ ] Oprit serverul local Python pe portul 3000 (rulează în background)

---
