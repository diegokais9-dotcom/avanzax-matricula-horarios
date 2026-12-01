[manual-de-usuario.md](https://github.com/user-attachments/files/35679019/manual-de-usuario.md)
# Manual de usuario de GitHub: Avanzax matrícula y horarios

Este manual explica cómo usar los archivos del repositorio y el flujo de trabajo en GitHub. El Instituto Avanzax es una institución ficticia y todos los datos son de prueba.

- Repositorio: https://github.com/diegokais9-dotcom/avanzax-matricula-horarios
- Página publicada: https://diegokais9-dotcom.github.io/avanzax-matricula-horarios/

## 1. Mapa de archivos

| Ruta | Qué contiene |
|---|---|
| `index.html` | Página del sistema: horario semanal, secciones, calculadora de pensión, validador de cruces y ocupación de aulas |
| `matricula/seccion.js` | Modelo de Sección con datos ficticios (compartido por matrícula y horarios) |
| `matricula/pension.js` | Función `calcularPension(montoBase, descuentoPct, mesesAtraso)` |
| `horarios/cruces.js` | Funciones `haySolape`, `motivoCruce` y `detectarCruces` |
| `reportes/ocupacion.js` | Función `ocupacionPorAula` |
| `tests/` | 18 pruebas automáticas de pensión y de cruces de horario |
| `docs/` | Convenciones del equipo y este manual |
| `.github/workflows/` | Scripts de GitHub Actions: `ci.yml`, `cd.yml` y `pr-check.yml` |
| `package.json` | Define el comando `npm test` |

## 2. Cómo obtener el proyecto

Necesitas Git instalado. En una terminal:

```
git clone https://github.com/diegokais9-dotcom/avanzax-matricula-horarios.git
cd avanzax-matricula-horarios
git checkout develop
```

## 3. Cómo ver el sistema

1. Abre `index.html` con doble clic y se muestra en el navegador.
2. O entra a la página publicada: https://diegokais9-dotcom.github.io/avanzax-matricula-horarios/

## 4. Cómo ejecutar las pruebas

Necesitas Node.js 20 o superior.

```
npm test
```

Debe mostrar 18 pruebas aprobadas. Si alguna falla, el CI también fallará en GitHub.

## 5. Flujo de trabajo con ramas

| Rama | Uso |
|---|---|
| `main` | Versión estable. Solo recibe cambios por pull request |
| `develop` | Integración del trabajo del equipo |
| `feature/<nombre>` | Una mejora o funcionalidad |
| `release/vX.Y` | Congela una versión antes de publicarla |
| `hotfix/<nombre>` | Corrección urgente creada desde `main` |

### Hacer un cambio

```
git checkout develop
git pull
git checkout -b feature/mi-cambio
# editar los archivos
git add .
git commit -m "feat: descripción del cambio"
git push -u origin feature/mi-cambio
```

Luego, en GitHub: **Pull requests → New pull request**, con **base: develop** y **compare: feature/mi-cambio**.

### Formato de commits y de títulos de pull request

`tipo: descripción`, con tipo `feat`, `fix`, `docs`, `chore`, `test` o `refactor`.
Ejemplo: `fix: ajustar capacidad de S-101`.

## 6. Qué hace cada script de GitHub Actions

| Script | Cuándo se ejecuta | Qué hace |
|---|---|---|
| `ci.yml` | En cada push y en cada pull request | Instala Node 20 y ejecuta `npm test` |
| `cd.yml` | Al fusionar cambios a `main` | Repite las pruebas y publica la página en GitHub Pages si pasan |
| `pr-check.yml` | En cada pull request a `develop` o `main` | Valida el nombre de la rama y el título del pull request |

Para ver los resultados abre la pestaña **Actions** del repositorio. Un check verde indica que todo pasó y una X roja indica un fallo: entra a la ejecución para ver el detalle.

## 7. Resolver un conflicto de merge

Un conflicto aparece cuando dos ramas cambian la misma línea.

1. En el pull request pulsa **Resolve conflicts**.
2. Busca los marcadores `<<<<<<<`, `=======` y `>>>>>>>`.
3. Deja una sola línea que conserve los cambios válidos de ambas ramas y borra los marcadores.
4. Pulsa **Mark as resolved** y luego **Commit merge**.
5. Espera a que los chequeos queden en verde y fusiona.

## 8. Publicar una versión (release)

1. Crea la rama `release/vX.Y` desde `develop`.
2. Abre un pull request de esa rama hacia `main` y fusiónalo.
3. En **Releases → Draft a new release**, crea el tag `vX.Y` apuntando a `main` y pulsa **Publish release**.

## 9. Hotfix: corregir un error en la versión estable

1. Crea la rama `hotfix/<nombre>` desde `main`.
2. Corrige el error y confirma el cambio.
3. Abre un pull request hacia `main` y fusiónalo cuando los chequeos estén en verde.
4. Publica una nueva release con el tag `vX.Y.Z` (por ejemplo `v1.0.1`).

## 10. Equipo

Alejandro Javier Buleje Ramos, Carlos Matias Rios Diaz, Rodrigo Orlando Hervis Alarcon, Diego Andres Contreras Mamani y Jefferson Ferriol Policarpo Padilla.
Curso: Herramientas de Desarrollo, UTP, sección 34375.
