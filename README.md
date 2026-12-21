# Demo de GitHub Actions

## Síntesis

Pipeline básico de GitHub Actions que muestra un saludo distinto según la rama que recibe el push. Es una práctica del curso de Infraestructura como Código (IaC) sobre disparadores, variables de entorno y condiciones por rama.

El workflow [`saludo.yaml`](.github/workflows/saludo.yaml) corre en `ubuntu-latest`:

| Rama | Mensaje en el log |
|---|---|
| `main` | `Saludo desde main, soy Piero Aguirre` |
| `develop` | `Saludo desde develop, soy Piero Aguirre` |

## Requisitos

- Git
- Una cuenta de GitHub con permiso de escritura en el repositorio (o en un fork propio con Actions habilitado)

## Clonación

```bash
git clone https://github.com/PieroAguirreDC/github-actions-demo.git
cd github-actions-demo
```

Si usas un fork, reemplaza `PieroAguirreDC` por tu usuario.

## Despliegue

El proyecto no publica ninguna aplicación ni requiere servidores o secretos: desplegarlo consiste en ejecutar el pipeline con un push.

1. Cambia a la rama que quieras probar (`main` o `develop`):

   ```bash
   git switch develop
   ```

2. Crea un commit vacío y súbelo para activar el workflow:

   ```bash
   git commit --allow-empty -m "chore: ejecutar pipeline"
   git push origin develop
   ```

3. En GitHub, abre la pestaña **Actions**, entra a la última ejecución y revisa el job `saludo`. El paso de la otra rama aparece como omitido.

## Autor

Piero Aguirre · [@PieroAguirreDC](https://github.com/PieroAguirreDC)
