# Acknowledgements de IDEA Research Group

Página para generar y comprobar los agradecimientos de financiación de los papers del grupo.

Cubre dos proyectos:

- **PID2024-155363OB-C42** (KOSMOS-US), Agencia Estatal de Investigación
- **DGP_PIDI_2024_01728**, Junta de Andalucía y FEDER

Genera el texto en inglés o español, para Word y para las plantillas LaTeX de Elsevier, Springer LNCS, IEEE y ACM.

## Uso

Abre `index.html` en un navegador. No hay que instalar nada, y los textos que se escriben no salen del navegador.

## Publicación

En **Settings > Pages**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.

## Cambiar los textos

Todo está en el script de `index.html`:

- `T` contiene las frases de cada proyecto, en inglés (`en`) y en español (`es`).
- `build` decide qué frases salen y en qué orden. La AEI va siempre primero.
- `check` contiene los elementos que revisa el comprobador.

Para añadir un proyecto hay que ampliar esas tres partes y poner su casilla en el formulario. Actualiza también la fecha de comprobación del pie.

## Fuentes de los textos

- [Guía de publicidad de la AEI](https://www.aei.gob.es/ayudas-concedidas/comunicacion-publicidad-ayudas-concedidas)
- [Normas de difusión de la US para la convocatoria DGP_PIDI 2024](https://investigacion.us.es/docs/convocatorias/2024/1705/normas_de_difusion_y_publicidad.pdf)
- [Resolución definitiva de concesión de la Junta](https://investigacion.ugr.es/sites/vic/investigacion/public/documentos/proyectos/planandaluz/2024/Concesion_def.pdf)

Las versiones en inglés de la frase de la Junta y de la frase completa de la AEI son traducciones. Si una guía cambia, manda la guía.

Las tipografías de `fonts/` se distribuyen con sus propias licencias.
