# 🛡️ Simulação de Ataques de Força Bruta com Kali Linux, Medusa e Hydra

Este repositório documenta a minha resolução do desafio prático proposto pela **Digital Innovation One (DIO)** na trilha de Cibersegurança. O objetivo do laboratório foi simular cenários reais de auditoria e ataques de força bruta (*Brute Force*) e *Password Spraying* em um ambiente controlado, além de propor medidas efetivas de mitigação.

> ⚠️ **Aviso Legal:** Todas as atividades, comandos e técnicas descritos neste documento foram executados estritamente em um ambiente de laboratório isolado (máquinas virtuais locais) para fins educacionais. Nunca execute esses testes em sistemas sem autorização explícita.

---

## 🎯 Objetivos do Laboratório

* Configurar um ambiente de testes isolado utilizando virtualização;
* Compreender o funcionamento de ataques de força bruta em diferentes protocolos e serviços (FTP, HTTP/Web e SMB);
* Utilizar ferramentas de auditoria do Kali Linux (**Medusa**, **Hydra** e **Enum4linux**);
* Documentar o processo de *troubleshooting* (resolução de problemas) durante os testes;
* Propor contramedidas de segurança para proteger os serviços explorados.

---

## 🖥️ Arquitetura e Configuração do Ambiente

Para garantir que nenhum tráfego malicioso vazasse para a rede externa, configurei duas máquinas virtuais no **VirtualBox** utilizando uma interface de rede **Host-Only (Placa Exclusiva de Hospedeiro)**:

* **Máquina Atacante:** Kali Linux (`IP: 192.168.56.101` *(exemplo - substitua pelo seu IP)*)
* **Máquina Alvo:** Metasploitable 2 (`IP: 192.168.56.102` *(exemplo - substitua pelo seu IP)*)

### Preparação das Wordlists
Para agilizar os testes no laboratório, criei duas wordlists simples diretamente no Kali Linux contendo usuários e senhas comuns (incluindo as credenciais padrão do Metasploitable):

```bash
# Criando wordlist de usuários
cat <<EOF > users.txt
admin
msfadmin
user
root
service
postgres
EOF

# Criando wordlist de senhas
cat <<EOF > passwords.txt
123456
password
admin
msfadmin
root
toor
EOF
```

---

## ⚔️ Cenários de Ataque Executados

### 1. Força Bruta no Serviço FTP (Medusa)

O protocolo FTP (porta 21) transmite dados em texto claro e, sem políticas de bloqueio, é um alvo clássico para ataques de dicionário.

* **Ferramenta:** Medusa
* **Comando executado:**
```bash
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M ftp -t 4
```
* **Parâmetros:**
  * `-h`: IP do alvo;
  * `-U` / `-P`: Caminhos para as listas de usuários e senhas;
  * `-M ftp`: Módulo correspondente ao serviço atacado;
  * `-t 4`: Número de *threads* simultâneas.
* **Resultado:** O Medusa identificou com sucesso as credenciais válidas (`msfadmin:msfadmin` e `user:user`).
* **Validação:** Realizei o acesso via terminal utilizando `ftp 192.168.56.102` e confirmei o login.

---

### 2. Ataque a Formulário Web no DVWA (Troubleshooting: Medusa ➡️ Hydra)

O segundo cenário consistia em automatizar tentativas de login na aplicação web **DVWA (Damn Vulnerable Web Application)**, hospedada no Metasploitable 2 (com nível de segurança configurado em *Low*).

* **O Problema Encontrado:** Inicialmente, tentei utilizar o módulo `web-form` do **Medusa** conforme a proposta original. No entanto, o Medusa apresentava falhas ao lidar com o redirecionamento HTTP e com o gerenciamento do cookie de sessão (`PHPSESSID`) exigido pelo DVWA para manter o estado da autenticação, resultando em falsos negativos ou travamentos na execução.
* **A Solução (Hydra):** Como alternativa de *troubleshooting*, optei por utilizar o **THC-Hydra**, que possui um módulo `http-get-form` mais flexível para manipular parâmetros de URL e cookies de sessão.
* **Passo a passo da execução:**
  1. Fiz login manual no DVWA para capturar o `PHPSESSID` ativo através das Ferramentas de Desenvolvedor do navegador (F12).
  2. Executei o Hydra passando o cookie na requisição:

```bash
hydra -L users.txt -P passwords.txt 192.168.56.102 http-get-form "/dvwa/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:F=Username and/or password incorrect.:H=Cookie: security=low; PHPSESSID=SEU_ID_DE_SESSAO_AQUI"
```
* **Parâmetros:**
  * `http-get-form`: Método utilizado pelo formulário de login do DVWA;
  * `F=Username and/or password incorrect.`: String que indica ao Hydra que a tentativa falhou;
  * `H=Cookie...`: Cabeçalho HTTP customizado injetando a sessão válida.
* **Resultado:** O Hydra contornou o bloqueio de sessão e encontrou rapidamente a credencial `admin:password`.

---

### 3. Enumeração e Password Spraying em SMB (Enum4linux + Medusa)

Diferente do força bruta tradicional (que testa várias senhas para um usuário), o **Password Spraying** testa uma única senha comum contra vários usuários para evitar o bloqueio de contas (*Account Lockout*).

* **Passo 1: Enumeração de Usuários**
  Antes de atacar, utilizei o `enum4linux` para descobrir quais usuários existiam no sistema alvo através do protocolo SMB (portas 139/445):
  ```bash
  enum4linux -U 192.168.56.102
  ```
  *(Salvei os usuários encontrados no arquivo `smb_users.txt`)*

* **Passo 2: Execução do Password Spraying**
  Utilizei o Medusa para testar a senha `msfadmin` em toda a lista de usuários enumerados:
  ```bash
  medusa -h 192.168.56.102 -U smb_users.txt -p msfadmin -M smbnt
  ```
* **Resultado:** A ferramenta validou o acesso para o usuário `msfadmin`, demonstrando o risco de utilizar senhas padrão em redes corporativas.

---

## 🛡️ Medidas de Mitigação e Prevenção

Com base nas vulnerabilidades exploradas neste laboratório, recomendo as seguintes práticas de defesa (*Blue Team*):

1. **Política de Bloqueio de Contas (Account Lockout):** Configurar o sistema para bloquear temporariamente o usuário ou o endereço IP após um número limite de tentativas falhas (ex: 5 tentativas em 10 minutos).
2. **Uso de Fail2Ban:** Implementar ferramentas de prevenção de intrusão baseadas em logs (como o *Fail2Ban* no Linux) para banir automaticamente IPs que realizam múltiplas requisições de autenticação em serviços como FTP, SSH e HTTP.
3. **Autenticação Multifator (MFA):** Exigir um segundo fator de autenticação, tornando senhas vazadas ou descobertas por força bruta insuficientes para o acesso.
4. **Políticas de Senhas Fortes:** Proibir o uso de senhas padrão, exigir complexidade (letras maiúsculas, minúsculas, números e símbolos) e comprimento mínimo de 12 caracteres.
5. **Desativação de Protocolos Inseguros e Enumeração Anônima:**
   * Substituir o **FTP** por **SFTP** ou **FTPS** (que utilizam criptografia).
   * Restringir o acesso anônimo (*Null Sessions*) no protocolo **SMB** para impedir a enumeração de usuários via ferramentas como `enum4linux`.
6. **Proteção em Aplicações Web:** Implementar tokens Anti-CSRF nos formulários de login, utilizar CAPTCHA após falhas consecutivas e aplicar *Rate Limiting* no servidor web ou WAF.

---

## 📁 Estrutura do Repositório

```text
├── README.md          # Documentação completa do projeto
├── wordlists/         # Wordlists utilizadas nos testes
│   ├── users.txt
│   └── passwords.txt
└── images/            # (Opcional) Capturas de tela das execuções
```

---

## 📚 Conclusão e Aprendizados

Este desafio consolidou na prática como serviços mal configurados e credenciais fracas expõem toda a infraestrutura de uma rede. Além de dominar a sintaxe do **Medusa** e técnicas de enumeração, o maior aprendizado técnico ocorreu durante o *troubleshooting* no ataque ao DVWA: entender como a aplicação gerencia sessões HTTP e adaptar a estratégia migrando para o **Hydra** reforçou a importância de compreender o funcionamento dos protocolos por baixo das ferramentas automatizadas.
