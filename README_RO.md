# Home lab Active Directory + Splunk pe AWS

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![ro](https://img.shields.io/badge/lang-ro-blue.svg)](README_RO.md)

Un home lab personal care colectează loguri Windows dintr-un domeniu Active Directory mic și le centralizează în Splunk Enterprise. L-am construit pe AWS în septembrie 2025, ca să exersez colectarea de loguri și depanarea din spatele unui SOC.

*🇬🇧 Also available in [English](README.md)*

![Dashboard-ul Windows Ingestion Health în Splunk](screenshots/14-dashboard-main.png)

## Stadiu

Tabelul reflectă ultimul jurnal de laborator, din 19 septembrie 2025.

| Componentă | Stadiu | Dovadă |
|------------|--------|--------|
| Rețea AWS (VPC, subnet public, internet gateway, security group) | ✅ Făcut | [Captură](screenshots/02-route-table.png) |
| Domeniul AD `lab.local`, cu un domain controller și un server membru | ✅ Făcut | [Raport, 16 sept.](docs/journal/2025-09-16.md) |
| Splunk Enterprise pe Ubuntu, cu indexuri separate pe tip de log | ✅ Făcut | [Structura indexurilor](docs/splunk-indexes.md) |
| Splunk Universal Forwarder pe ambele mașini Windows | ✅ Făcut | [Rezumat, 19 sept.](docs/journal/2025-09-19.md) |
| Dashboard-ul „Windows Ingestion Health” | ✅ Făcut | [Codul XML](splunk/dashboards/windows_ingestion_health.xml) |
| Sysmon | ⏳ Planificat: indexul `sysmon` există, dar instalarea Sysmon nu este consemnată | [Raport, 18 sept.](docs/journal/2025-09-18.md) |
| Shuffle (SOAR) și playbook-uri de răspuns | ⏳ Planificat | [Raport, 18 sept.](docs/journal/2025-09-18.md) |
| Reguli de detecție, alerte și simulări de atac | ⏳ Planificat | – |

Infrastructura a fost construită manual, din consola AWS. Repo-ul conține documentație, configurații Splunk și capturi alese, nu cod de instalare. Instanțele au fost șterse între timp.

## Arhitectură

```mermaid
graph LR
    DC[Win-DC01<br/>Domain Controller + DNS] -->|Universal Forwarder| S[Splunk Enterprise<br/>Ubuntu, port 9997]
    WT[Win-Test<br/>Membru în domeniu] -->|Universal Forwarder| S
    WT <-->|Kerberos, LDAP, SMB, RPC| DC
    S --> D[Dashboard Ingestion Health]
    S -.->|planificat| A[Alerte]
    A -.->|planificat| SH[Shuffle SOAR]
```

| Componentă | Detalii |
|------------|---------|
| VPC / subnet | `10.0.0.0/16` / `10.0.1.0/24` (public), regiunea Londra (`eu-west-2`) |
| Win-DC01 | Domain controller și DNS pentru `lab.local`, `10.0.1.86` |
| Win-Test | Windows Server 2022, membru în domeniu, cu rol de stație de lucru |
| Server Splunk | Ubuntu 22.04 cu Splunk Enterprise, `10.0.1.136` |
| Security group | `Lab-SG`, comun tuturor instanțelor |

### Surse de loguri și indexuri

| Log Windows | Index Splunk | Mașină |
|-------------|--------------|--------|
| Security | `wineventlog_security` | Ambele |
| System | `wineventlog_system` | Ambele |
| Application | `wineventlog_application` | Ambele |
| DNS Server | `wineventlog_dns` | Win-DC01 |
| Directory Service | `wineventlog_directory` | Win-DC01 |
| Sysmon | `sysmon` (rezervat) | – |

Configurația forwarderului pe Win-Test, din `Splunk_TA_windows/local/inputs.conf` (ambele mașini: [`splunk/inputs`](splunk/inputs)):

```ini
[WinEventLog://Security]
disabled = 0
index = wineventlog_security
start_from = oldest
renderXml = true

[WinEventLog://System]
disabled = 0
index = wineventlog_system
start_from = oldest

[WinEventLog://Application]
disabled = 0
index = wineventlog_application
start_from = oldest
```

## Probleme rezolvate

| Problemă | Cauză | Soluție |
|----------|-------|---------|
| Evenimentele de pe Win-Test nu ajungeau în indexurile corecte | `etc/system/local/inputs.conf` suprascria setările add-on-ului și forța alt index | Am salvat și am șters fișierul, apoi am verificat cu evenimente de test generate cu `eventcreate` |
| „The trust relationship between this workstation and the primary domain failed” (eroarea 1789) | Security group-ul bloca porturi necesare pentru Active Directory, inclusiv RPC dinamic | Am permis traficul în interiorul `Lab-SG`, apoi am reintrodus mașina în domeniu |
| Utilizatorul de domeniu nu se putea conecta prin RDP (`0x2407`) | Politica locală de securitate nu permitea conectarea | Am acordat grupului Remote Desktop Users dreptul *Allow log on through Remote Desktop Services* |
| Forwarderul respingea autentificarea de admin | Credențiale locale defecte | Am șters `passwd` și am recreat utilizatorul cu `user-seed.conf` |
| XML-ul dashboard-ului era invalid | Caracterul `&` neescapat | L-am înlocuit cu `&amp;` |

## Dovezi

| Pas | Captură |
|-----|---------|
| Regulile inițiale din security group | [03](screenshots/03-security-group.png) |
| Intrarea în domeniu eșuează | [06](screenshots/06-domain-join-error.png) |
| Portul SMB blocat, apoi deschis | [07](screenshots/07-smb-port-blocked.png), [08](screenshots/08-smb-port-open.png) |
| Ambele mașini apar în domeniu | [09](screenshots/09-domain-computers.png) |
| Configurația forwarderului, verificată cu `btool` | [12](screenshots/12-inputs-win-dc01.png), [13](screenshots/13-btool-check.png) |
| Panourile dashboard-ului | [14](screenshots/14-dashboard-main.png), [15](screenshots/15-dashboard-details.png) |

[Construcția pas cu pas](docs/build-walkthrough_RO.md) arată tot laboratorul în ordine, cu 37 de capturi.

Am creat contul de test exclusiv pentru acest laborator, folosind o identitate fictivă. Am mascat sau eliminat din materialele publicate ID-urile AWS, numărul contului, adresele IP publice și parolele.

[Fișierul XML al dashboardului](splunk/dashboards/windows_ingestion_health.xml) corespunde versiunii din jurnal și conține patru dintre cele opt panouri vizibile în capturi.

## Limitări cunoscute

- **Acces intern prea larg:** am permis tot traficul între membrii `Lab-SG`, ca să rezolv intrarea în domeniu. Varianta mai bună, notată în jurnale, dar neconsemnată ca aplicată, este să enumăr explicit porturile AD și să restrâng intervalul RPC dinamic.
- **Instalare manuală:** nu există Infrastructure as Code, deci laboratorul nu poate fi refăcut doar din acest repo.
- **Monitorizarea autentificărilor:** [Captura 14](screenshots/14-dashboard-main.png) arată autentificări reușite (4624) pe ambele sisteme Windows. Interogarea graficului include și autentificările eșuate (4625), dar în intervalul afișat se vede doar seria Success. Nu am implementat sau testat o regulă de alertare pentru autentificări eșuate repetate.
- **Scară mică:** sunt două mașini Windows și un utilizator de test, cu volume mici de evenimente.

## Pașii următori

- [ ] Instalarea Sysmon pe ambele mașini Windows și trimiterea evenimentelor în indexul `sysmon`
- [ ] Înlocuirea regulii care permite tot traficul cu porturi AD explicite
- [ ] Scrierea și testarea unei prime detecții: autentificări eșuate repetate (Event ID 4625)
- [ ] Conectarea Splunk la Shuffle și un playbook pentru blocarea conturilor, cu aprobare umană
- [ ] Simularea scenariului în laborator și documentarea rezultatului
- [ ] Mutarea configurației în fișiere versionate, apoi descrierea infrastructurii sub formă de cod

## Ce am exersat

- Construirea unei rețele AWS mici și controlul accesului prin security groups
- Configurarea Active Directory: intrarea în domeniu, OU-uri, utilizatori și DNS
- Configurarea indexurilor Splunk, a forwarderelor și a unui dashboard
- Diagnosticarea problemelor cu `Test-NetConnection`, `nltest`, `nslookup` și `btool`
- Ținerea unui jurnal tehnic zilnic

## Structura repo-ului

```text
active-directory-splunk-lab/
├── README.md, README_RO.md   Documentația în engleză și română
├── docs/
│   ├── build-walkthrough_RO.md  Construcția pas cu pas, cu capturi (și în engleză)
│   ├── journal/              Jurnale zilnice de laborator
│   └── splunk-indexes.md     Structura indexurilor
├── splunk/
│   ├── dashboards/           XML-ul dashboard-ului
│   └── inputs/               Configurația forwarderelor, pe mașini
└── screenshots/              15 capturi alese, plus 22 în walkthrough/
```

## Contact

**Dragoș Victor** · [GitHub](https://github.com/Oxigen76) · [LinkedIn](https://www.linkedin.com/in/dragos-n-9430b1274)

Acesta este un proiect de învățare, rulat într-un laborator personal.
