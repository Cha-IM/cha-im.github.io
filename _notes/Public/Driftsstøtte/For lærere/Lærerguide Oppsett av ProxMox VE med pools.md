---
title: Lærerguide Oppsett av ProxMox VE med pools
feed: show
date: 08-12-2026
---


Denne lærerguiden samler hele oppsettet for å gi elever ekstern og isolert tilgang til egne virtuelle laboratorier på én Proxmox VE-node, inkludert alle rettighets- og SDN-justeringene som kreves i praksis.

  

## Del 1: Ekstern tilgang med Tailscale (Isolert lab-konto)

For å hindre at elevnoden har nettverksvei inn til ditt private hjemmenettverk, oppretter du en egen Tailscale-konto for skolelaben og bruker **Node Sharing**.

  

1. **Opprett en dedikert Tailscale-konto for laben:** Registrer en egen gratis konto (for eksempel knyttet til en skole- eller lab-e-post) på [tailscale.com](https://tailscale.com/).
    
2. **Installer Tailscale på Proxmox-noden:** Åpne **Shell** på noden og kjør:
    
    Bash
    
    ```
    curl -fsSL https://tailscale.com/install.sh | sh
    tailscale up
    ```
    
    Åpne lenken som dukker opp i terminalen og logg inn med **lab-kontoen**.
    
3. **Del noden med deg selv og elevene:**
    
    - Gå til **[login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines)** på lab-kontoen.
        
    - Klikk på treprikker-menyen (`...`) ved Proxmox-noden og velg **Share...**.
        
    - Send en delingslenke til din **private Tailscale-bruker** (slik at du kan administrere noden fra dine egne enheter uten å bytte konto).
        
    - Generer og send delingslenker til **elevene**.
        
4. **Unngå Subnet Routing:** Ikke aktiver `--advertise-routes` på denne noden. Da får elevene kun tilgang til selve Proxmox-grensesnittet (`[https://100.](https://100.)x.y.z:8006`) og kan ikke nå skolens lokalnett.
    

_Verifisering:_ Når en elev har installert Tailscale hjemme og godtatt delingslenken, kommer de rett inn på innloggingsskjermen til Proxmox via nodens Tailscale-IP (`[https://100.](https://100.)x.y.z:8006`).

  

## Del 2: Isolerte elevnettverk med Proxmox SDN

Med Software-Defined Networking (SDN) får hver elev sitt eget lukkede subnett med internettilgang, slik at elevene kan kjøre egne DHCP-servere og Active Directory-domener uten å forstyrre hverandre.

  

1. **Opprett SDN-sone:**
    
    - Gå til **Datacenter → SDN → Zones** og klikk **Add → Simple**.
        
    - Sett **ID** til `elevsone` og klikk **Add**.
        
2. **Opprett ett VNet per elev:**
    
    - Gå til **Datacenter → SDN → VNets** og klikk **Create**.
        
    - Sett **Name** til `vnetElev1` (f.eks. `vnetElev2` osv.), velg **Zone** `elevsone`, og klikk **Create**.
        
3. **Opprett subnett med NAT (internettilgang):**
    
    - Marker `vnetElev1` i listen og klikk **Create** under **Subnets** til høyre.
        
    - **Subnet:** `10.100.1.0/24` (bruk `10.100.2.0/24` for elev 2, `10.100.3.0/24` for elev 3 osv.)
        
    - **Gateway:** `10.100.1.1`
        
    - **SNAT:** Huk av denne boksen (gir VM-ene internettilgang ut gjennom Proxmox-noden).
        
    - Klikk **Create**.
        
4. **Aktiver SDN-konfigurasjonen (kritisk steg):**
    
    - Gå til **Datacenter → SDN** og klikk **Apply**.
        

_Verifisering:_ Under **Datacenter → SDN** står både `elevsone` og alle `vnetElevX` oppført med status **available**.

  

## Del 3: Elevbrukere, Resource Pools og rettigheter

Hver elev trenger en lokal brukerkonto, en egen Resource Pool og **fem konkrete rettighetsoppføringer** for at poolen skal være synlig og brukbar i grensesnittet.

  

1. **Opprett bruker:**
    
    - Gå til **Datacenter → Permissions → Users → Add**.
        
    - **User name:** `elev1` (bruk små bokstaver).
        
    - **Realm:** `Proxmox VE authentication server` (`pve`).
        
    - **Password:** Velg et startpassord og klikk **Add**.
        
2. **Opprett Resource Pool:**
    
    - Gå til **Datacenter → Permissions → Pools → Create**.
        
    - **Name:** `pool-elev1` (merk deg nøyaktig bruk av store/små bokstaver) og klikk **Create**.
        
3. **Tildel de fem rettighetene:** Gå til **Datacenter → Permissions → Add → User Permission** og legg inn følgende for `elev1@pve` (la **Propagate** stå avhuket):
    

|**Path**|**User**|**Role**|**Formål**|
|---|---|---|---|
|`/pool/pool-elev1`|`elev1@pve`|`PVEVMAdmin`|Full styring over egne VM-er, konsoll og snapshots|
|`/pool/pool-elev1`|`elev1@pve`|`PVEPoolUser`|**Påkrevd** for at poolen vises i menyen og kan velges ved VM-opprettelse|
|`/storage/local-lvm`|`elev1@pve`|`PVEDatastoreUser`|Lar eleven opprette virtuelle harddisker|
|`/storage/local`|`elev1@pve`|`PVEDatastoreUser`|Lar eleven lese ISO-filer (Windows Server / Windows 11)|
|`/sdn/zones/elevsone/vnetElev1`|`elev1@pve`|`PVESDNUser`|Låser eleven til kun sitt eget virtuelle nettverk|

> **Viktig om SDN-stien:** Nedtrekksmenyen i Proxmox viser kun `/sdn/zones/elevsone`. Du må selv skrive til `/vnetElev1` manuelt på slutten av stien (uten skråstrek etterpå).
> 
>   

_Verifisering:_ Logg inn som `elev1` i et inkognitovindu. `pool-elev1` skal være synlig i menyen til venstre, og under **Create VM** skal eleven kunne velge `pool-elev1` under **General** og kun se `vnetElev1` under **Network → Bridge**.

  

## Del 4: Hurtigoppsett for en hel klasse (CLI-skript)

Når SDN-nettverkene (`vnetElev1` til `vnetElev15`) er opprettet og aktivert med **Apply**, kan du opprette alle brukere, pools og rettigheter på få sekunder i **Shell** på Proxmox-noden:

  

Bash

```
for i in {1..15}; do
  pveum user add elev$i@pve --password "StartPassord123!"
  pveum pool add pool-elev$i
  pveum aclmod /pool/pool-elev$i -user elev$i@pve -role PVEVMAdmin
  pveum aclmod /pool/pool-elev$i -user elev$i@pve -role PVEPoolUser
  pveum aclmod /storage/local-lvm -user elev$i@pve -role PVEDatastoreUser
  pveum aclmod /storage/local -user elev$i@pve -role PVEDatastoreUser
  pveum aclmod /sdn/zones/elevsone/vnetElev$i -user elev$i@pve -role PVESDNUser
done
```

## Del 5: Instruks til elevene ved oppstart

Gi elevene disse fire punktene første gang de logger inn:

1. **Innlogging:** Koble til Tailscale på egen PC, åpne `https://[node-ip]:8006` i nettleseren, skriv inn brukernavn/passord og kontroller at **Realm** står på `Proxmox VE authentication server`.
    
2. **Visning:** Bytt gjerne visningen øverst til venstre fra _Server View_ til **Pool View** for å få en ryddig oversikt over eget område.
    
3. **Opprette ny VM:** Klikk **Create VM** oppe til høyre og husk alltid to valg:
    
    - Under fanen **General**: Velg din egen pool under **Resource Pool** (ellers får du rettighetsfeil).
        
    - Under fanen **Network**: Kontroller at **Bridge** står på ditt eget `vnetElevX`.
        
4. **Bruk Proxmox Console (noVNC):** Styr Windows Server og Windows 11 via **Console**-fanen i Proxmox. Da mister du aldri forbindelsen selv om du endrer IP-adresser eller brannmurregler inne i Windows.