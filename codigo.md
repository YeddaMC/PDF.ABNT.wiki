from tkinter import Tk, Label, Entry, Text, Button, Frame, END
from tkinter import ttk  # Importar ttk para usar o Notebook
from fpdf import FPDF  # Importar FPDF para gerar o PDF

# Função para gerar o PDF
def gerar_pdf():
    # Coletar dados dos campos preenchidos pelo usuário
    dados = {
        'titulo': entrada_titulo.get(),  # Título do trabalho
        'autor': entrada_autor.get(),  # Autor do trabalho
        'instituicao': entrada_instituicao.get(),  # Instituição do autor
        'introducao': texto_introducao.get("1.0", END).strip(),  # Introdução
        'desenvolvimento': texto_desenvolvimento.get("1.0", END).strip(),  # Desenvolvimento
        'conclusao': texto_conclusao.get("1.0", END).strip(),  # Conclusão
        'referencias': texto_referencias.get("1.0", END).strip().split('\n'),  # Referências separadas por linha
        'nome_arquivo': entrada_nome_arquivo.get()  # Nome do arquivo para salvar o PDF
    }

    # Criar a instância do PDF
    pdf = PDF()
    pdf.set_auto_page_break(auto=True, margin=15)  # Habilitar quebra de página automática

    # Capa do PDF
    pdf.add_page()  # Adiciona uma página ao PDF
    pdf.set_font('Arial', 'B', 16)  # Define a fonte para o título (negrito e tamanho 16)
    pdf.cell(0, 10, dados['titulo'], 0, 1, 'C')  # Coloca o título no centro da página
    pdf.ln(10)  # Adiciona uma linha em branco
    pdf.set_font('Arial', '', 12)  # Define a fonte para autor e instituição (normal e tamanho 12)
    pdf.cell(0, 10, f"Autor: {dados['autor']}", 0, 1, 'C')  # Coloca o nome do autor no centro
    pdf.cell(0, 10, f"Instituição: {dados['instituicao']}", 0, 1, 'C')  # Coloca a instituição no centro

    # Folha de Rosto
    pdf.add_page()  # Adiciona uma nova página
    pdf.chapter_title("Folha de Rosto")  # Adiciona o título da folha de rosto
    pdf.chapter_body(f"Título: {dados['titulo']}\nAutor: {dados['autor']}\nInstituição: {dados['instituicao']}")  # Adiciona o corpo da folha de rosto

    # Sumário
    pdf.add_page()  # Adiciona uma nova página
    pdf.chapter_title("Sumário")  # Adiciona o título do sumário
    pdf.chapter_body("1. Introdução\n2. Desenvolvimento\n3. Conclusão\n4. Referências")  # Adiciona o conteúdo do sumário

    # Seções do conteúdo do trabalho
    pdf.add_section("1. Introdução", dados['introducao'])  # Adiciona a introdução
    pdf.add_section("2. Desenvolvimento", dados['desenvolvimento'])  # Adiciona o desenvolvimento
    pdf.add_section("3. Conclusão", dados['conclusao'])  # Adiciona a conclusão

    # Referências
    pdf.add_page()  # Adiciona uma nova página para as referências
    pdf.chapter_title("4. Referências")  # Título para a seção de referências
    for ref in dados['referencias']:  # Para cada referência, adicione no PDF
        pdf.chapter_body(ref.strip())  # Adiciona a referência no formato de texto

    # Salvar o PDF gerado
    nome_arquivo = f"{dados['nome_arquivo']}.pdf"  # Nome do arquivo para salvar o PDF
    pdf.output(nome_arquivo)  # Gera o arquivo PDF
    print(f"PDF gerado com sucesso: {nome_arquivo}")  # Exibe mensagem no terminal

# Classe PDF (herda de FPDF)
class PDF(FPDF):
    # Método para cabeçalho do PDF
    def header(self):
        self.set_font('Arial', 'B', 12)  # Define a fonte para o cabeçalho
        self.cell(0, 10, 'Trabalho Acadêmico', 0, 1, 'C')  # Adiciona o título 'Trabalho Acadêmico' no centro
        self.ln(10)  # Adiciona uma linha em branco após o título

    # Método para rodapé do PDF
    def footer(self):
        self.set_y(-15)  # Posiciona o rodapé a 15mm do fundo da página
        self.set_font('Arial', 'I', 8)  # Define a fonte para o rodapé (itálico e tamanho 8)
        self.cell(0, 10, f'Página {self.page_no()}', 0, 0, 'C')  # Exibe o número da página no centro

    # Método para adicionar o título de um capítulo
    def chapter_title(self, title):
        self.set_font('Arial', 'B', 12)  # Define a fonte do título do capítulo (negrito e tamanho 12)
        self.cell(0, 10, title, 0, 1, 'L')  # Adiciona o título do capítulo alinhado à esquerda
        self.ln(10)  # Adiciona uma linha em branco após o título

    # Método para adicionar o corpo de um capítulo
    def chapter_body(self, body):
        self.set_font('Arial', '', 12)  # Define a fonte do corpo do capítulo (normal e tamanho 12)
        self.multi_cell(0, 10, body)  # Adiciona o corpo do capítulo com múltiplas linhas
        self.ln()  # Adiciona uma linha em branco após o conteúdo

    # Método para adicionar uma nova seção ao PDF
    def add_section(self, title, content):
        self.add_page()  # Adiciona uma nova página
        self.chapter_title(title)  # Adiciona o título da seção
        self.chapter_body(content)  # Adiciona o conteúdo da seção

# Interface gráfica com tkinter
janela = Tk()  # Cria a janela principal
janela.title("Gerador de Trabalhos Acadêmicos")  # Define o título da janela
janela.geometry("800x600")  # Define o tamanho da janela
janela.configure(bg="#0047AB")  # Define a cor de fundo da janela (azul cobalto)

# Criar um Notebook (abas)
abas = ttk.Notebook(janela)  # Cria o widget Notebook para abas
abas.pack(fill="both", expand=True)  # Adiciona o Notebook na janela

# Aba 1: Informações Básicas
aba1 = Frame(abas, bg="#0047AB")  # Cria a primeira aba (Informações Básicas)
abas.add(aba1, text="Informações Básicas")  # Adiciona a aba ao Notebook

# Adiciona os campos de entrada na aba de Informações Básicas
Label(aba1, text="Título:", bg="#0047AB", fg="white").grid(row=0, column=0, sticky="w", pady=5)  # Rótulo para Título
entrada_titulo = Entry(aba1, width=50)  # Campo de entrada para Título
entrada_titulo.grid(row=0, column=1, pady=5)  # Posiciona o campo de entrada

Label(aba1, text="Autor:", bg="#0047AB", fg="white").grid(row=1, column=0, sticky="w", pady=5)  # Rótulo para Autor
entrada_autor = Entry(aba1, width=50)  # Campo de entrada para Autor
entrada_autor.grid(row=1, column=1, pady=5)  # Posiciona o campo de entrada

Label(aba1, text="Instituição:", bg="#0047AB", fg="white").grid(row=2, column=0, sticky="w", pady=5)  # Rótulo para Instituição
entrada_instituicao = Entry(aba1, width=50)  # Campo de entrada para Instituição
entrada_instituicao.grid(row=2, column=1, pady=5)  # Posiciona o campo de entrada

Label(aba1, text="Nome do arquivo:", bg="#0047AB", fg="white").grid(row=3, column=0, sticky="w", pady=5)  # Rótulo para Nome do Arquivo
entrada_nome_arquivo = Entry(aba1, width=50)  # Campo de entrada para Nome do Arquivo
entrada_nome_arquivo.grid(row=3, column=1, pady=5)  # Posiciona o campo de entrada

# Aba 2: Introdução
aba2 = Frame(abas, bg="#0047AB")  # Cria a aba de Introdução
abas.add(aba2, text="Introdução")  # Adiciona a aba ao Notebook

# Adiciona os campos na aba de Introdução
Label(aba2, text="Introdução:", bg="#0047AB", fg="white").pack(pady=5)  # Rótulo para Introdução
texto_introducao = Text(aba2, width=80, height=10)  # Área de texto para Introdução
texto_introducao.pack(pady=5)  # Posiciona a área de texto

# Aba 3: Desenvolvimento
aba3 = Frame(abas, bg="#0047AB")  # Cria a aba de Desenvolvimento
abas.add(aba3, text="Desenvolvimento")  # Adiciona a aba ao Notebook

# Adiciona os campos na aba de Desenvolvimento
Label(aba3, text="Desenvolvimento:", bg="#0047AB", fg="white").pack(pady=5)  # Rótulo para Desenvolvimento
texto_desenvolvimento = Text(aba3, width=80, height=15)  # Área de texto para Desenvolvimento
texto_desenvolvimento.pack(pady=5)  # Posiciona a área de texto

# Aba 4: Conclusão
aba4 = Frame(abas, bg="#0047AB")  # Cria a aba de Conclusão
abas.add(aba4, text="Conclusão")  # Adiciona a aba ao Notebook

# Adiciona os campos na aba de Conclusão
Label(aba4, text="Conclusão:", bg="#0047AB", fg="white").pack(pady=5)  # Rótulo para Conclusão
texto_conclusao = Text(aba4, width=80, height=10)  # Área de texto para Conclusão
texto_conclusao.pack(pady=5)  # Posiciona a área de texto

# Aba 5: Referências
aba5 = Frame(abas, bg="#0047AB")  # Cria a aba de Referências
abas.add(aba5, text="Referências")  # Adiciona a aba ao Notebook

# Adiciona os campos na aba de Referências
Label(aba5, text="Referências (uma por linha):", bg="#0047AB", fg="white").pack(pady=5)  # Rótulo para Referências
texto_referencias = Text(aba5, width=80, height=10)  # Área de texto para Referências
texto_referencias.pack(pady=5)  # Posiciona a área de texto

# Botão para gerar o PDF
Button(janela, text="Gerar PDF", command=gerar_pdf, bg="#1E90FF", fg="white", font=("Arial", 12)).pack(pady=20)  # Botão para gerar o PDF

# Rodar a interface gráfica
janela.mainloop()  # Inicia a interface gráfica e fica aguardando interações
