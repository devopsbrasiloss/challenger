# Prova Técnica — DevOps / Infraestrutura Linux & Windows

---

## Dados do candidato

| Campo | Resposta |
|-------|----------|
| Nome | |
| Telefone / WhatsApp | |
| E-mail | |
| Pretensão salarial | |
| Por onde ficou sabendo da vaga? | ☐ LinkedIn ☐ Grupos de WhatsApp/Telegram ☐ Outros canais |

---

## SSH

**6. Diretiva do SSH para restringir os usuários autorizados a fazer login**

- `AllowUsers`
- `LimitUsers`
- `DenyUsers`

**7. Parâmetro que restringe o login do usuário root via SSH**

- `AllowRootLogin`
- `RootLoginRestricted`
- `PermitRootLogin`

---

## DNS e resolução de nomes

**8. Diretiva do `/etc/resolv.conf` que define o servidor de consulta DNS**

- `search`
- `nameserver`
- `domain`

**9. Arquivo de configuração responsável pelo mapeamento de IPs em nomes**

- `/etc/resolv.conf`
- `/etc/nsswitch.conf`
- `/etc/hosts`

---

## Logs de autenticação

**10. Caminho dos logs de autenticação em sistemas Red Hat Like**

- `/var/log/secure`
- `/var/log/secury`
- `/var/loging/secure`

**11. Caminho dos logs de autenticação em sistemas Debian Like**

- `/var/log/auth.logging`
- `/var/log/auth.log`
- `/var/loging/auth.log`

---

## Usuários, permissões e privilégios

**12. Comando para usuários comuns obterem privilégios de outros usuários**

- `chmod`
- `su`
- `sudo`

> Observação: tanto `su` quanto `sudo` permitem assumir privilégios de outros usuários. `sudo` é a alternativa mais aceita por permitir delegação granular sem compartilhar senha.

**14. Comando para trocar a senha de um usuário Linux**

- `change`
- `alter`
- `passwd`

**15. Comando para trocar as permissões de usuário e grupo de arquivos/diretórios**

- `chown`
- `chmod`
- `perm`

**16. Comando para trocar os donos de arquivos**

- `chown`
- `chmod`
- `owner`

---

## Rede (Linux)

**13. Valor de TTL esperado como resposta padrão em um PING a um servidor Linux**

- `32`
- `64`
- `128`

**18. Comando para testar a conexão com uma porta TCP específica**

- `Ping`
- `nc`
- `netstat`

**20. Teste de conexão TCP diretamente pela shell, sem ferramentas externas**

- `echo '' > /tcp/ip/porta`
- `connect IP PORT`
- `echo '' > /dev/tcp/IP/PORTA`

---

## Shell script

**17. Shebang correto para o bash (`/bin/bash`)**

- `#!/usr/bin/bash`
- `#!bash/bin/bash`
- `#!/bin/bash`

---

## HTTP

**21. Método HTTP usado para enviar dados ao servidor (formulários)**

- `GET`
- `POST`
- `PUT`

**22. Código de status HTTP que indica "Não Encontrado"**

- `403`
- `404`
- `500`

**23. Cabeçalho HTTP que indica o tipo de conteúdo retornado**

- `Content-Type`
- `Accept-Type`
- `Response-Type`

---

## Windows — administração

**19. Comando do Windows para testar a conexão com uma porta TCP específica**

- `telnet`
- `ipconfig`
- `nslookup`

**24. Ferramenta para gerenciar usuários e grupos locais**

- `taskmgr`
- `netstat`
- `lusrmgr.msc`

**25. Comando para verificar se a máquina está unida a um domínio**

- `whoami /fqdn`
- `systeminfo`
- `echo %USERDOMAIN%`

> Observação: `systeminfo` e `echo %USERDOMAIN%` também exibem informação de domínio. `whoami /fqdn` retorna o nome distinto completo (FQDN) do usuário no domínio.

**26. Comando que adiciona um computador a um domínio**

- `add-computer -domainname`
- `join-domain`
- `net join`

**27. Atalho para abrir o Gerenciador de Serviços do Windows**

- `services.msc`
- `msconfig`
- `taskmgr`

**28. Comando que abre o Gerenciador de Certificados do usuário atual**

- `certman.msc`
- `certutil`
- `certmgr.msc`

---

## Contas de domínio (UPN / SAM)

**29. Forma correta de representar uma conta no formato UPN**

- `dominio\usuario`
- `usuario@dominio`
- `usuario:dominio`

**30. Forma correta de representar uma conta no formato SAM**

- `dominio\usuario`
- `usuario@dominio.com`
- `usuario:dominio`

**31. Vantagem do formato UPN em relação ao formato SAM**

- Só funciona em servidores Linux
- É mais curto e compatível com NT4
- É compatível com autenticação baseada em nuvem e mais amigável a serviços modernos

---

## LDAP

**32. O que significa LDAP**

- Lightweight Directory Application Protocol
- Lightweight Directory Access Protocol
- Linux Directory Access Protocol

**33. Porta padrão do LDAP para conexões não seguras (sem TLS/SSL)**

- `636`
- `443`
- `389`

**34. Como é chamado o ponto inicial da árvore de diretórios em um servidor LDAP**

- Root DN
- DN (Distinguished Name)
- CN (Common Name)

---