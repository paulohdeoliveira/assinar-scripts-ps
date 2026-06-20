### Bloquear uso do Winget para usuário final
Gerenciamento de Diretiva de Grupo<br>
GPO > Bloqueio-WinGet-Usuarios<br>
Configuração do Usuário > Diretivas > Modelos Administrativos > Componentes do Windows > Instalador de Aplicativo<br> 
Habilitar interfaces de linha de comando do Gerenciador de Pacotes do Windows > Desabilitado<br>

### Distribuir script via GPO
GPO > Instalacao-Scripts-WinGet<br>
Configuração do Computador > Diretivas > Configuração do Windows > Scripts (inicialização/Encerramento) Inicilização > Mostrar Arquivos<br>
Colar Script (dentro do sysvol)<br>
Scripts do PowerShell > Adicionar > Procurar > winget-audit.ps1

### Bloquear atualização de software específico
````
winget list
````

````
winget pin add --id Oracle.JavaRuntimeEnvironment --blocking
````

### Ver Softwares Ignorados
````
winget pin list
````

Liberar software
````
winget pin remove --id Nome.Do.ID
````
