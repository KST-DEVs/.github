# Cómo trabajamos en KST-DEVs

Estas reglas aplican a **todos los repositorios** de la organización.

## 1. Todo empieza en un Issue

- Cada trabajo es un **Issue**: 📋 *Historia de usuario* o 🐞 *Reportar un error*.
- Trabaja **solo** en Issues asignados a ti.
- Si algo no está claro, pregunta en el mismo Issue antes de programar.

## 2. Actualiza `main`

```bash
git switch main
git pull --ff-only origin main
```

> Nadie programa ni sube directo a `main`.

## 3. Crea una rama

| Tipo | Formato | Ejemplo |
|---|---|---|
| Historia | `hu-XXX-slug` | `hu-012-crear-roles` |
| Error | `fix/slug` | `fix/error-login` |
| Documentación | `docs/slug` | `docs/readme-kit` |

```bash
git switch -c hu-012-crear-roles
```

## 4. Commits claros

```text
tipo(HU-XXX): descripción breve
```

Tipos: `feat` (nuevo), `fix` (arreglo), `docs`, `refactor`, `test`, `style`.

```bash
git commit -m "feat(HU-012): crear roles con permisos por módulo"
```

## 5. Antes de subir

- [ ] Compila y pasa el lint.
- [ ] Revisaste `git diff` y solo hay cambios de tu HU.
- [ ] Nada de `.env`, contraseñas, tokens ni datos de clientes.

## 6. Pull Request

```bash
git push -u origin hu-012-crear-roles
```

- Abre el PR y llena la plantilla. Escribe `Closes #N` para que la HU se cierre sola al integrar.
- **Quien abre el PR no lo integra**: lo revisa y lo aprueba **otra persona**.
- Si hay desacuerdo, decide **Keysi**.

## 7. Después de integrar

```bash
git switch main
git pull --ff-only origin main
git branch -d hu-012-crear-roles
```
