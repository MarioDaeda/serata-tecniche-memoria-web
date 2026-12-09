# DESIGN.md — Serata Tecniche di Memoria

Design system anti-slop (ispirato a `pbakaus/impeccable` e `frontend-design`):

## 1. Direzione estetica
- **Test Partecipanti (`index.html`)**: *Editorial Paper* — fondo caldo `#f7f6f2`, superfici bianche nitide `#ffffff`, bordi hairline `#e4e2dc`, inchiostro profondo `#141413`, accento blu editoriale `#1e40af`. Zero gradienti decorativi, zero ombre pesanti, massima leggibilità su smartphone.
- **Regia Live (`dashboard.html`)**: *Swiss Dark Studio* — fondo `#0b0f16`, superfici `#121822` e `#18202c`, bordi netti `#263042`, tipografia tabulare (`font-variant-numeric: tabular-nums`) per numeri e percentuali, zero neon/glassmorphism.

## 2. Tipografia
- **UI & Titoli**: `Plus Jakarta Sans`, fallback di sistema pulito.
- **Cifre, timer, codici e punteggi**: `JetBrains Mono` con `tabular-nums`.

## 3. Regole anti-slop
- Niente card annidate dentro card con doppie ombre.
- Niente gradienti viola/blu generici o glow artificiali.
- Gerarchia affidata a contrasto tipografico, spaziatura e bordi hairline (`1px`).
- Responsive mobile-first anche sulla dashboard (`dashboard.html`) per consultazione rapida da smartphone.
