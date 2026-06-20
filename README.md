>[!CAUTION]
> Sempre usar Script Assinado

>[!TIP]
> Bypass temporário powershell ISE
>````
>Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
````

### Gerar Certificado para Assinar o Script

````
$Cert = New-SelfSignedCertificate -Type CodeSigningCert -Subject "CN=Assinatura de Scripts Corporativos" -KeyLength 3072 -NotAfter (Get-Date).AddYears(5) -FriendlyName "Certificado de Scripts TI"
````

### Exportar Certificado
Exporta e importa nas pastas de confiança
````
$TempPath = "$env:TEMP\temp_cert.cer"
Export-Certificate -Cert $Cert -FilePath $TempPath -Force > $null
Import-Certificate -FilePath $TempPath -CertStoreLocation Cert:\CurrentUser\Root > $null
Import-Certificate -FilePath $TempPath -CertStoreLocation Cert:\CurrentUser\TrustedPublisher > $null
Remove-Item $TempPath -Force
````

### Assinar Script
````
Set-AuthenticodeSignature -FilePath "$env:USERPROFILE\Desktop\script.ps1" -Certificate $Cert
````

### Confiança no Certificado
>[!TIP]
> A chave pública é o arquivo .cert

Configuração do Computador > Políticas > Configurações do Windows > Configurações de Segurança > Políticas de Chave Pública<br>
Fornecedores Confiáveis > Importar<br>
Autoridades de Certificação Raiz Confiáveis

### Atualização Diária
### Bloquear uso do Winget para usuário final
Gerenciamento de Diretiva de Grupo<br>
GPO > Bloqueio-WinGet-Usuarios<br>
Configuração do Usuário > Diretivas > Modelos Administrativos > Componentes do Windows > Instalador de Aplicativo<br> 
Habilitar interfaces de linha de comando do Gerenciador de Pacotes do Windows > Desabilitado<br>

### Distribuir script via GPO
GPO > Instalacao-Scripts-WinGet<br>
Configuração do Computador > Diretivas > Configuração do Windows > Scripts (inicialização/Encerramento) Inicilização > Mostrar Arquivos<br>
Colar Script (dentro do sysvol)<br>
Scripts do PowerShell > Adicionar > Procurar > script.ps1

### Atualização Agendada
Configurações do Computador > Preferências > configurações do Painel de Controle > Tarefas Agendadas<br>
Tarefas Agendadas > Novo > Tarefa Agendada<br>
Aba Geral > Nome: Atualização Automatica WinGet<br>
Conta Usuário > SYSTEM<br>
Opção de Segurança > Executar estando o usuário conectado ou não<br>
Privilégios > Executar com privilégios mais altos<br>
Disparadores > Semanalment ou Mensalmente > Horário<br>
Ações > Novo > Iniciar Um Programa > powershell.exe > -ExecutionPolicy AllSigned -WindowStyle Hidden -File "\\seu-dominio.local\NETLOGON\script.ps1"<br>
Configurações > Executar a tarefa o mais rápido possível após uma perda de inicialização agendada

 >[!NOTE]
> Salvar o script no NETLOGON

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
