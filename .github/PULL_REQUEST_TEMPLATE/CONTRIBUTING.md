@"
# 🤝 Guía de Contribución

¡Gracias por tu interés en contribuir a Git Workflow Guide!

## 📋 Tabla de Contenidos

- [Código de Conducta](#código-de-conducta)
- [¿Cómo Contribuir?](#cómo-contribuir)
- [Branching Strategy](#branching-strategy)
- [Commits Semánticos](#commits-semánticos)
- [Pull Requests](#pull-requests)
- [Style Guide](#style-guide)

## 📜 Código de Conducta

Este proyecto sigue un código de conducta. Al participar, se espera que mantengas este código.

## 🚀 ¿Cómo Contribuir?

### Reportar Bugs

1. Verifica que el bug no haya sido reportado
2. Abre un issue usando la plantilla de bug report
3. Incluye detalles específicos y pasos para reproducir

### Sugerir Features

1. Abre un issue usando la plantilla de feature request
2. Explica claramente el problema que resuelve
3. Proporciona ejemplos de uso

### Contribuir con Código

1. Fork el repositorio
2. Crea una branch desde \`main\`
3. Haz tus cambios siguiendo el style guide
4. Escribe tests si es aplicable
5. Asegúrate de que todos los tests pasan
6. Haz commit siguiendo Conventional Commits
7. Push a tu fork
8. Abre un Pull Request

## 🌿 Branching Strategy

Usamos **GitHub Flow**:

- \`main\`: Branch principal, siempre deployable
- \`feature/*\`: Nuevas funcionalidades
- \`fix/*\`: Corrección de bugs
- \`docs/*\`: Cambios en documentación

### Nomenclatura de Branches

\`\`\`bash
feature/add-git-commands-section
fix/navbar-mobile-responsiveness
docs/update-readme-installation
\`\`\`

## 💬 Commits Semánticos

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

### Tipos de Commit

- \`feat\`: Nueva funcionalidad
- \`fix\`: Corrección de bug
- \`docs\`: Cambios en documentación
- \`style\`: Formato, espacios en blanco, etc.
- \`refactor\`: Refactorización de código
- \`test\`: Añadir o modificar tests
- \`chore\`: Mantenimiento, dependencias, etc.
- \`perf\`: Mejoras de performance

### Formato

\`\`\`
<type>(<scope>): <subject>

<body>

<footer>
\`\`\`

### Ejemplos

\`\`\`bash
feat(ui): add dark mode toggle

Implement dark mode functionality with localStorage persistence.
Users can now switch between light and dark themes.

Closes #42

---

fix(navigation): resolve mobile menu overflow

The mobile menu was extending beyond viewport on smaller screens.
Added max-height and overflow-y properties.

---

docs(readme): update installation instructions

Add prerequisites section and clarify setup steps.
\`\`\`

## 🔀 Pull Requests

### Antes de Abrir un PR

- [ ] Tu código sigue el style guide del proyecto
- [ ] Has realizado self-review de tu código
- [ ] Has comentado código complejo
- [ ] Has actualizado la documentación
- [ ] Tus cambios no generan warnings
- [ ] Has añadido tests (si aplica)
- [ ] Todos los tests pasan

### Título del PR

Usa el formato de Conventional Commits:

\`\`\`
feat(auth): add OAuth2 authentication
fix(ui): resolve button alignment issue
docs(api): update endpoint documentation
\`\`\`

### Descripción del PR

Usa la plantilla proporcionada. Incluye:

- Descripción clara de los cambios
- Tipo de cambio
- Testing realizado
- Screenshots (si aplica)
- Issues relacionados

### Proceso de Review

1. Al menos 1 aprobación requerida
2. Todos los checks de CI/CD deben pasar
3. No conflicts con \`main\`
4. Code review completado

## 🎨 Style Guide

### HTML

- Usa indentación de 2 espacios
- Cierra todas las etiquetas
- Usa semantic HTML
- Añade atributos \`alt\` a imágenes

### CSS

- Usa clases descriptivas
- Sigue la metodología BEM cuando sea posible
- Agrupa propiedades relacionadas
- Usa variables CSS para colores y espaciado

### JavaScript

- Usa \`const\` y \`let\`, evita \`var\`
- Usa arrow functions cuando sea apropiado
- Nombres de variables descriptivos en camelCase
- Comenta código complejo
- Usa semicolons

### Commits

- Mensajes en español o inglés (consistente en el proyecto)
- Primera línea máximo 72 caracteres
- Usa imperativo: "add" no "added" ni "adds"
- Cuerpo del mensaje opcional para explicar el "por qué"

## ✅ Checklist Final

Antes de hacer merge:

- [ ] Branch actualizado con \`main\`
- [ ] Tests pasan
- [ ] Documentación actualizada
- [ ] PR reviewed y aprobado
- [ ] No hay conflictos
- [ ] CI/CD checks pasan

## 🎉 ¡Gracias!

Gracias por contribuir a Git Workflow Guide. Tu ayuda hace que este proyecto sea mejor para todos.

---

Si tienes preguntas, abre un issue o contacta a los maintainers.
"@ | Out-File -FilePath "CONTRIBUTING.md" -Encoding utf8