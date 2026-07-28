# mate-chess.com

Landingpage, Datenschutz und Impressum für **Mate!** — ausgeliefert von
GitHub Pages unter `https://mate-chess.com`.

Bewusst ein **eigenes, öffentliches** Repo: das Spiel-Repo ist privat, und
GitHub Pages kostet aus privaten Repos Geld. Hier liegt nur die Website, kein
Spielcode.

## Aufbau

    index.html               Landingpage — Ziel des Einladungslinks der App
    datenschutz/index.html   Pflichtseite für beide App-Stores
    impressum/index.html     § 5 DDG
    stil.css                 Obsidian & Gold, gespiegelt aus der App
    CNAME                    mate-chess.com

Kein Build-Schritt. Drei statische Dokumente rechtfertigen keine Baukette.

## ⚠️ Der Rechtstext hat ZWEI Orte

Datenschutz und Impressum stehen **wörtlich genauso** in der App, in
`src/ui/texte/about.ts` des privaten Spiel-Repos. Zwei Fassungen desselben
Rechtstextes, die auseinanderlaufen, sind schlimmer als eine schlechte.

**Wer hier etwas ändert, ändert es dort mit — und umgekehrt.**

## DNS

Die Nameserver bleiben bei **Hostinger**. Dort hängen sechs Einträge, die den
Mailverkehr tragen (ImprovMX-Empfang, Resend-Versand mit DKIM/SPF/DMARC). Ein
Nameserver-Umzug nimmt die nicht mit — er würde Empfang UND Versand
gleichzeitig abschalten. Für GitHub Pages genügen vier A-Records am Apex und
ein CNAME für `www`; die Mail-Einträge bleiben unangetastet.
