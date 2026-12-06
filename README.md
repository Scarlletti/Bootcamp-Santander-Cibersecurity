# Simulação de Ataques de Força Bruta com Medusa

![Bootcamp](https://img.shields.io/badge/Bootcamp-Santander_Ciberseguranca-E75480)
![Ferramenta](https://img.shields.io/badge/Ferramenta-Medusa_v2.3-CDB4DB)
![SO](https://img.shields.io/badge/Ambiente-Kali_Linux_2025-9B79B0)
![Virtualiza%C3%A7%C3%A3o](https://img.shields.io/badge/Virtualiza%C3%A7%C3%A3o-Oracle_VirtualBox-FADADD)
![Tipo](https://img.shields.io/badge/Natureza-Laborat%C3%B3rio_Educacional-B65B84)

> Desafio prático do **Bootcamp Santander de Cibersegurança** — simulação de ataques de força bruta contra serviços FTP, formulário web (DVWA) e SMB em ambiente 100% controlado e isolado.

---

[🇧🇷 Português](README.md) · [🇬🇧 English](README.en.md)

## 🌸 Resumo executivo

Laboratório educacional de segurança de autenticação em FTP, DVWA e SMB, com Kali Linux e Metasploitable 2. O relatório registra enumeração, validação de credenciais de teste e recomendações de mitigação. O objetivo é entender por que credenciais fracas e serviços desatualizados representam riscos e como reduzir esses riscos.

```mermaid
flowchart LR
    H[Host com VirtualBox] --- N[Rede host-only]
    N --- A[Kali Linux]
    N --- B[Metasploitable 2]
    B --- F[FTP]
    B --- W[DVWA]
    B --- S[SMB]
    classDef pink fill:#FADADD,stroke:#E75480,color:#563B58
    classDef lilac fill:#E6D8F0,stroke:#9B79B0,color:#563B58
    class A,B pink
    class H,N,F,W,S lilac
```

## ⚠️ Aviso Legal

Este projeto tem **finalidade exclusivamente educacional**. Todos os testes foram executados em um **laboratório privado e isolado**, construído com máquinas virtuais em rede *host-only* (VirtualBox), sem testar sistemas de terceiros. A configuração host-only foi relatada; a ausência de outros adaptadores ou rotas para a Internet não foi verificada nesta revisão.

A execução de ataques de força bruta contra sistemas que você não possui autorização explícita para testar é **crime**, previsto no art. 154-A do Decreto-Lei nº 2.848/1940 (Código Penal), incluído pela Lei nº 14.155/2021 ("Lei Carolina Dieckmann"). Use este material apenas para aprender e praticar em ambientes que você controla.

---

## 📋 Sobre o Projeto

O objetivo deste desafio foi compreender, na prática, como ataques de **força bruta** funcionam contra três vetores clássicos de autenticação: **FTP**, **formulários web** e **SMB**. Utilizando o **Kali Linux** como máquina atacante e o **Metasploitable 2** como alvo, o experimento cobre o ciclo completo de um teste de intrusão básico: preparação do ambiente, enumeração de serviços, execução dos ataques com a ferramenta **Medusa**, validação dos acessos obtidos e, por fim, a proposição de medidas de mitigação.

Mais do que simplesmente "quebrar senhas", o exercício demonstra **por que credenciais fracas e serviços legados expostos continuam sendo uma das principais causas de comprometimento de sistemas**, e como defensores podem se antecipar a esse tipo de ataque.

### 🎯 Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta e dicionário;
- Enumerar serviços e versões com **Nmap** e **enum4linux**;
- Executar ataques com **Medusa** contra os módulos `ftp`, `http` (formulário) e `smbnt`;
- Validar credenciais obtidas com clientes nativos (`ftp`, navegador, `smbclient`);
- Documentar processos técnicos de forma clara e reproduzível;
- Propor medidas de mitigação direcionadas a cada serviço atacado.

---

## 🖥️ Ambiente de Laboratório

| Componente | Papel | Sistema / Serviço | Endereço IP |
|---|---|---|---|
| **Kali Linux** | Atacante | Medusa v2.3, Nmap 7.95, enum4linux, smbclient | `não confirmado no relatório` |
| **Metasploitable 2** | Alvo | vsFTPD 2.3.4, Apache 2.2.8 + DVWA, Samba 3.0.20, OpenSSH 4.7p1 | `192.168.56.101` → `192.168.56.102`* |
| **Host físico** | Virtualização | Oracle VirtualBox | — |

> \* **Observação:** o endereço do alvo alternou entre `192.168.56.101` e `192.168.56.102` ao longo do laboratório em função de reinícios das VMs (lease DHCP na rede host-only). Os registros indicam o nome NetBIOS **METASPLOITABLE** em `192.168.56.102`. O endereço do Kali também foi listado originalmente como `192.168.56.102`; portanto, a atribuição deve ser conferida nas capturas e não pressupõe uso simultâneo do mesmo IP.

**Rede:** *host-only*, que permite comunicação entre o host e as VMs. Para impedir acesso externo, também é necessário verificar se não existem adaptadores adicionais, roteamento ou encaminhamento de tráfego.

---

## 🔬 Metodologia

O experimento seguiu cinco etapas sequenciais, reproduzindo o fluxo real de um teste de intrusão autorizado:

| Etapa | Descrição | Ferramentas |
|---|---|---|
| 1 | Preparação e verificação do ambiente | VirtualBox, `ip a`, `ping` |
| 2 | Enumeração de serviços e versões | `nmap`, `enum4linux` |
| 3 | Força bruta em **FTP** + validação | `medusa` (módulo `ftp`), `ftp` |
| 4 | Força bruta em **formulário web (DVWA)** + validação | DevTools, `medusa` (módulo `http`), navegador |
| 5 | Enumeração e força bruta em **SMB** + validação | `enum4linux`, `medusa` (módulo `smbnt`), `smbclient` |

---

## 🧪 Etapa 1 — Preparação do Ambiente

A VM alvo (Metasploitable 2) foi iniciada no VirtualBox e o endereço IP confirmado com o comando `ip a`. Em seguida, a partir do Kali, um teste de conectividade (`ping`) garantiu que o alvo estava acessível na rede host-only antes de qualquer atividade ofensiva.

```bash
# Na VM alvo (Metasploitable 2)
ip a

# Na VM atacante (Kali Linux)
ping -c 4 192.168.56.101
```

**Figura 1 — Alvo Metasploitable 2: confirmação do endereço IP com `ip a`.**

![Alvo Metasploitable com ip a](evidencias/01-ambiente/01-alvo-metasploitable-ip.png)

**Figura 2 — Kali Linux: teste de conectividade com `ping` ao alvo.**

![Ping do Kali ao alvo](evidencias/01-ambiente/02-teste-conectividade-ping.png)

---

## 🔍 Etapa 2 — Enumeração de Serviços com Nmap

Antes de atacar, foi realizada uma varredura direcionada nas portas dos serviços-alvo do desafio (FTP, SSH, HTTP e SMB), com detecção de versões (`-sV`). O resultado orientou toda a estratégia de ataque posterior.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

**Figura 3 — Varredura Nmap: portas abertas e versões dos serviços no alvo.**

![Nmap varredura de serviços](evidencias/02-enumeracao/03-nmap-varredura-servicos.png)

**Figura 4 — Nmap + `ip a` no Kali: mapeamento completo da rede do laboratório.**

![Nmap e IPs das máquinas](evidencias/02-enumeracao/04-nmap-ip-maquinas.png)

### Superfície de ataque identificada

| Porta | Serviço | Versão identificada | Risco relevante |
|---|---|---|---|
| 21/tcp | FTP | **vsftpd 2.3.4** | Versão obsoleta; autenticação em texto claro |
| 22/tcp | SSH | OpenSSH 4.7p1 | Versão antiga (protocolo 2.0) |
| 80/tcp | HTTP | Apache 2.2.8 + **DVWA** | Aplicação intencionalmente vulnerável |
| 139/tcp | NetBIOS | Samba smbd 3.X–4.X | Enumeração de usuários/compartilhamentos |
| 445/tcp | SMB | Samba smbd 3.X–4.X | Superfície clássica de força bruta |

A versão **2.3.4 do vsFTPD** e a **3.0.20 do Samba** são notoriamente afetadas por vulnerabilidades públicas — um lembrete de que manter serviços desatualizados expostos já é, por si só, um risco.

---

## 💥 Etapa 3 — Força Bruta em FTP

### 3.1 Criação das wordlists

Foram criadas listas curtas de usuários e senhas para o ataque de dicionário:

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt
```

> As wordlists completas estão versionadas em [`wordlists/`](wordlists/).

**Figura 5 — Criação das wordlists `users.txt` e `pass.txt`.**

![Criação das wordlists](evidencias/03-ataque-ftp/05-criacao-wordlists.png)

### 3.2 Execução do ataque com Medusa

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

| Parâmetro | Função |
|---|---|
| `-h` | Host alvo |
| `-U` / `-P` | Arquivos de usuários e senhas |
| `-M ftp` | Módulo de ataque FTP |
| `-t 6` | 6 threads paralelas |

**Figura 6 — Medusa testando combinações usuário/senha contra o serviço FTP.**

![Ataque Medusa FTP](evidencias/03-ataque-ftp/06-medusa-ataque-ftp-inicio.png)

### 3.3 Resultado e validação

O Medusa encontrou a credencial **`msfadmin : msfadmin`** — o clássico par usuário/senha idênticos do Metasploitable. O acesso foi validado com o cliente FTP nativo, confirmando o login bem-sucedido (`230 login successful`) no **vsFTPD 2.3.4**.

**Figura 7 — `ACCOUNT FOUND`: credencial válida identificada pelo Medusa.**

![Credencial encontrada](evidencias/03-ataque-ftp/07-medusa-credencial-encontrada.png)

**Figura 8 — Validação do acesso: login FTP bem-sucedido com a credencial descoberta.**

![Login FTP validado](evidencias/03-ataque-ftp/08-ftp-login-validado.png)

---

## 🌐 Etapa 4 — Força Bruta em Formulário Web (DVWA)

### 4.1 Análise do formulário de login

Antes de automatizar, é preciso entender o alvo. Com o **Firefox DevTools** (aba *Network*), submeti um login de teste e inspecionei a requisição `POST` para `login.php`:

- **Campos do formulário:** `username`, `password`, `Login`;
- **Mensagem de falha:** `Login failed` — string necessária para o parâmetro `FAIL` do Medusa.

**Figura 9 — DevTools: análise da requisição POST do login do DVWA (campos e mensagem de falha).**

![Análise do formulário DVWA](evidencias/04-ataque-web-dvwa/09-dvwa-analise-formulario-login.png)

### 4.2 Execução do ataque (módulo HTTP)

Com os campos e a mensagem de falha mapeados, o ataque foi configurado no módulo `http` do Medusa:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

Os marcadores `^USER^` e `^PASS^` são substituídos dinamicamente por cada combinação das wordlists, simulando submissões reais do formulário.

**Figura 10 — Medusa no módulo `http`: ataque ao formulário de login do DVWA.**

![Ataque Medusa DVWA](evidencias/04-ataque-web-dvwa/10-medusa-ataque-http-form.png)

### 4.3 Resultado e validação

O ataque identificou a credencial **`admin : password`**. O login manual no navegador confirmou o acesso ao painel do DVWA ("You have logged in as 'admin'").

**Figura 11 — Validação: acesso ao DVWA como `admin` após força bruta bem-sucedida.**

![DVWA login validado](evidencias/04-ataque-web-dvwa/11-dvwa-login-admin-validado.png)

---

## 🗂️ Etapa 5 — Enumeração e Força Bruta em SMB

### 5.1 Enumeração com enum4linux

O `enum4linux` extraiu do serviço SMB/NetBIOS o grupo de trabalho (**WORKGROUP**), o nome NetBIOS (**METASPLOITABLE**), grupos de domínio e a lista de usuários conhecidos — informação valiosa para direcionar o ataque de força bruta.

```bash
enum4linux -a 192.168.56.102 > enum4_output.txt
```

**Figura 12 — enum4linux: enumeração de usuários, grupos e NetBIOS do alvo.**

![enum4linux SMB](evidencias/05-ataque-smb/12-enum4linux-enumeracao-smb.png)

### 5.2 Wordlists direcionadas

Com os usuários enumerados, listas específicas para o alvo foram criadas:

```bash
echo -e 'user\nmsfadmin\nservice' > smb_users.txt
echo -e 'password\n123456\nWelcome123\nmsfadmin' > senhas_spray.txt
```

**Figura 13 — Criação das wordlists direcionadas ao SMB.**

![Wordlists SMB](evidencias/05-ataque-smb/13-criacao-wordlists-smb.png)

### 5.3 Execução do ataque (módulo smbnt)

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

> `-t 2` limita as conexões simultâneas por host e `-T 50` o ritmo geral — controles importantes no SMB, serviço sensível a bloqueios e tráfego excessivo.

**Figura 14 — Medusa no módulo `smbnt`: ataque de força bruta ao SMB.**

![Ataque Medusa SMB](evidencias/05-ataque-smb/14-medusa-ataque-smbnt.png)

### 5.4 Resultado e validação

Nova credencial válida identificada para o usuário **`msfadmin`**, validada com o `smbclient`, que listou os compartilhamentos expostos pelo servidor **Samba 3.0.20-Debian** — incluindo o compartilhamento `tmp` aberto ("oh noes!") e diretórios sensíveis como `root` e `opt`.

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

**Figura 15 — smbclient: compartilhamentos SMB acessíveis com a credencial descoberta.**

![smbclient compartilhamentos](evidencias/05-ataque-smb/15-smbclient-compartilhamentos.png)

---

## 📊 Resultados Consolidados

| Vetor | Ferramenta/Módulo | Credencial obtida | Validação |
|---|---|---|---|
| FTP (porta 21) | `medusa -M ftp` | `msfadmin : msfadmin` | ✅ Login `230` no vsFTPD 2.3.4 |
| Web/DVWA (porta 80) | `medusa -M http` | `admin : password` | ✅ Sessão autenticada no DVWA |
| SMB (portas 139/445) | `medusa -M smbnt` | `msfadmin : msfadmin` | ✅ Listagem de shares via `smbclient` |

**Conclusão central:** com listas pequenas de credenciais de teste, o relatório registrou autenticações bem-sucedidas nos três serviços. Credenciais fracas ou padrões de fábrica continuam sendo o elo mais frágil da maioria dos ambientes.

---

## 🛡️ Recomendações de Mitigação

### Por serviço atacado

- **FTP**
  - Desativar o FTP legado (vsftpd 2.3.4 possui vulnerabilidades públicas, inclusive backdoor na CVE-2011-2523) e migrar para **SFTP/SCP**;
  - Cifragem obrigatória: credenciais em texto claro são trivialmente interceptáveis.

- **Aplicações Web (DVWA)**
  - **Bloqueio progressivo da conta** após N tentativas falhas e atraso crescente entre tentativas;
  - **CAPTCHA** ou prova de humanidade após falhas repetidas;
  - **MFA** para contas privilegiadas;
  - Monitorar logs de autenticação e alertar sobre padrões de força bruta.

- **SMB**
  - Atualizar o Samba (3.0.20 acumula CVEs críticas, ex.: CVE-2007-2447 — execução remota via `username map script`);
  - Restringir compartilhamentos por princípio do menor privilégio e remover compartilhamentos abertos/desnecessários;
  - Desabilitar sessões nulas e enumeração anônima.

### Medidas transversais

- Políticas de **senhas fortes e únicas** (sem credenciais padrão de fábrica);
- **Autenticação multifator (MFA)** sempre que possível;
- **Rate limiting** e bloqueio por IP em camadas de firewall/WAF;
- **Fail2ban** ou equivalente para banir automaticamente origens abusivas;
- **Segmentação de rede** e exposição mínima de serviços (portas desnecessárias desligadas);
- **Monitoramento centralizado de logs (SIEM)** com alertas para múltiplas falhas de autenticação.

---

## 📁 Estrutura do Repositório

```
.
├── README.md                  # Este documento (relatório do experimento)
├── README.en.md               # English report
├── docs/
│   └── comandos.md            # Passo a passo completo e reproduzível
├── wordlists/                 # Wordlists utilizadas no laboratório
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── evidencias/                # Capturas de tela organizadas por fase
    ├── 01-ambiente/           # Ambiente e conectividade
    ├── 02-enumeracao/         # Nmap
    ├── 03-ataque-ftp/         # Força bruta FTP
    ├── 04-ataque-web-dvwa/    # Força bruta formulário web
    └── 05-ataque-smb/         # Enumeração + força bruta SMB
```

## 🔁 Como Reproduzir

O guia completo de reprodução — da criação das VMs à validação dos acessos — está em **[`docs/comandos.md`](docs/comandos.md)**.

**Resumo rápido:**

1. Instale o VirtualBox e importe Kali Linux e Metasploitable 2;
2. Configure ambas as VMs em rede **host-only**;
3. Siga as etapas 1 a 5 documentadas neste README e em `docs/comandos.md`.

## 🛠️ Ferramentas e Tecnologias

| Categoria | Ferramenta |
|---|---|
| Virtualização | Oracle VirtualBox |
| SO atacante | Kali Linux |
| SO alvo | Metasploitable 2 (Ubuntu 8.10) |
| Enumeração | Nmap 7.95, enum4linux |
| Força bruta | Medusa v2.3 (módulos `ftp`, `http`, `smbnt`) |
| Validação | `ftp`, Firefox DevTools, `smbclient` |
| Alvos | vsFTPD 2.3.4 · DVWA · Samba 3.0.20 |
