# Guia Completo para Rodar o Gerador de Trabalhos Acadêmicos no VSCode

Este guia passo a passo irá orientá-lo sobre como executar o script que gera um trabalho acadêmico em formato PDF, seguindo as normas **ABNT**, usando **Tkinter** para a interface gráfica e **FPDF** para gerar o PDF.

## Pré-requisitos

Antes de seguir com os passos abaixo, verifique se você tem os seguintes itens instalados:

- **Python 3** já instalado.
- **VSCode** configurado com a extensão Python.
- **Biblioteca fpdf** instalada.

Agora, com o ambiente já configurado, siga as etapas abaixo.

## Passo 1: Abrir o Terminal no VSCode

1. Abra o **VSCode**.
2. Navegue até o diretório onde o arquivo **`ABNT.tkinter.py`** está localizado (onde você salvou o código).

### Abrindo o Terminal

Para abrir o terminal no **VSCode**, siga os passos abaixo:

- Vá até o menu **Terminal** no VSCode e clique em **New Terminal** (ou **Novo Terminal**). Isso abrirá um terminal integrado dentro do VSCode.

No terminal, você verá algo como:

```bash
PS C:\Users\marya\OneDrive\Documentos\3_YMC\ABNT,TKINTER>
Passo 2: Navegar para a Pasta do Projeto
Agora que o terminal está aberto, é necessário garantir que você esteja na pasta correta onde o código está armazenado.

Se você não estiver na pasta correta, use o comando cd para navegar até o diretório do projeto. O comando seria semelhante a este:

bash
cd C:\Users\YMC\OneDrive\Documentos\NOME DA PASTA\NOME DA PASTA\NOME DO ARQUIVO.py
Esse comando vai te levar até a pasta onde o arquivo ABNT.tkinter.py está localizado.

Caso precise confirmar onde está, use o comando dir (no Windows) ou ls (no Linux/MacOS) para listar os arquivos e pastas no diretório atual.

Passo 3: Executar o Script
Agora que você está na pasta correta, execute o seguinte comando para rodar o script Python:

bash
python nome do seu arquivo.py
Ou, caso tenha problemas com a versão do Python, tente:

bash
python3 nome do seu arquivo.py
Isso vai abrir a interface gráfica do Tkinter.

Passo 4: Preencher os Campos na Interface Gráfica
A interface gráfica contém 5 abas para você preencher as informações necessárias para o trabalho acadêmico:

Aba 1: Informações Básicas
Título: Digite o título do seu trabalho.

Autor: Digite seu nome.

Instituição: Digite o nome da instituição.

Nome do arquivo: Escolha o nome para o arquivo PDF gerado.

Essas informações são as básicas para iniciar o seu trabalho.

Aba 2: Introdução
Introdução: No campo de texto, insira o conteúdo da introdução do seu trabalho acadêmico. Você pode digitar ou colar o texto desejado.

Aba 3: Desenvolvimento
Desenvolvimento: Insira o conteúdo do desenvolvimento do trabalho. Essa é a seção onde você coloca o corpo principal do seu trabalho.

Aba 4: Conclusão
Conclusão: Escreva ou cole o conteúdo referente à conclusão do seu trabalho.

Aba 5: Referências
Referências: Insira a lista de referências, uma por linha. Essas são as fontes que você usou para compor o trabalho.

Passo 5: Gerar o PDF
Depois de preencher todos os campos das abas:

Clique no botão "Gerar PDF".

O script irá coletar os dados inseridos nas abas e gerar o PDF de acordo com as normas da ABNT.

O PDF será salvo automaticamente com o nome que você inseriu no campo Nome do arquivo.

Passo 6: Verificar o PDF Gerado
O arquivo PDF gerado será salvo na mesma pasta onde o script Python foi executado. Abra o PDF gerado e verifique se o formato está de acordo com o esperado. O PDF gerado deve conter as seguintes seções:

Capa: Com o título, autor e instituição.

Folha de Rosto: Com as informações do trabalho.

Sumário: Uma lista simples das seções.

Introdução, Desenvolvimento, Conclusão e Referências: Com os conteúdos inseridos nas abas.

Passo 7: Personalização (Opcional)
Você pode personalizar o código para se ajustar melhor às suas necessidades:

Modificar fontes e estilos no PDF: A classe PDF usa o FPDF para gerar o documento. A fonte, tamanho e estilo podem ser alterados diretamente no código, no método set_font().

Adicionar novas seções: Se você precisar de mais seções no trabalho, basta adicionar novas abas na interface gráfica ou modificar a função gerar_pdf() para incluir as novas seções.