# 📑 Indexuri Splunk - Structura și Configurare

În cadrul laboratorului **SIEM/SOAR în AWS**, am creat mai multe indexuri dedicate pentru a organiza datele de log colectate din Windows Server și componentele de infrastructură.  

## 🎯 Obiectiv
Separarea logurilor pe tipuri și surse pentru:
- **Claritate în analiză** (știm imediat unde căutăm un eveniment).  
- **Performanță mai bună** (caută doar în indexul relevant).  
- **Aliniere la best practices** (indexuri dedicate per sursă critică).  

---

## 📂 Indexuri create

### 1. `wineventlog_security`
- **Rol**: Păstrează evenimentele de securitate Windows (logon, logoff, privilegii, acces resurse).  
- **Motivație**: Critice pentru scenarii de detecție atacuri (EventCode 4624, 4625, 4672 etc.).  
- **Setări**: Data Type: Events | Max Size: 10GB | Bucket Size: 5GB | Data Integrity Check: Enabled  

### 2. `wineventlog_system`
- **Rol**: Conține logurile de sistem (pornire/oprire servicii, drivere, erori hardware/software).  
- **Motivație**: Ajută la troubleshooting și corelarea cu evenimentele de securitate.  

### 3. `wineventlog_application`
- **Rol**: Păstrează logurile generate de aplicațiile instalate pe Windows.  
- **Motivație**: Monitorizarea aplicațiilor critice și detectarea erorilor software.  

### 4. `wineventlog_dns`
- **Rol**: Loguri generate de serviciul DNS Server (pe Domain Controller).  
- **Motivație**: Critic pentru identificarea abuzurilor DNS și rezoluțiilor suspecte (DNS tunneling, exfiltration).  

### 5. `wineventlog_directory`
- **Rol**: Loguri de la **Directory Service** (Active Directory replication, modificări schema, obiecte).  
- **Motivație**: Oferă vizibilitate în integritatea și sănătatea AD.  

### 6. `sysmon`
- **Rol**: Index rezervat pentru logurile generate de Sysmon (Microsoft Sysinternals).  
- **Motivație**: Sysmon oferă vizibilitate detaliată asupra proceselor, conexiunilor și modificărilor de registry → esențial pentru threat hunting.  

---

## 🏗️ Structură generală în panoul Splunk Indexes
Toate indexurile au fost create cu aceleași **setări standard** pentru consistență:  
- **Data Type**: Events  
- **Home Path / Cold Path / Thawed Path**: default  
- **Data Integrity Check**: Enabled  
- **Max Size of Index**: 10GB  
- **Max Bucket Size**: 5GB  
- **Tsidx Reduction**: Enabled (older than 30 days)  

---

## 📊 Mapping între Surse și Indexuri

| Sursă Windows EventLog      | Index Splunk            |
|-----------------------------|--------------------------|
| WinEventLog:Security        | wineventlog_security     |
| WinEventLog:System          | wineventlog_system       |
| WinEventLog:Application     | wineventlog_application  |
| WinEventLog:DNS Server      | wineventlog_dns          |
| WinEventLog:Directory Service | wineventlog_directory |
| Sysmon (Microsoft Sysinternals) | sysmon              |

---

### Exemple de căutări SPL

Prima căutare afișează evenimente de autentificare eșuată (4625). Pentru a detecta încercări repetate, ar trebui să corelez evenimentele într-un interval de timp și să testez regula. A doua căutare este un exemplu pentru Sysmon. În laborator am rezervat indexul, iar instalarea Sysmon a rămas în plan.

```spl
index=wineventlog_security EventCode=4625
index=sysmon Image="*powershell.exe"
index=wineventlog_dns query="*.malicious.com"
```
