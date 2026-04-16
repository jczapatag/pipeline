# Informe breve - Actividad 2 CI/CD

## Objetivo
Configurar un pipeline CI/CD con GitHub Actions para compilar y desplegar automaticamente una aplicacion SvelteKit en GitHub Pages al hacer `push` a la rama `main`.

## Pasos realizados
1. Se clono el repositorio base `prueba-actividad-2`.
2. Se adapto el proyecto para despliegue estatico en Pages:
   - Cambio de `@sveltejs/adapter-auto` a `@sveltejs/adapter-static`.
   - Configuracion de salida en carpeta `build`.
   - Configuracion de `BASE_PATH` para soportar ruta `/nombre-repo`.
   - Activacion de prerender global en `src/routes/+layout.ts`.
   - Ajuste en `src/routes/+page.server.ts` para compatibilidad durante prerender.
3. Se creo el workflow `.github/workflows/pipeline.yml` con dos etapas:
   - **build**: checkout, Node 20, `npm ci`, `npm run build`, upload artifact.
   - **deploy**: despliegue con `actions/deploy-pages`.
4. Se valido localmente con `npm run build` y se genero correctamente la carpeta `build`.

## Funcionamiento del pipeline
- Trigger: `push` a `main` y ejecucion manual (`workflow_dispatch`).
- En `build`, se construye el sitio con:
  - `BASE_PATH=/${{ github.event.repository.name }}`
- El resultado se publica como artifact de Pages.
- En `deploy`, GitHub Actions publica el artifact y expone la URL publica del sitio.

## Resultado esperado
- Repositorio publico con el workflow activo.
- Sitio disponible en:
  - `https://TU-USUARIO.github.io/NOMBRE-REPO`
