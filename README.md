
# Conversor de Arquivos — Leve e Prático

Este projeto foi criado com um propósito simples e importante: oferecer uma ferramenta de conversão de arquivos, especialmente útil para **professores** e usuários que não querem ou não podem instalar programas pesados.

O conversor é leve, direto ao ponto e funciona por meio da **linha de comando (CMD)**, utilizando o `PyInstaller` para gerar um arquivo executável simples e portátil.

---

## Tipos de arquivos suportados

O programa permite a conversão entre os seguintes formatos:

### Imagens

- `JPEG`
- `PNG`
- `BMP`
- `GIF`

### Documentos

- `DOCX`
- `PDF`

### Planilhas

- `XLSX`
- `CSV`

---

## Como instalar e utilizar

### 1. Extraia o arquivo ZIP

Extraia o arquivo baixado para obter a pasta `Conversor-arquivos-main`.

### 2. Abra o projeto

Abra a pasta do projeto no Visual Studio Code (VS Code).

### 3. Instale o PyInstaller

Com o projeto aberto, acesse o terminal e execute:

```bash
pip install pyinstaller
```

### 4. Gere o arquivo executável (.exe)

Execute o seguinte comando:

```bash
pyinstaller --onefile --paths=. converter.py
```

Após a conclusão, será criada uma pasta chamada `dist/` dentro do projeto, contendo o arquivo executável `converter.exe`.

### 5. Adicione o executável ao PATH do sistema

Para utilizar o conversor diretamente pelo CMD:

1. Acesse as configurações avançadas do sistema.
2. Abra a opção **Variáveis de Ambiente**.
3. Localize a variável `Path` e clique em **Editar**.
4. Clique em **Novo**.
5. Adicione o caminho completo da pasta `dist/`.
6. Salve as alterações.

Exemplo de caminho:

```text
C:\Users\souldiogo\Downloads\Conversor-arquivos-main\dist
```

### 6. Execute o conversor

Abra uma nova janela do Prompt de Comando (CMD) e digite:

```bash
converter
```

---

## Observações

Sempre que for converter um arquivo, informe seu nome juntamente com a extensão original.

Por exemplo:

```text
notas_do_ano.pdf
```

O sistema identificará que o arquivo está no formato PDF e realizará sua conversão para DOCX automaticamente.

### Conversão de arquivos em um pendrive

Caso o arquivo esteja armazenado em um pendrive, o caminho poderá variar de acordo com a letra atribuída ao dispositivo pelo Windows.

**Arquivo localizado diretamente no pendrive:**

```text
D:\Documento.docx
```

**Arquivo localizado dentro de uma pasta no pendrive:**

```text
D:\MeusArquivos\PDFs\relatorio.pdf
```

---

## 👨‍💻 Autor
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/souldiogo">
        <img src="https://github.com/souldiogo.png" width="100" height="100" style="border-radius:50%" alt="Foto de souldiogo"/>
      </a>
    </td>
    <td>
      <b>souldiogo</b><br/>
      <a href="https://github.com/souldiogo">
        <img src="https://img.shields.io/badge/GitHub-souldiogo-181717?style=flat&logo=github" alt="GitHub"/>
      </a>
    </td>
  </tr>
</table>
