<h1 align="center">📄 latex-cv</h1>

<p align="center">
  Modelo de currículo em LaTeX, em português, pronto para preencher e exportar em PDF.
</p>

<p align="center">
  <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white">
  <img alt="XeLaTeX" src="https://img.shields.io/badge/engine-XeLaTeX-0A66C2?style=flat-square">
  <img alt="Papel A4" src="https://img.shields.io/badge/papel-A4-lightgrey?style=flat-square">
  <img alt="Idioma" src="https://img.shields.io/badge/idioma-pt--BR-009c3b?style=flat-square">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-yellow?style=flat-square">
</p>

## ✨ Recursos

- 🎨 Estilo próprio em [`curriculum-vitae.sty`](curriculum-vitae.sty), com paleta azul/cinza e títulos de seção com régua.
- 🔤 Fontes embutidas em [`fonts/`](fonts) (Museo Sans para o texto, Bebas Kai para os títulos).
- 🧩 Ícones [Font Awesome 5](https://ctan.org/pkg/fontawesome5) para contato, datas e redes sociais.
- 🗂️ Conteúdo separado por seção em [`sections/`](sections), incluído por [`main.tex`](main.tex).
- 🔢 Idade e anos de experiência calculados automaticamente a partir de uma data (`\cvIdade`, `\cvAnosExperiencia`).
- 🔗 Links clicáveis (e-mail, WhatsApp, LinkedIn, GitHub, Google Maps) e rodapé com numeração `página de total`.

## 🧱 Estrutura

```
main.tex                  documento principal, inclui as seções na ordem desejada
curriculum-vitae.sty      pacote com cores, fontes, layout e comandos (\cvNome, \cvIcone, ...)
fonts/                    arquivos .otf usados pelo fontspec
sections/
  cabecalho.tex           nome, cargo e dados de contato
  resumo.tex              resumo profissional
  idiomas.tex             idiomas e níveis
  formacao_academica.tex  graduação e pós-graduação
  experiencia_profissional.tex
  competencias_tecnicas.tex
  cursos_treinamentos.tex cursos e certificações
  salario.tex             pretensão salarial
main.pdf                  saída compilada
```

## 🚀 Como compilar

Requisitos: uma distribuição LaTeX (TeX Live ou MiKTeX) com os pacotes `fontspec`, `fontawesome5`, `xstring`, `xifthen`, `moresize`, `geometry`, `fancyhdr`, `titlesec`, `enumitem` e `hyperref`.

O documento usa `fontspec` com fontes locais, portanto precisa de **XeLaTeX** ou **LuaLaTeX** (`pdflatex` não funciona):

```bash
xelatex main.tex   # rode duas vezes para atualizar o total de páginas (lastpage)
```

Ou com `latexmk`:

```bash
latexmk -xelatex main.tex
```

💡 No [Overleaf](https://www.overleaf.com), envie o repositório e selecione o compilador **XeLaTeX** em *Menu → Compiler*.

## ✏️ Como personalizar

1. 👤 Em [`sections/cabecalho.tex`](sections/cabecalho.tex): ajuste `\dataNascimento`, nome, cargo, cidade, e-mail, WhatsApp, LinkedIn e GitHub.
2. 🧾 Em [`sections/resumo.tex`](sections/resumo.tex): ajuste `\PrimeiroTrabalho` — os anos de experiência são calculados a partir dessa data.
3. 📝 Substitua os textos de exemplo (`Descreva`, `Nome do Curso`, `Empresa`) nas demais seções.
4. 🎯 Comente ou reordene os `\input{...}` em [`main.tex`](main.tex) para incluir apenas as seções desejadas (por exemplo, remover a pretensão salarial).
5. 🌈 Para trocar a cor de destaque, edite `\definecolor{blue}` em [`curriculum-vitae.sty`](curriculum-vitae.sty).

## 📜 Licença

Distribuído sob a licença MIT — veja [`LICENSE`](LICENSE).
