1. Crea Automation Account
![image](https://github.com/user-attachments/assets/a2a5eb42-5dec-413f-8e04-929b10a21de7)

2. Setta i ruoli della Managed Identity
![image](https://github.com/user-attachments/assets/9eb3309d-bcf5-430a-a387-89a0c53c5f7b)

3. Crea il RunBook
![image](https://github.com/user-attachments/assets/268ca1ce-8b60-4aae-bd16-560823b9efc3)

di seguito il codice
```
Param(
 [string]$resourceGroupName,
 [string]$serverName,
 [string]$databaseName,
 [string]$edition,
 [string]$serviceObjective
)

# Effettua l'accesso con la Managed Identity
# $AzureContext = (Connect-AzAccount -Identity).context
# Write-Output $AzureContext.Subscription

# Set and store context
# $AzureContext = Set-AzContext -SubscriptionName $AzureContext.Subscription -DefaultProfile $AzureContext
 
$Login = Connect-AzAccount -Identity
Write-Output "Connessione tramite managed identity avvenuta con successo"

# Imposta i parametri per il database SQL
# $resourceGroupName = "rg-training-sql"
# $serverName = "demosqlca2"
# $databaseName = "AdventureWorks"
# $edition = "Standard" # o "Standard", "Basic" ecc.
# $serviceObjective = "S0" # Specifica il livello desiderato

Write-Output "AVVIATO Scale up per il database $databaseName"

# Esegui lo scaling del database SQL
Set-AzSqlDatabase -ResourceGroupName $resourceGroupName `
    -ServerName $serverName `
    -DatabaseName $databaseName `
    -Edition $edition `
    -RequestedServiceObjectiveName $serviceObjective

Write-Output "COMPLETATO Scale up per il database $databaseName"
```

Come puoi notare ci sono 4 parametri che permettono di impostare il server, il database e il livello di servizio sul quale agire

4. Imposta gli SCHEDULES a livello di Automation Account e ricordati di attivarli. 
![image](https://github.com/user-attachments/assets/a1052641-fd4f-40c6-995e-594e0f6b7f66)

Quando vai a configurare gli SCHEDULES dovrai anche compilare i parametri richiesti
![image](https://github.com/user-attachments/assets/74757862-f520-422e-a280-c1b434739b1d)
