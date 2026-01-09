# 📘 Master QA Automation Playbook

## 📑 Inhaltsverzeichnis (İçindekiler)

1.  [Projekt-Philosophie & Architektur](https://www.google.com/search?q=%231-projekt-philosophie--architektur)
2.  [Installation & Setup (Von Null auf Hundert)](https://www.google.com/search?q=%232-installation--setup)
3.  [NPM Scripts & Test-Ausführung](https://www.google.com/search?q=%233-npm-scripts--test-ausf%C3%BChrung)
4.  [Git Workflow & Collaboration](https://www.google.com/search?q=%234-git-workflow--collaboration)
5.  [CI/CD Pipeline (GitHub Actions)](https://www.google.com/search?q=%235-cicd-pipeline-github-actions)
6.  [Best Practices (Do's & Don'ts)](https://www.google.com/search?q=%236-best-practices)

## 1\. Projekt-Philosophie & Architektur

Wir verfolgen einen **BDD-First (Behavior Driven Development)** Ansatz mit einer strengen Trennung der Ebenen (**Separation of Concerns**).

- **Layer 1 (Business):** `.feature` Dateien (Gherkin). Was macht das System?
- **Layer 2 (Translation):** Step Definitions. Verbindung zwischen Text und Code.
- **Layer 3 (Technical):** Page Object Model (POM). Wie interagieren wir mit dem DOM?

## 2\. Installation & Setup

Schritt-für-Schritt-Anleitung zum Aufsetzen einer neuen QA-Umgebung.

### 2.1. Voraussetzungen (Prerequisites)

- **Node.js:** (LTS Version empfohlen)
- **Git:** Installiert und konfiguriert.
- **VS Code:** Empfohlener Editor (mit Cucumber & ES6 Extensions).

### 2.2. Projekt-Initialisierung

Öffnen Sie das Terminal und führen Sie folgende Befehle aus:

# 1. Projektordner erstellen

mkdir mein-qa-projekt
cd mein-qa-projekt

# 2. Node.js initialisieren (erstellt package.json)

npm init -y

# 3. Cypress installieren

npm install cypress --save-dev

# 4. Cucumber & Preprocessor installieren (für BDD Support)

npm install @badeball/cypress-cucumber-preprocessor @bahmutov/cypress-esbuild-preprocessor esbuild --save-dev

# 5. Faker (für Testdaten) installieren

npm install @faker-js/faker --save-dev

# 6. Cypress zum ersten Mal öffnen (erstellt Ordnerstruktur)

npx cypress open

---

## 3\. NPM Scripts & Test-Ausführung

Wir automatisieren Befehle über die `package.json`, um Tippfehler zu vermeiden und die CI/CD-Integration zu erleichtern.

### Empfohlene `scripts` Konfiguration:

Fügen Sie dies in Ihre `package.json` ein:

"scripts": {
"cy:open": "cypress open",
"cy:run": "cypress run",
"test:chrome": "cypress run --browser chrome",
"test:firefox": "cypress run --browser firefox",
"test:smoke": "cypress run --env TAGS='@Smoke'",
"test:regression": "cypress run --env TAGS='@Regression'",
"report:generate": "node ./scripts/generate-html-report.js"
}

### Ausführung (Beispiele):

# GUI Modus öffnen (zum Entwickeln)

npm run cy:open

# Alle Tests im Headless Mode (Hintergrund) ausführen

npm run cy:run

# Nur Smoke-Tests ausführen (Wichtig für CI/CD)

npm run test:smoke

---

## 4\. Git Workflow & Collaboration

Wir arbeiten nach dem **Feature Branch Workflow**, um den `main`-Branch sauber und stabil zu halten.

### 4.1. Verbindung mit Remote Repo (GitHub)

# Lokales Repo initialisieren

git init

# Alle Dateien zur Staging-Area hinzufügen

git add .

# Erster Commit

git commit -m "chore: initial project setup with cypress and cucumber"

# Haupt-Branch umbenennen (Best Practice)

git branch -M main

# Remote Repo verknüpfen (URL von GitHub kopieren)

git remote add origin https://github.com/USERNAME/REPO-NAME.git

# Code hochladen

git push -u origin main

### 4.2. Der tägliche Workflow (Branching)

Niemals direkt auf `main` arbeiten\!

# 1. Neuesten Stand holen

git checkout main
git pull origin main

# 2. Neuen Feature-Branch erstellen (Namenskonvention: feature/ticket-id)

git checkout -b feature/login-test-JIRA-101

# ... Code schreiben & Tests ausführen ...

# 3. Änderungen speichern

git add .
git commit -m "feat: add login scenario for valid users"

# 4. Branch hochladen

git push origin feature/login-test-JIRA-101

### 4.3. Pull Request (PR) & Merge

1.  Auf GitHub gehen und **"Compare & Pull Request"** klicken.
2.  **Code Review:** Ein Kollege prüft den Code.
3.  **Merge:** Wenn alle Checks (CI Pipeline) grün sind, wird der Branch in `main` gemerged.

## 5\. CI/CD Pipeline (GitHub Actions)

Wir automatisieren die Tests. Sobald Code gepusht wird, führt GitHub die Tests automatisch aus.

### Konfiguration (`.github/workflows/main.yml`)

Erstellen Sie diese Datei im Projekt:

```yaml
name: E2E Automation Pipeline

# Trigger: Wann soll die Pipeline laufen?
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  cypress-run:
    runs-on: ubuntu-latest
    steps:
      # 1. Code auschecken
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Node.js Umgebung aufsetzen
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      # 3. Abhängigkeiten installieren
      - name: Install Dependencies
        run: npm ci

      # 4. Cypress Tests ausführen (Headless)
      - name: Run Cypress Tests
        uses: cypress-io/github-action@v6
        with:
          browser: chrome
          # Optional: Nur Smoke Tests im PR ausführen
          # command: npm run test:smoke
```

## 6\. Best Practices

### ✅ Do's

- **Data Attribute:** Nutze `[data-qa="submit-btn"]` statt komplexer CSS-Pfade.
- **Independent Tests:** Jeder Test (`it` / `Scenario`) muss alleine lauffähig sein.
- **Clean Up:** Nutze `after` Hooks, um Daten zu löschen (wenn möglich).
- **Traceability:** Verlinke Tests mit Ticket-IDs (`@JIRA-123`).

### ❌ Don'ts

- **Hard Waits:** Keine `cy.wait(5000)`. Nutze Assertions wie `.should('be.visible')`.
- **Chaining:** Vermeide extrem lange Befehlsketten.
- **Sensitive Data:** Passwörter gehören nicht in den Code (nutze `cypress.env.json` und `.gitignore`).
