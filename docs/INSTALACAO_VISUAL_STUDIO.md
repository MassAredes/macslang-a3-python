# Instalação do compilador C/C++ no Windows

Este projeto precisa do **MSVC** da Microsoft para executar o `cl.exe`. O `cl.exe` não deve ser instalado isoladamente: ele vem com o Visual Studio ou os Build Tools do Visual Studio.

## 1. Instalar o Visual Studio ou os Build Tools

1. Abra o **Visual Studio Installer**.
2. Se não estiver instalado, instale o **Visual Studio Build Tools 2022** ou o Visual Studio 2022.
3. Selecione o workload **Desktop development with C++**.
4. Confirme os componentes:
   - MSVC v143 para ferramentas C++ x86/x64;
   - Windows 10 SDK ou Windows 11 SDK;
   - ferramentas de compilação C++.
5. Em **Local da instalação**, escolha o disco desejado.
6. Conclua a instalação e reinicie o terminal.

O projeto pode ser guardado em `D:\`, mesmo que o Visual Studio tenha sido instalado em `C:\`. Também é possível instalar o Visual Studio em `D:\` e deixar o projeto no mesmo disco ou em outro.

## 2. Escolher o terminal certo

Procure no Menu Iniciar:

```text
x86 Native Tools Command Prompt for VS 2022
```

Para uma instalação do Visual Studio 2019, procure:

```text
x86 Native Tools Command Prompt for VS 2019
```

Abra o terminal correspondente à versão instalada.

## 3. Confirmar o cl.exe

No terminal aberto, execute:

```bat
where cl
cl
```

Se `where cl` mostrar um caminho terminado em `cl.exe`, o ambiente está correto.

Exemplo de caminho encontrado em máquinas com Build Tools 2019:

```text
C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Tools\MSVC\...\bin\Hostx86\x86\cl.exe
```

Se `where cl` não encontrar nada:

- confirme que o workload C++ foi instalado;
- confirme que o componente MSVC foi instalado;
- abra novamente o atalho do terminal x86;
- reinicie o computador caso o atalho tenha sido criado depois da instalação.

## 4. Instalação no disco D:

Se o Visual Studio Installer mostrar como destino `D:\VisualStudio`, o script `vcvars32.bat` provavelmente ficará em uma pasta parecida com:

```text
D:\VisualStudio\VC\Auxiliary\Build\vcvars32.bat
```

Em um Prompt de Comando comum:

```bat
call "D:\VisualStudio\VC\Auxiliary\Build\vcvars32.bat"
where cl
```

Use o caminho mostrado na opção **Local da instalação** do Visual Studio Installer. O caminho real pode ter uma pasta de edição ou produto diferente.

Não copie somente `cl.exe` para `D:\`. O compilador depende de cabeçalhos, bibliotecas, DLLs e arquivos do SDK.

## 5. Entrar no projeto

No Prompt de Comando:

```bat
cd /d "D:\Trabalho Compiladores\macslang-a3-c"
compilar.bat
powershell.exe -NoProfile -ExecutionPolicy Bypass -File testes\testar.ps1
```

No PowerShell aberto dentro do ambiente x86:

```powershell
Set-Location "D:\Trabalho Compiladores\macslang-a3-c"
.\compilar.bat
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\testes\testar.ps1"
```

Não use `cd /d` dentro do PowerShell. O comando equivalente é `Set-Location`.

## 6. Instalar no C: ou D:

Ambos são válidos:

- `C:\Program Files...`: instalação mais comum;
- `D:\VisualStudio`: útil quando o disco `C:` tem pouco espaço.

Após instalar no `D:\`, não é necessário mover a pasta `macslang-a3-c`. A única exigência é iniciar uma sessão com o ambiente x86 ativo.
