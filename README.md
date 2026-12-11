<div align="center">

  <h1>MacClean Organizer</h1>

  <p>
    <strong>Organizador de arquivos desktop em Python com interface minimalista estilo Terminal macOS</strong>
  </p>

  <p>
    <a href="https://www.python.org/">
      <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
    </a>
    <a href="https://github.com/TomSchimansky/CustomTkinter">
      <img src="https://img.shields.io/badge/UI-CustomTkinter%205.2.2-1F6AA5?style=for-the-badge&logo=python&logoColor=white" alt="CustomTkinter" />
    </a>
    <a href="https://www.microsoft.com/windows">
      <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 64-bit" />
    </a>
    <a href="https://pyinstaller.org/">
      <img src="https://img.shields.io/badge/Build-PyInstaller%20EXE-EAB308?style=for-the-badge&logo=pyinstaller&logoColor=black" alt="PyInstaller" />
    </a>
  </p>

  <p>
    <img src="https://skillicons.dev/icons?i=python,windows,powershell,git,github" alt="Tecnologias utilizadas" />
  </p>

  <p>
    <a href="#sobre-o-projeto">Sobre</a> •
    <a href="#funcionalidades">Funcionalidades</a> •
    <a href="#guia-completo-do-zero-ao-executável-no-windows">Guia de Instalação & Build</a> •
    <a href="#estrutura-do-projeto">Estrutura</a> •
    <a href="#aviso-de-segurança-windows-smartscreen">Segurança</a>
  </p>

  <br />

  <img src="images/image.png" alt="Banner do MacClean Organizer" width="760" />

</div>

---

## Sobre o Projeto

O **MacClean Organizer** varre a raiz de uma pasta selecionada, categoriza automaticamente os arquivos por extensão em subpastas organizadas, resolve conflitos de nomes sem sobrescrever nada e permite desfazer (`undo`) a última organização realizada — tudo dentro de uma interface escura minimalista estilo terminal.

### Funcionalidades

| Recurso | Descrição |
| ----- | ----- |
| **Categorização Inteligente** | Separa arquivos em `Documentos`, `Imagens`, `Vídeos`, `Áudios`, `Executáveis`, `Compactados`, `Código` e `Outros`. |
| **Varredura Segura (Apenas Raiz)** | Organiza somente os arquivos soltos na raiz da pasta escolhida, mantendo subpastas intactas. |
| **Resolução de Conflitos** | Renomeia arquivos duplicados com sufixos numéricos (ex.: `relatorio (1).pdf`). |
| **Reversão (`$ undo`)** | Desfaz a última operação de organização, devolvendo os arquivos aos locais originais e removendo pastas vazias. |
| **Console Interativo** | Suporte a botões rápidos (`$ select`, `$ run`, `$ undo`, `$ clear`) e comandos digitados direto no terminal do app. |

---

## Guia Completo: Do Zero ao Executável no Windows

Este roteiro reúne todo o passo a passo prático para configurar o ambiente no Windows, rodar a partir do código-fonte e gerar o executável standalone (`MacCleanOrganizer.exe`).

### 1. Instalar o Python no Windows (e desativar atalho da Microsoft Store)

No Windows, digitar `python` sem o interpretador nativo instalado pode abrir a Microsoft Store (`Python was not found...`).

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;"># 1. Verifique se o lançador py já está disponível no sistema:</span>
<span style="color: #8b949e;">PS C:\&gt;</span> <span style="color: #22c55e;">py --version</span>

<span style="color: #8b949e;"># 2. Caso não esteja instalado, instale o Python via winget:</span>
<span style="color: #8b949e;">PS C:\&gt;</span> <span style="color: #22c55e;">winget install Python.Python.3.12</span></code></pre>

> **Dica:** Se o comando `python` continuar abrindo a Microsoft Store, vá em **Configurações > Aplicativos > Configurações avançadas de aplicativos > Aliases de execução de aplicativos** e **desative** os interruptores de `python.exe` e `python3.exe`.

Feche e reabra o PowerShell para confirmar:

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;">PS C:\&gt;</span> <span style="color: #22c55e;">python --version</span>
<span style="color: #c9d1d9;">Python 3.12.x</span></code></pre>

### 2. Preparar o Projeto em uma Pasta Nativa do Windows

Evite rodar `python -m venv` diretamente dentro de caminhos de rede do WSL (`\\wsl.localhost\...`) ou pastas protegidas, pois isso pode gerar erro de **Acesso negado**.

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;"># Se os arquivos estiverem no WSL, copie para a Área de Trabalho do Windows:</span>
<span style="color: #8b949e;">cripton@ubuntu:~$</span> <span style="color: #22c55e;">cp -r ~/MacCleanOrganizer /mnt/c/Users/&lt;SeuUsuario&gt;/Desktop/MacCleanOrganizer</span></code></pre>

Abra a pasta no **Explorador de Arquivos**, clique na barra de endereço (`Alt + D`), digite `powershell` e pressione `Enter`.

### 3. Criar o Ambiente Virtual (`.venv-win`)

Crie um ambiente virtual exclusivo para o Windows para isolar as dependências:

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;">PS C:\Users\&lt;SeuUsuario&gt;\Desktop\MacCleanOrganizer&gt;</span> <span style="color: #22c55e;">python -m venv .venv-win</span></code></pre>

### 4. Instalar Dependências e Rodar o App

Se o PowerShell bloquear o `Activate.ps1` com `PSSecurityException`, **não é necessário alterar a política de segurança global**: basta invocar os binários de dentro de `.\.venv-win\Scripts\` diretamente.

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;"># Instalar CustomTkinter e PyInstaller dentro do ambiente virtual:</span>
<span style="color: #8b949e;">PS ...\MacCleanOrganizer&gt;</span> <span style="color: #22c55e;">.\.venv-win\Scripts\pip.exe install customtkinter==5.2.2 pyinstaller</span>

<span style="color: #8b949e;"># Iniciar a interface do MacClean Organizer:</span>
<span style="color: #8b949e;">PS ...\MacCleanOrganizer&gt;</span> <span style="color: #22c55e;">.\.venv-win\Scripts\python.exe -m src.main</span></code></pre>

> **Alternativas para ativar o ambiente virtual:**
>
> * **No Prompt de Comando (`cmd`):** `.\.venv-win\Scripts\activate.bat`
> * **Liberar scripts no PowerShell apenas para o usuário atual:**
>   `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
>   *(Para reverter depois: `Set-ExecutionPolicy -ExecutionPolicy Undefined -Scope CurrentUser`.)*

### 5. Compilar o Executável (`MacCleanOrganizer.exe`)

Para garantir um build limpo e evitar erros de módulo ausente (`No module named 'customtkinter'`), remova pastas de compilação anteriores e execute o `PyInstaller` como módulo do próprio `.venv-win`:

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;"># 1. Limpar compilações anteriores:</span>
<span style="color: #8b949e;">PS ...\MacCleanOrganizer&gt;</span> <span style="color: #22c55e;">Remove-Item -Recurse -Force build, dist -ErrorAction SilentlyContinue</span>

<span style="color: #8b949e;"># 2. Gerar o executável único sem janela de console:</span>
<span style="color: #8b949e;">PS ...\MacCleanOrganizer&gt;</span> <span style="color: #22c55e;">.\.venv-win\Scripts\python.exe -m PyInstaller --noconsole --onefile --clean --name "MacCleanOrganizer" --icon "assets\app_icon.ico" --collect-all customtkinter src\main.py</span></code></pre>

* Caso não utilize ícone personalizado, remova `--icon "assets\app_icon.ico"` do comando.
* O arquivo final estará pronto em **`dist\MacCleanOrganizer.exe`** e roda em computadores **Windows (64-bit)** sem necessidade de Python instalado.

### 6. Gerar Hash SHA-256 e Publicar no GitHub

Antes de subir o projeto, garanta que pastas locais (`build/`, `dist/`, `.venv-win/`, `__pycache__/`, `*.spec`) estejam listadas no `.gitignore`.

<pre style="background-color: #0d1117; padding: 14px; border-radius: 8px; overflow-x: auto;"><code><span style="color: #8b949e;"># Gerar o hash SHA-256 para publicar na descrição da GitHub Release:</span>
<span style="color: #8b949e;">PS ...\MacCleanOrganizer&gt;</span> <span style="color: #22c55e;">Get-FileHash .\dist\MacCleanOrganizer.exe -Algorithm SHA256</span></code></pre>

1. Envie o código-fonte para o repositório no GitHub.
2. Acesse a aba **Releases** do repositório, crie uma nova release e anexe o `dist\MacCleanOrganizer.exe` junto com o hash `SHA-256` gerado.

---

## (Opcional) Gerar Instalador (`Setup.exe`) com Inno Setup

Para criar um assistente de instalação tradicional com atalhos no Menu Iniciar e na Área de Trabalho:

1. Gere primeiro o `dist\MacCleanOrganizer.exe` (Etapa 5).
2. Abra o **Inno Setup Compiler** no Windows.
3. Aponte o assistente (ou seu script `.iss`) para `dist\MacCleanOrganizer.exe` e compile em **Build > Compile** (`Ctrl + F9`).

---

## Estrutura do Projeto

```text
MacCleanOrganizer/
├── assets/
│   └── app_icon.ico       # Ícone da aplicação no Windows
├── images/
│   └── image.png          # Banner do projeto exibido no README
├── src/
│   ├── __init__.py
│   ├── config.py          # Mapeamento de extensões e categorias
│   ├── main.py            # Ponto de entrada da aplicação
│   ├── organizer.py       # Lógica de movimentação, conflitos e undo
│   └── ui.py              # Interface gráfica em CustomTkinter
├── requirements.txt       # Dependências do projeto
└── README.md              # Documentação e guia de build
```

---

## Aviso de Segurança (Windows SmartScreen)

Executáveis compilados localmente com PyInstaller sem certificado de assinatura digital comercial podem exibir o aviso do **Windows Defender SmartScreen** na primeira execução em outra máquina. Para abrir normalmente, clique em **Mais informações** e selecione **Executar assim mesmo**.