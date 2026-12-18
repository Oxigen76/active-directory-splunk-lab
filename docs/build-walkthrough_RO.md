# Construcția laboratorului, pas cu pas

[![en](https://img.shields.io/badge/lang-en-red.svg)](build-walkthrough.md)
[![ro](https://img.shields.io/badge/lang-ro-blue.svg)](build-walkthrough_RO.md)

Pagina urmează laboratorul în ordinea în care l-am construit, între 14 și 19 septembrie 2025, cu o captură pentru fiecare pas. Fiecare explicație spune doar ce se vede în captură. Rezumatul este în [README](../README_RO.md), iar detaliile fiecărei zile sunt în [jurnale](journal).

Am făcut aproximativ 130 de capturi în timpul construcției. Pagina folosește 37 dintre ele. Am lăsat deoparte capturile în care apăreau parole sau o cheie privată și pe cele care repetau doar ecrane de instalare. În rest, am acoperit ID-urile resurselor AWS, numărul contului, adresele IP publice, parola utilizatorului de test și ID-urile de dispozitiv și de produs din Windows. Adresele private din `10.0.1.0/24` au rămas vizibile, pentru că laboratorul nu mai există.

## 1. Rețeaua AWS (14 septembrie)

**VPC.** Un singur VPC, `Lab-SIEM-SOAR-VPC`, cu intervalul `10.0.0.0/16`.

![Formularul de creare a VPC-ului](../screenshots/01-create-vpc.png)

**Subnet.** Un subnet public, `10.0.1.0/24`, în Londra (`eu-west-2a`).

![Formularul de creare a subnetului](../screenshots/walkthrough/w01-subnet.png)

**Internet gateway.** `Lab-IGW` este creat și atașat la VPC.

![Atașarea internet gateway-ului la VPC](../screenshots/walkthrough/w02-attach-internet-gateway.png)

**Tabela de rutare.** Ruta implicită `0.0.0.0/0` duce la internet gateway.

![Tabela de rutare cu ruta implicită spre internet gateway](../screenshots/02-route-table.png)

**Security group.** `Lab-SG` pornește cu reguli de intrare limitate la adresa mea IP.

![Regulile inițiale din security group](../screenshots/03-security-group.png)

## 2. Serverul Splunk pe Ubuntu (14 septembrie)

**Setările de lansare.** Un script cloud-config setează numele mașinii, instalează câteva utilitare și adaugă un fișier swap de 1 GB. Instanța este `t2.micro`, cu 1 GB de memorie, puțin pentru Splunk.

![Scriptul user data pentru instanța Ubuntu](../screenshots/walkthrough/w05-user-data-ubuntu.png)

**Prima conectare.** Conectare prin SSH la `splunk-ubuntu`, cu adresa privată `10.0.1.136`.

![Mesajul de întâmpinare Ubuntu după prima conectare SSH](../screenshots/walkthrough/w06-first-ssh-login.png)

**Descărcarea Splunk.** Splunk Enterprise 10.0.0 este descărcat cu `wget`.

![wget descarcă pachetul Splunk Enterprise](../screenshots/walkthrough/w07-download-splunk.png)

**Controlul costurilor.** Nota mea de pe această captură spune că instanțele trebuie oprite la sfârșitul fiecărei zile.

![Fereastra de oprire a instanței din consola EC2](../screenshots/walkthrough/w08-stop-instance.png)

## 3. Controlerul de domeniu (15 septembrie)

**Windows Firewall.** Regulile de intrare pentru Kerberos (TCP și UDP 88) sunt adăugate din PowerShell. Reguli similare au fost adăugate pentru DNS, LDAP și schimbarea parolei prin Kerberos.

![New-NetFirewallRule pentru Kerberos](../screenshots/walkthrough/w11-firewall-kerberos.png)

**Rolul AD DS.** Rolul este ales în asistentul Add Roles and Features, apoi instalat.

![Alegerea rolului Active Directory Domain Services](../screenshots/walkthrough/w10-select-ad-ds-role.png)

![Instalarea AD DS în desfășurare](../screenshots/04-install-ad-ds.png)

## 4. Acces fără porturi deschise (16 septembrie)

**Rolul IAM.** `EC2-SSM-CloudWatch-Role` are două politici administrate de AWS: nucleul Systems Manager și agentul CloudWatch.

![Rolul IAM cu cele două politici](../screenshots/walkthrough/w03-iam-role-ssm.png)

**Session Manager.** După atașarea rolului la instanță, pagina Connect oferă Session Manager.

![Fila Session Manager din pagina Connect](../screenshots/walkthrough/w04-session-manager.png)

## 5. Win-Test și intrarea în domeniu (16 și 17 septembrie)

**Setările de lansare.** Un script PowerShell redenumește serverul în `Win-Test`, activează regula de firewall pentru Remote Desktop și actualizează agentul SSM.

![Scriptul user data pentru instanța Windows](../screenshots/walkthrough/w13-user-data-windows.png)

**Elastic IP.** Fiecare dintre cele trei mașini are propriul Elastic IP, deci adresa publică nu se schimbă după repornire.

![Trei adrese Elastic IP, câte una pentru fiecare mașină](../screenshots/walkthrough/w14-elastic-ips.png)

**DNS.** Cu controlerul de domeniu setat ca server DNS, Win-Test rezolvă `lab.local` și `Win-DC01.lab.local` la `10.0.1.86`.

![nslookup pentru lab.local și Win-DC01.lab.local](../screenshots/walkthrough/w15-dns-lookup.png)

**LDAP și Kerberos.** Porturile 389 și 88 de pe controlerul de domeniu răspund.

![Test-NetConnection reușește pe porturile 389 și 88](../screenshots/walkthrough/w16-ad-ports-open.png)

**Intrarea în domeniu eșuează.** Apare eroarea „The specified network name is no longer available”.

![Eroarea la intrarea în domeniu](../screenshots/06-domain-join-error.png)

**Cauza.** Portul 445 (SMB) de pe controlerul de domeniu nu răspunde.

![Test-NetConnection eșuează pe portul 445](../screenshots/07-smb-port-blocked.png)

**Rezolvarea.** După adăugarea regulii în security group, portul 445 răspunde.

![Test-NetConnection reușește pe portul 445](../screenshots/08-smb-port-open.png)

**În domeniu.** Win-Test își arată numele complet `Win-Test.lab.local`, iar domeniul listează ambele calculatoare.

![Pagina About din Windows cu Win-Test.lab.local](../screenshots/walkthrough/w17-joined-domain.png)

![Get-ADComputer listează WIN-DC01 și WIN-TEST](../screenshots/09-domain-computers.png)

## 6. Obiecte în director (17 septembrie)

**Unitate organizațională.** OU-ul `Workstations` este creat lângă `Domain Controllers`, cel implicit.

![Rezultatul comenzii Get-ADOrganizationalUnit](../screenshots/05-organizational-units.png)

**Utilizatorul de test.** `dtrunk` este creat cu `New-ADUser` și trebuie să-și schimbe parola la prima conectare. Contul este fictiv și a existat doar în acest laborator.

![New-ADUser și Get-ADUser pentru contul de test](../screenshots/walkthrough/w12-create-test-user.png)

**Remote Desktop.** Utilizatorul de test este adăugat în grupul local Remote Desktop Users de pe Win-Test.

![net localgroup adaugă LAB\dtrunk în Remote Desktop Users](../screenshots/10-rdp-group.png)

## 7. Indexuri și forwardere (17 și 18 septembrie)

**Descărcarea forwarderului.** Programul de instalare Universal Forwarder 10.0.0 este descărcat pe Win-Test cu `Invoke-WebRequest`.

![Invoke-WebRequest descarcă Universal Forwarder](../screenshots/walkthrough/w18-download-forwarder.png)

**Pagina Indexes.** Pagina Indexes din Splunk Web, unde am adăugat câte un index pentru fiecare tip de log.

![Pagina Indexes din Splunk Web](../screenshots/walkthrough/w09-default-indexes.png)

![Formularul New Index pentru wineventlog_security](../screenshots/11-create-security-index.png)

**Inputs înainte de modificare.** `inputs.conf` de pe Win-Test nu numește încă niciun index.

![inputs.conf de pe Win-Test, fără nume de index](../screenshots/walkthrough/w19-inputs-win-test.png)

**Inputs după modificare.** Pe Win-DC01, fiecare log merge acum în indexul lui.

![inputs.conf de pe Win-DC01, cu nume de index](../screenshots/12-inputs-win-dc01.png)

**Verificare.** `btool` arată din ce fișier vine fiecare setare.

![Rezultatul btool cu intrările active](../screenshots/13-btool-check.png)

## 8. Dashboard (19 septembrie)

**Dashboard nou.** „Windows Ingestion Health” este creat ca dashboard Classic.

![Fereastra Create New Dashboard](../screenshots/walkthrough/w20-create-dashboard.png)

**Panouri.** Numărul de evenimente pe index și mașină, traficul forwarderelor, autentificările și cele mai frecvente coduri de evenimente Security.

![Dashboard, primul rând de panouri](../screenshots/14-dashboard-main.png)

![Dashboard, schimbări de stare ale serviciilor și evenimente DNS și Directory](../screenshots/15-dashboard-details.png)

**Avertismentele forwarderelor.** Panoul citește logurile proprii ale forwarderelor. Arată că forwarderul de pe Win-Test a respins o parolă inițială prea scurtă, adică problema de autentificare descrisă în README.

![Panoul cu avertismente și erori ale forwarderelor](../screenshots/walkthrough/w21-forwarder-warnings.png)

## 9. Pregătit pentru mai târziu (23 septembrie)

**Security group pentru o mașină de atac.** Formularul pentru `sg-attacker-lab` permite SSH doar de la adresa mea IP și limitează traficul de ieșire la HTTPS, HTTP și DNS.

![Formularul de creare a security group-ului sg-attacker-lab](../screenshots/walkthrough/w22-attacker-security-group.png)

Aici s-a oprit laboratorul. Jurnalele se termină pe 19 septembrie și nu consemnează nicio simulare de atac, deci detecțiile, alertele și testele de atac rămân de făcut, așa cum spune și README-ul.
