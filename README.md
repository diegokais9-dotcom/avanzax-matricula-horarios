
# avanzax-matricula-horarios

Mini-sistema ficticio de matrícula y horarios del Instituto Avanzax, usado para aplicar control de versiones con Git y GitHub, integración continua (CI) y despliegue continuo (CD) con GitHub Actions.

- Página publicada: https://diegokais9-dotcom.github.io/avanzax-matricula-horarios/
- Manual de usuario de GitHub: [docs/manual-de-usuario.md](docs/manual-de-usuario.md)
- Convenciones del equipo: [docs/convenciones.md](docs/convenciones.md)

## Qué incluye

- Cálculo de pensión con descuento y mora (`matricula/pension.js`).
- Validación de cruces de horario por aula o docente (`horarios/cruces.js`).
- Reporte de ocupación de aulas (`reportes/ocupacion.js`).
- 18 pruebas automáticas (`tests/`).
- Tres scripts de GitHub Actions (`.github/workflows/`): `ci.yml`, `cd.yml` y `pr-check.yml`.

## Cómo probarlo

```
npm test
```

Para ver el sistema, abre `index.html` en el navegador o entra a la página publicada.

## Equipo

Alejandro Buleje, Carlos Rios, Rodrigo Hervis, Diego Contreras y Jefferson Policarpo.
Herramientas de Desarrollo, UTP, sección 34375. Todos los datos son ficticios.
