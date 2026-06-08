# Product Requirements Document

## Product Name

AI Meeting Summary Generator

## Overview

Eine Webanwendung, die Meeting-Notizen analysiert und automatisch Zusammenfassungen, Entscheidungen und Aufgaben erstellt.

## Problem

Meetings erzeugen oft viele Informationen. Die manuelle Nachbereitung kostet Zeit und wichtige Punkte werden vergessen.

## Solution

Nutzer geben Notizen oder ein Transkript ein. Ein Large Language Model analysiert den Inhalt und erstellt strukturierte Ergebnisse.

## Target Users

- Studierende
- Projektteams
- Freelancer
- Kleine Unternehmen

## Core Features

### 1. Notizen eingeben

Textfeld für Meeting-Inhalte.

### 2. KI-Zusammenfassung

Automatische Generierung einer kompakten Zusammenfassung.

### 3. Aufgaben-Erkennung

Extraktion von To-dos aus dem Text.

### 4. Entscheidungs-Erkennung

Wichtige Beschlüsse werden separat dargestellt.

### 5. Markdown Export

Ergebnisse können als Markdown kopiert werden.

## Non-Goals

- Audioaufnahme
- Live-Transkription
- Benutzerverwaltung
- Team-Kollaboration

## Success Criteria

- Zusammenfassung wird in weniger als 10 Sekunden erzeugt.
- Mindestens 80 % der Aufgaben werden korrekt erkannt.
- Nutzer können Ergebnisse mit einem Klick kopieren.

## Suggested Tech Stack

### Frontend

- React
- Vite
- TypeScript

### Backend

- Node.js
- Express

### AI

- OpenAI API

### Deployment

- Vercel (Frontend)
- Render oder Railway (Backend)
