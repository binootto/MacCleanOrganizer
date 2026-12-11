# MacClean Organizer

Organizador de arquivos desktop em Python com interface inspirada no Terminal do macOS (`customtkinter`). O aplicativo varre a raiz de uma pasta selecionada, categoriza os arquivos por extensão em subpastas organizadas, resolve conflitos de nomes automaticamente e permite desfazer (`undo`) a última organização realizada.

---

## Funcionalidades

- **Organização por Categorias:** Separa arquivos em `Documentos`, `Imagens`, `Vídeos`, `Áudios`, `Executáveis`, `Compactados`, `Código` e `Outros`.
- **Varredura Segura (Apenas Raiz):** Organiza somente os arquivos soltos na raiz da pasta escolhida, preservando subpastas já existentes.
- **Resolução de Conflitos:** Renomeia arquivos duplicados com sufixos numéricos (ex.: `documento (1).pdf`) sem sobrescrever nada.
- **Reversão (`Undo`):** Desfaz a última operação de organização, devolvendo os arquivos aos locais originais e removendo pastas vazias.
- **Interface Estilo Terminal:** Suporte a botões rápidos (`$ select`, `$ run`, `$ undo`, `$ clear`) e comandos digitados diretamente no console da aplicação.

---

## Guia Completo: Do Zero ao Executável no Windows

Se você está configurando o ambiente no Windows pela primeira vez (ou quer um roteiro de referência para o futuro), siga estas etapas na ordem.

### 1. Instalar o Python no Windows e evitar o redirecionamento da Microsoft Store

No Windows, digitar `python` sem o Python nativo instalado pode abrir a Microsoft Store (`Python was not found...`).

1. Verifique se o lançador `py` já existe no PowerShell:
   ```powershell
   py --version
   ```
2. Se precisar instalar o Python para Windows, rode via `winget` no PowerShell (ou baixe o instalador oficial em `python.org` marcando **Add python.exe to PATH**):
   ```powershell
   winget install Python.Python.3.12
   ```
3. Caso o comando `python` continue abrindo a Microsoft Store, abra **Configurações > Aplicativos > Configurações avançadas de aplicativos > Aliases de execução de aplicativos** e **desative** os atalhos de `python.exe` e `python3.exe`.
4. Feche e reabra o PowerShell e confirme a instalação:
   ```powershell
   python --version
   ```

### 2. Colocar o projeto em uma pasta do Windows com permissão de escrita

Evite rodar `python -m venv` diretamente dentro de pastas protegidas ou de caminhos de rede do WSL (`\\wsl.localhost\...`), pois isso pode causar erro de **Acesso negado**.

1. Copie ou extraia a pasta do projeto para uma pasta nativa do seu usuário no Windows, por exemplo:
   - Na Área de Trabalho: `C:\Users\<SeuUsuario>\Desktop\MacCleanOrganizer`
   - Ou se os arquivos estiverem no WSL, copie do terminal Linux para a Área de Trabalho do Windows:
     ```bash
     cp -r ~/caminho/do/MacCleanOrganizer /mnt/c/Users/<SeuUsuario>/Desktop/MacCleanOrganizer
     ```
2. Abra o **PowerShell** diretamente nessa pasta:
   - Abra a pasta no **Explorador de Arquivos**, clique na barra de endereço (`Alt + D`), digite `powershell` e pressione `Enter`.

### 3. Criar o ambiente virtual do Windows (`.venv-win`)

Crie um ambiente virtual dedicado ao Windows para não misturar com o ambiente do Linux/WSL:

```powershell
python -m venv .venv-win
```

### 4. Instalar dependências e rodar o aplicativo (sem alterar ExecutionPolicy)

Se o PowerShell bloquear o `Activate.ps1` com `PSSecurityException`, você **não precisa** alterar a política global do sistema: basta chamar os executáveis de dentro de `.\.venv-win\Scripts\` diretamente.

1. Instale o `customtkinter` e o `pyinstaller` dentro do `.venv-win`:
   ```powershell
   .\.venv-win\Scripts\pip.exe install customtkinter==5.2.2 pyinstaller
   ```
2. Rode o aplicativo para testar:
   ```powershell
   .\.venv-win\Scripts\python.exe -m src.main
   ```

> **Alternativas para ativar o ambiente virtual:**
> - **No Prompt de Comando (`cmd`):** `.\.venv-win\Scripts\activate.bat`
> - **Liberar scripts no PowerShell apenas para o usuário atual:**
>   ```powershell
>   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
>   .\.venv-win\Scripts\Activate.ps1
>   ```
>   *(Para reverter depois: `Set-ExecutionPolicy -ExecutionPolicy Undefined -Scope CurrentUser`.)*

### 5. Compilar o executável (`MacCleanOrganizer.exe`) com PyInstaller

Para evitar que builds antigos ou de outro ambiente gerem o erro `No module named 'customtkinter'`, limpe `build` e `dist` e execute o `PyInstaller` como módulo do próprio `.venv-win`:

```powershell
Remove-Item -Recurse -Force build, dist -ErrorAction SilentlyContinue
.\.venv-win\Scripts\python.exe -m PyInstaller --noconsole --onefile --clean --name "MacCleanOrganizer" --icon "assets\app_icon.ico" --collect-all customtkinter src\main.py
```

- Se o arquivo `assets\app_icon.ico` não existir na pasta, remova `--icon "assets\app_icon.ico"` do comando.
- O executável final será gerado em `dist\MacCleanOrganizer.exe` e roda em máquinas **Windows (64-bit)** sem exigir Python instalado.

### 6. Gerar hash SHA-256 e publicar no GitHub

Antes de enviar o código ao GitHub, garanta que pastas locais (`build/`, `dist/`, `.venv-win/`, `__pycache__/`, `*.spec`) estejam no `.gitignore`.

1. Gere o hash `SHA-256` do executável no PowerShell para anexar na release (ajudando quem baixa a verificar a integridade do arquivo):
   ```powershell
   Get-FileHash .\dist\MacCleanOrganizer.exe -Algorithm SHA256
   ```
2. Envie o código-fonte para o repositório no GitHub e, em seguida, crie uma **Release** na aba **Releases** do repositório anexando o arquivo `dist\MacCleanOrganizer.exe` e o hash `SHA-256` gerado.

---

## (Opcional) Gerar Instalador (`Setup.exe`) com Inno Setup

Se quiser distribuir um instalador tradicional com atalhos no Menu Iniciar e na Área de Trabalho:

1. Gere primeiro o `dist\MacCleanOrganizer.exe` seguindo a Etapa 5.
2. Instale e abra o **Inno Setup Compiler** no Windows.
3. Configure um novo script apontando para `dist\MacCleanOrganizer.exe` (ou abra seu script `.iss`, se houver) e compile em **Build > Compile** (`Ctrl + F9`).

---

## Estrutura do Projeto

```text
MacCleanOrganizer/
├── assets/
│   └── app_icon.ico       # Ícone da aplicação no Windows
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

Executáveis compilados localmente com PyInstaller sem certificado de assinatura digital comercial podem disparar o **Windows Defender SmartScreen** na primeira execução em outro PC. Para prosseguir, clique em **Mais informações** e em seguida em **Executar assim mesmo**.