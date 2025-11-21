New-Item -ItemType Directory -Force -Path ".github\ISSUE_TEMPLATE"

@"
---
name: Bug Report
about: Reportar un bug o error
title: '[BUG] '
labels: bug
assignees: ''
---

## 🐛 Descripción del Bug

Una descripción clara y concisa del bug.

## 📋 Pasos para Reproducir

1. Ir a '...'
2. Hacer click en '...'
3. Scroll hasta '...'
4. Ver error

## ✅ Comportamiento Esperado

Descripción clara de lo que esperabas que sucediera.

## 🔴 Comportamiento Actual

Descripción de lo que realmente sucede.

## 📸 Screenshots

Si aplica, añade screenshots para explicar el problema.

## 🖥️ Entorno

- OS: [ej. Windows 11]
- Navegador: [ej. Chrome 120]
- Versión: [ej. 1.0.0]

## 📝 Información Adicional

Cualquier otra información relevante sobre el problema.
"@ | Out-File -FilePath ".github\ISSUE_TEMPLATE\bug_report.md" -Encoding utf8