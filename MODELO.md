# Gerador de Trabalhos Acadêmicos com Tkinter e FPDF

Este projeto tem como objetivo facilitar a criação de trabalhos acadêmicos no formato PDF, seguindo as normas **ABNT**. Ele utiliza a biblioteca **Tkinter** para construir uma interface gráfica simples e intuitiva e a biblioteca **FPDF** para gerar o arquivo PDF com o conteúdo formatado conforme as exigências da ABNT.

---

## Introdução

A criação de trabalhos acadêmicos que sigam as normas da **ABNT** pode ser um processo trabalhoso, especialmente quando se trata de formatação e organização do conteúdo. Com a utilização do Python, juntamente com as bibliotecas **Tkinter** e **FPDF**, é possível automatizar a geração desses documentos. Este projeto tem como objetivo fornecer uma solução simples e prática para gerar trabalhos acadêmicos no formato PDF, seguindo as diretrizes estabelecidas pela ABNT. Através de uma interface gráfica construída com **Tkinter**, o usuário pode inserir o conteúdo necessário para as seções do trabalho, e o script gera um arquivo PDF formatado de acordo com as normas da ABNT.

---

## Desenvolvimento

O desenvolvimento deste projeto envolveu a utilização de duas bibliotecas principais: **Tkinter** e **FPDF**.

### Tkinter: Interface Gráfica

**Tkinter** é uma biblioteca do Python que permite criar interfaces gráficas. A principal vantagem do Tkinter é a sua simplicidade, sendo ideal para projetos pequenos e médios. Para este projeto, foi utilizado o Tkinter para criar uma interface com abas, onde o usuário pode inserir o conteúdo de diferentes seções do trabalho acadêmico, como **Título**, **Introdução**, **Desenvolvimento**, **Conclusão**, e **Referências**.

As informações inseridas pelo usuário nas diferentes abas são coletadas e, com o auxílio da biblioteca **FPDF**, geradas em um arquivo PDF com formatação adequada.

### FPDF: Geração do PDF

A biblioteca **FPDF** é utilizada para gerar arquivos PDF no Python. Ela permite personalizar o formato do PDF, como as fontes, o tamanho do texto, o alinhamento, entre outros aspectos. Para este projeto, a **FPDF** foi configurada para gerar um documento com as normas da **ABNT**, como o formato de capa, folha de rosto e o estilo das seções de conteúdo. A função `gerar_pdf()` é responsável por coletar os dados inseridos pelo usuário nas abas e criar o documento PDF correspondente.

No código, é possível configurar o tipo e tamanho das fontes, adicionar margens e configurar a estrutura do trabalho, incluindo a capa, a folha de rosto, o sumário e as seções de introdução, desenvolvimento, conclusão e referências.

---

## Conclusão

Com a utilização das bibliotecas **Tkinter** e **FPDF**, foi possível desenvolver um script simples e eficaz para gerar um trabalho acadêmico no formato PDF, seguindo as normas da **ABNT**. A interface gráfica criada com **Tkinter** proporciona uma experiência amigável ao usuário, permitindo-lhe inserir os dados de forma fácil e intuitiva. A **FPDF** cuida da parte da formatação e geração do PDF, garantindo que o documento final esteja no formato adequado.

Esse projeto pode ser uma excelente ferramenta para quem precisa gerar trabalhos acadêmicos seguindo as normas da ABNT de maneira rápida e sem complicações. Além disso, é possível personalizar o código para incluir novas seções ou modificar o formato do PDF conforme as necessidades do usuário.

---

## Referências

1. **Python Software Foundation.** *Python Documentation*. Disponível em: [https://docs.python.org/](https://docs.python.org/). Acesso em: 2 mar. 2025.
2. **Tkinter Documentation**. *Tkinter – Python interface to Tcl/Tk*. Disponível em: [https://docs.python.org/3/library/tkinter.html](https://docs.python.org/3/library/tkinter.html). Acesso em: 2 mar. 2025.
3. **FPDF.** *FPDF for Python Documentation*. Disponível em: [http://www.fpdf.org/](http://www.fpdf.org/). Acesso em: 2 mar. 2025.
4. **TkDocs.** *Tkinter for Python – TkDocs*. Disponível em: [https://tkdocs.com/](https://tkdocs.com/). Acesso em: 2 mar. 2025.
