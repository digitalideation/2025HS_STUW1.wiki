## 📚 Lernziele

- Studierende können ihre kreativen Ideen umsetzen und als funktionierende Webapps publizieren
- Studierende kennen aktuelle Webtechnologien und können diese zielorientiert einsetzen
- Studierende verfügen über vertiefte Kenntnisse in einem JavaScript-Framework

## 🎯 Ziel des Projekts

Im Rahmen des Moduls **Web & Mobile Studio 1** entwickelt ihr ein **eigenständiges Webprojekt**, das:

- gestalterisch überzeugt ([gemäss Designbriefing](https://github.com/digitalideation/2025HS_STUW1/wiki/Design-Briefing))
- technisch solide umgesetzt ist
- einen realen ~~oder erfundenen~~ Use Case adressiert
- als MVP veröffentlicht wird

Das Projekt ist eure Spielwiese für digitales Gestalten, technologische Neugier und produktorientiertes Denken.

## 🧳 Projektinhalt & Anforderungen

Euer Projekt soll eine **Webapplikation** sein, die:

1. **ein konkretes Bedürfnis** anspricht (Alltag, Kultur, Gesellschaft, Kunst, Bildung, etc.)
2. auf eine **innovative User Experience** setzt, mit Fokus auf:
   - visuelle Gestaltung
   - Interaktionsdesign
   - intuitive Benutzerführung
3. **eine (oder mehrere) AI-Funktionalität(en) integriert**

## 🤖 AI-Komponente (Pflicht)

Euer Projekt **muss** mindestens eine AI-Funktion beinhalten. Beispiele:

| Funktion                                     | API-Vorschläge (Beispiele)                      |
| -------------------------------------------- | ----------------------------------------------- |
| Chatbot / Textverarbeitung                   | OpenAI ChatGPT, Google Gemini                   |
| Bildgenerierung                              | OpenAI Image API, Stability AI, Hugging Face    |
| Bildanalyse                                  | Google Vision AI, Azure Computer Vision         |
| Sprachsynthese, Text-to-Speech, Transkripion | Google Text-to-Speech, ElevenLabs, Amazon Polly |

[OpenAI API Playground](https://ai.crazy-internet.ch/index.html)

Die Integration kann funktional, experimentell oder gestalterisch-interpretativ sein – **entscheidend ist der kreative und eigenständige Umgang mit KI**.

## 💡 Anwendungsbeispiele

- Ein **Grusskartengenerator** welcher aufgrund von User-Inputs individuelle Bilder generiert und versendet.
- Ein **Kalorienrechner** mit dem die User Bilder von Gerichten hochladen und so die im Gericht enthaltenen Kalorien errechnen können.
- Eine **AI Journaling** Web-App
- …

## 📋 Konzeptionelle Anforderungen

Erstellung eines inhaltlichen und funktionalen Konzepts, das die inhaltliche Idee (Thema, Fragestellung, Zielgruppe, Story etc.), die Kernfunktionalitäten sowie die Benutzerführung der Webapplikation beschreibt (technisches Konzept, Architektur, Technologien etc.).

Bestandteile Dokumentation:

- Projekttitel (Arbeitstitel, Fragestellung, 250-300 Wörter zur Idee, Was wollt ihr machen? Was interessiert euch daran? Wo verortet ihr das Projekt?)
- Inhalte, Story, Datensätze
- visuelle Referenzen, Skizzen, Tests mit API,
- Projektarchitektur mit Diagramm
- Requirementsanalyse (User Stories, FR, NFR)

## 🔧 Technische Anforderungen

**Pflicht:**

- Frontend als Single Page Application (SPA) mit einem modernen JavaScript-Framework (Nuxt [Vue]) & CSS-Framwork (TailwindCSS)
- Integration einer AI-API
- Reponsive Design (Desktop & Mobile)
- Deployment (Vercel, Netlify, VPS)

**Optional (je nach Zielsetzung):**

- Backend (Serverless (Cloud) vs. Self-Hosted (VPS) -> Node, PHP, AWS, Google Cloud ...)
- Datenbank (Postgres, MongoDB, SQLite, Supabase)
- User Authentifizierung
- CMS-Anbindung (Sanity, Contentful)
- Web-Scraping & Big Data
- Progressive Web App
- Payment Gateways (Stripe), Marketing, Analytics

## 🎨 Gestalterische Anforderungen

- Iterativer Designprozess (Skizzen/Wireframes, diverse Entwürfe)
- Visuell und interaktiv überzeugendes User Interface
- Konsistentes Designsystem (Typografie, Farbe, Komponenten, Layout, Animation)
- Responsives Design

## 🧩 Arbeitsweise & Organisation

- Projektarbeit in **interdisziplinären Teams** (Design + Informatik)
- Agile Methoden empfohlen (Scrum, Kanban, Iterationen)
- Git-Entwicklungsumgebung und -workflow
- Wöchentliche Check-ins und Zwischenpräsentationen
- Dokumentation in Form eines Design- & Tech-Dossiers

## 🚀 Präsentationen

Ihr präsentiert euren Prozess in drei Phasen:

- Konzeptpräsentation nach Abschluss der Konzeptphase
- Zwischenpräsentation während der Umsetzung
- Abschlusspräsentation nach Abschluss des Projekts

Die Termine sind der [Agenda](https://docs.google.com/spreadsheets/d/1SjBKTK1EZbWSPD_4dK5UMWwOf0zaK-Fu8CpXz4QtFxQ/edit?usp=sharing) zu entnehmen.

---

# Vorgehensweise

## Ideenfindung und Konzeption

- Brainstormt mögliche Anwendungen und definiert, welche AI-Services ihr benutzen wollt
- Definiert die Zielgruppe, den Nutzen und die Hauptfunktionen eurer Anwendung (User-Stories)
- Erstellt ein Konzeptdokument, das die Idee, die AI-Funktion, die Benutzerführung und die technische Architektur beschreibt

## Design

- Erstellt Moodboards um den Look & Feel des UIs festzulegen.
- Entwickelt Mockups der Benutzeroberfläche, um eure Ideen visuell zu testen und zu verfeinern.
- Legt eine Komponentenbibliothek in Figma an, wo ihr die Styles eurer interaktiven Komponenten und deren verschiedenen States definiert.
- Entwickelt/gestaltet auf Basis der Bibliothek sämtliche relevanten Ansichten und Layouts (Views) eures User Interfaces (UI).

## Entwicklung

- Setzt die Webapplikation mit aktuellen Webtechnologien gemäss Konzept & Design um.
- Testet die Applikation kontinuierlich, um sicherzustellen, dass alle Funktionen einwandfrei arbeiten.

## Abschlusspräsentation

Präsentiert eure Applikation vor der Gruppe. Erläutert die Idee, das Konzept und den Prozess der Umsetzung. Geht dabei auch auf die Herausforderungen ein, die ihr während des Projekts gemeistert habt.

[10 Tipps für eine gute Projektpräsentation](https://drive.google.com/file/d/1Glkbn_-wL5VpXZGHiUP44z7F0TyVLmRz/view) von Andres

## 📌 Abgabe

### **Endabgabe:**

- Funktionierendes MVP (online)
- Design Files (Figma)
- Projektdokumentation
- Präsentation

---

## 🤖 Didaktik & Inhalt & Offene Fragen Technik

### Inhalte

- Vertiefung JavaScript-Framework (Nuxt)
- Zudem Querschnitt über verschiedene Technologien (siehe technische Anforderungen oben --> Cloud vs. VPS, verschiedene Datenbanksysteme etc.)
- Fokus zudem auf Modularisierung, Testing (E2E), Debugging, Code-Verständnis, Version Control, Sicherheit (DB) (wenn mit AI programmiert werden soll)

### Wie wird programmiert?

- Fokus auf Architektur (welche Technologien verwende ich) & Programmierung mit AI (Copilot, Cursor ...)
- In welcher Tiefe soll Code noch vermittelt werden? (Syntax?)
- Anwendungsorientiertes Modul --> Ziel ist die funktionierende Webapp (Erfolgserlebnis)

### Didaktik

- Inputs (Frontal)
- Code-Alongs
- Code-Reviews
- Übungen
