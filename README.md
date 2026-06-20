### Bloquear uso do Winget para usuário final
Gerenciamento de Diretiva de Grupo
GPO > Bloqueio-WinGet-Usuarios
Configuração do Usuário > Diretivas > Modelos Administrativos > Componentes do Windows > Instalador de Aplicativo
Habilitar interfaces de linha de comando do Gerenciador de Pacotes do Windows > Desabilitado

### Distribuir script via GPO
GPO > Instalacao-Scripts-WinGet
Configuração do Computador > Diretivas > Configuração do Windows > Scripts (inicialização/Encerramento)
Inicilização > Mostrar Arquivos
Colar Script (dentro do sysvol)
Scripts do PowerShell > Adiconal > Procurar > winget-audit.ps1
