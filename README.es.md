[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# keyword-density-report

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`keyword-density-report` es una herramienta de línea de comandos gratuita y
de código abierto que mide la densidad y la cobertura de una palabra clave
en un texto en portugués de Brasil. También lista los bigramas y trigramas
más frecuentes (sin stopwords), para que vea de qué trata realmente el texto
más allá de la palabra clave que tenía en mente. Se ejecuta localmente y usa
solo la biblioteca estándar de Python.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La lista de stopwords es específica del portugués de Brasil (pt-BR). En
textos en otros idiomas, las listas de n-gramas incluirán palabras
funcionales que deberían haberse filtrado.

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos de densidad de palabras clave para textos en portugués de Brasil |
| Para quién es | Redactores, editores y profesionales de SEO que revisan textos en portugués de Brasil |
| Problema que resuelve | Muestra si la palabra clave se repite de forma mecánica y de qué trata de verdad el texto, más allá de la palabra clave prevista |
| Qué verifica | Densidad de la frase exacta, cobertura de palabras para palabras clave de 4+ palabras, aviso por encima del 2%, bigramas y trigramas más frecuentes sin stopwords del pt-BR |
| Entrada | Archivo de texto o entrada estándar, con la palabra clave opcional en --kw |
| Salida | Informe en la terminal |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente |
| Idioma del informe | Portugués de Brasil |
| Limitaciones | La densidad de palabra clave es, en el mejor de los casos, una señal débil de relevancia, y la lista de stopwords solo sirve para el portugués de Brasil |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Densidade de palavras-chave](https://lucasferrazseo.com/ferramentas/densidade-de-palavras-chave/) (en portugués de Brasil) |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Cómo funciona](#cómo-funciona)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Cómo funciona

**Densidad de la palabra clave.** Para términos cortos (hasta 3 palabras),
cuenta las apariciones de la frase exacta y las divide por el total de
palabras. Para términos largos (4 palabras o más), usa la cobertura de
palabras: apariciones de la frase exacta multiplicadas por el número de
palabras de la palabra clave, divididas por el total de palabras. Las
densidades por encima del 2% reciben una advertencia en el informe.

**Bigramas y trigramas.** Cuenta las combinaciones de 2 y 3 palabras más
frecuentes del texto y descarta cualquier n-grama que contenga una stopword
del pt-BR, para que los resultados no se llenen de pares como "de um" o
"para a".

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/keyword-density-report.git
cd keyword-density-report
```

## Uso

La herramienta imprime el informe en portugués de Brasil.

**1. Pase el archivo de texto y la palabra clave objetivo.**

```bash
python keyword_density_report.py texto.txt --kw "consultoria de seo"
```

**2. Lea el informe.** Ejemplo de salida real:

```
=== keyword-density-report ===
75 palavra(s) no texto

Keyword "schema markup" (frase exata): 1 ocorrência(s), densidade 1.33%

-- Bigramas mais frequentes --
     1x  schema markup
     1x  preciso configurar
     1x  json ld
     1x  google entenda
     ...

-- Trigramas mais frequentes --
     1x  schema markup h2
     1x  json ld corretamente
     ...
```

**3. Defina cuántos n-gramas mostrar** (por defecto: 10):

```bash
python keyword_density_report.py texto.txt --kw "seo" --top 15
```

**4. Envíe el texto directamente por la entrada estándar**, sin guardar un
archivo antes:

```bash
cat texto.txt | python keyword_density_report.py - --kw "seo para ia"
```

**5. Ejecútela sin `--kw`** si solo quiere los n-gramas más frecuentes, sin
cálculo de densidad para una palabra clave específica.

## Preguntas frecuentes

**¿keyword-density-report es realmente gratuito?**
Sí. Es de código abierto bajo la licencia MIT.

**¿Cuál es la densidad ideal de palabra clave?**
No existe un número mágico oficial. Una densidad por encima del 2 al 3%
suele indicar un texto forzado. Trátela como señal de repetición mecánica
que conviene evitar, no como una meta que perseguir.

**¿La herramienta funciona en inglés?**
La lista de stopwords es específica del portugués de Brasil. En otros
idiomas, los bigramas y trigramas incluirán palabras funcionales que
deberían haberse descartado.

## Limitaciones

La densidad de palabra clave es, en el mejor de los casos, una señal débil de
relevancia. Los buscadores modernos no clasifican solo por esta métrica, y
forzar una densidad objetivo tiende a producir un texto peor, no mejor.

## Metodología

Una generalización del criterio de densidad usado en el proceso editorial
de [lucasferrazseo.com](https://lucasferrazseo.com).

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é palavra-chave?](https://lucasferrazseo.com/glossario/palavra-chave/) (entrada del glosario de Lucas Ferraz SEO): qué es una palabra clave, sus tipos y lo que dice Google sobre la repetición.
- [Densidade de palavras-chave](https://lucasferrazseo.com/ferramentas/densidade-de-palavras-chave/) (herramienta en línea gratuita de Lucas Ferraz SEO): pegue el texto en el navegador y vea palabras, bigramas y trigramas, sin stopwords.
- [Pesquisa de palavras-chave pelo que o cliente digita](https://lucasferrazseo.com/blog/seo-estrategico/pesquisa-de-palavras-chave/) (artículo del blog de Lucas Ferraz SEO): investigación de palabras clave sin herramientas de pago: frases del cliente, sugerencias de Google y el informe de Search Console.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.
- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI que compara el top 10 de dos o más búsquedas para indicar si una sola página puede atenderlas.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI que señala seis construcciones estructurales comunes en textos en portugués generados por máquina.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encuentra consultas de Google Search Console repartidas entre dos o más URL del sitio.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima el ancho del title y de la meta description en píxeles.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/keyword-density-report/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).
