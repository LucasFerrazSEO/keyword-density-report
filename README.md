**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# keyword-density-report

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`keyword-density-report` is a free, open source command-line tool that
measures the density and coverage of a keyword in a Brazilian Portuguese
text. It also lists the most frequent bigrams and trigrams (stopwords
removed), so you can see what the text is actually about beyond the
keyword you had in mind. It runs locally with the Python standard library
only.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

The stopword list is specific to Brazilian Portuguese (pt-BR). On texts in
other languages, the n-gram lists will include function words that should
have been filtered out.

## At a glance

| | |
|---|---|
| What it is | Command-line keyword density report for Brazilian Portuguese texts |
| Who it is for | Writers, editors and SEO professionals who review Brazilian Portuguese texts |
| Problem it solves | Shows whether a keyword is repeated mechanically and what the text is actually about beyond the keyword you had in mind |
| What it checks | Exact-phrase density, word coverage for keywords of 4+ words, warning above 2%, top bigrams and trigrams without pt-BR stopwords |
| Input | Text file or standard input, with an optional --kw keyword |
| Output | Terminal report |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally |
| Report language | Brazilian Portuguese |
| Limitations | Keyword density is at best a weak relevance signal, and the stopword list only fits Brazilian Portuguese |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| Online version | [Densidade de palavras-chave](https://lucasferrazseo.com/ferramentas/densidade-de-palavras-chave/) (in Brazilian Portuguese) |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## How it works

**Keyword density.** For short terms (up to 3 words), it counts
occurrences of the exact phrase and divides by the total word count. For
long terms (4 words or more), it uses word coverage: exact-phrase
occurrences multiplied by the number of words in the keyword, divided by
the total word count. Densities above 2% get a warning in the report.

**Bigrams and trigrams.** It counts the most frequent 2-word and 3-word
combinations in the text and discards any n-gram that contains a pt-BR
stopword, so results are not cluttered with pairs like "de um" or
"para a".

## Requirements

Python 3.9 or newer. Standard library only, no external dependencies.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/keyword-density-report.git
cd keyword-density-report
```

## Usage

The tool prints its report in Brazilian Portuguese.

**1. Pass the text file and the target keyword.**

```bash
python keyword_density_report.py texto.txt --kw "consultoria de seo"
```

**2. Read the report.** Real sample output:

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

**3. Set how many n-grams to show** (default: 10):

```bash
python keyword_density_report.py texto.txt --kw "seo" --top 15
```

**4. Pipe text in directly**, without saving a file first:

```bash
cat texto.txt | python keyword_density_report.py - --kw "seo para ia"
```

**5. Run without `--kw`** if you only want the most frequent n-grams and
no density calculation for a specific keyword.

## FAQ

**Is keyword-density-report really free?**
Yes. It is open source under the MIT license.

**What is the ideal keyword density?**
There is no official magic number. Density above 2 to 3% usually points to
forced text. Treat it as a sign of mechanical repetition to avoid, not as
a target to chase.

**Does the tool work in English?**
The stopword list is specific to Brazilian Portuguese. In other languages,
the bigrams and trigrams will include function words that should have been
discarded.

## Limitations

Keyword density is, at best, a weak relevance signal. Modern search
engines do not rank on this metric alone, and forcing a target density
tends to produce worse text, not better.

## Methodology

A generalization of the density criterion used in the editorial process
of [lucasferrazseo.com](https://lucasferrazseo.com).

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é palavra-chave?](https://lucasferrazseo.com/glossario/palavra-chave/) (glossary entry, Lucas Ferraz SEO): what a keyword is, its types and what Google says about repetition.
- [Densidade de palavras-chave](https://lucasferrazseo.com/ferramentas/densidade-de-palavras-chave/) (free online tool, Lucas Ferraz SEO): paste a text in the browser and see words, bigrams and trigrams, with stopwords removed.
- [Pesquisa de palavras-chave pelo que o cliente digita](https://lucasferrazseo.com/blog/seo-estrategico/pesquisa-de-palavras-chave/) (article on the Lucas Ferraz SEO blog): keyword research without paid tools: customer phrases, Google suggestions and the Search Console report.

## Related repositories

Other open source repositories by the same author:

- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI that checks heading hierarchy: single H1, no skipped levels, empty headings.
- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI that compares the top 10 of two or more searches to tell whether one page can serve them.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI that flags six structural constructions common in machine-generated Brazilian Portuguese prose.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Finds Google Search Console queries split across two or more URLs of a site.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI that estimates title and meta description width in pixels.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/keyword-density-report/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
