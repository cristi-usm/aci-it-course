---
transition: slide-left
layout: cover
color: cyan-light
---

### O introducere în DevOps și Infrastructure as Code

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Ce este DevOps?

:: content ::

**DevOps** nu este un titlu sau un software specific, ci o **cultură** și un set de **practici** care combină dezvoltarea software (**Dev**) cu operațiunile IT (**Ops**). Scopul principal este de a scurta ciclul de viață al dezvoltării și de a oferi livrare continuă de software de înaltă calitate.

Ne gândim la DevOps ca la eliminarea zidului dintre echipele de dezvoltare, care vor să lanseze funcționalități noi rapid, și echipele de operațiuni, care prețuiesc stabilitatea sistemelor.

<br>

<AdmonitionType type="info">

DevOps se concentrează pe **automatizare**, **colaborare** și **comunicare** pentru a face procesul de livrare software mai rapid, mai eficient și mai sigur.

</AdmonitionType>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Ciclul de Viață DevOps

:: content ::

DevOps este un proces iterativ și continuu, adesea reprezentat ca o buclă infinită. Fiecare fază se leagă de următoarea, creând un ciclu de îmbunătățire constantă.

<img src="/DevOps Loop.png" />

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Fazele Ciclului DevOps: De la Idee la Cod

:: content ::

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">1. Planificare</h3>
    <div class="mt-4">
    
Este faza fundamentală în care echipa de dezvoltare, operațiuni, management și stakeholderii decid funcționalitățile și criteriile pentru fiecare iterație a proiectului.

</div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">2. Codare</h3>
    <div class="mt-4">
    
Odată ce planul este stabilit, dezvoltatorii încep să scrie codul. Acesta este adăugat într-un repozitoriu centralizat (ex: GitHub), unde este revizuit, optimizat și inspectat continuu.

</div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Fazele Ciclului DevOps: Construire și Testare

:: content ::

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">3. Construire (Build)</h3>
    <div class="mt-4">
    
Codul este preluat automat, compilat, testat și împachetat în "artefacte" (ex: fișiere executabile). În această fază se implementează Integrarea Continuă (CI) pentru a identifica erorile timpuriu.

</div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">4. Testare</h3>
    <div class="mt-4">
    
Codul construit este supus unor teste automate pentru a verifica infrastructura internă (white box testing) și funcționalitatea externă (black box testing), asigurând calitatea software-ului.

</div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Fazele Ciclului DevOps: Implementare și Feedback

:: content ::

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">5. Implementare (Deployment)</h3>
    <div class="mt-4">
    
După ce testele trec cu succes, software-ul este implementat în mediul de producție (live). Implementarea Continuă (CD) asigură că noile modificări ajung la utilizatori automat și fără intervenție umană.

</div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">6. Monitorizare</h3>
    <div class="mt-4">
    
Odată ce software-ul este live, este monitorizat continuu pentru a colecta feedback de la utilizatori și a detecta erori. Aceste informații sunt folosite pentru a planifica următoarele îmbunătățiri.

</div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Principiile DevOps și Rolul Automatizării

:: content ::

<div class="grid grid-cols-2 gap-8 mt-8 text-center text-base">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Automatizare Extinsă</h3>
    <div class="mt-4">Se automatizează tot ce se poate: de la build și testare până la provizionarea infrastructurii și monitorizare. Scopul este eliminarea sarcinilor manuale, repetitive și predispuse la erori.</div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Livrare Continuă</h3>
    <div class="mt-4">
    Integrare Continuă (CI) și Livrare/Implementare Continuă (CD). Codul este integrat, testat și livrat în producție frecvent și în mod automat, reducând riscurile și accelerând feedback-ul.
    </div>
  </div>
    <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Infrastructură ca și Cod (IaC)</h3>
    <div class="mt-4">
    Infrastructura (servere, rețele, baze de date) este definită și gestionată prin cod, la fel ca software-ul aplicației. Acesta este un pilon al automatizării moderne.
    </div>
  </div>
    <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Monitorizare și Feedback</h3>
    <div class="mt-4">
    Colectarea continuă de date despre performanța aplicației și a infrastructurii pentru a detecta problemele proactiv și a informa deciziile viitoare de dezvoltare.
    </div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Infrastructure as Code (IaC)

:: content ::

**Infrastructure as Code (IaC)** este practica de a gestiona și proviziona infrastructura IT (servere, rețele, load balancers, baze de date) printr-o abordare declarativă, folosind fișiere de configurare lizibile pentru mașină, în loc de configurare manuală sau scripturi interactive.

<br>

<AdmonitionType type="info">

Pe scurt, infrastructura ta devine parte din baza de cod. O tratezi la fel ca pe codul aplicației: o scrii, o versionezi în Git, o testezi și o implementezi automat.

</AdmonitionType>

<br>

Acest lucru transformă o sarcină tradițional lentă și predispusă la erori (configurarea manuală) într-un proces rapid, consistent și scalabil.

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Avantajele IaC

:: content ::

Adoptarea IaC aduce beneficii majore care se aliniază perfect cu obiectivele DevOps.

<style>
.why-rn-container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  width: 100%25;
  margin-top: 1.5rem;
}
.why-rn-card {
  background-color: var(--neversink-bg-color);
  padding: 20px;
  border-radius: 12px;
  border: 1px solid var(--neversink-admon-border-color);
  text-align: center;
}
.why-rn-card h3 {
  font-size: 1.2em;
  font-weight: 600;
  color: var(--neversink-highlight-color);
  margin-top: 0;
  margin-bottom: 10px;
}
.why-rn-card p {
  font-size: 0.9em;
  color: var(--neversink-admon-text-color);
}
</style>

<div class="why-rn-container neversink-cyan-light-scheme">
  <div class="why-rn-card">
    <h3>Consistență</h3>
    <p>Elimină "configuration drift" (devieri de configurare). Fiecare mediu (dezvoltare, testare, producție) este identic, reducând erorile de tip "dar la mine pe mașină funcționa".</p>
  </div>
  <div class="why-rn-card">
    <h3>Repetabilitate</h3>
    <p>Poți recrea întreaga infrastructură de la zero, rapid și fără erori, oricând. Acest lucru este vital pentru recuperarea în caz de dezastru (disaster recovery) și testare.</p>
  </div>
  <div class="why-rn-card">
    <h3>Versionare</h3>
    <p>Infrastructura este versionată în Git. Poți urmări fiecare modificare, reveni la versiuni anterioare și colabora cu echipa folosind Pull Requests, la fel ca la codul aplicației.</p>
  </div>
  <div class="why-rn-card">
    <h3>Viteză și Scalabilitate</h3>
    <p>Provizionarea de noi resurse sau scalarea infrastructurii existente devine un proces automatizat și rapid, care durează minute în loc de ore sau zile.</p>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# IaC: Abordări - Declarativ vs. Imperativ

:: content ::

Există două moduri principale de a scrie IaC, fiecare cu filozofia sa.

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Declarativ ("Ce")</h3>
    <div class="mt-2">
    
Descrii **starea finală dorită** a infrastructurii. Uneltele IaC (ex: Terraform, CloudFormation) se ocupă de a calcula și a executa pașii necesari pentru a ajunge la acea stare.

</div>
    <p class="mt-4 font-mono text-sm bg-[var(--neversink-bg-code-color)] p-2 rounded">"Vreau un server web de tip t2.micro cu Ubuntu și 20GB de stocare."</p>
    <p class="mt-4 text-sm"><strong>Avantaj:</strong> Abordarea modernă, preferată. Previne devierile de configurare și este mai ușor de gestionat.</p>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Imperativ ("Cum")</h3>
    <div class="mt-2">
    
Scrii **scripturi cu pașii exacți** care trebuie executați pentru a ajunge la starea dorită. Tu ești responsabil pentru logica secvențială.

</div>
    <p class="mt-4 font-mono text-sm bg-[var(--neversink-bg-code-color)] p-2 rounded">"Pas 1: Creează o instanță. Pas 2: Așteaptă să pornească. Pas 3: Atașează un volum de 20GB..."</p>
    <p class="mt-4 text-sm"><strong>Avantaj:</strong> Oferă control total, dar este mai complex și mai greu de menținut. (Ex: scripturi Bash, AWS CLI).</p>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Unelte Populare de IaC

:: content ::

Ecosistemul IaC este vast și matur, cu unelte specializate pentru diferite sarcini și platforme. Vom explora în detaliu cele mai importante.

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="neversink-cyan-light-scheme p-4 rounded-lg bg-[var(--neversink-bg-color)]">
<h3 class="font-bold text-lg text-[var(--neversink-highlight-color)]">Managementul Configurației</h3>
<div class="text-sm">Se concentrează pe instalarea și configurarea software-ului pe servere existente.
<br/>

**Unelte:** Ansible, Puppet, Chef.

</div>
</div>
<div class="neversink-cyan-light-scheme p-4 rounded-lg bg-[var(--neversink-bg-color)]">
<h3 class="font-bold text-lg text-[var(--neversink-highlight-color)]">Provizionarea Infrastructurii</h3>
<div class="text-sm">Se concentrează pe crearea, modificarea și distrugerea resurselor de infrastructură

**Unelte:** Terraform, CloudFormation (AWS), ARM Templates (Azure).

</div>

</div>
</div>
<br/>

<AdmonitionType type="tip" class="mt-6">
Multe unelte moderne combină aceste capabilități, dar specializarea lor principală rămâne un factor important de decizie.
</AdmonitionType>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

<div class="flex gap-2 items-center justify-center"> 
<img src="/ansible.png" class="w-10" /> 

# Ansible

</div>
:: content ::

**Ansible** este un instrument open-source de automatizare IT, extrem de popular pentru simplitatea sa. Se folosește pentru managementul configurației, orchestrare și implementarea aplicațiilor.

**Caracteristici Cheie:**
<div class="ns-c-tight">

- **Agentless**: Nu necesită instalarea unui agent software pe mașinile gestionate. Comunică prin SSH (pentru Linux/Unix) sau WinRM (pentru Windows), ceea ce îl face foarte ușor de adoptat.
- **YAML**: Folosește YAML (YAML Ain't Markup Language) pentru a defini "Playbook-uri" - fișiere de configurare care descriu sarcinile de automatizare. Sintaxa este simplă și lizibilă pentru oameni.
- **Idempotența**: Un Playbook poate fi rulat de mai multe ori pe același sistem, dar va efectua modificări doar dacă starea sistemului este diferită de starea dorită.
- **Extensibil**: Are o comunitate uriașă și mii de module pre-construite pentru a gestiona pachete, servicii, fișiere, resurse cloud și multe altele.

</div>

---
layout: center
---

```yaml
---
- name: Update web servers
  hosts: webservers
  remote_user: root

  tasks:
  - name: Ensure apache is at the latest version
    ansible.builtin.yum:
      name: httpd
      state: latest

  - name: Write the apache config file
    ansible.builtin.template:
      src: /srv/httpd.j2
      dest: /etc/httpd.conf

- name: Update db servers
  hosts: databases
  remote_user: root

  tasks:
  - name: Ensure postgresql is at the latest version
    ansible.builtin.yum:
      name: postgresql
      state: latest

  - name: Ensure that postgresql is started
    ansible.builtin.service:
      name: postgresql
      state: started
```

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

<div class="flex gap-2 items-center justify-center"> 
<img src="/puppet.png" class="w-20" /> 


# Puppet

</div>


:: content ::

**Puppet** este unul dintre cele mai vechi și mai mature instrumente de management al configurației, utilizat pe scară largă în medii enterprise.

**Caracteristici Cheie:**
<div class="ns-c-tight">

- **Arhitectură Master-Agent**: Se bazează pe un model client-server. Un server central ("Puppet Master") stochează configurațiile, iar un "Puppet Agent" rulează pe fiecare nod gestionat, cerând periodic configurația de la master și aplicând-o.
- **Limbaj Declarativ Propriu**: Folosește un limbaj specific (Puppet DSL) pentru a scrie "Manifest-uri" care descriu starea finală a resurselor (fișiere, pachete, servicii).
- **Idempotența**: Similar cu Ansible, agenții se asigură că sistemul ajunge și rămâne în starea descrisă, fără a efectua modificări inutile.
- **Raportare și Audit**: Oferă capabilități avansate de raportare, permițând administratorilor să vadă exact ce modificări au fost făcute pe fiecare nod.

</div>

---
layout: center
---

```md
class apache {
  # Ensure the Apache package is installed
  package { 'httpd':
    ensure => installed,
  }

  # Ensure the Apache service is running and enabled to start on boot
  service { 'httpd':
    ensure  => running,
    enable  => true,
    require => Package['httpd'], # Ensure package is installed before starting service
  }

  # Create a simple index.html file for the web server
  file { '/var/www/html/index.html':
    ensure  => file,
    content => '<h1>Welcome to Apache!</h1>',
    owner   => 'apache',
    group   => 'apache',
    mode    => '0644',
    require => Package['httpd'], # Ensure package is installed before creating file
  }
}
```
---
layout: top-title
align: c
color: cyan-light
---

:: title ::

<div class="flex gap-2 items-center justify-center"> 
<img src="/chef.png" class="w-10" /> 


# Chef

</div>

:: content ::

**Chef** este un alt instrument puternic de management al configurației, similar cu Puppet în arhitectura sa master-agent, dar cu o filozofie diferită.

**Caracteristici Cheie:**
<div class="ns-c-tight">

- **Arhitectură Master-Agent (Chef Server)**: Nodurile (clienții) se autentifică la un Chef Server pentru a descărca "Cookbook-urile" (rețetele) care descriu configurația lor.
- **Ruby DSL**: Configurațiile ("Recipes") sunt scrise într-un limbaj specific domeniului (DSL) bazat pe Ruby. Acest lucru oferă o flexibilitate și o putere foarte mare, permițând scrierea de logică complexă.
- **Abordare mai Imperativă**: Deși este declarativ în esență, Chef permite un stil de programare mai imperativ datorită utilizării Ruby, oferind control detaliat asupra pașilor de configurare.
- **Comunitate și Supermarket**: Are o comunitate activă și un "Supermarket" public de unde se pot descărca mii de Cookbook-uri pre-construite.

</div>

---
layout: center
---

```ruby
yum_package 'httpd' do
  action :install
end

file 'index.html' do
  content "Hello everyone from DevOpsSchool"
end

cookbook_file '/var/www/html/index.html' do
  source "index.html"
  action :create
end

service 'httpd' do
  action :start
end

bash 'extract_module' do
  code <<-EOH
    cp index.html /var/www/html/index.html
  EOH
end
```


---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Ansible vs. Puppet vs. Chef

:: content ::

<div class="text-base">

| Caracteristică | Ansible | Puppet | Chef |
| :--- | :--- | :--- | :--- |
| **Arhitectură** | Agentless (Push-based) | Master-Agent (Pull-based) | Master-Agent (Pull-based) |
| **Limbaj** | YAML (simplu, declarativ) | Puppet DSL (declarativ) | Ruby DSL (flexibil, imperativ) |
| **Simplitate** | Foarte ușor de învățat | Curba de învățare medie | Mai complex (Ruby)|
| **Viteză Inițială**| Cel mai rapid de configurat | Necesită setarea la master | Necesită setup-ul master-ului |
| **Scalabilitate** | Scalabil, dar poate fi mai lent la mii de noduri | Excelent pentru medii mari, enterprise | Excelent pentru medii mari și complexe |
| **Comunitate** | Uriașă și foarte activă | Matură și stabilă | Activă, orientată spre dezvoltatori |
| **Caz de Utilizare**| Automatizare rapidă, orchestrare, medii dinamice | Medii enterprise stabile, cu cerințe de conformitate | Medii complexe care necesită logică de configurare avansată |

</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

<div class="flex gap-2 items-center justify-center"> 
<img src="/terraform.png" class="w-15" /> 


# Terraform

</div>

:: content ::

**Terraform** este un instrument open-source de IaC, creat de HashiCorp, care se specializează în **provizionarea infrastructurii**. Este agnistic față de cloud, permițând definirea și gestionarea resurselor de la diverși provideri (AWS, Azure, Google Cloud, etc.) folosind o singură sintaxă.

**Caracteristici Cheie:**

<div class="ns-c-tight">

- **Agnostic față de Cloud**: Suportă sute de provideri, permițând crearea de infrastructuri multi-cloud sau hibride.
- **Limbaj Declarativ (HCL)**: Folosește HashiCorp Configuration Language (HCL), un limbaj declarativ conceput pentru a fi ușor de citit și scris.
- **Plan de Execuție**: Înainte de a aplica orice modificare, Terraform generează un "plan" care arată exact ce resurse vor fi create, modificate sau distruse. Acest lucru permite revizuirea și validarea schimbărilor.
- **Graf de Dependințe**: Terraform înțelege dependențele dintre resurse (ex: o mașină virtuală depinde de o rețea) și le creează în ordinea corectă.

</div>

---
layout: center
---

```json
terraform {
  required_version = ">= 1.0.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 2.0"
    }
  }
}
variable "azure_subscription_id" {
  type = string
}
provider "azurerm" {
  features {}
  subscription_id = var.azure_subscription_id
}
resource "azurerm_resource_group" "changeme_simple_app_service_plan_resource_group" {
  name     = "changeme-simple-app-service-plan-resource-group"
  location = "West Europe"
}
resource "azurerm_storage_account" "changeme_simple_app_service_plan_storage_account" {
  name                     = "changemesimpleaspsaname"
  resource_group_name      = azurerm_resource_group.changeme_simple_app_service_plan_resource_group.name
  location                 = azurerm_resource_group.changeme_simple_app_service_plan_resource_group.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

<div class="flex gap-2 items-center justify-center"> 
<img src="/cloudformation.png" class="w-15" /> 


# CloudFormation (AWS)

</div>

:: content ::

**AWS CloudFormation** este serviciul nativ al Amazon Web Services pentru a modela și proviziona resursele AWS într-un mod automatizat și sigur. Este unealta de IaC specifică și profund integrată în ecosistemul AWS.

**Caracteristici Cheie:**

<div class="ns-c-tight">

- **Integrare Profundă cu AWS**: Suportă aproape toate serviciile și funcționalitățile AWS, adesea încă din ziua lansării acestora.
- **Template-uri în JSON/YAML**: Infrastructura este definită în fișiere template, folosind sintaxa JSON sau YAML.
- **Gestionarea Stării**: CloudFormation gestionează starea infrastructurii ("stacks"), permițând actualizări previzibile și rollback-uri automate în caz de eroare.
- **Gratuit**: Serviciul CloudFormation în sine este gratuit; plătești doar pentru resursele AWS pe care le creează.

</div>

<AdmonitionType type="warning">

Principalul dezavantaj este că este limitat **doar** la ecosistemul AWS (vendor lock-in).

</AdmonitionType>

---
layout: center
---

```json
"Parameters" : {
    "AdminUserAccount": {
      "Default": "admin",
      "NoEcho": "true",
      "Description" : "The admin account user name",
      "Type": "String",
      "MinLength": "1",
      "MaxLength": "16",
      "AllowedPattern" : "[a-zA-Z][a-zA-Z0-9]*"
    }
}

```

<br/>

```yaml
Parameters:
  AdminUserAccount:
    Default: admin
    NoEcho: true
    Description: The admin account user name
    Type: String
    MinLength: 1
    MaxLength: 16
    AllowedPattern: '[a-zA-Z][a-zA-Z0-9]*'
```


---
layout: top-title
align: c
color: cyan-light
---

:: title ::

<div class="flex gap-2 items-center justify-center"> 
<img src="/arm.png" class="w-15" /> 

# ARM Templates (Azure)

</div>

:: content ::

**Azure Resource Manager (ARM) Templates** sunt echivalentul CloudFormation pentru cloud-ul Microsoft Azure. Ele permit definirea declarativă a tuturor resurselor necesare pentru o soluție într-un singur fișier JSON.

**Caracteristici Cheie:**

<div class="ns-c-tight">

- **Nativ pentru Azure**: Este unealta principală de IaC pentru platforma Azure, cu suport complet pentru toate serviciile.
- **Sintaxă JSON**: Template-urile sunt scrise în JSON, deși pot deveni 'verbose' și complexe. (O evoluție mai nouă este limbajul **Bicep**, care compilează în ARM JSON).
- **Implementare Paralelă**: Azure Resource Manager poate implementa resursele în paralel (dacă nu au dependențe), accelerând procesul de provizionare.
- **Idempotență**: La fel ca alte unelte declarative, o implementare a aceluiași template va rezulta în aceeași stare a infrastructurii.

</div>

---
layout: center
---

```json
{
 "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "userAssignedIdentities_WarehouseDBMgmt_name": {
            "defaultValue": "WarehouseDBMgmt",
            "type": "String"
        },
        "userAssignedIdentities_Region_name": {
            "defaultValue": "canadacentral",
            "type": "String"
        }
    },
    "variables": {},
    "resources": [
        {
            "type": "Microsoft.ManagedIdentity/userAssignedIdentities",
            "apiVersion": "2023-07-31-preview",
            "name": "[parameters('userAssignedIdentities_WarehouseDBMgmt_name')]",
            "location": "[parameters('userAssignedIdentities_Region_name')]"
        }
    ]
}
```

---
layout: center
---


```powershell
param identityName string = 'WarehouseDBMgmt'
param region string = 'canadacentral'

resource WarehouseDBMgmtIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-07-31-preview' = {
    name: identityName
    location: region
}
```

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Playbook-uri, Manifest-uri și Template-uri

:: content ::

Indiferent de unealta IaC aleasă, conceptul de bază este definirea infrastructurii în fișiere text. Terminologia variază, dar scopul este același: descrierea stării dorite a sistemului.

<div class="grid grid-cols-3 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Playbook (Ansible)</h3>
    <div class="mt-4">
    Un fișier YAML care conține o listă ordonată de "sarcini" (tasks) ce trebuie executate pe un grup de mașini (hosts).
    </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Manifest (Puppet)</h3>
    <div class="mt-4">
    Un fișier `.pp` scris în Puppet DSL care descrie resursele (fișiere, pachete, etc.) și starea lor dorită pe un nod.
    </div>
  </div>
    <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Template (Terraform/CloudFormation)</h3>
    <div class="mt-4">
    Un fișier (HCL, JSON, YAML) care definește resursele de infrastructură ce trebuie provizionate și relațiile dintre ele.
    </div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Scriptare pentru Automatizare

:: content ::

Deși uneltele declarative de IaC sunt puternice, adesea avem nevoie de **scripturi** pentru a executa sarcini personalizate, a automatiza procese ad-hoc sau a lega diferite unelte între ele. Scriptarea este "lipiciul" care unește diversele etape ale unui pipeline de automatizare.

Aceste scripturi sunt, în esență, programe care execută o serie de comenzi într-o manieră secvențială (imperativă).

**Cazuri de Utilizare Comune:**
<div class="ns-c-tight">

- Automatizarea sarcinilor de administrare a sistemului.
- Crearea de scripturi de build și deployment personalizate.
- Procesarea de fișiere text sau log-uri.
- Interacțiunea cu API-uri pentru a extrage sau trimite date.
- Crearea de unelte de linie de comandă (CLI) pentru echipă.

</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Unelte de Scriptare Populare

:: content ::

Alegerea limbajului de scriptare depinde adesea de platforma țintă și de complexitatea sarcinii.

<div class="grid grid-cols-3 gap-6 mt-8">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">Bash</h3>
    <div class="text-sm mt-2">
    
Shell-ul implicit pe majoritatea sistemelor Linux și macOS. Este excelent pentru a manipula fișiere, a rula comenzi de sistem și a orchestra alte programe. Sintaxa sa este concisă, dar poate deveni greu de citit pentru scripturi complexe.

  </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">Python</h3>
    <div class="text-sm mt-2">

Un limbaj de programare de uz general, extrem de popular în DevOps datorită lizibilității sale, ecosistemului vast de librării (ex: Boto3 pentru AWS) și capabilităților puternice de a lucra cu date și API-uri.

  </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">PowerShell</h3>
    <div class="text-sm mt-2">

Shell-ul și limbajul de scriptare de la Microsoft, standardul pentru automatizarea pe platformele Windows. Este bazat pe obiecte .NET, nu pe text, ceea ce îl face extrem de puternic pentru administrarea sistemelor Windows. Este cross-platform.

  </div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Automatizarea Implementării Aplicațiilor (CI/CD)

:: content ::

**Integrarea Continuă (Continuous Integration - CI)** și **Livrarea/Implementarea Continuă (Continuous Delivery/Deployment - CD)** sunt practici esențiale în DevOps care automatizează procesul de transformare a codului sursă într-o aplicație funcțională, livrată utilizatorilor.

Acest proces automatizat se numește **pipeline CI/CD**.

<br>

<AdmonitionType type="info">

Un pipeline CI/CD este o serie de pași automați care compilează, testează și implementează codul nou de fiecare dată când un dezvoltator face o modificare în repozitoriul de cod.

</AdmonitionType>

<br>

**Scopul principal**: A face procesul de lansare a software-ului mai rapid, mai frecvent și mai fiabil.

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Unelte Populare pentru CI/CD

:: content ::

Există numeroase platforme care permit crearea și gestionarea pipeline-urilor CI/CD, fiecare cu avantajele și particularitățile sale.

<div class="grid grid-cols-3 gap-6 mt-8">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">Jenkins</h3>
    <div class="text-sm mt-2">
    
Un server de automatizare open-source, extrem de extensibil și flexibil. Este unul dintre cele mai vechi și mai puternice instrumente, dar poate necesita mai multă configurare și mentenanță.
    
  </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">GitLab CI/CD</h3>
    <div class="text-sm mt-2">

O soluție CI/CD puternică, integrată direct în platforma GitLab. Pipeline-urile sunt definite în fișiere `.gitlab-ci.yml` direct în repozitoriul de cod, fiind foarte convenabil.
    
  </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">GitHub Actions</h3>
    <div class="text-sm mt-2">Platforma CI/CD nativă a GitHub. Similar cu GitLab, fluxurile de lucru ("workflows") sunt definite în fișiere YAML în repozitoriu. Beneficiază de o piață uriașă de "acțiuni" pre-construite.</div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Pașii unui Pipeline CI/CD Tipic

:: content ::

Deși detaliile variază, majoritatea pipeline-urilor urmează o structură similară de pași automați, numiți "stagii" sau "job-uri".

<style>
.pipeline-container {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 2rem;
  font-family: 'Segoe UI', sans-serif;
  color: var(--neversink-text-color);
}
.pipeline-step {
  background-color: var(--neversink-bg-color);
  padding: 15px;
  border-radius: 8px;
  text-align: center;
  font-weight: 600;
  border: 1px solid var(--neversink-admon-border-color);
}
.pipeline-arrow {
  font-size: 2em;
  color: var(--neversink-fg-code-color);
  margin: 0 10px;
}
</style>

<div class="pipeline-container neversink-cyan-light-scheme">
  <div class="pipeline-step">Build</div>
  <div class="pipeline-arrow">➡️</div>
  <div class="pipeline-step">Testare</div>
  <div class="pipeline-arrow">➡️</div>
  <div class="pipeline-step">Analiză Cod</div>
  <div class="pipeline-arrow">➡️</div>
  <div class="pipeline-step">Implementare (Staging)</div>
  <div class="pipeline-arrow">➡️</div>
  <div class="pipeline-step">Implementare (Producție)</div>
</div>

<div class="ns-c-tight mt-6">

- **Build**: Codul sursă este compilat și împachetat (ex: crearea unei imagini Docker, compilarea unui binar Java).
- **Testare**: Se rulează teste automate (unitare, de integrare) pentru a valida corectitudinea codului.
- **Analiză Cod**: Se folosesc unelte de analiză statică pentru a verifica calitatea codului și a detecta vulnerabilități.
- **Implementare (Staging)**: Aplicația este implementată automat într-un mediu de testare, similar cu cel de producție.
- **Implementare (Producție)**: După validare (automată sau manuală), aplicația este implementată în mediul live.

</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Livrare Continuă vs. Implementare Continuă

:: content ::

Deși termenii sunt adesea folosiți interschimbabil, există o diferență cheie în ultimul pas al pipeline-ului.

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Livrare Continuă (Continuous Delivery)</h3>
    <div class="mt-4">
    
Fiecare modificare care trece cu succes prin pipeline-ul automatizat este considerată **"gata de lansare"**. Totuși, pasul final de implementare în producție necesită o **aprobare manuală** (ex: un click pe un buton).

  </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Implementare Continuă (Continuous Deployment)</h3>
    <div class="mt-4">
    
Este următorul pas logic. Dacă **toate** etapele pipeline-ului trec cu succes, modificarea este implementată **automat** în producție, fără nicio intervenție umană. Acesta este cel mai înalt nivel de automatizare.
    
  </div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Managementul Configurațiilor și Mediilor

:: content ::

Un aspect fundamental al automatizării este asigurarea că aplicația rulează consistent în diferite medii: dezvoltare, testare (staging) și producție.

**Obiective:**

<div class="ns-c-tight">

- **Configurarea Automată**: Serverele, containerele și serviciile trebuie configurate automat, folosind unelte de management al configurației (Ansible, Puppet) pentru a instala dependențe, a seta variabile și a aplica politici de securitate.
- **Medii Replicabile**: Mediile de dezvoltare, testare și producție trebuie să fie cât mai identice posibil ("parity") pentru a evita surprizele la implementare. IaC și containerizarea (Docker) sunt esențiale aici.
- **Gestionarea Secretelor**: Informațiile sensibile (parole de baze de date, chei API) nu trebuie stocate niciodată în codul sursă. Acestea trebuie gestionate separat și injectate în aplicație la runtime.

</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Gestionarea Secretelor

:: content ::

Stocarea secretelor direct în fișierele de configurare sau în codul sursă (ex: în Git) este o vulnerabilitate majoră de securitate. Se folosesc unelte specializate numite "vaults" (seifuri) pentru a stoca și gestiona aceste secrete în mod securizat.

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="neversink-cyan-light-scheme p-4 rounded-lg bg-[var(--neversink-bg-color)]">
<h3 class="font-bold text-lg text-[var(--neversink-highlight-color)]">HashiCorp Vault</h3>
<p class="text-sm">O unealtă open-source, extrem de populară și puternică. Oferă stocare criptată, politici de acces granulare, generare dinamică de secrete și audit detaliat. Poate fi auto-găzduită sau folosită ca serviciu cloud.</p>
</div>
<div class="neversink-cyan-light-scheme p-4 rounded-lg bg-[var(--neversink-bg-color)]">
<h3 class="font-bold text-lg text-[var(--neversink-highlight-color)]">Servicii Cloud Native</h3>
<div class="text-sm">Providerii de cloud oferă propriile lor soluții integrate:

<br/>

- **AWS Secrets Manager**: Serviciul gestionat de AWS.
- **Azure Key Vault**: Soluția echivalentă în Azure.
- **Google Secret Manager**: Serviciul din Google Cloud Platform.
  
</div>
</div>
</div>
<br/>
<AdmonitionType type="tip">
Fluxul tipic: Aplicația, la pornire, se autentifică la serviciul de secrete (folosind un rol sau o identitate) și preia dinamic secretele de care are nevoie.
</AdmonitionType>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Automatizarea Infrastructurii Containerizate

:: content ::

**Containerizarea** a revoluționat modul în care aplicațiile sunt construite, livrate și rulate. În loc să ruleze direct pe un sistem de operare, aplicațiile sunt împachetate în unități izolate, portabile, numite **containere**.

Fiecare container include aplicația și **toate** dependențele sale (librării, fișiere binare, fișiere de configurare), asigurând că rulează consistent oriunde.

<br>

<AdmonitionType type="info">

Gândiți-vă la un container ca la o "cutie" standardizată care conține tot ce are nevoie o aplicație pentru a funcționa, eliminând problema clasică "dar la mine pe mașină funcționa".

</AdmonitionType>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Configurarea și Administrarea cu Docker

:: content ::

**Docker** este platforma open-source de facto pentru crearea și gestionarea containerelor. A simplificat procesul de containerizare, făcându-l accesibil pentru toți dezvoltatorii.

**Concepte Cheie Docker:**

<div class="ns-c-tight">

- **`Dockerfile`**: Un fișier text, similar cu un script, care conține instrucțiunile pas cu pas pentru a construi o imagine de container (ex: `FROM ubuntu`, `COPY . .`, `RUN npm install`).
- **Imagine (Image)**: Un șablon "read-only" care conține aplicația și dependențele sale. Imaginile sunt construite pe baza unui `Dockerfile`.
- **Container**: O instanță rulabilă a unei imagini. Puteți porni, opri, muta și șterge containere. Este unitatea de execuție.
- **Docker Hub / Registry**: Un registru pentru stocarea și distribuirea imaginilor de container, similar cu GitHub pentru cod.

</div>
<br/>

Automatizarea cu Docker implică scrierea de `Dockerfile`-uri optimizate și integrarea comenzilor Docker (`docker build`, `docker run`, `docker push`) în pipeline-urile CI/CD.

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Podman: O Alternativă la Docker

:: content ::

**Podman** este un motor de containere open-source, nativ pentru Linux, care oferă o alternativă directă la Docker, dar cu o arhitectură fundamental diferită. Este conceput pentru a fi compatibil la nivel de comenzi, permițând o tranziție ușoară.

Principala sa inovație este eliminarea procesului centralizat (daemon).

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Arhitectură fără Daemon</h3>
    <div class="mt-4">
    
Spre deosebire de **Docker**, care folosește un proces centralizat (daemon) ce rulează constant ca `root`, **Podman** este "daemonless". Fiecare comandă rulează ca un proces separat, direct sub utilizatorul care a lansat-o.

</div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Securitate Îmbunătățită</h3>
    <div class="mt-4">
    
Datorită arhitecturii fără daemon, **Podman** poate rula containere fără privilegii de `root` ("rootless") în mod implicit. Acest lucru reduce semnificativ suprafața de atac și este considerat o practică de securitate superioară.

</div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Podman vs. Docker: Alte Diferențe

:: content ::

Pe lângă arhitectură, cele două unelte diferă și în modul de abordare a ecosistemului și a compatibilității.

<div class="grid grid-cols-2 gap-8 mt-8 text-center">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Compatibilitate CLI</h3>
    <div class="mt-4">
    
Majoritatea comenzilor `docker` funcționează identic cu `podman`. Mulți utilizatori creează un alias pentru a face tranziția transparentă:
<br/>
``bash
alias docker=podman
``
</div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-admon-bg-color)] p-6 rounded-lg border border-[var(--neversink-admon-border-color)]">
    <h3 class="text-xl font-bold text-[var(--neversink-text-color)]">Ecosistem</h3>
    <div class="mt-4">
    
**Docker** oferă o suită integrată (Docker Compose, Docker Swarm).

<br/><br/>

**Podman** se concentrează pe gestionarea containerelor și se integrează cu unelte specializate precum **Buildah** (pentru construit imagini) și **Skopeo** (pentru inspectat și copiat imagini).
</div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---
:: title ::

# Orchestrarea cu Kubernetes și Helm

:: content ::

Rularea unui singur container este simplă. Dar gestionarea a sute sau mii de containere într-un mediu de producție (scalare, networking, high availability) necesită un **orchestrator**.

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

### Kubernetes (K8s)

Este platforma open-source standard pentru automatizarea implementării, scalării și gestionării aplicațiilor containerizate. Kubernetes grupează containerele în unități logice și gestionează complexitatea legată de rețea, stocare și load balancing.

</div>
<div>

### Helm

Este "managerul de pachete" pentru Kubernetes. Helm permite definirea, instalarea și actualizarea chiar și a celor mai complexe aplicații Kubernetes printr-un sistem de "chart-uri" (șabloane). Simplifică dramatic gestionarea manifestelor Kubernetes.

</div>
</div>

<AdmonitionType type="tip" class="mt-6">
Terraform poate proviziona clusterul de Kubernetes, iar Ansible poate configura nodurile, în timp ce Helm implementează aplicația în interiorul clusterului.
</AdmonitionType>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Monitorizare și Feedback Automat

:: content ::

Odată ce infrastructura și aplicațiile sunt implementate, este esențial să le monitorizăm performanța în timp real pentru a detecta problemele proactiv și pentru a colecta date. În DevOps, acest proces este, de asemenea, automatizat.

**Scopul Monitorizării Automate:**

<div class="ns-c-tight">

- **Detectarea Proactivă a Problemelor**: Identificarea anomaliilor (ex: consum crescut de CPU, erori în aplicație) înainte ca acestea să afecteze utilizatorii.
- **Alertare Automată**: Trimiterea de notificări automate către echipa potrivită (prin Slack, PagerDuty, etc.) atunci când se depășesc anumiți praguri.
- **Vizibilitate și Înțelegere**: Crearea de dashboard-uri care oferă o imagine clară asupra sănătății sistemului.
- **Optimizarea Performanței**: Colectarea de metrice pentru a identifica blocajele (bottlenecks) și a planifica îmbunătățirile.

</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Unelte Populare de Monitorizare

:: content ::

Ecosistemul de monitorizare este vast, dar un "stack" (set de unelte) a devenit extrem de popular în lumea cloud-native și a containerelor.

<div class="grid grid-cols-3 gap-6 mt-8">
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">Prometheus</h3>
    <div class="text-sm mt-2">
    O bază de date open-source de tip "time series" (serii de timp), specializată în colectarea de metrice. Folosește un model "pull", interogând periodic endpoint-uri HTTP expuse de aplicații și infrastructură.
    </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">Grafana</h3>
    <div class="text-sm mt-2">

O platformă open-source pentru vizualizare și analiză. Se conectează la diverse surse de date (inclusiv Prometheus) pentru a crea dashboard-uri interactive și alerte puternice.
    
  </div>
  </div>
  <div class="neversink-cyan-light-scheme bg-[var(--neversink-bg-color)] p-5 rounded-lg text-center">
    <h3 class="text-lg font-bold text-[var(--neversink-text-color)]">ELK Stack</h3>
    <div class="text-sm mt-2">

Un set de unelte pentru managementul log-urilor: **E**lasticsearch (căutare și analiză), **L**ogstash (colectare și procesare) și **K**ibana (vizualizare). Permite centralizarea și analiza log-urilor de la sute de servicii.
   
  </div>
  </div>
</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Politici de Securitate și Conformitate Automatizată

:: content ::

Securitatea nu este un pas final, ci un proces continuu, integrat în fiecare fază a ciclului DevOps. Această abordare se numește **DevSecOps**. Automatizarea este cheia pentru a implementa securitatea la scară largă.

**Practici de Securitate Automatizată:**

<div class="ns-c-tight">

- **Scanarea Automată a Codului (SAST & DAST)**: Integrarea în pipeline-ul CI/CD a unor unelte care scanează codul sursă și aplicația în execuție pentru a detecta vulnerabilități cunoscute.
- **Scanarea Containerelor și Dependințelor**: Analiza automată a imaginilor Docker și a librăriilor terțe pentru a identifica pachete cu vulnerabilități de securitate.
- **Aplicarea Automată a Politicilor (Policy as Code)**: Definirea politicilor de securitate și conformitate ca și cod (ex: cine are acces la ce resurse, ce porturi pot fi deschise) și aplicarea lor automată cu unelte de IaC.
- **Audit și Monitorizare Continuă**: Verificarea automată și constantă a configurațiilor pentru a detecta devieri de la standardele de securitate.

</div>

---
layout: top-title
align: c
color: cyan-light
---

:: title ::

# Practici de Versionare și Colaborare (GitOps)

:: content ::

**GitOps** este o evoluție a IaC care folosește **Git** ca **unică sursă de adevăr** (`single source of truth`) pentru a gestiona atât infrastructura, cât și aplicațiile.

**Cum funcționează?**

<div class="ns-c-tight">

1.  **Starea Dorită în Git**: Întreaga stare dorită a sistemului (ex: manifestele Kubernetes, configurațiile Terraform) este stocată declarativ într-un repozitoriu Git.
2.  **Modificări prin Pull Request**: Orice modificare a infrastructurii sau a aplicației se face printr-un Pull Request (PR) în Git. Acest lucru asigură revizuirea codului, colaborarea și un istoric complet al schimbărilor.
3.  **Sincronizare Automată**: Un agent automatizat (ex: Argo CD, Flux) rulează în cluster și compară continuu starea live a sistemului cu starea definită în Git. Dacă detectează o diferență, aplică automat modificările necesare pentru a sincroniza starea.

</div>
<br/>
<AdmonitionType type="info">

Cu GitOps, nu mai aplici modificări manual cu `kubectl apply` sau `terraform apply`. Totul este condus de commit-uri în Git.

</AdmonitionType>