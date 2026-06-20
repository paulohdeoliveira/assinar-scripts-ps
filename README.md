>[!CAUTION]
> Sempre usar Script Assinado

>[!TIP]
> Bypass temporário powershell ISE
>````
>Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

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
